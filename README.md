# Ember (miracle-musical.hpii)

This repository contains a hardened proxy service with onboarding page for VPN-style access.

## Quick start

1. `cd /workspaces/miracle-musical.hpii`
2. `npm install`
3. `npm start`
4. Open `http://localhost:3000` (redirects to `/onboard`)
5. Open `http://localhost:3000/onboard` for automatic onboarding instructions
6. Proxy a URL: `http://localhost:3000/fetch?url=https://example.com`

## What it does

- `/fetch?url=<target>`: forwards request to the target site and returns response.
- `/health`: simple health check.
- `helmet` + `cors` for basic security.

## VPN-style access (examples)

This service is a web proxy; to get VPN-like behavior, run a local tunnel and route traffic via this host.

- **SSH SOCKS5**:
  - `ssh -N -D 1080 user@your-server`
  - Set browser SOCKS5 proxy to `localhost:1080`
- **HTTP proxy**:
  - In browser, set HTTP proxy to `http://your-server:3000` and use `/fetch` endpoint.

## Legal and ethical notice

Use only for your own properties and permitted sites. Do not bypass geo-blocking/filters illegally.

