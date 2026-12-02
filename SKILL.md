---
name: hreflang-international-seo-audit
description: "End-to-end audit of hreflang annotations and country/language switchers across multi-domain or multi-locale estates, and content or traffic analysis across many market or language versions. Load this skill when the user mentions an hreflang audit, hreflang reciprocity or return-link checks, country switcher or language switcher verification, checking whether a new market or domain was added to the switcher, pre-launch international SEO checks, cross-domain rel=alternate coverage, or multi-domain crawl setup. Also trigger on \"is the new domain in the switcher\", switcher-vs-hreflang mismatches or localised slug verification across markets. Also load for hreflang implementation advice: which pages get hreflang, choosing x-default, untranslated pages, canonical plus hreflang, en-GB vs en values, the delivery channel, geo redirects, and whether Google respects the set."
license: CC-BY-4.0
metadata:
  author: Eoghan Henn and contributors
  source: https://github.com/rebelytics/hreflang-international-seo-audit
  version: "1.1.1"
  core_max_lines: "182"
---

# Hreflang & International Switcher Audit

Methodology for auditing the two channels through which a multi-market
website declares its international structure — hreflang annotations and the
user-facing country/language switcher — and for catching the failure modes
that pass casual checks: a rule derived from non-discriminating samples, a
selector that silently drops the one entry under investigation, and an
export column that is empty for the values being filtered on. Distilled
from real multi-domain audit engagements (estates of dozens of domains).

The shared verification rules this skill applies (expected alternate URL,
defect shape and scope, the deployment gate) are owned by the published
open-source companion redirect-verification
(https://github.com/rebelytics/redirect-verification); the pointers below
name its § Shared verification rules.

**Licence:** This skill is released under CC BY 4.0 — share and adapt for
any purpose with credit.

---

## When to use

- Pre-launch verification that a new market/domain is wired into the estate
  (switcher entries, hreflang sets, sitemaps) on both sides of the link.
- Ongoing audits of hreflang correctness: reciprocity, self-reference,
  x-default, canonical alignment, code validity.
- Any "is X in the switcher on Y?" question — which is never as trivial as
  it sounds (see Phase 3's exceptional-member trap).

## Mental model

An international estate declares its structure through two independent
emitters that are supposed to agree:

1. **The head annotations** — `<link rel="alternate" hreflang="…">`
   elements (or the XML-sitemap equivalent).
2. **The switcher component** — user-facing navigation anchors, often also
   carrying `rel="alternate"` + `hreflang` attributes.

Audit them as two populations and compare. A destination present in one
and absent from the other is itself a finding, and the comparison is also
the cheapest validation of each measurement: two independently derived
counts that agree are worth more than one count repeated on more pages.

---

## Phases — load the reference before each

The five phases run in order; each one's method lives in a reference file,
moved there with its phase number unchanged so the cross-references in this
file and in the references resolve. **Load the file named before starting
its phase** — the one-line rule beside each pointer binds even before the
load, but the method, the observed failure cases and the tool mechanics are
only in the file (each file's line ceiling: `references/ceilings.txt`).

| Phase | Reference — load when | Binding rule |
|---|---|---|
| 1 — Derive the switcher's URL-generation rule | `references/switcher.md` — before working out how the switcher builds its URLs or designing any test of that rule | Derive the rule from a sample page where the candidate rules disagree, and name it; for a rule that consults server-side state, test the switcher's actual output, never a constructed URL list. |
| 2 — Enumerate the estate and set up the crawl | `references/crawl-setup-and-exports.md` — before enumerating the estate, configuring a multi-host crawl, or handing over a host list | Write the per-market expected alternate before crawling, and the expected hreflang set per `references/annotation-design.md` (load it first); state which tool field any paste-ready host list is formatted for. |
| 3 — Read the switcher: selector discipline | `references/switcher.md` — before writing a switcher selector or reporting an entry as present or missing | Key selectors on semantic attributes, never presentation, and validate every selector against an independent count. |
| 4 — Classify link emitters in crawl exports | `references/crawl-setup-and-exports.md` — before filtering or classifying a link export | Separate emitters by link position and path, and check any column's distribution on a known-positive population before filtering on it. |
| 5 — Validate the hreflang layer | `references/hreflang-validation.md` — before validating the annotation sets | Validate per market pair over parsed annotation sets; test any metric-inferred coverage surplus for redirects into the cluster before calling it a gap; check each set is readable (one channel, head intact, rendered) and respected (search-side evidence). |

Content or traffic analysis across many market or language versions —
presence claims, "All URLs" and segment-scoped exports, the
traffic-aggregation basis, content triage by function, cross-tool count
validation, per-locale URL normalisation — is not a phase. **Load
`references/multi-market-analysis.md` when analysing content or traffic
across many market versions, running a keep / rework / remove triage,
validating counts across two tools, or normalising URLs in bulk.**

Advice on what an hreflang set should be — values, x-default, which pages
carry it, untranslated pages, canonical alignment, delivery channel, root
redirects — is not a phase either. **Load `references/annotation-design.md`
before advising on any of it**, so the advice and the audit share one spec.

## Reporting

- Report per market pair and per template, not as a single aggregate — an
  estate-wide percentage buries the one new market that is 100% broken.
- Every count comes from parsed nodes, never substring occurrences.
- When verifying a fix or a launch requirement, run the deployment gate.
  Shared rule — see `redirect-verification/SKILL.md` § Shared
  verification rules (deployment gate). The instance here: a switcher
  entry or hreflang annotation observed live does not establish that the
  reported deployment or launch happened — it may have been there all
  along, or be emitted by something unrelated — and a crawl that started
  before the deployment cannot verify it.
- Name the discriminating instances used in Phase 1 and the independent
  count used in Phase 3, so the reader can see the checks were falsifiable.

## Anti-patterns

- Deriving the switcher's rule from the homepage or shared static paths —
  every hypothesis passes there; confirming evidence from
  non-discriminating cases raises confidence without raising accuracy.
- Selecting switcher entries by flag icon, image path, or any presentation
  detail.
- Trusting a stable, well-formed, nearly complete result without an
  independent count — silent incompleteness is more dangerous than
  emptiness.
- Filtering a link export on `Rel` (or any column) without first checking
  the column is populated for a known-positive row.
- Handing the user a paste-ready host list without stating which tool
  field it is formatted for.
- Reporting "missing from the switcher" from a selector result alone,
  without reading one page's raw markup.
- Naming a locale-code finding by its shape ("uses country codes
  instead of language codes") from the failing domains alone, without
  checking the domains with the same differing pair that work (shared
  rule — defect shape and scope).
- Writing the expected alternate for a domain as the path the switcher
  currently links, or as the spelling a consistent rule would produce
  (shared rule — expected alternate URL).
- Reporting an id-level metric surplus over the hreflang cluster as
  unlinked alternates without first testing the surplus URLs for
  redirects into the cluster.
- Reporting a missing x-default as a defect, or advising x-default in
  place of a version's own value.
- Annotating a non-canonical URL, pointing at one, or accepting a
  canonical that crosses versions.
- Pointing an untranslated page's set at another version's home page.
- Reporting "no return tags" as a markup defect before checking the
  alternate's index status and canonical.

## Pre-flight checklist — run before delivering any finding

1. Was the URL-generation rule derived from an instance where the
   candidate rules disagree? Name the instance.
2. Is every selector keyed on semantic attributes, and validated against
   an independent count of the population?
3. Was every export column filtered on checked against a known-positive
   row first?
4. Do the switcher population and the hreflang population agree — and if
   not, is the divergence reported as a finding rather than reconciled
   silently?
5. Are all counts from parsed nodes? For any deployment being verified,
   was the deployment gate passed (shared rule —
   `redirect-verification/SKILL.md` § Shared verification rules) — is
   **whether** it shipped at all resolved or stated as unresolved in the
   opening line, with no causal reading of the live switcher or hreflang
   state, and is the evidence dated against a deployment date sourced
   from evidence rather than a completion comment?
6. Does the report name what was checked per market pair, so absence of a
   finding is distinguishable from absence of a check?
7. For any locale-code finding, was every domain with a differing
   language/country pair checked — not only the broken ones — and is
   the finding named by its scope (which domains) with any working
   counterexample reported alongside the failures (shared rule —
   `redirect-verification/SKILL.md` § Shared verification rules)?
8. Was the expected alternate per market written down before crawling,
   per the shared expected-alternate-URL rule — not copied from what the
   switcher links, and not regularised for consistency?
9. For any coverage gap inferred from an id-level metric surplus, was
   every surplus URL tested for a redirect into the hreflang cluster
   before being reported as an unlinked alternate?
10. Was `references/annotation-design.md` loaded before any expected set
    or advice was written, and does every pair carry its readable and
    respected result — or say it was not checked?

## Feedback on this skill

If the user has methodology feedback, offer to draft a report for
https://github.com/rebelytics/hreflang-international-seo-audit; before
drafting, search that repository's open and closed issues and pull requests
for the same problem, and read its CONTRIBUTING file for how the maintainer
takes reports. If the problem is the agent not following the skill's rules,
acknowledge and correct it instead.

Hreflang & International Switcher Audit: Eoghan Henn and contributors | CC BY 4.0
