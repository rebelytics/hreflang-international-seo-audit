# Multi-market content and traffic analysis — hreflang-international-seo-audit reference

Load triggers: analysing content or traffic across many market or language versions; a keep / rework / remove content triage; validating counts across two tools; a bulk URL normalisation on a multi-locale estate

Reference file for the `hreflang-international-seo-audit` skill (CC BY 4.0 — Eoghan Henn
and contributors). These sections are not one of the audit's phases; the core `SKILL.md`
applies alongside this file.

## Contents

- Multi-Market Content and Traffic Analysis
  - Presence claims need structural evidence, not instance counts
  - "All URLs" exports are a URL universe, not a live-content inventory
  - Before declaring an export incomplete, check whether it is segment-scoped
  - State the traffic-aggregation basis before computing totals
  - Content triage — classify by function, not by template
  - Cross-tool count validation is meaningless until corpus scope is matched
  - Bulk URL normalisation on a multi-locale estate needs per-locale evidence

---

## Multi-Market Content and Traffic Analysis

When analysing a content system deployed across many country or language
versions (e.g. a blog where one article exists in many market
variants), the recurring failure modes share one theme:
the export in front of you is a *view* of the site, not the site itself.
Seven validation rules keep claims within what the view can actually
support.

### Presence claims need structural evidence, not instance counts

Before reporting "category/section X is missing in market Y", check
structural evidence — dedicated listing/hub pages, navigation entries,
hreflang annotations on the structure's own URLs — not whether crawled
*instances* of the structure appeared in the dataset. Instance-derived
presence metrics systematically under-count small groups: a category
with few articles looks "absent" in any market where no article
happened to make it into a sample-limited crawl (partial crawl
coverage, untranslated articles).

The failure shape: a presence metric built from crawled articles reports
that a third of the categories exist in fewer than half of the markets, and
one spot-check dissolves it — every market has all the category listing
pages, identical navigation and full hreflang sets on the category pages.
The apparent "taxonomy drift" is a measurement artifact. The cheapest
structural source is often already in the same dataset (the category
listing URLs themselves); check it before reporting.

**Principle:** Distinguish content gaps from data gaps before reporting
either. Structural pages (hubs, navigation, hreflang) are the ground
truth for "does this exist in market X"; instance counts only answer
"how much of it is there".

### "All URLs" exports are a URL universe, not a live-content inventory

A multi-source URL export (union of crawl + GSC + backlink + historical
sources) answers "which URLs have we ever seen" — not "what exists
now". Before deriving inventory-style claims from it (articles per
market, per category):

1. **Filter to final-status 200 + indexable.** Multi-source exports
   keep stale redirected slugs alive indefinitely, because GSC and
   backlink sources still reference them.
2. **Diff a sample market against the live XML sitemap**, joining on a
   stable content id rather than on URL — slugs change, ids don't.

The failure shape: in one small market, about a third of the export's
article rows are stale 301-redirected slugs while about a third of the
live sitemap articles are missing from the export — yet the totals match
almost exactly (say 200 exported against 198 live), with only about 130
of the 200 rows belonging to the live set.

**Principle:** Matching aggregate totals is NOT evidence of
correctness. Composition can be rotten while counts look fine — a
silent failure mode that only an id-level diff against a live source
(sitemaps, listing pages) catches.

### Before declaring an export incomplete, check whether it is segment-scoped

When a diff against a live source shows systematic absences, check the
export's own scoping — segment filters, page-type classification, table
filters — BEFORE hypothesising about collection failures. A
thematically coherent "missing" cluster is itself evidence of a
classification boundary, not a random gap. The typical case: a block of
"missing from the export" articles is classified under a different
page-type segment in the crawl tool, not lost by the crawler.

Once scoping is discovered, **re-audit every absence-based inference**
built on that export. "It's not in the impressions data, therefore zero
impressions" is silently invalidated if the impressions universe was
segment-filtered too — those pages may have real traffic.

**Principle:** A thematically coherent "missing" cluster usually marks
a classification boundary, not a data-loss bug. Scoping invalidates
absence-based inferences: every "absent, therefore zero" conclusion
must be re-checked once you learn the data was filtered.

### State the traffic-aggregation basis before computing totals

On a multi-market site where one article exists in many market
versions, "traffic per category" has two legitimate but wildly
different bases:

- **Dedupe to one canonical row per article** — answers "how does this
  piece/translation perform relative to others".
- **Sum GSC across all market URLs** mapped to the article's category —
  answers "how much total search traffic does this category system
  carry for the business".

The two can differ by an order of magnitude: a dedup step that silently
switches basis mid-analysis can shrink a category total tenfold, enough
to reorder a "which categories are load-bearing" report. Choose the
basis explicitly before computing category/segment totals, state it in
the deliverable, and keep it consistent throughout.

**Rules of thumb:** article *counts* always dedupe by content id;
*traffic* sums across markets over live URLs. A large unexplained swing
in a total across a refactor is usually a basis change, not a data
change — check the basis before hunting for data bugs.

### Content triage — classify by function, not by template

A keep / rework / remove triage starts with a scoping step: classify every
URL by the job the content does, *before* any traffic or citation
comparison between groups.

1. **Site infrastructure** — promotions, service, shipping and returns,
   policy, trust, store locations. Out of scope for keep / rework / remove.
2. **Own-product support** — manuals, instructions, set-up guides for the
   shop's own products. Kept by rule.
3. **Editorial** — guides, articles, news. In scope, whatever template
   carries it.

URL template patterns only find candidates; function is assigned per page,
by slug review or by sampling the content. Check each template for mixed
functions (news next to evergreen guides inside one blog). The failure
shape: grouping by template reports that "CMS pages out-click the blog"
when most of those clicks land on a promotion, the shipping page and
product manuals — say, on a shop whose one generic content-page
template carries all three beside a few buying guides. The
comparison then measures the CMS, not the content.

Decision rules that go with the triage:

- **A decision keyed on a cross-domain article id applies to all domains
  or to none.** Removing an article in one market while its siblings stay
  splits one piece of content into inconsistent states.
- **Low current traffic is the candidate filter, never the cut trigger.**
  It picks which pages to review; the review decides.
- **Evidence is asymmetric: any sign of value in any market blocks a
  cut** — clicks, citations, links or conversions in one market outweigh
  silence in the rest, because removal is the irreversible direction.
- **Read the API date range before reading any zero.** A zero from a
  query whose window predates the page, or falls outside the data the API
  retains, is missing data, not no demand.

**Principle:** a URL template records how a page is built, not what it is
for. Group by function before comparing performance.

### Cross-tool count validation is meaningless until corpus scope is matched

"Do these counts match across two tools" sounds like a one-query check;
in practice every discrepancy tends to be a scope mismatch rather than a
data problem. The failure shape: one validation takes four rounds, each
round's mismatch caused by scope — compared against a nightly partial
crawl (far too low), then against a multi-crawl append table with no crawl
filter (several times too high, because an unscoped query silently sums
across every stored snapshot), then scoped to one crawl but without a
needed site exclusion (which inverts the ratio between two related search
terms — the tell that boilerplate navigation on the unexcluded site
dominates one of them). Only the fully matched comparison produces an
exact match on all counts.

Before treating any cross-tool count as validation, pin down and state
four things explicitly:

1. **Which snapshot/crawl** — one crawl, matched by id, on both sides.
2. **Which field** — the same field name and definition in both tools.
3. **Which exclusions** — sites, sections or segments filtered out, applied
   identically.
4. **What unit** — rows vs distinct entities (URLs, documents, ids).

Treat a mismatch as a scope difference until proven otherwise, and
predict the expected direction of a discrepancy before seeing it. The
direction of a single error is uninformative (the rounds above went low,
then high) — but an unexplained *inversion* in the ratio between two
related metrics is a stronger diagnostic than either metric's absolute
value.

**Principle:** Two numbers only disagree if they are measuring the same
thing. Most apparent data discrepancies are definition discrepancies, and
the cheapest way to find the definition gap is to look at which
*relationships* between metrics changed, not which values did.

### Bulk URL normalisation on a multi-locale estate needs per-locale evidence

"Strip the parameters and use the canonical URL" sounds like one
find-and-replace. On an estate spanning many country or language versions it is
a set of hypotheses, each of which has to be tested per locale. Pre-flight
before any bulk rewrite:

- **Disambiguate "canonical" with the requester, and quantify the difference.**
  The parameter-free URL and the URL in the `rel=canonical` tag are different
  things. Where some country pages canonicalise to the international
  version, following the tag literally relabels a country's page as
  international — destroying the very dimension the audit measures. Count
  the rows on which the two readings differ before choosing.
- **Test each parameter empirically rather than classifying it by name.** Fetch
  with and without, compare title and body hash. A parameter that looks like
  tracking cruft can switch the rendered language on one URL out of fifty
  instances. Note that a body-hash difference can also be rotating content (a
  carousel's slide order), so a diff needs reading, not just a boolean.
- **Verify canonicalisation direction separately per language.** Two URL
  spellings of the same page can canonicalise in *opposite* directions by
  locale — the hyphenated slug canonical under one language prefix, the
  unhyphenated one under another — so a blanket replace that is right for
  one language breaks every affected URL in the other.
- **Watch for routes where the filename is decorative.** A download handler that
  ignores everything after the numeric id means the id is the identity — which
  changes what "duplicate" means for the whole normalisation.

**Principle:** a normalisation rule verified in one locale is a hypothesis about
the others. Locale is a dimension along which URL behaviour genuinely varies, so
any blanket rewrite needs per-locale evidence before it is applied.
