# Labee Protocol Searcher

[![CI](https://github.com/mengbingrock/Labee-Protocol-Searcher/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/mengbingrock/Labee-Protocol-Searcher/actions/workflows/ci.yml)
[![Daily publisher health](https://github.com/mengbingrock/Labee-Protocol-Searcher/actions/workflows/health.yml/badge.svg?branch=main)](https://github.com/mengbingrock/Labee-Protocol-Searcher/actions/workflows/health.yml)

## Find lab protocols your AI assistant can actually use

Labee helps researchers move from a scientific question to useful protocol
content without searching journal sites, vendor catalogs, and enzyme databases
one by one.

Ask for a method in ordinary language. Labee searches across trusted protocol
publishers and suppliers, brings matching results together, and tells your AI
assistant what can be read now—full text, abstract, open-access link, or source
link only.

It works as a connector for ChatGPT, Claude, Codex, and other assistants that
support MCP.

## Runtime architecture

Labee has one execution path and two transports:

```text
remote MCP client ──────────────────────────────┐
                                               ▼
local MCP client → stdio forwarding bridge → https://labee.online/mcp
                     │                         │
                     └─ encrypted exit agent ─┴→ AWS Browserless → publisher
```

The hosted Streamable HTTP service is authoritative: it owns every tool,
search, fetch, cache, and fallback. The default local stdio executable is only
an authenticated JSON-RPC bridge to that service; it does not execute a second
copy of the MCP tools locally.

When explicitly enabled, the same stdio process can keep an outbound encrypted
residential-exit connection registered with Browserless. It advertises that
capability only on forwarded `search` and `fetch` calls. Advertising is not
usage: ordinary publisher traffic still follows its configured datacenter
route, and the residential connection carries bytes only for a publisher that
prefers it or after a datacenter render fails or exposes a subscription-only
preview. No residential-agent secret is sent in the MCP request.

## Install the Codex plugin

The public Labee marketplace packages the MCP server with a core workflow skill
and one toggleable source skill for every publisher, supplier, and REBASE. Open
Labee in **Plugins**, then use the switches under **Skills** to choose the
sources searched by default. The core workflow also prefers Codex's integrated
Browser for NEB search and retrieval.

```bash
codex plugin marketplace add mengbingrock/Labee-Protocol-Searcher --ref main
codex plugin add labee-protocol-searcher@labee_market
```

Start a new Codex conversation after installation or after changing source
switches so the plugin's tools and enabled skills are loaded. The plugin
downloads the pinned public npm release `@mengbingrock/labee-protocol-searcher@0.6.0`
when its MCP server starts.

## The problems Labee solves

| What slows researchers down | How Labee helps |
| --- | --- |
| Protocols are scattered across journals, supplier sites, and databases. | One request searches all supported sources and presents the results together. |
| Publisher and supplier search pages often block automation or hide results behind interactive pages. | Labee renders each publisher's own search first through AWS Browserless, then uses scholarly or site-scoped search only when that first-party route returns no credible result. |
| A promising search result may lead to a paywall, an abstract, or a broken page. | Every result says what Labee expects to be readable, and every retrieval reports what it actually got — the two are never conflated. |
| One literature index can miss an important paper or be temporarily unavailable. | Labee checks multiple scholarly indexes and combines their findings instead of stopping after the first successful search. |
| A source can change or break without warning. | Daily CI searches every declared journal and vendor, fetches a result from each, and publishes the per-source outcome in this README. |
| Restriction-enzyme details are difficult to extract from commercial product pages. | Labee reads the open REBASE record for recognition sites, cut positions, isoschizomers, methylation sensitivity, and suppliers. |

## What you can ask

- “Find RNA extraction protocols for FFPE tissue that include
  deparaffinization, proteinase K, and DNase treatment.”
- “Compare open protocols for Gibson assembly.”
- “Find a spatial transcriptomics protocol for formalin-fixed samples.”
- “Show me the recognition site and cut position for BsaI.”
- “Search all supported sources and retrieve the methods sections I can read.”

You can narrow a request by organism, sample type, instrument, reagent, journal,
supplier, or protocol step.

### Preferred protocol publishers

Labee searches and presents selected publishers in this priority order:

1. `protocols-io` — protocols.io, with native API filters and sorting.
2. `jove` — JoVE (Journal of Visualized Experiments).
3. `nature-protocols` — Nature Protocols.
4. `morimoto-lab` — Northwestern University's Morimoto Lab.

Other enabled sources follow these publishers. Priority does not override source
toggles or an explicit source subset. Morimoto Lab is available as its own
plugin toggle; it searches document titles and categories across the lab's
[public PDF catalog](https://www.morimotolab.org/protocols). `fetch` reads the
selected PDF. Search does not scan PDF full text. The live catalog is cached for
one hour, and a failed category load is reported instead of returning a partial
catalog as a complete search.
Verify live search and PDF retrieval with
`LABEE_LIVE_MORIMOTO=1 npm test -- test/morimoto-lab-live.test.ts`.

Protocol Exchange is not a separate supported source. Its protocols have
[migrated to protocols.io](https://group.springernature.com/gp/group/media/press-releases/protocols-io-migration/27181110)
and may appear in protocols.io searches. Historical counts in external source
tables are not treated as current collection sizes.

### protocols.io-specific search controls

When `protocols-io` is selected, the MCP `search` tool accepts a `protocolsIo`
object that mirrors the public protocols.io search interface:

- `sortBy`: `relevance`, `date`, `title`, `mentions` (Impact), or `wfm`
  (Works for me); `order`: `asc` or `desc`; and one-indexed `page`.
- `access`, `techniques`, `antibodies`, `organisms`, and `cellLines` for the
  normal faceted search.
- `mode: "simple"` (default) for sidebar facets; `mode: "advanced"` for
  pre-search criteria. Modes are never converted automatically.
- `tags` as a convenient advanced-mode keywords filter.
- `fields` for advanced field/value searches across scientific concepts,
  title, author, ORCID, affiliation, funders, abstract, keywords, equipment,
  reagents, SKUs, RRIDs, CAS numbers, and catalog numbers.
- `journalTitle`, `articleDoi`, and paired `publishedFrom` / `publishedTo`
  dates for the remaining advanced-search controls.
- `openAccess` and `springerProtocol` booleans for advanced access constraints.
  These differ from the simple-mode `access` union; advanced mode rejects
  sidebar facet parameters instead of silently changing their meaning.

With `PROTOCOLS_IO_ACCESS_TOKEN` configured, Labee sends those values directly
to the website's native JSON search API (`/api/v1/search`) and keeps the site's
requested result order. It returns protocol version URLs and publisher totals
and facets without launching a browser. This observed website endpoint differs
from the documented `/api/v3/protocols` REST API and may change with the website.
Browserless is the fallback and is also used when no token is configured.
If that filtered publisher search fails,
Labee returns the exact search URL rather than silently substituting unfiltered
web-search results.

Simple search defaults to `access: ["open_access"]`, matching the website.
Use `access: []` to search all access categories; this is preserved in subsequent
refinement. See [the API investigation](docs/protocols-io-api.md) for verified
capabilities, curl examples, and the differences between the two API endpoints.

### Search, inspect facets, then refine

`search` returns `artifact.protocolsIo` with an opaque `searchId`, effective
query/options, sort/page, selected filters, publisher `totalMatches`, and
`availableFacets` with publisher counts. These are not counts of the few rows
returned by Labee. Unknown totals are `null`; confirmed zero matches are not
treated as a backend failure. Facets are publisher-provided subsets
(`complete: false`), not an exhaustive vocabulary. API entity lists were capped
at 100 choices in live probes; rendered fallback groups may be collapsed or absent. Advanced mode
reports `facetStatus: "unsupported-in-advanced-mode"`.

```json
{"query":"pcr","sources":["protocols-io"],"protocolsIo":{"sortBy":"mentions"}}
```

Pass the returned ID to `refine_search`:

```json
{"searchId":"<returned searchId>","changes":{"access":["open_access"],"techniques":["PCR"]}}
```

Refinement searches the entire publisher index again, only for protocols.io.
Query and limit are preserved. Arrays replace just the named selection; `[]`
clears it. Omitted options remain unchanged. Filter/sort changes reset page to 1
unless explicitly provided; `{"page":2}` preserves all other criteria.
Advanced fields can be revised in the same mode; switching modes requires a new
`search`. Every response includes a fresh ID and updated counts/state in both
text and the structured artifact.

IDs are opaque capabilities backed by a bounded process-local cache (256
snapshots, 30-minute TTL). They expire on restart or eviction; rerun `search`
with the echoed options if expired. Multi-worker deployments need sticky routing
or a shared, tenant-scoped state store before enabling refinement across workers.
The remote authoritative MCP service must be deployed with this code; rebuilding
the local stdio plugin alone does not add remote tools.

Run the optional live Browserless smoke test with
`LABEE_LIVE_SEARCH=1 npm test -- test/protocols-io-live.test.ts` after configuring
`BROWSERLESS_TOKEN` (and `BROWSERLESS_URL` if needed). It exercises simple search,
result refinement, and a separate advanced search. Normal tests use fixtures.
Run `LABEE_LIVE_PROTOCOLS_IO_API=1 npm test -- test/protocols-io-api-live.test.ts`
to verify the configured token, all five native sorts, pagination, facets,
cleared filters, advanced search, and confirmed zero matches over direct HTTP.
Configure the token on the authoritative hosted backend to enable this route
for remote MCP clients; a local `.env` only configures local CLI/HTTP execution.

## What you receive

### One clear result list

Results from protocol journals, community repositories, suppliers, and REBASE
appear in one response. Duplicate papers found by several indexes are combined.

### Publisher-first search and fetch

protocols.io first uses its native JSON API when `PROTOCOLS_IO_ACCESS_TOKEN`
is configured. Other protocol journals, suppliers, and its browser fallback
follow these steps:

1. Render the publisher's own search page through the self-hosted AWS
   Browserless service. Ordinary pages use `/content`; NEB uses `/scrape` with
   challenge solving and prefers an available local residential exit to read
   its live Coveo result anchors; `/function` is reserved for publishers that
   require form interaction and for IDT's Shadow DOM results.
2. Wait up to 30 seconds for client-rendered results, reject navigation links,
   challenge pages, and soft 404s, keep only URLs matching that publisher's
   known result shape, and rank those links by query-term coverage before
   applying the requested result limit.
3. If publisher search fails, use scholarly indexes for journals or a
   site-scoped Brave/Google query for suppliers.
4. Fetch a selected publisher page through Browserless first. If that render
   fails and an explicitly enabled local residential exit is registered, retry
   through that exit; then fall through to the source's legal direct/API
   alternatives.

If a successful datacenter render exposes only a publisher subscription
preview, Labee also retries that page through an available registered
residential exit before returning `abstract-only`. This can use subscription
access already attached to the user's network; it does not create an
entitlement or bypass a paywall. When that retry exposes the protocol body, the
result is labelled `entitled-full-text`, never open access, and remains governed
by the applicable subscription terms. The retrieval note explicitly says
whether that residential retry occurred; it never claims a retry when the
client did not register an exit.

Each source in JSON output includes the route that actually supplied its
results. The daily matrix below publishes the same route, so a fallback is
visible instead of being reported as a successful publisher search.

### Honest access information

Labee separates discovery from access. Finding a paper does not automatically
mean its full text is available.

Search results carry a prediction; `fetch` reports what actually happened.

| Search label | What it means for you |
| --- | --- |
| **Likely fetchable** | An index reported an open-access copy for this paper during this search. |
| **May not fetch** | Only the journal’s usual behaviour is known; this paper has not been tried. |
| **Links only** | The site does not allow automated reading, so Labee gives you the direct page. |

Every search label is a prediction, and says so. Labee deliberately keeps no
shared record of past retrievals: whether a paper can be read depends on the
network asking — an institutional address may reach content a datacenter cannot
— so a claim like “verified full text” was only ever true for whoever measured
it. Predictions are computed fresh for each search and shared with nobody.

`fetch` reports the payload it actually got as a machine-readable `_status`.
When full text is unavailable it also reports a separate `_reason`, so an
expected subscription boundary is not presented as a technical error:

- Access limitation: `_reason: subscription-required_` or `_reason: no-public-full-text_`.
- Technical failure: `_reason: technical-retrieval-failure_` or `_reason: technical-execution-failure_`.
- Input/index problem: `_reason: invalid-id_` or `_reason: not-indexed_`.

| `fetch` status | What you received |
| --- | --- |
| `ok` | Readable protocol content from an open-access source. |
| `entitled-full-text` | The publisher’s own copy, read under your institution’s subscription. **Not open access** — that subscription’s terms govern what you may do with it. |
| `display-only-full-text` | Readable text from a public page without a detected redistribution licence (including PMC copies outside the Open Access Subset). Read it; don’t republish it. |
| `display-only-link` | A free-to-read PMC copy exists, but its publisher has not licensed machine-readable redistribution; open the supplied PMC link in a browser. |
| `oa-link` | No machine-readable text, but a legal open copy was found and linked. |
| `abstract-only` | Only the abstract or publisher preview was retrieved. Check `_reason`: `subscription-required` is an expected access limitation (not an error); `no-public-full-text` means the open repositories checked had no downloadable body. |
| `not-found` | No matching indexed record was found (`_reason: not-indexed_`). |
| `not-fetchable` | Automated retrieval failed or the site refused it (`_reason: technical-retrieval-failure_`). This is a technical failure, not evidence of a subscription requirement. |
| `interaction-required` | Labee opened its dedicated Chrome window, but a human verification page still needs your attention; complete it and retry. |
| `chrome-browser-required` | Native retrieval stopped short of full text and an explicitly authorized connected-Chrome capture task is ready for the Codex plugin. |

### Network context

Because entitlement is decided by IP, the process that executes tools checks
once at startup whether it is running on an academic network and prints what it
found. For the hosted path that is the remote service, not the local stdio
bridge. A separately enabled residential exit can expose access already
attached to the user's network during the publisher retry described above.
Set `PROTOCOLS_ENTITLED_FETCH=off` on a self-hosted backend to never attempt its
own entitled route, or `PROTOCOLS_NETWORK_DETECT=off` to skip that backend check.

Labee still bypasses no access control. The entitled path uses only the access
your network already has, and it is labelled distinctly precisely so that
subscription content is never mistaken for open content.

### Useful content, not just citations

When permitted by the source, Labee returns readable protocol text and can focus
on a section such as Methods, Materials, Procedure, or Troubleshooting. If full
text is unavailable, it returns the best legal alternative it can find rather
than pretending the retrieval succeeded.

Labee does not bypass paywalls, authentication, robots restrictions, or other
access controls. The self-hosted Browserless operator may configure challenge
solving for public anti-bot pages; that does not authenticate, create an
entitlement, or change the content's licence.

### Optional default-profile browser for a self-hosted backend or one-shot CLI

Some public supplier pages, including NEB pages, reject server-style requests
but work in an ordinary visible browser. A backend intentionally self-hosted on
the user's Mac can use `browser: default` on `fetch`; the one-shot CLI can use
`--browser default`. The default stdio bridge cannot: it forwards that tool call
to the remote backend. The
`browser_launch`, `browser_status`, and `browser_close` MCP tools provide an
explicit one-click lifecycle.

Default mode uses one dedicated window in the user's normal Google Chrome
profile, so it shares the cookies and verification state that already work in
Chrome. It does not enable CDP, enumerate or inspect existing tabs, or close any
window except the one it created. In Chrome, first enable **View > Developer >
Allow JavaScript from Apple Events**. If a verification page appears, Labee
waits briefly for you to complete it; it never solves or bypasses the check. For
NEB, Labee prefers an official protocols.io protocol linked from the supplier
page. Otherwise browser-readable publisher text is labelled
`display-only-full-text`.

This mode currently requires macOS, Google Chrome, macOS Automation permission,
and a trusted local MCP process; it is not intended for the hosted service.
Operator-managed CDP remains available as `browser: cdp` via
`PROTOCOLS_BROWSER_CDP_URL`.

### Optional remote browser for headless installs

Every mode above needs a browser on the machine running Labee, so none of them
help a headless server or CI. Setting `BROWSERLESS_TOKEN` enables the remote
browser used as the **primary publisher search and publisher-page fetch
route**. It renders each publisher's own search page first; scholarly or
site-scoped web databases run only when that publisher search fails. Publisher
result pages also use Browserless first, with ordinary HTTP as fallback.

The self-hosted AWS fork uses `/content` for normal pages, `/scrape` for NEB's
live Coveo anchors, and `/function` only when it must submit an interactive
search form or traverse open Shadow DOM. The `/content` and `/scrape` routes
allow a 30-second render settle window and request the server's configured
public-page challenge solver. Hosted browserless.io is a different codebase:
its `/unblock` route remains supported for page retrieval, but it is not used
for publisher search and cannot use the residential-exit extension.

Observed reach changes over time, so the daily record is authoritative. In the
2026-09-18 production run—before NEB moved to `/scrape`—first-party AWS
Browserless search supplied 9 of 15 publisher sources. STAR Protocols, JoVE,
Current Protocols, NEB, Sigma-Aldrich, and EMD Millipore used their configured
database/web fallbacks. Even though
Sigma-Aldrich and EMD search fell back, Browserless successfully fetched the
selected product pages; the report flags that as grade drift rather than
silently rewriting a long-term reliability claim from one observation.

NEB PDF manuals under `/-/media/` remain directly fetchable and are listed
ahead of equivalent HTML pages when a fallback web search finds both.

The post-change live verification on 2026-09-18 used AWS Browserless
`/scrape`, headless Chromium, challenge solving, and the local residential
exit. It returned three canonical NEB products in 36.2 seconds with route
`publisher-browserless-residential`; fetching the top product through
`/content` returned 16,378 characters as `display-only-full-text`.

Bio-protocol uses a different recovery route. Its article HTML may trigger
SafeLine, but the numeric `bpdetail?id=…` value is also the suffix of its DOI
and official open-access PDF. Labee therefore converts the publisher result to
`doi:10.21769/BioProtoc.…` and fetches
`https://en.bio-protocol.org/pdf/Bio-protocol….pdf` directly, before attempting
the protected HTML or bibliographic fallbacks. A 2026-09-19 AWS-origin check of
article 5775 returned a 7.4 MB PDF with a valid `%PDF-` signature, and the built
CLI extracted its procedure as `_status: ok_`.

Two limits are deliberate. Results are labelled `display-only-full-text` rather
than `ok`, because a page that needed a remote browser is not the same evidence
as one a plain request returned. And entitled retrieval never uses it: that path
depends on the calling network's own IP, so content fetched from a datacenter
could not honestly be labelled `entitled-full-text`.

Unset the token, or set `PROTOCOLS_BROWSERLESS=off`, to disable it. Without a
token nothing changes.

### Optional residential exit for the remote browser

The remote browser above calls from its own datacenter, which is exactly why it
cannot prove access attached to the user's network and why vendor sites can be
hostile to it. This option turns the relationship around: the stdio forwarding
bridge running on **your** PC registers itself with the self-hosted Browserless
server as a residential exit. It also attaches bounded, non-secret capability
metadata to relevant calls so the remote MCP process can select that exit. The
remote browser can then make only the necessary publisher request from the same
network you are on.

```bash
PROTOCOLS_RESIDENTIAL_PROXY=on
RESIDENTIAL_PROXY_CONSENT=true
RESIDENTIAL_PROXY_AGENT_TOKEN=<the server's agent token>
BROWSERLESS_URL=https://browserless.example.com
RESIDENTIAL_PROXY_COUNTRY=US
```

The agent dials **out** over a WebSocket, so your PC never opens a listening
port. Tunnelled traffic is limited to ports 80 and 443 and to public addresses —
loopback, private, link-local and cloud-metadata ranges are refused after DNS
resolution — and `RESIDENTIAL_PROXY_ALLOW_HOSTS` narrows it further. The control
channel is encrypted end to end (X25519 + ChaCha20-Poly1305, keyed off the
shared token) independently of TLS, so a CDN or load balancer in front of the
server relays ciphertext it cannot read.

Four things to know before enabling it:

- It needs a **self-hosted** browserless with `RESIDENTIAL_PROXY_ENABLED=true`.
  The hosted browserless.io service has no such feature.
- Residential calls go to `/content`; `/unblock` is hosted-only and 404s on a
  self-hosted server.
- Stdio mode and one-shot `--query`/`--fetch` register. Stdio still forwards all
  MCP JSON-RPC to the remote HTTP service; only the encrypted exit agent runs
  locally. Under `--http` this process *is* the server, and a server offering
  itself as a residential exit would be a datacenter IP wearing the wrong label.
- Consent is a separate variable from enabling, deliberately. Other people's
  browser traffic will exit from your IP address.

The datacenter browser is never treated as entitled. If a datacenter render is
only a subscription preview and the registered residential exit exposes the
protocol body, Labee reports `entitled-full-text` and identifies the residential
network as the source. If that network has no subscription, the result remains
`abstract-only` with `_reason: subscription-required_`.

For NEB, `search` also accepts `browser: default`. Labee opens each returned
NEB page in its dedicated window and retains the rendered content HTML. A following
`fetch` of the result ID automatically reuses the same profile and returns the
captured HTML as `display-only-full-text`; it does not request the NEB page a
second time. An explicit `browser: off` disables this handoff.

### Codex integrated Browser

For most browser tasks, prefer Codex's integrated Browser. It keeps browsing
inside Codex, uses a separate profile, and provides a shared view. It is
especially suitable for public websites, research, and localhost testing.

When Labee is installed as a Codex plugin, use `browser: host` for NEB.
The initial `search` returns a `hostBrowserTask` instead of using a server-side
web-search provider for NEB. The bundled skill opens NEB's rendered search page
in the integrated Browser, opens selected results in that same Browser
profile, and submits their exact main/article HTML (or rendered-text fallback)
through `neb_search_commit`. The commit returns normal result IDs and caches the
captures, so a subsequent `fetch` returns the captured content without another
NEB navigation.

This is an agent-orchestrated handoff: an MCP subprocess cannot invoke another
host tool by itself. The plugin skill coordinates the Labee MCP tools and the
host Browser. Labee does not silently switch to system Chrome. Use
`browser: default` or `cdp` only when the integrated Browser is unavailable and
the user explicitly authorizes that fallback; other clients can still use
native retrieval.

### Connected-Chrome journal fallback

When normal DOI/PMID retrieval returns only an abstract or link, the Codex
plugin can reuse the user's already connected Chrome session as an explicit
fallback. Call `fetch` with `browser: chrome`; if native retrieval is still
unresolved, Labee returns a short-lived `chromeBrowserTask`. The plugin reuses a
matching open article tab or opens the task's canonical URL, verifies the
DOI/title, and submits complete article HTML or text extracted from a PDF
downloaded through Chrome via `chrome_fetch_commit`.

Chrome applies its own signed-in session state; Labee never asks the plugin to
read, export, or print cookies. A committed publisher capture is labelled
`entitled-full-text`, never open access, and remains subject to the publisher or
subscription terms. The task uses the canonical DOI URL rather than an
incidental URL found in abstract metadata—specifically guarding the successful
`10.1038/nprot.2016.055` workflow. This fallback is used only after explicit
user authorization and only in a host that exposes a connected Chrome session.

## Sources covered

### Protocol journals and repositories

- STAR Protocols
- Nature Protocols
- JoVE (Journal of Visualized Experiments)
- Bio-protocol
- Current Protocols
- protocols.io

### Reagent and instrument suppliers

- Thermo Fisher Scientific
- QIAGEN
- New England Biolabs
- Bio-Rad
- Sigma-Aldrich / Merck
- EMD Millipore
- Takara Bio
- Promega
- Integrated DNA Technologies

### Restriction enzymes

- REBASE, the open Restriction Enzyme Database

## Start using Labee

### ChatGPT

If your organization provides access to the hosted Labee service:

1. Open **Settings → Plugins → MCPs → Add**.
2. Choose **Streamable HTTP**.
3. Enter `https://labee.online/mcp`.
4. Enter the bearer-token environment variable supplied by your administrator
   (normally `MCP_BEARER_TOKEN`).
5. Save the connection and add Labee from the tools menu in a new conversation.

Your access token should stay in an environment variable. Do not paste it into a
README, chat message, screenshot, or public configuration file.

### Claude, Codex, and other MCP clients

Use the same hosted MCP address and bearer token in any client that supports a
remote Streamable HTTP MCP connection. For clients that require a local stdio
command, run the package as the bridge and provide the remote bearer token:

```sh
PROTOCOLS_REMOTE_MCP_TOKEN=<token> npx -y @mengbingrock/labee-protocol-searcher
```

The URL defaults to `https://labee.online/mcp`; override it with
`PROTOCOLS_REMOTE_MCP_URL` for a self-hosted backend. `MCP_BEARER_TOKEN` and
`PROTOCOLS_MCP_TOKEN` remain accepted token aliases. Teams that prefer to
operate their own backend can use the self-hosting notes below.

## What Labee is—and is not

Labee is a research-discovery and retrieval assistant. It helps you find source
material and understand what is accessible. It does not replace scientific
judgment, institutional safety review, validated laboratory procedures, or the
manufacturer’s current instructions for a regulated product.

Before using a protocol at the bench, confirm critical parameters against the
linked source and your laboratory’s approved practices.

## Current service transparency

Labee's daily CI uses the production CLI to search every declared protocol
journal and vendor through its publisher page on AWS Browserless first, records
any scholarly or site-scoped fallback that was needed, and fetches a result from
each source. It also fetches every unique journal DOI returned by the sweep. The
badges above show the current build and daily-probe workflow results; the
generated per-source matrix below is written back into this README. The latest
completed run—including the route used for every source—is shown below.

Latest measured result (2026-09-18):

| Check | Result |
| --- | --- |
| Build/typecheck/test CI | ✅ Passed ([run](https://github.com/mengbingrock/Labee-Protocol-Searcher/actions/runs/35406749206)) |
| Publisher-health workflow | ✅ Passed in 9m19s ([run](https://github.com/mengbingrock/Labee-Protocol-Searcher/actions/runs/35406753346)) |
| First-party publisher search | ⚠️ 9/15 publishers; the other 6 used declared fallbacks |
| Search coverage | ⚠️ 15/16 sources returned hits; the REBASE probe failed in this run |
| Top-result full-text fetch | ⚠️ 13/16 sources |
| Journal DOI retrieval | ⚠️ 14/25 returned full text |
| Fallback backend health | ⚠️ 5/6 configured backends answered; Semantic Scholar returned HTTP 429 |
| Notable change | Sigma-Aldrich and EMD Millipore product pages fetched successfully through Browserless after fallback search; both remain flagged for re-grading until the result is repeatable |

<details>
<summary>View the detailed daily reliability record</summary>

<!-- HEALTH:BEGIN -->
_Measured automatically by [`scripts/health-check.mjs`](scripts/health-check.mjs), re-run daily by [the health workflow](.github/workflows/health.yml). Last run: **2026-12-14T23:03Z** · probe query `PCR purification` (`EcoRI` for REBASE; `PCR` for Morimoto Lab)._

The scheduled run searches every declared protocol journal and vendor, then calls `fetch` for each source's top result. It additionally fetches every unique journal DOI returned by the sweep. Publisher search uses the AWS Browserless deployment first, except protocols.io uses its native API when configured and Morimoto Lab searches its public PDF catalog; this report shows when a scholarly or web database had to answer instead.

❌ **1 backend not answering:** `semanticscholar`. The chains fall through, so search still works as long as one provider per chain is up.

⚠️ **Grade drift — re-check `fetchability` in `src/vendors.ts`:** `neb` (graded `full` but the site refused the request); `sigma-aldrich` (graded `none` but the page extracted fine); `emd-millipore` (graded `none` but the page extracted fine); `takarabio` (graded `full` but the site refused the request).

**Backends**

| Backend | Chain | Today |
| --- | --- | --- |
| `crossref` | journal | ✅ 3 results |
| `europepmc` | journal | ✅ 3 results |
| `openalex` | journal | ✅ 3 results |
| `semanticscholar` | journal | ❌ semanticscholar: Semantic Scholar HTTP 429 |
| `pubmed` | journal | ✅ 3 results |
| `brave` | web | ✅ 2 results |
| `google` | web | — not configured |

**Sources**

| Source | Search route | Declared `fetch` | Search hits | Top result `fetch` |
| --- | --- | --- | --- | --- |
| `protocols-io` | ✅ AWS Browserless | ✅ full | ✅ 3 | ✅ `display-only-full-text` |
| `jove` | ✅ AWS Browserless | ⚠️ partial | ✅ 3 | ✅ `display-only-full-text` |
| `nature-protocols` | ✅ AWS Browserless | ⚠️ partial | ✅ 3 | ⚠️ `abstract-only` · subscription required (not an error) |
| `morimoto-lab` | ✅ Morimoto Lab PDF catalog | ✅ full | ✅ 3 | ✅ `ok` · pdf extraction |
| `star-protocols` | ⚠️ fallback · `crossref+openalex+pubmed` | ✅ full | ✅ 9 | ⚠️ `error` · fetch process failed |
| `bio-protocol` | ✅ AWS Browserless | ✅ full | ✅ 2 | ✅ `ok` |
| `current-protocols` | ⚠️ fallback · `crossref+europepmc+openalex+pubmed` | ⚠️ partial | ✅ 10 | ⚠️ `abstract-only` · no public full text · Europe PMC abstract |
| `thermofisher` | ✅ AWS Browserless | ✅ full | ✅ 3 | ✅ `ok` · html extraction |
| `qiagen` | ✅ AWS Browserless | ✅ full | ✅ 3 | ✅ `display-only-full-text` |
| `neb` | ⚠️ fallback · `brave` | ✅ full | ✅ 3 | ❌ `not-fetchable` · technical retrieval failure |
| `bio-rad` | ✅ AWS Browserless | ✅ full | ✅ 3 | ✅ `display-only-full-text` |
| `sigma-aldrich` | ⚠️ fallback · `brave` | ❌ none | ✅ 3 | ✅ `display-only-full-text` |
| `emd-millipore` | ⚠️ fallback · `brave` | ❌ none | ✅ 3 | ✅ `display-only-full-text` |
| `takarabio` | ⚠️ fallback · `brave` | ✅ full | ✅ 3 | ❌ `not-fetchable` · technical retrieval failure |
| `promega` | ✅ AWS Browserless | ✅ full | ✅ 3 | ✅ `display-only-full-text` |
| `idt` | ✅ AWS Browserless | ✅ full | ✅ 3 | ✅ `display-only-full-text` |
| `rebase` | — REBASE flat file | ✅ full | ❌ fetch failed | — not probed |

**Per-DOI retrieval:** 11/20 returned full text in this run. Not persisted: the result depends on the network the probe ran from, so it is reported, not published as a fact.

_A `partial` source showing `abstract-only`, `no-open-fulltext` or `may-not-fetch` is behaving as graded, not failing. Every ❌ above is a second failed attempt — probes retry once before being recorded as down._

**Daily history**

| Date | Backends up | Publisher search | Sources with hits | Top result `fetch` ok | Down | Drift |
| --- | --- | --- | --- | --- | --- | --- |
| 2026-12-14 | ⚠️ 5/6 | ⚠️ 10/16 | ⚠️ 16/17 | ⚠️ 11/17 | `semanticscholar` | `neb`, `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-13 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-12 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-11 | ⚠️ 5/6 | ⚠️ 11/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `neb`, `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-10 | ⚠️ 5/6 | ⚠️ 10/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-09 | ⚠️ 5/6 | ⚠️ 11/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-08 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-07 | ⚠️ 4/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 12/17 | `europepmc`, `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-06 | ⚠️ 5/6 | ⚠️ 11/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-05 | ⚠️ 5/6 | ⚠️ 11/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-04 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-03 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-12-02 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-30 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-29 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-28 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-27 | ⚠️ 5/6 | ⚠️ 11/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-26 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-24 | ⚠️ 5/6 | ⚠️ 11/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-23 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-22 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-21 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-20 | ⚠️ 5/6 | ⚠️ 10/16 | ⚠️ 16/17 | ⚠️ 12/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-19 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-18 | ⚠️ 3/6 | ⚠️ 11/16 | ⚠️ 16/17 | ⚠️ 12/17 | `europepmc`, `openalex`, `semanticscholar` | `neb`, `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-17 | ✅ 6/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 11/17 | — | `star-protocols`, `neb`, `sigma-aldrich`, `emd-millipore`, `takarabio` |
| 2026-11-16 | ⚠️ 5/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 14/17 | `semanticscholar` | `sigma-aldrich`, `emd-millipore` |
| 2026-11-15 | ⚠️ 5/6 | ⚠️ 11/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `neb`, `sigma-aldrich`, `emd-millipore` |
| 2026-11-14 | ⚠️ 5/6 | ⚠️ 13/16 | ⚠️ 16/17 | ⚠️ 13/17 | `semanticscholar` | `neb`, `sigma-aldrich`, `emd-millipore` |
| 2026-11-13 | ✅ 6/6 | ⚠️ 12/16 | ⚠️ 16/17 | ⚠️ 14/17 | — | `sigma-aldrich`, `emd-millipore` |

_One row per day, most recent first, last 30 days. Every run — including extra same-day ones — is kept in [`health-history.jsonl`](health-history.jsonl), which is where to look for a longer trend._
<!-- HEALTH:END -->

</details>

<details>
<summary>Self-hosting and contributor notes</summary>

### Install locally

Requires Node.js 20 or newer.

```sh
git clone https://github.com/mengbingrock/Labee-Protocol-Searcher.git
cd Labee-Protocol-Searcher
npm install
npm run build
```

The built executable is `dist/index.mjs`. With no arguments it is the local
stdio forwarding bridge. Run it with `--http` to operate the authoritative
backend as a loopback HTTP service behind your own authenticated HTTPS proxy.

You can also use the published package:

```sh
npx -y @mengbingrock/labee-protocol-searcher
```

Journal fallback search and open-access retrieval need no keys — Crossref,
Europe PMC, NCBI, OpenAlex and Unpaywall are all open. Publisher-first search
requires `BROWSERLESS_TOKEN`. Vendor fallback search requires `BRAVE_API_KEY`,
or `GOOGLE_API_KEY` together with `GOOGLE_CSE_CX`. Without those web-search
keys, a vendor can still return first-party Browserless results; only a failed
publisher search loses its web fallback, and the response says why.

(A keyless DuckDuckGo scraper used to fill that gap. It answered every request
with HTTP 202 and a CAPTCHA for months, so it was removed rather than left in
place to make an unkeyed install look like it was working.)

Copy `.env.example` to `.env` for the available settings. Never commit real
credentials.

### Useful commands

```sh
npm run build
npm run typecheck
npm test
npm run health
```

### Main project areas

| Area | Location |
| --- | --- |
| Publisher-first search and source coverage | `src/search.ts`, `src/publisher-search.ts`, `src/journals.ts`, `src/providers/` |
| Content retrieval | `src/fetch.ts`, `src/fulltext.ts`, `src/extract.ts` |
| AWS Browserless and residential retry | `src/browserless.ts`, `src/residential.ts`, `src/residential/` |
| Browser-assisted retrieval | `src/agent/` |
| MCP implementation and transports | `src/mcp.ts`, `src/http.ts`, `src/stdio-proxy.ts` |
| Daily reliability checks | `scripts/health-check.mjs`, `.github/workflows/health.yml` |
| Network context and entitlement | `src/network-context.ts` |
| Cookie jar (identity-provider handshakes) | `src/cookies.ts` |

</details>

## License

MIT
