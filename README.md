# hreflang-international-seo-audit

Open-source skill for the **end-to-end audit of hreflang annotations and country/language switchers across multi-domain or multi-locale estates, and content or traffic analysis across many market or language versions.** It audits the two channels through which a multi-market website declares its international structure — hreflang annotations and the user-facing switcher — and catches the failure modes that pass casual checks: a rule derived from non-discriminating samples, a selector that silently drops the one entry under investigation, and a metric read as a gap that is a redirect. Load it into any MCP-capable AI agent (Claude, Cursor, Codex, n8n, etc.).

Part of the [Open Skill Library](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/OPEN-SKILL-LIBRARY.md), the open-source agent skills maintained with Task Observer.

## When it triggers

When the user mentions an hreflang audit, hreflang reciprocity or return-link checks, country switcher or language switcher verification, checking whether a new market or domain was added to the switcher, pre-launch international SEO checks, cross-domain rel=alternate coverage, or multi-domain crawl setup for an international audit. Also on "is the new domain in the switcher", switcher-vs-hreflang mismatches, localised slug verification across markets, or x-default questions in a multi-domain context.

## What this repo contains

- `SKILL.md` — the five phases (derive the switcher's URL-generation rule, enumerate the estate and set up the crawl, read the switcher, classify link emitters, validate the hreflang layer) with the rule each phase holds even before its reference is loaded, the multi-market analysis pointer, reporting, and the pre-flight checklist.
- `references/switcher.md` — deriving the switcher's URL-generation rule from a sample where the candidate rules disagree, and selector discipline: semantic attributes, never presentation, validated against an independent count.
- `references/crawl-setup-and-exports.md` — enumerating the estate, the per-market expected alternate, multi-host crawl configuration, paste-ready host lists, and classifying link emitters in crawl exports.
- `references/hreflang-validation.md` — validating per market pair over parsed annotation sets, checking that each set is readable (one delivery channel, head order, raw vs rendered) and respected (per-market search evidence), and testing a metric-inferred coverage surplus for redirects into the cluster before calling it a gap.
- `references/annotation-design.md` — what the annotation set should be: the version map, language and region values, the ccTLD rule, when to use x-default, which URLs carry or receive annotations, untranslated pages, scope, and how each set is delivered.
- `references/multi-market-analysis.md` — content or traffic analysis across many market versions: presence claims, segment-scoped exports, the traffic-aggregation basis, content triage by function, cross-tool count validation, per-locale URL normalisation.
- `references/ceilings.txt` — line ceilings for the reference files, read by the skill validator.
- `LICENSE` — CC BY 4.0.

## Install

Install the whole skill directory — `SKILL.md` and `references/` must travel together — into your MCP-capable agent's skills directory, following the client-specific path, and restart the client.

## Contributing

Open an issue or a PR at [github.com/rebelytics/hreflang-international-seo-audit](https://github.com/rebelytics/hreflang-international-seo-audit).

## Credits

- Original author: [Eoghan Henn](https://www.rebelytics.com) / [LinkedIn](https://www.linkedin.com/in/eoghanhenn)

## License

CC BY 4.0 — the licence text is in [LICENSE](./LICENSE): the full legal code, unmodified, as Creative Commons publishes it; the [human-readable summary](https://creativecommons.org/licenses/by/4.0/) says what it allows. Use it, fork it, adapt it, monetise it. Keep the attribution.

Copyright (c) 2026 Eoghan Henn / rebelytics.com
