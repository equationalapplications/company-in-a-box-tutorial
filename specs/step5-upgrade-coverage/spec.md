# Step 5 upgrade coverage: Upgrading walkthrough, checksum step, example refresh

**Date:** 2026-12-06
**Status:** Reviewed — owner approved the design (Discord msgs
1579187077235343474 + 1579187133334290583 + 1579187141270044874,
2026-12-06), including keeping `0.13.0` as the concrete verified asset,
the 0.14.0+ note on the installer's printed reminder, and the macOS
checksum variant. Implementation authorized.
**Branch:** docs/step5-upgrade-coverage
**Issue:** curated-thoughts-integrations#135 (tutorial side of the same
upgrade path as CTI #134; the doctor + installer half ships in that repo)

**Ground-truth law:** this page teaches only commands verified live on
2026-12-06 against the real release assets and the installed Hermes CLI.
The verification pass re-runs every command shape before the ready flip.

## Problem

CTI #135 found three gaps in step 5 (`site/first-integration.html`,
verified in this worktree at `58aee1b`):

1. **No upgrade coverage.** The page says the installer is "safe to run
   again any time" but never teaches what an upgrade must verify. Two
   things genuinely differ on an upgraded machine: files the new
   release no longer ships survive the merge-copy (CTI #134), and the
   running gateway serves the pre-upgrade skill registry until an
   explicit reload (hermes-agent #165078) — a plain new session never
   activates the upgrade even though disk and doctor look green.
2. **No checksum step.** The page teaches downloading the release
   tarball but never verifying it. The release publishes a `SHA256SUMS`
   asset (verified live on release `hermes-v0.13.0`: assets are
   `hermes-0.13.0.tar.gz` + `SHA256SUMS`).
3. **Stale example.** The walkthrough and its SVG figure still show
   `0.7.2` throughout.

## Design

All changes stay inside `site/first-integration.html` and the checker's
hard laws (at most 5 top-level `<li>` across all `<ol>`; the page
currently has 3 — this design adds one, leaving 4). One topic per page;
`data-topic` and the SVG figure stay. Footer and analytics untouched.

### Step 1 — download, now with checksum verification

- Refresh the example version `0.7.2` → `0.13.0` in the prose, the
  `tar` command, and the SVG figure text, and keep the existing
  "0.13.0 is an example — use your downloaded version" framing. Add a
  date note ("examples current as of December 2026") so future drift is
  visible.
- Extend this step with the checksum verify, taught as its own nested
  block inside step 1 (keeps the top-level count at 4): download
  `SHA256SUMS` from the same release, then verify the tarball with one
  portable line that works on Linux and macOS,
  `grep " hermes-0.13.0.tar.gz" SHA256SUMS | sha256sum -c -`
  (macOS ships `shasum`; its variant
  `grep " hermes-0.13.0.tar.gz" SHA256SUMS | shasum -a 256 -c -` is
  printed alongside — the tutorial's audience includes macOS readers
  per the setup page). Piping the one matching line through `check`
  avoids both tools' different handling of not-yet-downloaded files.
  The GNU `sha256sum` form is verified against the real
  `hermes-v0.13.0` assets before ship; the `shasum` form is verified
  against its documented flags and labeled as such.

### Step 2 — installer, honest about upgrades

Keep the step, but replace the bare "safe to run again any time"
promise with: safe to re-run; on an upgrade it refreshes files in place
— and from release `0.14.0` onward it prints a reload step at the end;
follow it before trusting the upgrade. (A `0.13.0`-era installer does
not print the reminder — readers on `0.13.0` should jump straight to
the Upgrading step, which teaches the reload command itself. The
printed reminder ships in the CTI #134 PR, not here; this page teaches
the command either way, so the page does not depend on having the
newest installer.)

### New step 3 — "Upgrading later"

One top-level step with a nested walk-through, placed after the config
step (renumbered to step 4 by position in the list):

1. Some later release fixes bugs or adds skills. Re-download the newest
   `hermes-v…` release the same way (checksum included), unpack, and
   re-run the installer — it refreshes the copy in place.
2. Make the upgrade live — copied files do nothing until the running
   Hermes reloads them:
   `hermes plugins disable curated-thoughts && hermes plugins enable curated-thoughts`
   (the enable step reloads the gateway), or restart the gateway with
   `hermes gateway restart`.
3. Verify: run
   `python3 ~/.hermes/plugins/curated-thoughts/scripts/ct_doctor.py check`
   and expect `0 FAIL`; then prove a skill actually resolves in a fresh
   session:
   `hermes -s curated-thoughts:curated-thoughts-usage -z "Reply with ONLY the names of your curated-thoughts skills, comma-separated."`
   (the prompt verified live per the ledger; an earlier draft of this
   spec showed a shorter prompt — the ledger's verified line rules).
   A wrong or stale registry fails this loudly (`Error: unknown_skill`
   is the verified failure shape for a name the live session cannot
   resolve).

The wording avoids the nonexistent `hermes plugins activate` command
that CTI #134's scope comment cites; the correction is ruled in the
owner ruling recorded on CTI #136 + #134 (issuecomment-7461643438); one wording rules both repos' surfaces).

### Cross-links

Step 6 (`check-it-works.html`) already verifies memory end to end; the
new step links to it as the "check after upgrading" follow-on, matching
the existing routing pattern for skip-ahead readers.

## Test plan

- `python3 tools/test_check_site.py` (unit) passes.
- `python3 tools/check_site.py` (full, networked) passes: top-level
  `<li>` count ≤ 5, `data-topic` unchanged, redaction grep clean,
  footer byte-identical, no new `<script>`.
- Command ground truth (all before ready flip, recorded with output):
  `grep " hermes-0.13.0.tar.gz" SHA256SUMS | sha256sum -c -` against
  the real `hermes-v0.13.0` assets in a scratch dir (both the good
  tarball and a corrupted copy — the corrupted copy must fail); the
  `shasum -a 256` variant checked against its documented flags;
  `hermes plugins disable/enable` surface check (`--help` level — the
  reload path itself is not exercised on the live shared gateway
  without an owner go); doctor command as installed today;
  `hermes -s curated-thoughts:curated-thoughts-usage -z …` one real
  launch resolving the skill, plus the bogus-name failure shape.
- Pages deploy: merge to `main` triggers `pages.yml`; verify the live
  site shows the new content after the workflow run goes green.

## Alignment with INTENT.md

- Accuracy over plausibility: every command on the page is verified;
  the version example is refreshed and date-stamped so drift is visible.
- The page must work for a reader who skipped earlier manual steps: the
  Upgrading step restates the download from scratch, not "re-run what
  you did before".

## Rejected alternatives

1. **A separate step 5b page.** The checker's one-topic-per-page law
   and the page map make a new page a bigger structural change than the
   issue needs; the nested-walkthrough shape fits the existing page.
2. **Teaching `hermes plugins activate curated-thoughts`.** The command
   does not exist in any installed or documented Hermes surface
   (verified 2026-12-06). Rejected; see the companion CTI spec's
   Ground truth section.
3. **Teaching only the gateway restart as the reload.** Deterministic
   but heavier than the disable→enable cycle; the restart stays in as
   the named fallback instead.
4. **Marking the version example with a "latest" placeholder.** The
   page's audience copies commands verbatim; a concrete, dated example
   with an explicit "use your downloaded version" note teaches better
   than a placeholder that hides drift.
