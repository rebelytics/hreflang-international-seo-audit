# Crawl setup and link exports — hreflang-international-seo-audit reference

Load triggers: before enumerating the estate and configuring a multi-host crawl or handing over a paste-ready host list; before filtering or classifying a crawl's link export by emitter

Reference file for the `hreflang-international-seo-audit` skill (CC BY 4.0 — Eoghan Henn
and contributors). The section below is moved verbatim from the skill core with its
heading and phase number unchanged; the core `SKILL.md` (mental model, reporting rules,
anti-patterns, pre-flight checklist and the phase map) applies alongside this file.

## Contents

- Phase 2 — Enumerate the estate and set up the crawl
- Phase 4 — Classify link emitters in crawl exports

## Phase 2 — Enumerate the estate and set up the crawl

Enumerate every domain/locale from an authoritative source (the client's
launch plan, existing hreflang sets, sitemap indexes) and record what
"correct" means per market before crawling — the expected hreflang set
per the design rules the core's Phase 2 row has you load.

**What the expected alternate is.** Shared rule — see
`redirect-verification/SKILL.md` § Shared verification rules (expected
alternate URL). The instance here: write the per-market expectation before
crawling — each domain's alternate as that language's own variant, taken
from the route table or the live self-canonicals, with established,
indexed URLs kept where they are valid variants — so the audit compares
the observed head annotations and switcher entries against the spec
rather than against the link template.

**Concrete tool: Screaming Frog SEO Spider** (any crawler with multi-host
support and link exports works; adapt the mechanics):

- To crawl across the estate's sibling hosts in one crawl, add them under
  `Configuration > CDNs`. **The CDNs field requires each entry as a bare
  host with a trailing slash** (`example.dk/`, not `example.dk` and not
  `https://example.dk/`) — bare hostnames are rejected. One entry per line.
- **List mode wants a different rendering of the same host set:** full
  URLs including scheme (`https://example.dk/`). When handing the user a
  paste-ready host list, state which field it is formatted for; the same
  hosts need two renderings depending on the consumer.
- Enable custom extraction for the switcher component's anchors when the
  rule is slug-aware (Phase 1).

## Phase 4 — Classify link emitters in crawl exports

The same destination URL is typically reached from two emitters: the
switcher (navigation anchors) and the head annotations. In link exports:

- **Do not filter on the `Rel` column to find `rel="alternate"` anchors.**
  In Screaming Frog exports it has varied by crawl: on one multi-domain
  crawl run by 24.x it was `null` on every row, switcher anchors carrying
  `rel="alternate"` in source included; on crawls run by 25.1 it held
  anchor values (`nofollow`, `noopener`, `noreferrer`) but was `null` on
  head link elements. Whether 25.1 records `rel="alternate"` on anchors is
  untested, and an empty filter reads as "the component emits no links".
- **Use `Link Position` to separate emitters** (`Navigation` = switcher
  anchors, `Head` = hreflang link elements, plus `Content`/`Footer`) and
  **`Link Path` (XPath) to pin the exact component**; cross-check the two
  against each other. One destination reached from both Navigation and
  Head is separable by Link Position alone — and the split IS the
  per-emitter population the audit compares.
- **General rule: before building a filter on any export column, check its
  distribution across a known-positive population.** If every row is null
  where the attribute is verifiably present in source, the field is not
  recording what its name suggests, and a filter over it fails silently as
  absence rather than loudly as error.
