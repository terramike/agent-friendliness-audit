# Changelog

## v0.2.2 — 2026-11-24

- SOL round-3 audit edits: the templates' Run/Verify instructions now
  use the conditional wording (verify the observed result against the
  request; verify the receipt's link only if the task produces one).
  All findings F1–F6 closed.

## v0.2.1 — 2026-11-24

- SOL round-2 targeted edits: classification by effect (a server
  autosave is a commit, whatever the UI calls it), redaction of all
  recorded evidence, task-specific gates, receipt/artifact
  requirements made conditional on the task producing one, README
  claims scoped to the S309 evidence.

## v0.2 — 2026-11-24

Revised after an audit by SOL (findings F1–F6):

- Action-level authorization for field tests
- Share-safety limits for URLs/page state
- Interruption & recovery checks
- Outcome-first scoring (0/1/2 = observed failure / partial /
  verified success, plus Unverified and N/A)
- Smallest-fix P0 with false-pass failure cases
- Case-study claims trimmed to the evidence
- Three paper cases added under `validation/`

## v0.1 — 2026-11-23

- First public version, from two live audits run the same day
  (SpectralBreak, JumbieArt): the five questions, the live drive test,
  scoring, the builder spec, and the post-build field test.
