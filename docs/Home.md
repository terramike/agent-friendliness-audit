# Agent-Friendliness Audit — Wiki

**A skill that tests whether an AI agent can actually use your
website — and writes the spec that fixes it if it can't.**

Humans see a page. Agents see **state, names, and signals** — or their
absence. A site is agent-friendly when an agent can arrive at a state
from a link, set that state from documented data, observe what is
happening, know when it is done, and verify the result — without
screen-scraping guesswork. Where a task legitimately requires an
account or a person's approval, agent-friendly doesn't mean the gate
is absent; it means the gate is **expected, clearly signalled, and
resumable**.

## Pages

- **[Quickstart](Quickstart)** — run your first audit in four steps
- **[The Method](The-Method)** — the five questions and five phases,
  on one page
- **[Case Studies](Case-Studies)** — SpectralBreak and JumbieArt, as
  far as the evidence goes
- **[FAQ](FAQ)** — short answers

## For agents

Start with `SKILL.md` in the repo root — it is the method.
`AGENTS.md` is the map; `llms.txt` indexes every document, including
the two templates and the validation cases.

## Proof

The method was run live on 2026-11-23 against two real sites. On
SpectralBreak, the builder shipped the spec's P0 surfaces in one build
and an agent then completed two reported end-to-end export runs
against it, with receipts recorded. On JumbieArt it found the inverse
gap: strong catalog discovery, weak gallery navigation. Details in
[Case Studies](Case-Studies) — claims scoped to that evidence, no
further.

## Get it

- Repo: https://github.com/terramike/agent-friendliness-audit (MIT)
