# ECO-SYS Security Event Analytics

> A local starter for Security Event Analytics in defensive cybersecurity.

## What this repository is for

This repository is the ECO-SYS starting point for **Security Event Analytics**. Its focus is reviewing local security configuration against a small defensive baseline. Use it to explore the problem area, add domain rules, and validate changes locally.

## What it can do today

The demo audits sample settings for debug mode, public admin access, unconfirmed at-rest encryption, and default credentials. It does not scan networks, repositories, or third-party systems.

## What you will find

- `src/core.js` — tested domain helpers for the defensive security demo.
- `server.mjs` — a small Node.js HTTP server with a browser UI and JSON endpoints.
- `public/` — the local interface and its styles.
- `test/core.test.js` — unit and HTTP tests.
- `docs/` — architecture and development notes.
- `.github/workflows/ci.yml` — install, lint, build, and test checks.

## What solution you get

A safe offline baseline check that reports concrete configuration findings and can be extended with documented policy rules.

The local app exposes `GET /api/health` for readiness and `GET /api/demo` for the deterministic example. The browser button runs that same example.

## Run it

Requirements: Node.js 22+ and npm 10+.

```sh
npm ci
npm run dev
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

Run the checks before changing or sharing the starter:

```sh
npm run lint
npm run build
npm test
```

## Next steps

Define a versioned policy schema, add representative configuration fixtures, and preserve explicit, actionable findings.

## Scope

This is a functional starter, not a production-ready platform. It uses no external services, credentials, database, or hardware. Add integrations only with explicit configuration, tests, and operational documentation.
