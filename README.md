# A Necessity for Violence

Invitation and admission folio for a one-shot set in the siege of Hollowmere.
A single static page: no build step, no dependencies.

## Pages
I. Title poster → II. Details → III. Admission → Folios I–III → the seal, the die, the fate.

## Data
Sealed applications are written to Cloud Firestore:

- `applications/{whatsapp digits}`: name, mother tongue, WhatsApp, the three answers, time sealed
- `fates/{whatsapp digits}`: the d20 roll, verdict and quote

- `visits/{device id}`: one record per device: furthest page, time spent writing, characters typed, whether it sealed

`firestore.rules` lets players create applications and fates and update their own visit record; only the
admin account (by UID) can read. Unsent answers are never uploaded, only their lengths and timings.

## Admin
`/admin` is a hidden ledger behind Firebase Authentication (email + password). It is not linked from the
site and is marked noindex.
One application per WhatsApp number is enforced by the database; a cookie (`anfv_sealed`) also
stops the same browser applying twice.

Firebase web config lives at the top of the Registrar script in `index.html` (`const FIREBASE`).
That config is public by design; the rules are what protect the data.

## Deploy
Vercel serves the repo root as a static site. Every push to `main` redeploys.
