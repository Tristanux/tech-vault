---
tags: [charsheets, architecture, deployment]
---

# Private Beta Deployment

> Companion to [[architecture/Global Architecture]]. How to serve the app over HTTPS for a private beta without paid infrastructure.

## Context

Before public launch, we want a **private beta** — the backend running on a home machine, accessible to a few friends over HTTPS. The constraint: no paid certificate provider, no complex infrastructure.

## Decision: Cloudflare Tunnel

Use **Cloudflare Tunnel** (`cloudflared`) to expose the local dev server to the internet with automatic HTTPS.

```
Internet                       Your Machine
                              ┌──────────────┐
   Friend ──HTTPS──► CF Edge ──encrypted──► cloudflared ──► localhost:3000
                              └──────────────┘
```

A lightweight daemon on the host machine creates an outbound connection to Cloudflare's edge. Traffic arrives at Cloudflare's HTTPS endpoint and is proxied through the encrypted tunnel to the local server. No port forwarding, no router configuration, no certificate management.

**Setup (one-time):**
```bash
# Install cloudflared
# Create and name the tunnel
cloudflared tunnel create charsites-beta

# Point a subdomain at the tunnel
cloudflared tunnel route dns charsites-beta beta.yourdomain.com

# Run it — optionally as a systemd service for persistence
cloudflared tunnel run charsites-beta
```

## Requirements

- A domain name (~$10/year) pointed to Cloudflare DNS (free tier)
- `cloudflared` running on the host machine

## Why not the alternatives

| Alternative | Reason rejected |
|---|---|
| **Direct Let's Encrypt + port forwarding** | Exposes home IP. Requires router config. ISP may block ports 80/443. Dynamic DNS needed if IP changes. |
| **Tailscale Funnel** | Limited to `.ts.net` URLs, not a custom domain. Better for ad-hoc sharing than a named beta. |
| **Ngrok / localtunnel** | Free tiers rotate URLs on restart. Paid tiers work but Cloudflare Tunnel is free and keeps the domain. |

## Security considerations

- Cloudflare terminates TLS at their edge (they decrypt, re-encrypt for the tunnel). Acceptable for a character sheet app with no financial data.
- The tunnel is an **outbound-only** connection — your machine is never directly reachable from the internet. No open ports.
- Optionally, layer **Cloudflare Access** on top: friends get an email with a one-time code before even reaching the app. Adds a pre-authentication gate independent of the app's own auth.
- `Secure` cookies work normally — Cloudflare's edge presents HTTPS to the browser, so the `Secure` attribute is satisfied.

## Future

When moving to production, the tunnel can be replaced with a traditional deployment (VPS + Let's Encrypt, or a cloud provider's load balancer) without changing any application code — the app only ever sees requests on `localhost:3000`.
