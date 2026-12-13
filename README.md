# glossarist-deploy (legacy template)

> **Superseded.** Do not deploy from this template. Every capability it
> described is now built into [glossarist-server](https://github.com/glossarist/glossarist-server)
> itself, with a safer, verified, one-command journey. This repository is
> kept as a historical reference; its `wrangler.jsonc` carries placeholder
> ids only.

## The canonical journey (use this instead)

```sh
# 0. One command from zero — scaffold, build, and run the COMPLETE server
#    locally with zero Cloudflare account (no login, no ids, no secrets):
git clone https://github.com/glossarist/glossarist-server.git
cd glossarist-server && npm install
npm run init -- my-vocab --title "My Vocabulary"

# 1. Provision your own Cloudflare resources (D1 + schema, R2, KV switch,
#    Vectorize with the register metadata index), write the wrangler config,
#    and deploy:
npm run provision -- --name my-vocab --mounts vocab \
     --canonical-origin https://vocab.example.org --route vocab.example.org --deploy
npx wrangler secret put ADMIN_TOKEN -c wrangler.my-vocab.jsonc
npx wrangler deploy -c wrangler.my-vocab.jsonc

# 2. Load the build and flip the serving switch (bundled GLOSS ontologies
#    upload automatically; the switch refuses a half-built release):
ADMIN_TOKEN=<token> npm run ingest -- --site my-vocab/dist --push \
     --config wrangler.my-vocab.jsonc --r2-via https://vocab.example.org

# 3. Verify: the deployment-agnostic golden suite + real-browser smoke:
npm run verify -- https://vocab.example.org --config wrangler.my-vocab.jsonc
```

Full walkthrough (semantic embeddings, Ask, teardown, rollback, and the
reusable GitHub Actions workflow): [docs/end-to-end.md](https://github.com/glossarist/glossarist-server/blob/main/docs/end-to-end.md)
in glossarist-server.

## What you get

| Surface | Route |
|---|---|
| Human concept browser (multilingual) | `/vocab/` |
| Interactive API explorer | `/docs` |
| FAIR identifiers (303 content negotiation) | `/id/{register}/concept/{uuid}` |
| REST API | `/v1/*` — see `/openapi.json` |
| Ask-the-register (cited answers) | `/v1/ask` |
| SPARQL 1.1 subset (read-only, cost-limited) | `/sparql` |
| Model Context Protocol for AI agents | `/mcp` |
| DCAT catalog · PROV-O provenance | `/dcat` · `/prov` |
| Ontology + SHACL shapes | `/ontologies/gloss` · `/ontologies/gloss-shacl` |
| Conformance self-check | `/conformance` |
| AI-crawler index | `/llms.txt` · `/llms-full.txt` |

## Data ownership

- Your **dataset repository** (git) is the single source of truth. Proposals and edits flow through the register procedure as pull requests — the service never writes to your repo.
- Re-ingest whenever your dataset publishes a new build; the served indexes and the static site flip atomically per build id.
- Rights statements are carried on every artifact; your copyright is never asserted away.

## Why this template was retired

The previous version of this repository hardcoded resource names and ids and
instructed manual `wrangler` provisioning that missed the Vectorize register
metadata index and the serving-switch parity gate. glossarist-server now
provisions everything itself (`scripts/new-deployment.mjs`) with validation,
per-deployment resource names, idempotent teardown, and a verification gate —
so the template duplicated it badly. Use glossarist-server directly.

## Upstream

Reference deployment: https://vocab.oimlsmart.org (OIML VIM/VIML).

## License

BSD-2-Clause
