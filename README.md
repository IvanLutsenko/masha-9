# Masha turns 9 — an invitation to Camp Half-Blood

A static site (GitHub Pages) with a Google Apps Script backend on top of a Google Sheet.

- `index.html` — the invitation, RSVP and a wishlist where guests reserve gifts. Personal link: `…/#Name`.
- `admin.html` — the parents' HQ (behind a PIN): sign-ups, who gives what, and a button that frees a gift.
- `config.js` — backend URL, time, place, gift list and Kaspi links.
- `apps-script/Code.gs` — the backend.

Without `scriptUrl` the site runs in demo mode and saves nothing.

## Backend
An Apps Script bound to the Google Sheet, deployed with clasp from a folder with `Code.gs`, `appsscript.json` and `Secrets.gs`.

1. `Secrets.gs` (not in git): `const ADMIN_PIN = '…';` — the admin page does not open without it.
2. `clasp push -f && clasp update-deployment <deploymentId>` — the web app URL stays the same.
3. `appsscript.json` must have a `webapp` block (`ANYONE_ANONYMOUS`, `USER_DEPLOYING`).
4. New gift in `config.js` → add its id to `ALLOWED_IDS` in `Code.gs` and redeploy.

Protection: only ids from `ALLOWED_IDS` can be reserved, at most 20 reservations in 10 minutes, and the PIN locks for 15 minutes after 5 wrong attempts.

## What is public
Only which gifts are taken, without names. Names, phone numbers and comments are kept in the sheet and shown in `admin.html` behind the PIN.
The guest list is not stored in the repository: the name comes from the link (`#Name`, `#Name1+Name2`).
