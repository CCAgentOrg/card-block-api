# Card Block API

> Open, machine-readable directory of how to block a lost or stolen card (debit, credit) or UPI access at an Indian bank.

**Live data / site:** https://ccagentorg.github.io/card-block-api/  
**Repo:** https://github.com/CCAgentOrg/card-block-api

Started in 2026 by [CashlessConsumer](https://cashlessconsumer.in) to make emergency card-blocking information findable for humans and AI agents.

## What is here

- A **static JSON data layer** on GitHub Pages: one file per bank plus indexes, versioned in git.
- Every blocking method carries `confidence`, `last_verified`, `sources` and `confirmations` so agents and humans can judge freshness.
- `app/` contains an optional Flask API service (`run.py`, `Dockerfile`, `fly.toml`), `openapi.yaml` describes the data API, and `app/static/` carries a browsable UI.
- Data changes only through pull requests — git history is the audit trail.

## Endpoints

Base URL: `https://ccagentorg.github.io/card-block-api`

| Endpoint | Purpose |
|---|---|
| `/data/index.json` | Manifest: schema version, endpoint map, bank count, freshness aggregate, channels, method count |
| `/data/banks/index.json` | Summary of all banks (slug, name, type, card types, method count, verification, freshness) |
| `/data/banks/<slug>.json` | Full blocking data for one bank |
| `/data/networks/index.json` | Summary of card/UPI networks |
| `/data/networks/<slug>.json` | Network-level blocking information |
| `/schemas/bank.schema.json` | JSON Schema for per-bank files |
| `/schemas/index.schema.json` | JSON Schema for the bank index |

```sh
# Manifest
curl https://ccagentorg.github.io/card-block-api/data/index.json

# Bank index, then a single bank
curl https://ccagentorg.github.io/card-block-api/data/banks/index.json
curl https://ccagentorg.github.io/card-block-api/data/banks/axis.json | jq .
```

`llms.txt` provides a plain-language guide for AI agents; `docs/API.md` and `openapi.yaml` describe the API surface.

## Verification and freshness

Verification status ladder: `human_verified` > `agent_verified` > `unverified` > `disputed` (suppressed pending re-verification).

Freshness is computed from `last_verified` (ISO date):

- **fresh** — verified within 30 days
- **aging** — 31–90 days
- **stale** — over 90 days; treat as "verify through a second source before relying on it"

The manifest carries a pre-computed freshness aggregate.

## Data layout

```
data/
  index.json          manifest
  banks/              per-bank JSON files + index.json
  networks/           network-level JSON + index.json
  overrides/          curated overrides
  govt/               government/regulatory blocking references
  release.json        release metadata
schemas/              JSON Schemas (draft 2020-12)
app/                  Flask API + static browser UI
scripts/              data build and maintenance scripts
docs/                 API notes and progress log
openapi.yaml          OpenAPI description
```

## Contributing

- Add or correct a bank by editing its JSON under `data/banks/` (official sources required) and opening a PR.
- Data is validated against `schemas/` by the data CI workflow.
- Reports/corrections can also come through GitHub issues; a report flags the bank for re-verification rather than mutating data directly.
- Never include card numbers, PINs, OTPs or passwords in any issue or PR.

## License

MIT — see `LICENSE`. Maintained by CashlessConsumer / CCAgentOrg.
