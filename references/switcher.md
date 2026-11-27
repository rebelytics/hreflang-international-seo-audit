# Reading the switcher — hreflang-international-seo-audit reference

Load triggers: before working out how the switcher builds its target URLs or designing any test of that rule; before writing a selector for the switcher's entries or reporting an entry as present or missing

Reference file for the `hreflang-international-seo-audit` skill (CC BY 4.0 — Eoghan Henn
and contributors). The section below is moved verbatim from the skill core with its
heading and phase number unchanged; the core `SKILL.md` (mental model, reporting rules,
anti-patterns, pre-flight checklist and the phase map) applies alongside this file.

## Contents

- Phase 1 — Derive the switcher's URL-generation rule from a discriminating instance
- Phase 3 — Read the switcher: selector discipline

## Phase 1 — Derive the switcher's URL-generation rule from a discriminating instance

Before designing any test, work out HOW the switcher builds its target
URLs. Candidate rules typically include: *path-preserving* (append the
current path to each sibling host, no server knowledge) and *slug-aware*
(look up the market's localised equivalent server-side, possibly with a
fallback to the domain root for pages with no equivalent or no indexable
equivalent).

**Pick a sample page where the candidate rules disagree.** On a homepage
or a shared static path, "append the path" and "look up the equivalent"
produce byte-identical output — a sample of such pages cannot distinguish
the hypotheses, and two agreeing observations of that kind are one
observation twice. The discriminating instance on a localised estate is a
page whose path differs by market: a product or article with a translated
slug. State the discriminating instance in the write-up, so a reader can
see the rule was tested rather than guessed.

**If the rule consults server-side state, do not build a constructed
test.** A pre-computed URL list only verifies rules the auditor can apply
themselves. For slug-aware switchers, read the component's actual output
from the pages — via the crawler's custom extraction or a DOM read — and
test *those* URLs.

## Phase 3 — Read the switcher: selector discipline

Two binding rules for extracting the switcher from the DOM:

1. **Key the selector on semantic or behavioural attributes** —
   `a[rel~="alternate"][hreflang]`, `role`, ARIA attributes, or the
   component's own container — **never on presentation** (flag-icon class,
   image path, colour, list position). Presentation is where per-item
   exceptions live, and in an investigation the item under investigation
   is disproportionately likely to be the structurally exceptional one: a
   new international entry is exactly the member with no national flag, no
   place in the alphabetical run, no regional code. A selector built from
   the shared presentation of the established members is selectively blind
   to the subject. (The failure shape: a flag-image selector returns every
   switcher entry but one, stable across pages and domains, and the missing
   one is the newly launched domain the check exists to find — it renders a
   globe icon instead of a flag.)
2. **Validate the selector against an independent count** before trusting
   its output: the `<head>` annotation set, a published market list, or
   the raw markup of one page read directly. A selector returning n−1
   well-formed rows looks exactly like one returning n; a nearly complete
   result suppresses the suspicion an empty one would raise, and re-running
   it on more pages of the same template corroborates nothing. Expect
   legitimate duplicates (desktop and mobile copies of the component) and
   de-duplicate by market, not by anchor.
