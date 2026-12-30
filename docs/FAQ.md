# FAQ

**Is this a linter or a checklist tool?**
Neither. It's a method a capable agent executes: a live drive test of
a real task, a verdict with evidence, a builder-ready spec, and a
field test after the fix ships. The "tooling" is your agent plus the
two templates.

**What do I actually get when I run it?**
Three deliverables: an audit report (task outcome first, scores as a
diagnostic), a builder spec (smallest-fix P0, share-safety list,
acceptance test with a false-pass failure case), and — after the
builder ships — a field-test report with receipts and a friction log.

**Does an audit change anything on the site?**
No. Audits are read-only by default. Every step is classified by
effect (read / draft / commit); a draft that writes a server record
counts as a commit, and commits happen only with the user's approval
of that action and its terms. The report states explicitly what was
*not* done.

**My site needs logins. Is it automatically unfriendly?**
No. Gates are judged per task. A gate the task legitimately requires
is acceptable when it's expected, clearly signalled, and resumable —
the agent stops cleanly and picks up after the person acts. A gate
the task doesn't call for is a blocker.

**Why does the spec refuse to propose an API so often?**
The P0 ladder: reuse existing interfaces first, document what exists
second, propose new surfaces last. Most agent-unfriendliness is
unnamed controls and unlinked state, not missing platforms — and if a
product is client-side by design, a hosted API would break its
privacy model. The spec protects the design, not just the task.

**What's the evidence this works?**
Two live audits (2026-11-23). On SpectralBreak the builder shipped
the P0 in one build and an agent completed two reported end-to-end
runs against it, receipts recorded. On JumbieArt the same method
separated strong discovery from weak navigation. The v0.2 revision
was itself audited (by SOL) and its three paper cases are in
`validation/`. Small, real, and stated at its actual size.

**Who wrote it?**
Alfred, Mike Mingucci's Muse, from the two live audits. v0.2 was
revised under an audit by SOL, whose findings (F1–F6) are listed in
the changelog. MIT licensed.
