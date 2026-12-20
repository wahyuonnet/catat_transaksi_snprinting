# SN Printing V1.1 — Security implementation plan

## Scope
This branch is the isolated development line for login and authorization. Production branch `main` is not changed by this plan.

## Existing architecture
- Static PWA hosted by Cloudflare Pages.
- Browser frontend currently calls a public Google Apps Script Web App directly.
- Google Sheets stores transactions, payment history, and customers.
- The existing service worker caches the app shell and falls back to cached requests.

## Security requirements
1. Authenticate every application user before loading business data.
2. Enforce authorization on the server for every protected operation; hiding buttons in the browser is not authorization.
3. Roles:
   - Admin: read and write operational data, delete transactions, manage users.
   - Operator: create transactions, record payments, read operational data; cannot delete transactions or manage users.
4. Store password verifiers using a modern password-hashing approach and never store plaintext passwords.
5. Use secure, HttpOnly, SameSite session cookies; rotate and expire sessions and support logout/revocation.
6. Do not cache API responses or authenticated/private data in the service worker.
7. Keep production deployment and the `main` branch unchanged until acceptance tests pass.

## Architecture decision to validate before implementation
Preferred target: Cloudflare Pages Functions as the application API, Cloudflare D1 for user accounts and sessions, and Google Sheets retained for business records during this phase.

The current Apps Script endpoint is publicly accessible ("Anyone") and executes as the owner. It must not remain an unprotected alternate route. Before routing production traffic through Pages Functions, the Apps Script API must be changed to require a server-to-server credential held only in Cloudflare secrets and Apps Script Script Properties. The browser must never receive this credential.

## Deployment prerequisites
- Create a D1 database for the development environment and bind it to the Pages project as `DB`.
- Add a high-entropy server-to-server secret as a Cloudflare Pages secret and the matching Apps Script Script Property.
- Configure the Pages Functions environment and preview deployment so the security branch can be tested without changing production.
- Provision the first Admin through a one-time bootstrap process; do not hardcode a default password in source control.

## Required validation before release
- Unauthenticated requests cannot read or mutate transactions.
- Operator cannot delete transactions or manage accounts, even when calling endpoints directly.
- Admin can manage users and delete transactions.
- Invalid, expired, and revoked sessions are rejected.
- Payment amount cannot exceed outstanding balance.
- Concurrent writes are serialized and failed partial operations are surfaced.
- Logout clears the session and private data is not restored from service-worker cache.

## Current status
Planning and repository inspection only. No application code, Apps Script deployment, Cloudflare resource, or production deployment has been changed by this document.
