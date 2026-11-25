# A Necessity for Violence

Invitation and admission folio for a one-shot set in the siege of Hollowmere.
A single static page: no build step, no dependencies.

## Pages
I. Title poster → II. Details → III. Admission → Folios I–III → the seal, the die, the fate.

## Data
Sealed applications are written to Cloud Firestore:

- `applications/{whatsapp digits}`: name, mother tongue, WhatsApp, the three answers, time sealed
- `fates/{whatsapp digits}`: the d20 roll, verdict and quote

`firestore.rules` only allows creating documents, so the page can never read anyone's answers.
One application per WhatsApp number is enforced by the database; a cookie (`anfv_sealed`) also
stops the same browser applying twice.

Firebase web config lives at the top of the Registrar script in `index.html` (`const FIREBASE`).
That config is public by design; the rules are what protect the data.

## Deploy
Vercel serves the repo root as a static site. Every push to `main` redeploys.
