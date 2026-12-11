---
tags: [charsheets, architecture]
---

# CharSheets — Global Architecture

> Language- and framework-agnostic. Defines the system's structural bones: what talks to what, how state flows, and where coupling is intentionally loose.

## Design Constraint: Light Load, Loose Coupling

The expected usage pattern is **read-heavy and write-light**:

- Users spend most of their time *viewing* a character sheet (static render, no server calls)
- Writes happen every few minutes (autosave) — low frequency, small payload
- CRUD operations (create/delete/clone sheet, manage sharing, account changes) are rare

This means we don't need a complex, high-throughput architecture out of the gate. What we *do* need is **strong decoupling** between components, so if/when load grows, we can evolve the architecture (shard the DB, split the monolith, add queues) without rewriting the core logic.

The guiding principle: **the server talks to abstractions, not implementations.**

## Three Tiers

```mermaid
flowchart TB
    subgraph FE["Front End — SPA (Svelte 5)"]
        direction LR
        SPA["<b>Browser</b><br/>Renders Templates in sandboxed iframes<br/>Calls REST API<br/>Holds access token in memory"]
    end

    subgraph Disk["Static Files — Disk"]
        direction LR
        TmplFiles["<b>templates/</b><br/>dnd5/1.0.0.html<br/>dnd5/1.0.0-thumb.png"]
    end

    subgraph SVR["Server — Python + FastAPI"]
        direction TB
        Static["Static File Server<br/>(SPA assets + Templates)"]
        Router["API Router<br/>/api/auth/* /api/sheets/*<br/>/api/templates/* /api/users/*"]
        Auth["Auth<br/>Service"]
        Sheet["Sheet<br/>Service"]
        User["User<br/>Service"]
        Tmpl["Template<br/>Service"]

        Static -.->|"serves SPA + Templates"| SPA
        Router --> Auth
        Router --> Sheet
        Router --> User
        Router --> Tmpl
        Auth --> SheetRepo["SheetRepository"]
        Auth --> UserRepo["UserRepository"]
        Sheet --> SheetRepo
        Sheet --> UserRepo
        User --> UserRepo
        Tmpl --> Disk
    end

    subgraph DB["Database — PostgreSQL"]
        direction LR
        DBData["Users · Refresh Tokens<br/>Sheets (JSONB values)"]
    end

    FE -- "HTTPS (static files)" --> Static
    FE -- "HTTPS (REST API)" --> Router
    UserRepo --> DBData
    SheetRepo --> DBData
```

### 1. Front End

A single-page application built with **Svelte 5** (ADR-0003).

**Responsibilities:**
- Fetch and display the SPA shell (HTML/CSS/JS) from the server's static file endpoint
- Render Sheet Templates as interactive, fillable documents **inside sandboxed iframes** (ADR-0006). Templates are isolated from the app's origin — no access to auth tokens or the API. Values are passed in/out via `postMessage`.
- Call the REST API for: sign up/in, Sheet CRUD, Template browsing, sharing management, export/import
- Manage auth state: hold the short-lived access token in memory, refresh it via httpOnly cookie
- Handle autosave: debounce changes, send periodic PUT requests (whole-Sheet last-write-wins), show save status
- Generate PNG exports client-side via `html2canvas`
- Show Write Access Warning when a Sheet is shared with read/write

**Does not:**
- Talk to the database directly
- Store sensitive data (passwords, private notes of other users)
- Contain business logic beyond UI state management and input debouncing

### 2. Server

A single server process built with **Python + FastAPI** (ADR-0004), handling both static file serving and API routing.

**Two halves:**

| Half | Role |
|------|------|
| **Static file server** | Serves the SPA's HTML, JS, CSS, and Template files (HTML + thumbnails). No logic — just file delivery. In production this could be offloaded to a CDN or reverse proxy without changing the architecture. |
| **API router** | Receives REST calls, delegates to the appropriate service, returns JSON responses. Thin — no business logic. |

#### CORS Policy

Single-origin only. In dev, Vite proxies `/api/*` to FastAPI so the browser sees one origin. In production, everything sits behind one domain. No CORS headers needed anywhere. See [[architecture/Tooling]].

#### Error Format

All API errors use RFC 7807 (Problem Details). FastAPI's `HTTPException` produces the standard format natively:

```json
{
  "type": "about:blank",
  "title": "Not Found",
  "status": 404,
  "detail": "No sheet with id 'abc123' exists."
}
```

#### Rate Limiting

Deferred for private beta (trusted users). A middleware slot is reserved in the API router for future rate limiting on auth endpoints.

**Services** (each is a module/package behind the router):

- **Auth Service** — sign up, sign in, token refresh, password reset, email verification. Owns user credentials. Talks to `UserRepository`.
- **Sheet Service** — CRUD for Sheets, autosave, metadata editing, archive/delete, sharing management, export/import, clone. Talks to `SheetRepository` and `UserRepository`.
- **User Service** — profile management, display name changes, account deletion. Talks to `UserRepository`.
- **Template Service** — serves the Template library (list available Templates, fetch a Template definition + thumbnail). Reads from the filesystem — no database. Template metadata (system, version) is inferred from the file path: `templates/{system}/{version}.html`.

#### Key abstraction: Per-Service Repositories

Each service declares its own repository interface rather than funneling through one monolithic DB Gateway. FastAPI's `Depends()` wires the concrete implementation.

```mermaid
flowchart LR
    AuthSvc["Auth Service"] --> UserRepo["UserRepository<br/>(interface)"]
    SheetSvc["Sheet Service"] --> SheetRepo["SheetRepository<br/>(interface)"]
    SheetSvc --> UserRepo
    UserSvc["User Service"] --> UserRepo
    TmplSvc["Template Service"] --> Disk[("templates/ on disk")]

    UserRepo --> Impl["PostgreSQL Impl"]
    SheetRepo --> Impl
    Impl --> RealDB[("PostgreSQL")]
```

This means:
- Testing: services can be unit-tested against a mock repository
- Swapping databases changes one module, not every service
- Future scaling: if a read replica or cache is added, the repository absorbs the change

### 3. Data Storage

Two storage backends, chosen for their domain fit:

| Storage | What | Why |
|---------|------|-----|
| **PostgreSQL** (ADR-0005) | Users, auth tokens, Sheet metadata, Sheet field values (`JSONB`), sharing permissions | Relational integrity for structured data; `JSONB` for variable-content field values without schema migrations |
| **Filesystem** (ADR-0007) | Template HTML definitions, Template thumbnails | Version-controlled in git, no DB overhead, instant dev iteration |

| Entity | Stored in | Contains |
|--------|-----------|----------|
| **User** | PostgreSQL (relational) | Email, hashed password, display name, verification status, refresh token hash, creation date |
| **Sheet** | PostgreSQL (relational + `JSONB`) | Creator reference, Template reference + version, metadata labels, creation/modification dates, archive status (relational). Template field values, private notes, sharing permissions (`JSONB`). |
| **Template** | Filesystem | `templates/{system}/{version}.html` — HTML/CSS definition. `templates/{system}/{version}-thumb.png` — preview thumbnail. Metadata (system, version) inferred from path. |

## Template Rendering Model

Templates are rendered in **sandboxed iframes** (ADR-0006). The app shell loads the Template HTML into an iframe. The iframe has `sandbox="allow-same-origin"` — styles and layout render normally, but scripts are blocked. The app communicates field values in and out via `postMessage`:

```
App Shell (Svelte)          ───postMessage───►   Sandboxed iframe
(holds auth token,           ◄──postMessage───    (renders Template HTML,
 calls API, manages state)                         no access to app origin)
```

This means Template CSS must be self-contained — no access to parent page styles or fonts unless explicitly passed.

## Authentication Flow

**Decision: hybrid JWT + refresh token** (see [[Session Management]] for detailed rationale)

```mermaid
sequenceDiagram
    participant Browser
    participant Server

    Note over Browser,Server: Sign In
    Browser->>Server: POST /api/auth/signin {email, password}
    activate Server
    Server-->>Server: validate credentials
    Server->>Browser: 200 OK {accessToken, expires}<br/>Set-Cookie: refreshToken (httpOnly, Secure, SameSite)
    deactivate Server
    Browser-->>Browser: store accessToken in memory

    Note over Browser,Server: Authenticated API Call
    Browser->>Server: GET /api/sheets<br/>Authorization: Bearer <accessToken>
    activate Server
    Server-->>Server: validate JWT signature + expiry
    Server->>Browser: 200 OK {sheets...}
    deactivate Server

    Note over Browser,Server: Access Token Expired
    Browser->>Server: GET /api/sheets<br/>Authorization: Bearer <expired>
    activate Server
    Server->>Browser: 401 Unauthorized
    deactivate Server

    Note over Browser,Server: Silent Token Refresh
    Browser->>Server: POST /api/auth/refresh<br/>(httpOnly cookie sent automatically)
    activate Server
    Server-->>Server: validate refresh token
    Server->>Browser: 200 OK {accessToken, expires}
    deactivate Server
    Browser-->>Browser: store new accessToken

    Note over Browser,Server: Retry Original Request
    Browser->>Server: GET /api/sheets<br/>Authorization: Bearer <newToken>
    activate Server
    Server->>Browser: 200 OK {sheets...}
    deactivate Server
```

- **Access token**: short-lived JWT, stored in a JS variable (not localStorage), sent as `Authorization: Bearer` header
- **Refresh token**: longer-lived opaque token, stored in an httpOnly Secure SameSite=Strict cookie, only sent to `/api/auth/refresh`
- **Token refresh**: happens transparently — the API client intercepts 401 responses, calls refresh, retries the original request
- **Sign out**: client deletes the access token from memory, calls `POST /api/auth/signout` to invalidate the refresh token server-side

## What This Architecture Enables Later

Because the tiers are loosely coupled:

1. **Scale the API horizontally** — the stateless server (no sessions, no sticky routing) can be replicated behind a load balancer with zero changes
2. **Offload static files to a CDN** — the static file server half is already a separate concern; swap it for a CDN without touching the API
3. **Add a cache layer** — insert a read-through cache in a repository implementation; services don't know or care
4. **Split into microservices** — each service already owns its domain (auth, sheets, users, templates); extracting one into a separate process is a deployment change, not a rewrite
5. **Swap the database** — the repository interfaces isolate the storage choice; implement a new repository, swap the dependency injection
6. **Move Templates to DB** — if user-contributed Templates become a feature, the Template Service can switch from filesystem reads to database reads without affecting any other service
