# Case study: London

London first. Biggest runner market in Europe, dark commutes from October
to March, 33 boroughs that work as a repeatable unit — nail London, then
expand borough-by-borough logic to any city if partners bite.

## Method

1. **Benchmark** — per-borough OSM `lit` coverage (the table below is
   generated automatically by the `london-data` GitHub Action, which runs
   `scripts/coverage.mjs --london` against Overpass and commits the
   result).
2. **Ingest** — borough open-data lamp inventories via
   `scripts/ingest.mjs` into `data/lamps/`.
3. **Conflate** — `scripts/conflate.mjs` turns ingested lamps into
   human-reviewable `lit=yes` proposals for the boroughs where OSM is
   weakest (highest-value contributions first).
4. **Prove it** — score iconic London routes and publish before/after
   coverage for the boroughs we improve.

## Borough lighting coverage in OSM

<!-- coverage:start -->

*Generated 2026-12-07 from live OSM data via Overpass.*

| City | Ways | Tagged `lit` | Coverage | Lamps | Verdict |
|---|---|---|---|---|---|
| City of London | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Westminster | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Camden | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Islington | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Hackney | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Tower Hamlets | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Southwark | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Lambeth | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Wandsworth | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Hammersmith & Fulham | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Kensington & Chelsea | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Brent | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Ealing | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Hounslow | 2533 | 582 | 23% | 40 | 🔴 sparse |
| Richmond upon Thames | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Kingston upon Thames | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Merton | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Sutton | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Croydon | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Bromley | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Lewisham | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Greenwich | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Bexley | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Newham | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Waltham Forest | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Redbridge | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Barking & Dagenham | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Havering | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Enfield | 2778 | 1105 | 40% | 123 | 🟡 partial |
| Barnet | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Haringey | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Harrow | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |
| Hillingdon | — | — | error | — | ⚠️ Unexpected token '<', "<?xml vers"... is not valid JSON |

<!-- coverage:end -->

Reading the table: **Verdict** reflects how much of each borough's
runnable streets carry any `lit` tag in OSM. 🔴 boroughs with an open
lamp dataset are the highest-value ingestion targets.

## Borough open-data sources

| Borough | Dataset | Status |
|---|---|---|
| Barnet | [Street lighting inventory](https://open.barnet.gov.uk/dataset/e7kq2/street-lighting-inventory) | ✅ **Ingested** — 19,898 lamps (`data/lamps/barnet.csv.gz`, 2020-07 inventory, filtered to `SL` asset types) |
| Camden | [Camden open data portal](https://opendata.camden.gov.uk) (Socrata) | ✅ **Ingested** — 10,376 lamps (`data/lamps/camden.csv.gz`, auto-fetched by CI) |
| Lambeth | Lambeth open mapping data portal | Known to publish street lighting; needs URL |
| All boroughs | [London Datastore](https://data.london.gov.uk/search?q=street%20lighting) + [data.gov.uk](https://www.data.gov.uk/search?q=street+lighting+london) | Search for the rest |

Note: TfL manages lighting on red routes; boroughs manage the rest. A
complete London layer eventually needs both.

## Routes to score for the pitch

Before/after demo candidates (GPX → after-dark score in the app):

- Thames Bridges loop (Westminster ↔ Tower Bridge) — the postcard
- Regent's Park Outer Circle — classic winter training loop
- Victoria Park 5k — east London's running hub
- Hampstead Heath — famously unlit; the honest "score: low, confidence: high" example
- A south London commuter run crossing Clapham/Tooting commons

The pitch artefact: "X% of [borough]'s streets had no lighting data;
after ingesting the council's lamp inventory and community-reviewed OSM
tagging, runners can now score routes there with Y% confidence."
