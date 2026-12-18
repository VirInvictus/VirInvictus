# AGENTS.md

Guidance for any coding agent working in this repository.

## What this is

`VirInvictus` is Brandon's GitHub profile repository: `README.md` renders as the public profile at `github.com/VirInvictus`. **README-only**: no code, no build, no test suite. The tree is the profile page's sources (`README.md`), the `project.done` curation record, and `.github/`.

## Conventions

- **Public the instant it lands.** A push changes what anyone visiting the profile sees; there is no staging or preview. Batch content edits into reviewed commits.
- **Hand-written voice.** The profile is Brandon's own writing: update facts (project rows, links, one-liners), never rewrite prose wholesale, and draft any new long-form content for his review before it lands.
- **Version strings and shipping claims are claims.** Before pushing any project one-liner or status, check it against that project's own version source (`VERSION`, `Cargo.toml`, `pyproject.toml`, `meson.build`). This repo is the "public surfaces" tier of the sync-reference-docs skill, so release waves and fleet-sync audits read it; keep it truthful rather than current-sounding.
- **Ownership:** this is one of Brandon's owned repos per the workspace catalog (`~/.gitrepos/AGENTS.md`). The standing docs-only push grant applies to factual updates; anything touching the voice or the six-project selection waits for his eyes.

## Release flow

No releases and no tags: there is nothing to release. The gate for a push is the rendered profile reading correctly.
