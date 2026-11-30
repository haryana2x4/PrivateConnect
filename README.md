# PrivateConnect

Host-moderated ephemeral room chat with browser-side AES-GCM message encryption and Socket.IO relay.

## Overview

- Rooms are created on demand with a short room code and optional host approval.
- Message and image payloads are encrypted in the browser using the Web Crypto API (`AES-GCM`) before transmission; the server acts only as a relay.
- Rooms live in server memory and are cleared on restart.

## Running Locally

Requires Node.js 18 or later.

```bash
npm install
npm start
```

Open `http://localhost:3000`.

## Deployment

Includes a `render.yaml` configuration for deploying as a Node.js web service:

- Build command: `npm install`
- Start command: `npm start`
- Health check: `/health`

The server reads `process.env.PORT` (default `3000`) and binds to `0.0.0.0`.

## Security Notes

This project is an experimental prototype, not an audited secure messenger:

- All participants in a room share a common passphrase; there is no forward secrecy, key rotation, or identity verification.
- Because the web server delivers the client JavaScript, HTTPS protects transport only and does not guard against a compromised host.
- Room codes, membership events, and connection metadata remain visible to the server.
