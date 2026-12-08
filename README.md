# trugs-site

The public website for the TRUGS specification: static pages and an Atom feed, no script, build step or dependency.

- `index.html` — specification, four types, released tooling and public repositories.
- [news/](news/) — news from TRUGS LLC.
- [First post](news/what-is-trugs/) — what TRUGS is and how to try its language tools and runner.
- [Atom feed](news/feed.xml) — the news feed.
- [onboard/](onboard/) — the onboarding kit’s install and check sequence.
- [overview/](overview/) — a plain-language overview with four worked drawings.
- [Overview PDF](overview/trugs-overview.pdf) — the overview for reading offline.
- `overview/graphs/` — the four drawings’ source graphs.
- [LICENSE](LICENSE) and [NOTICE](NOTICE) — the site’s Apache licence and notice.
- `CNAME` — the domain declaration for trugs.ai.

## Scope

This software does not include self-modifying TRUGS: graphs that change their
own structure while they run.

## Neutrality

This page describes the standard, not any one implementation of it. TRUGS LLC stewards CORE and the language and holds the specification neutral of any implementer, so the page carries no vendor pitch and links no commercial product. Keep it that way — the neutrality is the reason the standard is adoptable.

## Companies

One owner holds both TRUGS LLC and Arek Starr LLC. Arek Starr LLC is the only company building TRUGS. TRUGS LLC’s open material needs no Arek Starr LLC product.

## Sources and facts

Content pins: TRUGS `37bb78c7`; TRUGS-AGENT `1a17fb1f`; TRUGS-TOOLS `a0a4218f`; TRUGS-STORE `696d01fc`; TRUGS-WEB `aee2164e`; TRUGS-ACCOUNTING-CALCULATOR `b806f115`; TRUGS-VIEWER `c27e39fe`; TRUGS-RUNNER `2732640418e2989bcf20fc45388590a80155040e`. Starting site: `d2de19cb29ccfecdaeceaf281053575961414493`.
The pages follow released tools, including the live [TRUGS-VIEWER](https://trugs-llc.github.io/TRUGS-VIEWER/). The pinned specification README’s describe version and viewer status predate those releases. Calculator behavior comes from [its README](https://github.com/TRUGS-LLC/TRUGS-ACCOUNTING-CALCULATOR/blob/b806f115/README.md); viewer behavior from [its README](https://github.com/TRUGS-LLC/TRUGS-VIEWER/blob/c27e39fe/README.md). Onboarding commands and expected outputs are copied from [the kit README](https://github.com/TRUGS-LLC/TRUGS-AGENT/blob/1a17fb1f/README.md).

One row per numeric or package fact on the pages; numbered rule labels identify the rules in the structural-rule source. Example literals are sample instructions, not service promises. Future changes should re-check every row.

| Fact on the pages | Source file or release |
|---|---|
| Specification 2.0.0 | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/pyproject.toml) |
| Apache-2.0 / Apache License 2.0 | [Source](LICENSE) |
| Three graph components | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/README.md) |
| Four types | [Source](https://github.com/TRUGS-LLC/TRUGS-AGENT/blob/1a17fb1f/README.md) |
| 233 executable words | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_LANGUAGE/SPEC_vocabulary.md) |
| 9 parts of speech | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_LANGUAGE/SPEC_vocabulary.md) |
| 21 SI prefixes | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_LANGUAGE/SPEC_vocabulary.md) |
| 30 parsed examples | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_LANGUAGE/SPEC_examples.md) |
| 7 CORE boundaries | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/CORE.md) |
| 10 primitive classes | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/CORE.md) |
| Approximately 140 primitives | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/CORE.md) |
| 16 validation rules | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/CORE.md) |
| 9 structural rules | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| 7 compositional rules | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/CORE.md) |
| Example RETRY limit 3 (illustrative, not a tool default) | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/README.md) |
| Example WITHIN 60s (illustrative) | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/README.md) |
| trugs-tools package | [Source](https://github.com/TRUGS-LLC/TRUGS-TOOLS/blob/a0a4218f/pyproject.toml) |
| trugs-tools 2.4.0 | [Source](https://pypi.org/project/trugs-tools/2.4.0/) |
| trugs-store package | [Source](https://github.com/TRUGS-LLC/TRUGS-STORE/blob/696d01fc/trugs-store/pyproject.toml) |
| trugs-store 2.2.0 | [Source](https://pypi.org/project/trugs-store/2.2.0/) |
| trugs-web package | [Source](https://github.com/TRUGS-LLC/TRUGS-WEB/blob/aee2164e/pyproject.toml) |
| trugs-web 2.1.0 | [Source](https://pypi.org/project/trugs-web/2.1.0/) |
| trugs-agent package | [Source](https://github.com/TRUGS-LLC/TRUGS-AGENT/blob/1a17fb1f/installer/pyproject.toml) |
| trugs-agent 2.0.0 | [Source](https://pypi.org/project/trugs-agent/2.0.0/) |
| trugs-runner package | [Source](https://github.com/TRUGS-LLC/TRUGS-RUNNER/blob/2732640418e2989bcf20fc45388590a80155040e/pyproject.toml) |
| trugs-runner 0.1.2 | [Source](https://pypi.org/project/trugs-runner/0.1.2/) |
| Python 3.11 minimum for tools and describe | [Source](https://github.com/TRUGS-LLC/TRUGS-TOOLS/blob/a0a4218f/pyproject.toml) |
| Onboarding install constraint >=2.4.0,<3 | [Source](https://github.com/TRUGS-LLC/TRUGS-AGENT/blob/1a17fb1f/README.md) |
| Onboarding command success status 0 | [Source](https://github.com/TRUGS-LLC/TRUGS-AGENT/blob/1a17fb1f/README.md) |
| trug help success status 0 | [Source](https://github.com/TRUGS-LLC/TRUGS-TOOLS/blob/a0a4218f/src/trugs_tools/lang_cli.py) |
| Copyright 2026 | [Source](NOTICE) |
| Structural rule 1: Node ID uniqueness | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| Structural rule 2: Edge ID validity | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| Structural rule 3: Hierarchy consistency | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| Structural rule 4: Metric level ordering | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| Structural rule 5: Dimension declaration | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| Structural rule 6: Required fields present | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| Structural rule 7: Field type correctness | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| Structural rule 8: Extension declaration | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| Structural rule 9: Metric level format | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/TRUGS_PROTOCOL/SPEC_validation.md) |
| Published DOI 10.5281/zenodo.19379454 | [Source](https://github.com/TRUGS-LLC/TRUGS/blob/37bb78c7/README.md) |
| Six parts in the overview | The six entries under [Which part should I use?](overview/index.html#parts) |
| TRUGS-VIEWER in three dimensions | [Source](https://github.com/TRUGS-LLC/TRUGS-VIEWER/blob/c27e39fe/README.md) |
| News and first-post date 2026-11-28 | Editorial date in [news](news/) and [post](news/what-is-trugs/) |
| Feed updated 2026-11-28T00:00:00Z | Editorial timestamp in [feed](news/feed.xml) |
| Post: three graph parts | [Specification README](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/README.md) |
| Post: four types | [Specification README](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/README.md) |
| Post: sixteen validation rules | [CORE](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/TRUGS_PROTOCOL/CORE.md) |
| Post: nine structural rules | [CORE](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/TRUGS_PROTOCOL/CORE.md) |
| Post: seven compositional rules, applied when the graph declares the current ruleset | [CORE](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/TRUGS_PROTOCOL/CORE.md) |
| Post: TRL has 233 words | [Specification README](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/README.md#trugs-language) |
| Post: sample RETRY limit 3 | [Source sentence](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/README.md#trugs-language) |
| Post: sample WITHIN 60s | [Source sentence](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/README.md#trugs-language) |
| Post: sample compiles to 8 nodes | Source sentence above, reproduced with [trugs-tools 2.4.0](https://pypi.org/project/trugs-tools/2.4.0/) |
| Post: sample compiles to 11 edges | Source sentence above, reproduced with [trugs-tools 2.4.0](https://pypi.org/project/trugs-tools/2.4.0/) |
| Post: sample decompiles to the same four lines | Source sentence above, reproduced with [trugs-tools 2.4.0](https://pypi.org/project/trugs-tools/2.4.0/) |
| Post: seven example graphs checked | [Examples](https://github.com/TRUGS-LLC/TRUGS/tree/898666f465cfe3a264c07f5acc19ec5abb78407f/EXAMPLES), reproduced with [trugs-tools 2.4.0](https://pypi.org/project/trugs-tools/2.4.0/) |
| Post: example validation reports 0 errors | Same released-tools validation run as the examples row |
| Post: example and repository-graph validation each exit 0 | [Specification commands](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/README.md), reproduced with [trugs-tools 2.4.0](https://pypi.org/project/trugs-tools/2.4.0/) |
| Post: Python 3.11 minimum for language tools and runner | [trugs-tools](https://pypi.org/project/trugs-tools/2.4.0/) and [trugs-runner](https://pypi.org/project/trugs-runner/0.1.1/) package metadata |
| Post: install trugs-tools>=2.4.0,<3 | [trugs-tools 2.4.0](https://pypi.org/project/trugs-tools/2.4.0/) satisfies the constraint |
| Post: trugs-web package describes web sources or local folders | [TRUGS-WEB README](https://github.com/TRUGS-LLC/TRUGS-WEB/blob/main/README.md) and [release](https://pypi.org/project/trugs-web/2.1.0/) |
| Post: trugs-tools package compiles and decompiles TRL | [Specification README](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/README.md#instruct) and [release](https://pypi.org/project/trugs-tools/2.4.0/) |
| Post: trugs-runner 0.1.1 and its executable_trug help command | [Runner README](https://github.com/TRUGS-LLC/TRUGS-RUNNER/blob/ea69abfd21411c2e0ee7e329256a02ff07ef99c5/README.md#install) and [release](https://pypi.org/project/trugs-runner/0.1.1/) |
| Post: Apache License 2.0 | [Specification licence](https://github.com/TRUGS-LLC/TRUGS/blob/898666f465cfe3a264c07f5acc19ec5abb78407f/LICENSE) |


## Deploy

Publication is an owner action. `CNAME` declares trugs.ai; it does not by itself make the domain serve this tree.

1. Enable GitHub Pages on `main`, root (`/`).
2. Confirm the Pages address `https://trugs-llc.github.io/TRUGS-SITE/` serves the accepted tree.
3. Remove the placeholder at its current host.
4. Point the apex DNS records to the addresses listed by Pages in the repository settings.
5. Enforce HTTPS once the certificate issues.

Live-only checks: DNS returns those addresses; [the home page](https://trugs.ai/) and [the unslashed onboarding address](https://trugs.ai/onboard) return the tree’s bytes, with no "Coming Soon" text and no `X-Robots-Tag` header suppressing indexing. HTTP redirects to HTTPS. Link and phone checks pass on the live site. Domain verification and any `www` record remain owner settings for publication.

## Preview locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

Expected: a serving message naming port 8000; the server keeps running until stopped. The home page and `/onboard` load locally; the latter redirects to `/onboard/`.
