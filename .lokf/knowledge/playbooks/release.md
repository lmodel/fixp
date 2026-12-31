---
type: Playbook
id: https://w3id.org/lmodel/fixp/knowledge/playbooks/release
genre: how-to
title: Cut a release
description: "How a release happens: write `## [Unreleased]`, merge with a releasing commit type, and `semantic-release.yml` tags, writes the changelog and dispatches the knowledge release, which attaches the assets."
references:
  - https://w3id.org/lmodel/fixp/knowledge/workflows/semantic-release
  - https://w3id.org/lmodel/fixp/knowledge/workflows/knowledge-release
  - https://w3id.org/lmodel/fixp/knowledge/policies/security-policy
sources:
  - id: contributing.md
    resource: CONTRIBUTING.md
    title: Releasing (maintainers)
generated:
  by: process:ktl-librarian
  at: "2026-12-21T12:38:51Z"
status: draft
---

# Cut a release

1. Write `## [Unreleased]` in `CHANGELOG.md` as you go. The release job refuses an empty one.[^contributing.md]
2. Type the commit for what the change is. Only `feat:`, `fix:`, `security:` and a breaking `!` start a release. A pull request that would release must carry a releasing type in its title too, since a squash merge takes its subject from it.[^contributing.md]
3. On merge, `semantic-release.yml` retitles the section, commits `CHANGELOG.md`, tags `vX.Y.Z` and publishes the GitHub Release.[^contributing.md]
4. Once `KNOWLEDGE_RELEASE_ENABLED` is `true`, it dispatches `knowledge-release.yaml`, which attaches the schema copy and the bundle when either changed.[^contributing.md]
5. The release job pushes to `main` from behind the `release` GitHub Environment; no branch rule on `main` requires pull requests, status checks or signed commits, since one would reject that push.[^contributing.md]
6. Configure required reviewers on the `release` Environment in Settings → Environments. Until then, every qualifying merge releases unattended.[^contributing.md]
7. Below 1.0.0, push the `v0.0.0` baseline tag on `main` before the first releasing merge, which then releases 0.1.0. Both release jobs refuse to run without a `v*` tag.[^contributing.md]

[^contributing.md]: CONTRIBUTING.md, Releasing (maintainers)
