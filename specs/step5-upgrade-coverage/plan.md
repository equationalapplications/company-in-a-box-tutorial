# Step 5 Upgrade Coverage — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> superpowers:subagent-driven-development (recommended) or
> superpowers:executing-plans. Steps use checkbox syntax.

**Goal:** step 5 (`site/first-integration.html`) teaches the upgrade
case: checksum-verified fresh download, the verified reload, and
doctor + positive-skill verification.

**Architecture:** hand-edited HTML within the checker's hard laws; all
commands verified live before the page ships.

**Tech Stack:** static HTML + `tools/check_site.py` (stdlib).

**Spec:** `specs/step5-upgrade-coverage/spec.md` (Status: Reviewed).

## Global Constraints

- At most 5 total top-level `<li>` across all `<ol>` on the page
  (currently 3; this change adds 1 → 4). Nested lists don't count.
- Exactly one topic per page; `data-topic` unchanged; existing SVG
  figure stays (its `0.7.2` text refreshes to `0.13.0`).
- Footer byte-identical; no new `<script>`.
- Redaction law: no real home-directory paths; use `~`.
- Reload wording (owner-ruled, identical to CTI #136):
  `hermes plugins disable curated-thoughts && hermes plugins enable curated-thoughts`
  (the enable step reloads the running gateway), gateway restart as the
  named fallback.
- `0.13.0` is the concrete, live-verified example; date-stamped
  "examples current as of December 2026".

---

### Task 1: Ground-truth verification pass (record outputs first)

- [ ] Step 1: scratch dir; download real assets:
      `gh release download hermes-v0.13.0 -R equationalapplications/curated-thoughts-integrations -D /tmp/cibt-gt`
      then verify the portable checksum line on the good tarball:
      `cd /tmp/cibt-gt && grep " hermes-0.13.0.tar.gz" SHA256SUMS | sha256sum -c -`
      → expect `hermes-0.13.0.tar.gz: OK`. Corrupt a copy
      (`cp hermes-0.13.0.tar.gz bad.tar.gz; printf 'x' >> bad.tar.gz`)
      and a matching SHA256SUMS line → expect FAILED. Check the
      `shasum` form's flags against `shasum --help` (macOS tool; label
      as verified-against-documentation on the page).
- [ ] Step 2: verify failure shape
      `hermes -s bogus-nonexistent-skill -z "hi"` → `Error: unknown_skill`
      (already observed 2026-12-06 — re-run and record).
- [ ] Step 3: verify success shape (one real launch):
      `hermes -s curated-thoughts:curated-thoughts-usage -z "Reply with the names of your curated-thoughts skills."`
      → session starts, skill listed/loaded. Record exit code and
      output shape. (This exercises the live registry; harmless.)
- [ ] Step 4: doctor command as installed:
      `python3 ~/.hermes/plugins/curated-thoughts/scripts/ct_doctor.py check`
      → record tally line shape.
- [ ] Step 5: write all receipts into `specs/step5-upgrade-coverage/ledger.md`
      (create; one verified-command block each).

### Task 2: Page edit

**Files:** `site/first-integration.html` (only).

- [ ] Step 1: Step 1 (download): refresh `0.7.2` → `0.13.0` in prose,
      `tar` command, folder name, SVG figure text; add "examples
      current as of December 2026 — use your downloaded version".
- [ ] Step 2: add checksum block inside step 1 (nested `<ul>`, two
      `<li>`): download `SHA256SUMS` from the same release; then
      `<pre><code>grep " hermes-0.13.0.tar.gz" SHA256SUMS | sha256sum -c -</code></pre>`
      expecting `...tar.gz: OK`; plus the macOS line
      `<code>... | shasum -a 256 -c -</code>`; one sentence: a FAILED
      line means the download is bad — delete and re-download.
- [ ] Step 3: Step 2 (installer): replace "safe to run again any time"
      with the honest upgrade text per spec (safe to re-run; refreshes
      in place; from 0.14.0 it prints a reload reminder at the end; a
      0.13.0-era installer does not — use the Upgrading step's command).
- [ ] Step 4: add new top-level step 3 "Upgrading later" (the list
      becomes 4 top-level `<li>`): nested walk-through per spec — fresh
      checksum-verified download → re-run installer → reload command
      line → verify: doctor `0 FAIL`, then the positive
      `hermes -s curated-thoughts:curated-thoughts-usage -z "Reply with the names of your curated-thoughts skills."`
      with its failure shape noted; link onward to the existing
      check-it-works page as the follow-on. Old step 3 becomes step 4
      by list position — check any prose that says "step 3" and fix.
- [ ] Step 5: run `python3 tools/test_check_site.py` (unit) and
      `python3 tools/check_site.py` (full, networked) — both PASS.

### Task 3: Ready flip + merge gates

- [ ] Step 1: commit — `docs: step 5 upgrade coverage (checksum, reload
      walkthrough, 0.13.0 refresh)`; push.
- [ ] Step 2: run the review ladder (doc-only: T1.5 review suffices;
      escalate only if a reviewer finds a factual risk); flip PR #4
      READY with receipts in the PR body.
- [ ] Step 3: after owner merge go: merge, watch `pages.yml` go green,
      verify the live site shows the new step (curl the published page
      for `sha256sum -c`), and post the #135 completion comment with
      PR + site links.

## Rollback

Revert commit; Pages redeploys the prior page on next main push.
