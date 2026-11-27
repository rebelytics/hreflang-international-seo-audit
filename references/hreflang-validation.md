# Validating the hreflang layer — hreflang-international-seo-audit reference

Load triggers: before validating the parsed hreflang annotation sets per market pair (reciprocity, self-reference, x-default, codes, target quality, channel and switcher agreement, metric-inferred coverage)

Reference file for the `hreflang-international-seo-audit` skill (CC BY 4.0 — Eoghan Henn
and contributors). The section below is moved verbatim from the skill core with its
heading and phase number unchanged; the core `SKILL.md` (mental model, reporting rules,
anti-patterns, pre-flight checklist and the phase map) applies alongside this file.

## Phase 5 — Validate the hreflang layer

For each market pair, over the parsed (never substring-counted) annotation
sets:

- **Reciprocity:** every alternate link must return-link. A→B without B→A
  invalidates the pair.
- **Self-reference:** each page includes itself in its own set.
- **x-default:** present, consistent, and pointing at a real
  chooser/international page.
- **Code validity:** ISO 639-1 language (+ optional ISO 3166-1 alpha-2
  region); watch the classic invalids (`uk` as a language, `en-EU`).
- **Locale key vs ccTLD — check every differing pair, not only the
  broken ones.** Shared rule — see `redirect-verification/SKILL.md`
  § Shared verification rules (defect shape and scope). The instance
  here: where a market's language code differs from its country code
  (`da`/`.dk`, `ja`/`.jp`, `el`/`.gr`), the country code is the one
  most likely to have been keyed by mistake — in hreflang values, in
  switcher attributes, and in any outbound link built on a locale key
  (a vendor support-portal path, for example). Enumerate **every**
  domain in the estate with a differing pair and record each one's
  actual key, in a single table: the domains keyed correctly are the
  passing rows that the shape "country code used where a language
  code belongs" is tested against.
- **Target quality:** alternates must resolve 200, be indexable, and not
  canonicalise elsewhere — an alternate pointing at a redirect or
  noindexed URL is a finding. An alternate that the search engine has
  canonicalised to a same-language sibling (a ccTLD clustered under the
  international host) moves its *reporting*, not its traffic: Search
  Console attributes clicks to the cluster's canonical, so a coverage or
  indexed count on the losing host is not a visibility count — measure the
  net across both hosts' properties over matched windows before calling it
  a loss.
- **Channel agreement:** where hreflang exists in both head and sitemaps,
  diff the two; disagreement between channels is a finding in itself.
- **Switcher agreement:** compare the switcher's per-market destinations
  (Phase 3/4) against the hreflang set per template. Divergence usually
  means one emitter is slug-aware and the other is not.
- **Coverage inferred from a metric — test the surplus for redirects
  first.** A cheap way to find unlinked alternates is to aggregate a
  URL-level metric (Search Console clicks, crawl inlinks, sessions) by a
  language-independent content id across every host and compare it with
  the total over the hreflang cluster for that id. When the id-level sum
  exceeds the cluster total, the surplus URLs are *candidates* for
  unlinked language versions — but before classifying any of them as an
  hreflang gap, **fetch each surplus URL and test whether it redirects to
  a member of the cluster.** A time-windowed metric keeps crediting every
  URL that was valid inside the window, so a renamed slug that now 301s
  to the current, linked URL still carries its pre-rename clicks and
  shows up as a "missing" alternate. The failure shape: a set of articles
  whose id-level clicks exceed the hreflang-linked total by a fifth or
  more, every one explained by older slugs redirecting to the linked
  URL, with no hreflang gap behind any of them. Only
  a surplus URL that resolves 200 on its own, outside the cluster, is a
  coverage finding.
