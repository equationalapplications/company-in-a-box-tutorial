# Spec — License footer correction: LLM Wiki Memory is the MIT layer; SynapseTree is hosted

Status: footer sentence approved by Kurt 2026-12-07 (Discord thread
1549485073689092267, Gate B); the links.html bullet below was added by the
review ladder (rung-2 MINOR fold) and is pending owner sign-off;
reviewer-verified link/license receipts in the PR body
Date: 2026-12-07

## Problem

The footer on all 15 shipped pages said: "Curated Thoughts, Curated Thoughts
Integrations, and SynapseTree are also MIT-licensed open source." SynapseTree
(synapsetree.dev) is EA's hosted commercial SaaS — the MIT-licensed
open-source layer underneath it is **LLM Wiki Memory** (the
`@equationalapplications/*` npm packages in `expo-llm-wiki`). Naming
SynapseTree itself as MIT-licensed open source could confuse buyers or create
IP ambiguity.

## Change (owner-approved wording, verbatim)

> This tutorial is free and open source under the MIT license. Curated
> Thoughts, Curated Thoughts Integrations, and LLM Wiki Memory are also
> MIT-licensed open source; SynapseTree is our hosted memory service built on
> LLM Wiki Memory.

Owner approval (Gate B) covered the original wording "built on top of them";
the rung-2 MAJOR narrowed it to "built on LLM Wiki Memory" (see below).

The links.html bullet added at rung 2, in the "When the company grows"
section before the SynapseTree entry:

> LLM Wiki Memory — the open-source memory engine behind SynapseTree; MIT licensed

- LLM Wiki Memory links to `https://github.com/equationalapplications/expo-llm-wiki`
  (verified: HTTP 200, `package.json` license MIT).
- SynapseTree links to `https://synapsetree.dev`.
- Plain anchors only; the site stays zero-`<script>` static HTML/CSS/SVG
  (INTENT.md rule 6).
- Applied to the identical footer sentence on all 15 pages.
- **Unchanged on purpose:** body mentions of SynapseTree (`team-memory.html`
  title/body/SVG, `the-pattern.html` pointer, `links.html` hosted-option
  description) are vendor-description pointers under the site spec's
  established rules and stay as written.

## Rung-2 adjudicated narrowing (2026-12-07)

Tier-1.5 rung 2 (sonnet review-depth xhigh) returned a MAJOR: "built on top
of them" grammatically claims a dependency on all three named projects while
the evidence names only LLM Wiki Memory. Wording narrowed to "built on LLM
Wiki Memory" - same clarification intent, referent now exact.

## Rung-3 folds (2026-12-07)

- Dropped "runs on your own machine" from the links.html bullet: the
  expo-llm-wiki packages are MIT libraries an app embeds, not a standalone
  local runtime; the runtime claim had no receipt (INTENT rule 4).
- Spec now covers the links.html bullet itself: rung 2 requested the
  directory entry, and this section records it as an approved part of the
  change rather than an out-of-scope addition.

## Alignment with INTENT.md

- **Rule 4 (accuracy over plausibility):** the "built on top of them" claim is
  EA's own published position — `equationalapplications.com/llms.txt` says
  SynapseTree is "Built on the open-source LLM Wiki Memory engine", and
  `/products/memory/` describes the same relationship. The tutorial is
  correcting a licensing mislabel, not asserting a new dependency.
- **Rule 7 (attribution and openness):** the footer now attributes the MIT
  layer to its actual open-source project and links its repo, exactly the
  openness the rule asks for.
- Central ruling untouched: one sentence changes in an existing footer
  paragraph; no layout, page structure, or step content is affected.

## Gates

`python tools/check_site.py --check-external` (15 pages, 0 warnings) and
`python tools/test_check_site.py` (24/24) must pass before merge; the
deploy-boundary workflow re-asserts the Pages boundary after deploy.
