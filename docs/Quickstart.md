# Quickstart

Run your first audit in four steps.

## 1. Install the skill

Copy `SKILL.md` and `templates/` into your agent's skills directory,
or point your agent at this repo.

## 2. Pick the task, not just the site

An audit is always of **a task on a site**: "can an agent find the
price of plan X," "can an agent configure and export a Y." Write the
task in the user's plain words — the report leads with whether that
task got done.

## 3. Ask

> "Is this site agent friendly? Audit <URL> for this task: <task>."

Your agent runs the phases: recon (discovery files, machine surface,
walls), a live drive test (every step classified read / draft /
commit — commits only with your approval), then the verdict.

## 4. Read the deliverables

- **Audit report** — task outcome first, scores as a diagnostic,
  evidence quoted verbatim and redacted.
- **Builder spec** — the smallest fix that passes the task test, a
  share-safety list, and an acceptance test defined *before* anyone
  builds — including a failure case that can catch a false pass.
- **Field test** (after the builder ships) — the acceptance test
  re-run end to end as an agent, receipts checked against the request,
  and a friction log of everything still awkward.

Templates for the first two are in `templates/`. The method behind
them is [The Method](The-Method); the proof is in
[Case Studies](Case-Studies).
