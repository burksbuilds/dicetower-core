# Agent instructions

This repo uses spec-driven development. Read `CONSTITUTION.md` before changing behavior, interfaces, or data formats. Proposed constitution rules are not approved until Andrew says so.

## Where things live

- Constitution: `CONSTITUTION.md`
- Agent skills config: `docs/agents/`
- Grilling input (not a spec): `docs/grilling-input.md`
- Glossary: `GLOSSARY.md` (created during `/grill-with-docs`, not before)
- ADRs: `docs/adr/` (created when a decision meets the ADR bar)
- Specs and tickets: GitHub Issues, per `docs/agents/issue-tracker.md`

Do not treat `docs/grilling-input.md` as a spec, ADR, glossary, or roadmap.

## Workflow

Use Matt Pocock's skills. They are installed in `.agents/skills/` and `.cursor/skills/` so Grok Build Agents Window, Cloud Agents, and automations can load them. If a surface lists a skill twice, invoke it once by name. The MIT notice is in `LICENSE.mattpocock-skills`.

Main flow:

1. `/grill-with-docs` to interview Andrew and record glossary terms and ADRs as they settle.
2. `/to-spec` to publish a spec to GitHub Issues.
3. `/to-tickets` to split the spec into tickets.
4. `/implement` for one ticket, which drives `/tdd` and then `/code-review`.

`/ask-matt` routes to the other skills. Do not invent product rules. If a spec does not settle a behavior, interface, or data format, ask Andrew.

This founding pull request installed and configured the toolkit. It did not run grilling, write specs, or create issues.

## Agent skills

### Issue tracker

Issues and specs live as GitHub Issues in this repo. See `docs/agents/issue-tracker.md`.

### Triage labels

The five canonical triage roles use the default label strings. See `docs/agents/triage-labels.md`. Those labels still need to be created on GitHub; this setup did not create issues or labels.

### Domain docs

Single-context: `GLOSSARY.md` at the repo root and ADRs in `docs/adr/`. See `docs/agents/domain.md`. Those files are created lazily when terms or decisions are resolved.

## Skills source

Copied from [mattpocock/skills](https://github.com/mattpocock/skills) at commit `558baad362af1352fb24c7998d758ba15ed8d581`.
