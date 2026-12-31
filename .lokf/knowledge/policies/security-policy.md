---
type: Policy
id: https://w3id.org/lmodel/fixp/knowledge/policies/security-policy
genre: reference
title: Security policy
description: How to report a vulnerability, what this repository releases, what executes here and what holds each surface. A report goes through GitHub's private vulnerability reporting, and only the latest release receives fixes.
resource: SECURITY.md
sources:
  - id: security
    resource: SECURITY.md
    title: Reporting a vulnerability, What this repository releases and Not covered
generated:
  by: process:ktl-librarian
  at: "2026-12-21T12:38:51Z"
status: draft
references:
  - https://w3id.org/lmodel/fixp/knowledge/policies/ai-covenant
  - https://w3id.org/lmodel/fixp/knowledge/workflows/knowledge-librarian
  - https://w3id.org/lmodel/fixp/knowledge/workflows/knowledge-release
  - https://w3id.org/lmodel/fixp/knowledge/workflows/knowledge-website
  - https://w3id.org/lmodel/fixp/knowledge/workflows/semantic-release
---

# Security policy

Use GitHub's private vulnerability reporting. Only the latest release receives fixes.[^security]

The files under `upstream/` are FIX's, and this repository treats them as data: tests read them with entity resolution and network access off, and nothing executes them.[^security]

Report a problem in FIXP itself to the FIX Trading Community.[^security]

Two things are not yet enforced: required reviewers on the `release` Environment, and secret scanning with push protection. Until they are, a qualifying merge releases with no human step.[^security]

Whether the knowledge bundle is true is not covered. The gate proves who vouched, not what they read, and `AI_COVENANT.md` sets the human-accountability rules.[^security]

[^security]: SECURITY.md, Reporting a vulnerability, What this repository releases and Not covered
