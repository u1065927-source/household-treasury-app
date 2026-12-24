# Household Treasury

Separate PWA (GitHub Pages) + Google Apps Script backend + Google Sheet.
Frontend displays; backend calculates; sheet is the source of truth.
Paid/paused/holds/match-confirmations are append-only events in the
`_Ledger` tab. Backend requires a per-device token.

## Deploy checklist
1. Edit frontend here / backend in Apps Script editor (never deploy an
   editor that does not match the live version — diff first).
2. Bump version: frontend title + pill + sw.js cache; backend API_VERSION.
3. Syntax-check JS (`node --check`) and run `node tests/reconcile.test.js`.
4. Frontend: upload index.html + sw.js to main; wait for Pages; check live title.
5. Backend: paste into editor, Save, verify line count/version, then
   Manage deployments > edit > New version > Deploy (settings unchanged).
6. Open app on phone: version pill, ceiling unchanged unless intended,
   paused/paid state intact, tap ceiling breakdown adds up.
7. Note version numbers (frontend, backend, deployment) in the commit/ledger.

## Rules
- No new localStorage state; server-side or not at all.
- Money in pence for sums; format only at display.
- Bill identity excludes amount.
- Never commit the device token or backend code to this public repo.
