# Ground-truth ledger — step 5 upgrade coverage (PR #4)

Every command below was run live on 2026-12-06 (controller session,
machine kv-thinkpad-t420-ubuntu). Receipts in
`~/.hermes/cache/scratch/cibt-gt/` (scratch — volatile; values recorded
here are the durable copy).

## Release assets (release `hermes-v0.13.0`, verified live)

- `gh release download hermes-v0.13.0 -R
  equationalapplications/curated-thoughts-integrations` →
  `hermes-0.13.0.tar.gz` (233721 bytes) + `SHA256SUMS` (87 bytes).
- Good path: `grep " hermes-0.13.0.tar.gz" SHA256SUMS | sha256sum -c -`
  → `hermes-0.13.0.tar.gz: OK`, exit 0.
- Corrupt path (byte appended to a copy, checksum line renamed to
  match): same command → `corrupt.tar.gz: FAILED` +
  `WARNING: 1 computed checksum did NOT match`, exit 1.
- macOS tool form, verified on this machine (perl shasum,
  /usr/bin/shasum): `grep " hermes-0.13.0.tar.gz" SHA256SUMS |
  shasum -a 256 -c -` → OK, exit 0; corrupt copy → FAILED, exit 1.

## Skill-resolution checks (`hermes -s`)

- Failure shape: `hermes -s bogus-nonexistent-skill -z "reply with
  just: ok"` → `Error: unknown_skill` (2026-12-06 ~12:05 ET).
- Success shape: `hermes -s curated-thoughts:curated-thoughts-usage -z
  "Reply with ONLY the names of your curated-thoughts skills,
  comma-separated."` → exit 0; reply listed all five
  `curated-thoughts:*` skills (~12:45 ET).

## Doctor

- `python3 ~/.hermes/plugins/curated-thoughts/scripts/ct_doctor.py
  check` (installed 0.13.0) → tally `0 FAIL, 0 WARN, 10 PASS — exit 0`.
  The page teaches `0 FAIL` (not a check count), so adding the
  registry-liveness check in CTI #136 does not invalidate the page.

## Reload surfaces

- `hermes plugins disable/enable` exist as CLI verbs; the enable path
  calls `activate_plugin_now` which reloads the running gateway
  (`gateway_reloaded: true`), verified in hermes source 2026-12-06.
  The cycle itself is NOT exercised on the live shared gateway during
  this lane without an owner go (it is exercised in CTI #136's Task 6
  live verification, owner-sanctioned in spec review).
