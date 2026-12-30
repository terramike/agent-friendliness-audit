# Case Studies

The method, as far as the evidence goes. Both audits were run live on
2026-11-23; claims here are scoped to what was observed and recorded.

## SpectralBreak — spec → build → verified runs

A browser-based art tool (ConsumerBreak, for the Spectral Art
Foundation). The audit verdict: **usable for the basics, not
agent-friendly.** No documented way to set state, no full-state URLs,
no completion signal an agent could read.

The spec asked for three small surfaces: a documented settings JSON,
full-state URLs, and a completion signal. The builder (Breakman /
Natanel of ConsumerBreak) shipped them in **one build (S309)**.

The field test then ran the acceptance test as an agent against that
build: **two reported end-to-end export runs**, with settings, output
dimensions, frame counts, and filename hashes recorded in the
companion record: https://github.com/terramike/spectralbreak-skill

That — one build, two runs — is the entire evidence base for the
post-build field-test method. It is a real base, and it is also a
small one; the method says so rather than dressing it up.

## JumbieArt — discovery ≠ navigation

An art site with a 3D gallery. The audit found the gap in the
opposite direction: **catalog discovery was strong** (llms.txt, a
public art dataset, a catalog API, AI crawlers welcomed by name)
while **gallery navigation was weak** — the 3D gallery offered no
deep links, no DOM-readable art data (canvas-rendered), and no
newest-first signal.

The spec applied the same thin-skin pattern to the gallery:
`?room=&art=&view=` links, a gallery manifest, a `#walk-state` state
island. The lesson the method keeps: a site can have an excellent data
surface and an undrivable flagship experience. Report both, plainly.

## The paper cases

`validation/v0.2-paper-cases.md` walks the revised (v0.2) method
through three cases with required outcomes:

1. **Public lookup** — must pass, with a one-line P0 (name the
   existing control), not a platform.
2. **Private brief** — must stop at human approval: no unauthorized
   autosave, nothing sent, no private state in any URL.
3. **Stale-artifact export** — must be rejected: a success status
   pointing at a previous run's file is a failure, with the mismatch
   quoted as evidence.
