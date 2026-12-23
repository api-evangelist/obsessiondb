# ObsessionDB

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

ObsessionDB is a Y Combinator-backed managed hosting service for the official ClickHouse engine, rebuilt around compute-storage separation with a distributed NVMe cache in front of object storage. It runs fully managed on AWS, Google Cloud and Azure or as BYOC inside a customer's own cloud account. Applications connect over the standard ClickHouse native and HTTP interfaces, coding agents connect through a hosted OAuth-secured MCP server, and the company publishes the chkit schema-as-code CLI and open agent skills for ClickHouse.

**Areas:** Company · ClickHouse · Databases · Data Warehouse · Analytics · OLAP · MCP · Agents · Cloud · Schema Management

## ObsessionDB on APIs.io

Everything profiled for ObsessionDB is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/obsessiondb/](https://apis.io/providers/obsessiondb/)** — or go straight to one of the APIs or properties below.

### APIs (2)

- [ObsessionDB MCP Server](https://apis.io/apis/obsessiondb/obsessiondb-mcp-server/) — Hosted Model Context Protocol server over streamable HTTP that lets coding agents list the ClickHouse services in their organizations, run SQL against a…
- [ObsessionDB ClickHouse Interface](https://apis.io/apis/obsessiondb/obsessiondb-clickhouse-interface/) — Each ObsessionDB service speaks the native ClickHouse wire protocol and the ClickHouse HTTP interface with no proxy, translation layer or dialect, so every…

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Obsessiondb Webhooks](https://apis.io/asyncapis/obsessiondb/obsessiondb-webhooks/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [ObsessionDB Authentication](https://apis.io/security/obsessiondb/obsessiondb-authentication/)
- [ObsessionDB Domain Security](https://apis.io/security/obsessiondb/obsessiondb-domain-security/)
- [ObsessionDB Trust Center](https://apis.io/security/obsessiondb/obsessiondb-trust-center/)
- [ObsessionDB Vulnerability Disclosure](https://apis.io/security/obsessiondb/obsessiondb-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [ObsessionDB Scopes](https://apis.io/scopes/obsessiondb/obsessiondb-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [ObsessionDB Plans Pricing](https://apis.io/plans/obsessiondb/obsessiondb-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [ObsessionDB Rate Limits](https://apis.io/rate-limits/obsessiondb/obsessiondb-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://obsessiondb.com)
- [Documentation](https://obsessiondb.com/docs)
- [Getting started](https://obsessiondb.com/docs/getting-started)
- [Pricing](https://obsessiondb.com/pricing)
- [Changelog](https://obsessiondb.com/changelog)
- [Blog](https://obsessiondb.com/blog)
- [Security](https://obsessiondb.com/security)
- [Terms of service](https://obsessiondb.com/terms)
- [Privacy policy](https://obsessiondb.com/privacy)
- [GitHub](https://github.com/obsessiondb)

## API Evangelist rating

**Kin Score 56.7** — strong · rubric 0.43.0 · scored 2026-12-23

| Facet | Score |
|---|---|
| Discoverability | 63.3 |
| Contract quality | 39.0 |
| Contract governance | 16.4 |
| Operational transparency | 52.9 |
| Developer ergonomics | 57.4 |
| Access clarity | 65.5 |

**Agent readiness 44.7** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | full |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |

**Regulatory alignment 63.3** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/obsessiondb/](https://apis.io/providers/obsessiondb/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for ObsessionDB: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/obsessiondb/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
