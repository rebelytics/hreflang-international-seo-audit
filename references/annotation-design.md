# Annotation design — hreflang-international-seo-audit reference

Load triggers: before writing the expected hreflang set per market (Phase 2); before advising on what an hreflang set, its delivery channel or a root redirect should be

Reference file for the `hreflang-international-seo-audit` skill (CC BY 4.0 — Eoghan Henn
and contributors). It holds the spec an audit compares against and the method
for advising on one, in the order the decisions are made; the core `SKILL.md`
applies alongside this file. Whether separate versions are needed at all is a
structural decision this file does not make: ask it before designing a set,
because every version added is one more to keep equivalent.

## Contents

- Version map
- Values
- x-default
- Membership
- Untranslated pages
- Scope
- Mixed signals
- Delivery

## Version map

Before assigning a single value, write one row per version: URL root,
exactly one content language, and the set of countries it targets. Values
are derived from this table, never typed per page. Which URL each
alternate points at is the shared expected-alternate rule
(`redirect-verification/SKILL.md` § Shared verification rules).

## Values

- A value is an ISO 639-1 language, optionally followed by an ISO 3166-1
  alpha-2 region. Each language-region pair appears once per cluster.
- One URL may carry several values: a version serving several countries
  gets one `language-REGION` value per country. A language-only value
  beside a regional one on the same URL (`en` beside `en-US`) is redundant
  but harmless.
- A language-only value covers every country without its own version: with
  only `pt-BR` and `pt` in the set, a searcher in Portugal gets the `pt`
  URL.
- The language always matches the page's actual content language. A page
  in one language annotated with another to reach that language's speakers
  is a defect, and a page mixing languages has no correct value.
- A version on a country-code domain targets that country only, so its
  region matches the domain's country; multi-country and rest-of-world
  versions belong on a generic domain. An estate of country-only domains
  can add generic language versions on a generic domain for the rest of
  the world — an opportunity, not a defect.

## x-default

Reserve x-default for a content-less root that redirects by location or
browser language, and for a pure language or country selector page. As a
fallback on a version with content it is optional, with no proven benefit,
and it never replaces that version's own value: a URL with content carrying
x-default alone has lost its language signal.

## Membership

- Only canonical, indexable URLs answering 200 carry a set, and only such
  URLs are pointed at. Never annotate a non-canonical URL or point at one,
  a redirect, a noindexed page or a URL that does not exist.
- A canonical works inside one version and never across versions. A
  canonical from one version to another removes the other from the index;
  where it seems to work, the search engine is ignoring it.
- A self-referencing canonical on an annotated page is correct.

## Untranslated pages

A page with no equivalent in another version carries a self-referencing
set or none. Never point it at the other version's home page or at any
non-equivalent page: the target cannot return-link, so the pair breaks and
the signal is wrong. Many CMS plugins do exactly this by default — check
the plugin's behaviour on a page known to be untranslated.

## Scope

Annotate every equivalent page across the whole site. A set limited to a
few chosen pages is incomplete by design.

## Mixed signals

Where canonical, noindex, redirect and hreflang disagree, do not predict
which one the search engine follows: align the signals, and advise that.

## Delivery

- **One channel per URL, never two.** Head link elements are the default:
  read with the page. XML sitemaps are read less often than pages and
  their errors lag — a fallback for very large estates (annotations count
  toward a sitemap's file size, not its URL limit); one sitemap per
  version, linked from an index, keeps errors readable. The HTTP `Link`
  header is the only channel that can annotate a redirecting root and
  non-HTML files.
- **Location or language redirects:** only the content-less root
  redirects, with a 302, to a version, and it carries x-default. Never
  redirect between versions: a crawler fetching from one country with one
  browser language never reaches the others. With head annotations the
  redirecting root cannot return-link; that is acceptable, or the root
  takes its set by HTTP header.
- **Script injection** (a tag manager or a client-side framework) is a
  last resort: the rendered set is the one used, it is picked up only as
  often as the page is rendered, and raw-HTML tools report it missing.
- **Fixing a broken set:** replace it in one go, not market by market.
  Processing follows crawl frequency; no step speeds it up.
