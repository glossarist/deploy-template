# glossarist-deploy — your vocabulary service on Cloudflare

Deploy a complete Glossarist vocabulary service (human browser + REST API + SPARQL + MCP + dereferenceable IRIs + DCAT/PROV + conformance) to your own Cloudflare account in one command. Your data stays yours: the dataset repository remains the source of truth; this service is a read-only projection of it.

## What you get

| Surface | Route |
|---|---|
| Human concept browser (static, 5-language) | `/vocab/` |
| FAIR identifiers (303 content negotiation) | `/id/{register}/concept/{uuid}` |
| REST API | `/v1/*` — see `/openapi.json` |
| SPARQL 1.1 subset (read-only, cost-limited) | `/sparql` |
| Model Context Protocol for AI agents | `/mcp` |
| DCAT catalog · PROV-O provenance | `/dcat` · `/prov` |
| Ontology + SHACL shapes | `/ontologies/gloss` · `/ontologies/gloss-shacl` |
| Conformance self-check | `/conformance` |
| AI-crawler index | `/llms.txt` · `/llms-full.txt` |

## Prerequisites

- A Cloudflare account (free tier works: Workers, D1, R2, KV free allowances cover a small register)
- Node.js ≥ 20 and npm
- `npx wrangler login`

## Deploy

```sh
npm install
npx wrangler d1 create glossarist          # note the database_id
npx wrangler r2 bucket create glossarist-artifacts
npx wrangler vectorize create glossarist-semantic --dimensions 1024 --metric cosine
npx wrangler kv namespace create VERSIONS  # note the id

# put the ids into wrangler.jsonc (d1 database_id, kv namespace id)

# ingest your concept-browser build (the output of a glossarist dataset build):
node scripts/ingest.mjs --data ../your-dataset/dist/data \
  --ontologies ../concept-model/dist-ontologies \
  --site ../your-dataset/dist --build-id $(date +%Y-%m-%d) --push

npx wrangler deploy
```

Then: `npx wrangler secret put ADMIN_TOKEN` (random hex) to enable the semantic-seeding route, and walk `GET /admin/embed?token=…&cursor=…` until it reports `done` — that fills the vector search index.

## Data ownership

- Your **dataset repository** (git) is the single source of truth. Proposals and edits flow through the register procedure as pull requests — the service never writes to your repo.
- Re-ingest whenever your dataset publishes a new build; the served indexes and the static site flip atomically per build id.
- Rights statements are carried on every artifact; your copyright is never asserted away.

## Upstream

This template deploys [glossarist-server](https://github.com/glossarist/glossarist-server) ([glossarist-sparql](https://github.com/glossarist/glossarist-sparql), [glossarist-mcp](https://github.com/glossarist/glossarist-mcp)) and serves a [concept-browser](https://github.com/glossarist/concept-browser) build. Reference deployment: https://vocab.oimlsmart.org (OIML VIM/VIML).

## License

BSD-2-Clause
