# CordovaOS

[![CI](https://github.com/Axius-SDC/CordovaOS/actions/workflows/ci.yml/badge.svg)](https://github.com/Axius-SDC/CordovaOS/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Axius-SDC/CordovaOS)](https://github.com/Axius-SDC/CordovaOS/releases)
[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![SDC4](https://img.shields.io/badge/SDC4-Compliant-teal.svg)](https://semanticdatacharter.com)

**A fictional nation's entire government — 10 domains, zero integration code.**

![The CordovaOS dashboard: ten domain applications, 1,460 records, one knowledge graph](docs/images/dashboard.png)

CordovaOS is a self-contained, clone-and-run proof of concept for [SDC4](https://semanticdatacharter.com) (Semantic Data Charter). This is version 4.6.3 ([releases](https://github.com/Axius-SDC/CordovaOS/releases)), the fourth CordovaOS built on SDC4 and the first whose ten models are composed from the published component libraries rather than modeled locally: the patient, condition, medication and encounter come from the FHIR library, the incident, arrest, vessel, voyage and organization from the NIEM library, the person, name and address from the Default library, the provenance, audit and workflow from the ProvGov library, each named by its identifier slot, with Cordova adding only what only Cordova defines (its identifiers, its geography, its administrative statuses). The ten models and the ten applications generated from them by SDCStudio are in the repo exactly as downloaded, under `sdcstudio_downloads/`, so anyone who clones can read the raw models and apps before reading anything we wrote around them. It models the Republic of Cordova, a fictional island nation, as 10 fully operational government domain applications that share data through a common semantic foundation — no middleware, no API adapters, no ETL pipelines, no data mapping layer. Every domain is a self-describing SDC4 data model, and cross-domain questions are answered by SPARQL against one shared knowledge graph.

Each record is **governance-composed**: alongside its data, every instance carries its own **Provenance** (the PROV-O activity and agent that made it), an **Audit Event**, and a structural **Audit** record naming the system, city and province that handled it, bound to the data at the source rather than bolted on afterward. Every model binds a **workflow**, so every record carries a current state that the [Verifiable Settlement Layer](https://semanticdatacharter.com) can settle against the state machine in the model, and `scripts/settle_demo.py` does exactly that for one record per domain.

## Two guides, depending on why you are here

- **[What to look at, and what to ask](app/sdc4/docs/FOR-DECISION-MAKERS.md)** —
  a fifteen minute walk-through for the person who signs. No technical
  background assumed.
- **[For the people who run it](app/sdc4/docs/FOR-IT-STAFF.md)** — what is
  generated, how one record becomes three projections, how absence is stated,
  and the operational notes we learned the hard way.

## Run it locally

You need Docker (or Podman) with the compose plugin, ~6GB free RAM, and Python 3.12 on the host (for data generation only). Then:

```bash
git clone https://github.com/Axius-SDC/CordovaOS.git
cd CordovaOS
git checkout v4.6.3
make demo
```

`git checkout v4.6.3` pins the release this README describes; skip it to run the current `main`. Every release also publishes the web image as `ghcr.io/axius-sdc/cordovaos:<version>`, and `make pull` fetches it instead of building locally.

4.6.3 moves to the 4.6.2 models. Some of their components linked to a concept that had nothing to do with them, such as a Wikidata entry for a person or a place; those links are corrected or removed. The structure, the constraints and the demo's values have not changed, but the ten models and the components they changed have new identifiers, so generate and load the demo again rather than keeping records from an earlier release.

`make demo` starts the stack, generates the small demo dataset, and loads it. There are no accounts to create and nothing to send anywhere. The first run needs the network to pull container images and the two host-side Python packages; after that the stack runs disconnected. When it finishes there are two front doors:

| Open | What it is |
|---|---|
| **http://localhost:18000/console/** | The record console. Ten domains, one record shown as table, document and graph, and the governance behind it. Start here. |
| **http://localhost:18000/demo/** | The dashboard, "The Contagion" narrative, and the SPARQL explorer. Every result has a **Graph** tab: the records behind the rows as nodes, and every identifier two of them share drawn as a node between them, labelled by the component it sits in. Click a record to open it in the console. |

### Check it worked

The demo is deterministic: the generators are seeded, so every run on every
machine produces the same records with the same identifiers, the same values
and the same relationships. Only the record timestamps move. The console front
page should show:

| | Expected |
|---|---|
| Records loaded | **1,460** |
| Named graphs in GraphDB | **1,460** (one per record, no drift) |
| Domains | **10** |
| Records stating an absence | **7** (125 in the full set) |

Those seven are there on purpose. Each records a medication whose dose is not
known, so the dose carries an ISO 21090 null flavor naming the reason (`ASKU`,
"asked but unknown") instead of a zero that would parse downstream as a real
value. The model allows an Exceptional Value in place of a value, so the seven
validate. The console front page shows the count and links straight to examples
rather than hiding them, they are projected into the graph like every other
record, and they carry an `i-ev-` identifier prefix so the fact survives
outside the document. If your run shows 1,460 records and 1,460 named graphs,
everything below is reproducible on your machine.

### Choose your dataset

Generation takes seconds; **loading is the cost**: each instance is validated against its XSD 1.1 schema, then written to PostgreSQL and projected into GraphDB as its own named graph. Pick the scale you want:

| Command | Dataset | Load time |
|---|---|---|
| `make demo` (default) | 250 residents, 1,460 records | about 3 minutes on a laptop (25 minutes on the one-record-at-a-time path, `load_all_data --batch 0`) |
| `make demo-full` | 25,000 residents, 101,275 records | about two hours and ten minutes on a laptop (generation takes three minutes; every record is validated and projected on the way in, and 125 of them state an absence) |

`make help` lists all targets. The full 25,000-resident set is the realistic stress test; the small set is the fast proof of concept, and both exercise the identical cross-domain machinery.

The 10 domain apps are already in the repo (auto-discovered on startup), so there is no separate install step — the demo apps light up as soon as the stack is running.

## Domains

All 10 domain apps were generated by [SDCStudio](https://github.com/Axius-SDC/SDCStudio) AppGen from SDC4-compliant data models. They interoperate because every app shares the same SDC4 Reference Model.

| Domain | Description |
|--------|-------------|
| **Civil Registry** | Citizen identity records — National IDs (CIDs) shared across all domains |
| **Vital Statistics** | Birth, marriage, and death certificates |
| **Business Registry** | Business entity registrations with Business Registry Numbers (BRNs) |
| **Property Registry** | Land and property ownership records |
| **Education Record** | Student enrollments, faculty appointments, academic records |
| **Employment Record** | Employment history linking persons to businesses |
| **Tax & Revenue** | Tax filings for individuals and businesses |
| **Maritime Port Authority** | Vessel port calls, crew manifests, cargo manifests |
| **Healthcare Record** | Patient encounters, vitals, lab results, diagnoses |
| **Law Enforcement Record** | Incident reports and case files |

## The Contagion

The centerpiece is a 7-beat crisis narrative that demonstrates cross-domain graph traversal in action:

1. **The Arrival** — A cargo vessel docks at Porto Sereno. A crew member falls ill.
2. **The Diagnosis** — The hospital identifies a novel pathogen.
3. **The Trace** — Contact tracing crosses maritime, civil, employment, and education domains.
4. **The Spread** — University exposure expands the contact network across four tiers.
5. **The Response** — The Provincial Health Officer triggers cross-domain containment.
6. **The Investigation** — Law enforcement opens an incident tied to maritime and health records.
7. **The Resolution** — A complete government profile query shows every touchpoint for the index case.

Every beat is answerable by SPARQL against the shared knowledge graph — no custom integration required.

## SPARQL queries

Seven pre-built queries in `sparql/` demonstrate deterministic cross-domain graph traversal:

| # | Query | Domains traversed |
|---|-------|-------------------|
| 1 | Complete Government Profile | Civil, Healthcare, Vital (shared CID) |
| 2 | Economic Network Analysis | Business, Maritime, Tax (shared business number) |
| 3 | Social Services Identification | Civil, Healthcare |
| 4 | Supply Chain Provenance | Maritime, Business |
| 5 | Family Economic Unit | Civil + any domain carrying the CID |
| 6 | Institutional Impact | Business, Education |
| 7 | Contagion Contact Tracing | Healthcare, Maritime, Law Enforcement, Education |

Cross-domain joins work because the shared components (National ID, City, organization identifier) resolve to the **same SDC4 component across schemas**, and each component's value is carried in the RDF as an RDF-star reified triple — so a value stays interpretable across domains with no integration layer.

## If something goes wrong

The failures below are the ones we hit ourselves. Each has a one-line check.

| Symptom | Cause and fix |
|---|---|
| `make demo` hangs at "Waiting for the web app" | First run migrates the database and initialises the GraphDB repository, which takes 1-2 minutes. If it exceeds five, check `docker compose -f app/sdc4/docker-compose.yml logs web`. |
| Ports already in use | The stack binds 18000 (web), 17200 (GraphDB), 18080 (Keycloak), 15432 (PostgreSQL), 16379 (Redis), 19443 (SirixDB). Each is overridable by environment variable (`WEB_PORT`, `GRAPHDB_PORT`, `KEYCLOAK_PORT`, `DB_PORT`, `REDIS_PORT`, `SIRIX_PORT`) rather than by editing the compose file. |
| Containers die or the load stalls | GraphDB wants headroom. Give Docker ~6GB of RAM; below about 4GB it is the first to fail. |
| Record count is right, named graph count is higher | Orphaned graphs from a previous load. Each load mints new instance identifiers, so `--clear` must clear both stores. Re-run `make demo`, which passes `--clear`. |
| Records show as invalid that should be valid | Schema resolution went to the network and failed. Every data model schema includes `sdc4.xsd` by URL; an OASIS catalog at `app/sdc4/mediafiles/dmlib/catalog.xml` resolves it locally instead. A warning in the load output names it if the catalog was missed. |
| SirixDB exits with "Realm does not exist" | Keycloak did not import the realm SirixDB authenticates against, `app/sdc4/mediafiles/keycloak/import/sirixdb-realm.json`. It is in the repository; if the directory was created root-owned by an earlier container start, fix its ownership and recreate Keycloak. |
| Starting this stack stops another SDC4 stack, or the reverse | Every generated stack lives in a directory named `sdc4`, and Docker Compose names a project after its directory unless the compose file names it. This one is named `cordova` in `docker-compose.yml`; give any other stack on the machine its own `name:` and its own ports. |
| Nothing renders, or styling is missing | The stack vendors all CSS and JS under `app/sdc4/static/vendor/` and pulls nothing from a CDN. If assets are missing, `collectstatic` failed at container start; the web logs name the file. |

**Air-gapped evaluation.** Once the images are pulled and `make demo` has run, the stack needs no outbound network. If you are evaluating for a disconnected deployment, unplug and reload: validation falls back to the local schema and every page still renders.

## Technology stack

- **Django 5.2** — web framework for all domain applications
- **PostgreSQL** — operational database (JSONB instances)
- **GraphDB** — OWL 2 RL reasoning triplestore for RDF/SPARQL
- **SirixDB** — temporal JSON/XML versioning database
- **Keycloak** — enterprise SSO (OAuth2, OIDC, SAML 2.0)
- **Docker / Podman** — containerized, runs entirely on your machine

## Project structure

```
CordovaOS/
├── Makefile               # clone-and-run targets (make demo / demo-full)
├── app/sdc4/              # Django project with all 10 domain apps
│   ├── docker-compose.yml # local stack (GraphDB, SirixDB, Keycloak, PostgreSQL, Redis)
│   ├── import_data/       # generated XML instances per domain (gitignored)
│   ├── ontologies/        # SDC4 ontology + Reference Model (sdc4.xsd, .ttl)
│   ├── mediafiles/dmlib/  # per-domain DM schema library
│   └── docs/              # the two guides linked above, plus triplestore notes
├── datagen/               # Python synthetic data generators (host-side)
├── sdcstudio_downloads/   # exactly what SDCStudio produced, unmodified (model packages and applications from 28 December 2026)
│   ├── models/            # the 10 published data models (XSD, RDF, SHACL, JSON-LD, GQL, HTML)
│   └── apps/              # the 10 generated applications, as downloaded
├── docs/design/           # console design notes and the original mockups
└── sparql/                # 7 cross-domain SPARQL queries
```

## Releases

- The version lives in one place, `app/sdc4/VERSION`. The page badges read it. The only other place it is written is this README's first paragraph and its checkout line, so a release bump touches both.
- Every pull request and push runs the unit tests, validates the compose file and builds the web image (`.github/workflows/ci.yml`).
- A tag `v<version>` on `main` runs the tests, builds the image, pushes it to `ghcr.io/axius-sdc/cordovaos:<version>` and creates the GitHub Release (`.github/workflows/release.yml`). The workflow refuses a tag that does not match `VERSION` or is not on `main`.
- `make pull` fetches the published image for the checked-out version so the first run skips the local build. `make demo` still builds locally and works offline after the first pull of the base images.
- To cut a release: bump `app/sdc4/VERSION` and the two README mentions on `dev`, merge to `main`, then `git tag -a v<version> -m "CordovaOS <version>"` on the merge commit and push the tag.

## License

Apache-2.0. See [LICENSE](LICENSE).
