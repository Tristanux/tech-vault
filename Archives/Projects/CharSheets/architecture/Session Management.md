---
tags: [charsheets, architecture, auth]
---

# Session Management

> Companion to [[architecture/Global Architecture]]. Why we chose hybrid JWT + refresh token, and what the alternatives were.

## The Problem

A user signs in. The server needs to know *who they are* on every subsequent request. How does the browser prove identity without re-sending the password every time?

## Options Considered

### 1. Server-Side Sessions (Cookie + Session Store)

The classic approach.

```mermaid
sequenceDiagram
    participant Browser
    participant Server
    participant Redis

    Browser->>Server: POST /signin
    activate Server
    Server->>Redis: create session
    Redis-->>Server: sessionId: abc
    Server->>Browser: Set-Cookie: sid=abc
    deactivate Server

    Browser->>Server: GET /api/sheets<br/>Cookie: sid=abc
    activate Server
    Server->>Redis: get session "abc"
    Redis-->>Server: {userId: 42}
    deactivate Server
```

**Pros:**
- Simple mental model: one session, one user
- Instant invalidation: delete the session server-side → user is signed out everywhere
- No sensitive data in the browser (just an opaque ID)

**Cons:**
- **Stateful server.** Every API instance must reach the session store. Adding a second server instance requires shared infrastructure (Redis) from day one — or sticky sessions, which are fragile.
- **Extra network hop** on every request (server → session store)
- **Scaling pain.** Session store becomes a bottleneck and a single point of failure

**Verdict:** Rejected. Conflicts with the architecture principle of strong decoupling and horizontal scalability. Adding Redis before we have a single user is over-engineering; *not* adding it means we can't scale past one server instance without breaking sessions.

### 2. Pure Client-Side JWT (localStorage)

```mermaid
sequenceDiagram
    participant Browser
    participant Server

    Browser->>Server: POST /signin
    activate Server
    Server->>Browser: {accessToken, refreshToken}
    deactivate Server

    Browser-->>Browser: localStorage.setItem("at", ...)

    Browser->>Server: GET /api/sheets<br/>Authorization: Bearer <at>
    activate Server
    Server-->>Server: validate JWT signature + expiry
    deactivate Server
```

**Pros:**
- Stateless server — the JWT *is* the proof, no session store needed
- Scales horizontally with zero infra
- Simple to implement

**Cons:**
- **XSS vulnerability.** Any injected script can read `localStorage` and steal the token. The attacker then impersonates the user until the token expires.
- **No instant revocation.** The server can't invalidate a JWT before it expires (it's self-contained). You could maintain a blocklist, but then you're back to server state — defeating the purpose.
- Long-lived tokens are dangerous (stolen token = long-lived access); short-lived tokens mean frequent re-logins.

**Verdict:** Rejected. localStorage is the wrong place for sensitive tokens. The XSS risk is real and there's no defense in depth.

### 3. Hybrid: JWT + Refresh Token Cookie ✅ (Chosen)

```mermaid
sequenceDiagram
    participant Browser
    participant Server

    Browser->>Server: POST /signin
    activate Server
    Server-->>Server: generates short-lived AT (5-15 min)
    Server->>Browser: {accessToken}<br/>Set-Cookie: refreshToken<br/>(httpOnly, Secure, SameSite)
    deactivate Server

    Browser-->>Browser: store AT in JS variable

    Browser->>Server: GET /api/sheets<br/>Authorization: Bearer <at>
    activate Server
    Server-->>Server: validate JWT
    deactivate Server

    Note over Browser,Server: AT expires

    Browser->>Server: POST /api/auth/refresh<br/>(cookie sent automatically)
    activate Server
    Server-->>Server: validate refresh token → issue new AT
    Server->>Browser: {accessToken}
    deactivate Server
```

**How it works:**
- Sign-in returns a **short-lived access token** (JWT, 5-15 minutes) in the response body
- Sign-in also sets a **refresh token** as an httpOnly, Secure, SameSite=Strict cookie
- The client stores the access token in a JavaScript variable (in-memory, not localStorage)
- Every API request sends the access token as an `Authorization: Bearer` header
- When a request returns 401, the client silently calls `/api/auth/refresh` — the browser sends the httpOnly cookie automatically
- The refresh endpoint validates the cookie, issues a new access token, and the client retries the original request
- On sign-out, the client drops the access token from memory and calls `/api/auth/signout` to invalidate the refresh token server-side

**Why this wins:**

| Concern | How it's handled |
|---------|------------------|
| **Stateless API** | Access token is validated without any server-side lookup — just check the JWT signature and expiry |
| **No XSS theft** | The refresh token lives in an httpOnly cookie — unreachable by JavaScript. The access token is in a JS variable (not localStorage), so it's lost on tab close and harder for persistent XSS to exfiltrate. |
| **Revocable** | The refresh token is stored server-side (a hash in the User record). `POST /api/auth/signout` deletes it. A stolen access token only lives 5-15 minutes. |
| **Seamless UX** | Token refresh is transparent — the user never sees a "you've been logged out" message mid-session unless the refresh token itself expires or is revoked |
| **Scales** | The refresh endpoint is the only stateful part (it checks the token against the DB). But it's hit rarely — once every 5-15 minutes per active user. The other 99% of requests (API calls) are stateless. |

**Trade-offs accepted:**
- Slightly more client complexity (intercepting 401s, token refresh queue to avoid thundering-herd on expiry)
- The refresh endpoint needs a DB call — but at negligible frequency
- CSRF protection needed for the refresh cookie (SameSite=Strict handles most of this; a CSRF token header adds defense in depth)
- On tab close, the access token is lost — refresh happens on next page load, which is fine

## Implementation Notes

- **Access token payload:** `{ sub: userId, iat, exp }` — minimal, no roles or permissions needed for v1
- **Refresh token storage:** a random opaque string (e.g., 32 bytes, base64-encoded), hashed with SHA-256 before storing in the User record. The raw token is only in the cookie.
- **Refresh endpoint:** validates the cookie token against the stored hash for the user, checks expiry. Issues a new access token. Does *not* rotate the refresh token on every use (that adds complexity for v1 with marginal gain; we can add rotation later).
- **401 interceptor on the client:** must queue concurrent refresh attempts — if three API calls all get 401 at once, only one refresh call is made; the others wait and retry with the new token.
