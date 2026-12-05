# projects hub

the hub at casuconsulto.click — the index of everything oz builds: cards
for every project, hardchats, cad-pems, and a small api. brutalist bones +
personal-os structure, glitch as the primary language.

live: https://casuconsulto.click (vercel project `projects-hub-ten-psi`)

## files
- `index.html` — the hub
- `api/` — serverless api routes (incl. the bouncer outbox)
- `hardchats/` — the hardchats web ui
- `cad-pems/` — cad/pems viewer
- `how-i-use-ai/`, `infra/` — hub sections
- `deploy-hub.sh` — the deploy script. use it for EVERY hub deploy: it
  aborts unless every required item exists in source, copies the full
  deploy set (index.html + assets/ + how-i-use-ai/ + infra/ +
  hardchats/ + api/ + cad-pems/ + vercel.json), deploys, and curl-checks
  /, /hardchats/, /api/bouncer/outbox, /cad-pems/ after.
- `vercel.json` — hub root headers (api no-store, hardchats
  must-revalidate, sw.js no-store — the web-push service worker must
  never be edge-cached)

## deploy

use `deploy-hub.sh` — do not hand-roll the copy list. a fresh clone needs
`vercel link` first (the `.vercel/` linkage is per-machine state and is
not committed).
