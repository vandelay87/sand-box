# sand-box

Falling-sand simulation on a canvas, served at sandbox.akli.dev and linked from the Apps page in personal-website.

## Agent skills

### Issue tracker

Issues and specs are tracked in this repo's GitHub Issues via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default triage vocabulary: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the repo root. See `docs/agents/domain.md`.

## Specs

New specs go in `docs/specs/`. Before implementing any new feature, check `docs/specs/` for a relevant spec and `docs/adr/` for decisions that touch the area. If a spec exists, read it fully and follow it. Do not add features beyond what the spec describes.

### Legacy PRDs

`docs/prds/` holds specs written before the move to `docs/specs/`. They're no longer updated, but still record the rationale behind past features (OIDC deploy credentials, the subdomain migration). Read the relevant one before changing those areas.

## Stack

- TypeScript, no framework
- Canvas 2D
- Vite 5
- Package manager: pnpm (do not use npm or yarn)
- No test suite: `pnpm build` (`tsc` then `vite build`) is the check
