# Validating the hreflang layer — hreflang-international-seo-audit reference

Load triggers: before validating the parsed hreflang annotation sets per market pair (reciprocity, self-reference, x-default, codes, target quality, switcher agreement, metric-inferred coverage, readable and respected)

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
- **x-default:** where the Phase 2 spec has one, consistent across the
  set and pointing at the content-less redirecting root or the selector
  page. Its absence is not a finding; x-default as the only value on a
  URL with content is.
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
  noindexed URL is a finding, and so is a set on a page that is not
  itself canonical, or a canonical pointing from one version to another.
  An alternate that the search engine has canonicalised to a same-language
  sibling (a ccTLD clustered under the
  international host) moves its *reporting*, not its traffic: Search
  Console attributes clicks to the cluster's canonical, so a coverage or
  indexed count on the losing host is not a visibility count — measure the
  net across both hosts' properties over matched windows before calling it
  a loss.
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

### Readable and respected

A well-formed set proves nothing until it can be read and is used. Per
market pair, and per template where delivery differs:

- **Channel inventory:** record which channels carry annotations — head
  link elements, XML sitemaps, HTTP `Link` headers. More than one channel
  for the same URLs is a finding even where they agree; where they
  disagree, diff them and report both.
- **Head order:** in the raw HTML and in the rendered DOM, count the
  alternates inside the *parsed* `<head>` against the alternates in the
  source. A body-only element above them (an `<iframe>` or `<img>` from a
  tag snippet, a `<div>`, stray text) closes the head early, and every
  annotation below it is read as body and ignored.
- **Raw vs rendered:** diff the parsed set in both fetches and record
  which fetch each count came from. The rendered set is the one used: in
  controlled tests, a set present raw but removed in the rendered DOM
  stopped working, while a script-injected set worked but was picked up
  more slowly and was reported missing by raw-HTML tools.
- **Root redirect:** a root that redirects by location or browser
  language answers 302, carries x-default, and is the only URL that
  redirects; any version redirecting to another by visitor location or
  language is a finding.
- **Respected:** the search console performance report filtered by the
  market's country shows the market's own version receiving its
  impressions (for language versions, compare query language with the
  ranking page's language); URL inspection shows whether a sibling
  version was chosen as canonical. A pair with no such evidence is
  reported "well-formed, use unverified", never as working.
- **"No return tags":** before reporting it as a markup defect, check
  the alternate's index status and canonical — the usual cause is an
  alternate not yet crawled or not indexed, often through a canonical
  pointing across versions.
