# Prajanik — Offline-first Public Services

A lightweight Progressive Web App prototype for citizens and authorised CSC workers.

## Demo login details

| Role | Login ID | Password |
|---|---|---|
| Citizen | `citizen` | `citizen123` |
| CSC Worker | `csc` | `csc123` |

Sign-in is a **frontend demonstration gate only**. Both demo roles currently access the same prototype features and local browser database; there is no real role-based authorization or separate citizen data partition.

## Demo login accounts
- Citizen: `citizen` / `citizen123`
- CSC Worker: `csc` / `csc123`

Use **Get started** on the welcome page, then sign in. The User details tab stores a local demo profile per login ID.

## Features in this prototype
- Demo login screen for Citizen and CSC Worker, with logout.
- Installable PWA shell with service-worker caching.
- Welcome / Get started page with a four-step usage guide.
- Citizen and CSC Worker demo login screen.
- User details/profile page with name, mobile, email, village/town, role, login ID, and optional CSC centre ID. Saved profile details pre-fill new application forms.
- Application form works offline after the first successful load.
- Drafts saved in IndexedDB and encrypted with AES-GCM using the Web Crypto API.
- Unique UUID per application and separate `created`, `date_modified`, and `rule_version` metadata.
- Local application status: Saved Offline → Demo synced.
- English, Telugu, and Hindi interface text for key headings, plus browser text-to-speech guidance.
- Responsive interface for low-cost phones.

## Run locally
Service workers and Web Crypto require a secure context. Use localhost:

```bash
python -m http.server 8000
```

Open http://localhost:8000 in Chrome or Edge. Load once, then test in DevTools → Network → Offline. Add an application and check that it remains in My Applications.

## Important prototype limitations
- The Sync button is a local demonstration. It does **not** submit data to a government server.
- A production deployment needs authenticated citizen/CSC roles, server APIs, consent, audit logs, authoritative policy-rule history, server-side idempotency, and conflict-resolution workflows.
- Demo login credentials are hard-coded in frontend JavaScript and can be inspected by anyone. They are not secure authentication.
- The demo encryption key is held in sessionStorage for convenience and is not suitable for production. A real system should derive/unwrap keys from a user PIN or secure device keystore, enforce lockout/session expiry, and define recovery procedures.
- Attachments are stored inside the encrypted application packet. Large documents should be compressed and streamed in production.
- Browser speech recognition is not guaranteed to work offline or in every language. The demo provides text-to-speech only.
- The app does not verify Aadhaar, DigiLocker, pension eligibility, or any government identity/document.
- Never use real Aadhaar numbers, bank details, or sensitive citizen records in this demo.

## Policy-safe sync design to implement on the server
Use `date_modified` (trusted, integrity-protected client metadata with server-side validation) and the applicable effective-dated `rule_version`, not the arrival/sync timestamp, to select the policy snapshot. Preserve both timestamps for audit. Do not blindly trust a device clock: production must define trusted timestamp evidence and dispute handling. Use an idempotency key generated per application to make retries safe. If two parties edit the same record, return a conflict requiring explicit merge/review rather than silently overwriting.

## Suggested production architecture
PWA + service worker → encrypted local queue → authenticated sync API → idempotency/deduplication service → effective-dated policy engine → conflict review queue → official system of record → status events to citizen/CSC dashboard.


## Phone + OTP demo login
The login screen now asks only for a 10-digit mobile number and a six-digit OTP. Select **Generate OTP**; because this is an offline prototype, the generated demo OTP is displayed on the page and is valid for five minutes. Enter it and select **Verify OTP & login**. No SMS is sent and this is not real identity verification.

For production, remove the client-generated demo OTP and integrate an authenticated server-side OTP provider with rate limiting, attempt limits, expiry, abuse monitoring, and secure role assignment. CSC-worker privileges must be granted only by the trusted backend, not by a user-controlled client.
