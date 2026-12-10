## Agent skills

Skills contain workflow policy only. Retrieve every route, schema, catalog value, availability result, and runtime rule from current Horizon Discovery; never copy platform contracts into this repository.

### Releases

Every change under `skills/` ships with a version bump: update `VERSION`, the `version` in each `skills/*/SKILL.md`, the install URL in `README.md`, and add a `CHANGELOG.md` entry.

### Issue tracker

Issues live as local Markdown under `.scratch/<feature-slug>/`. See `docs/agents/issue-tracker.md`.

### Triage labels

Uses `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, and `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `CONTEXT.md` and `docs/adr/`. See `docs/agents/domain.md`.
