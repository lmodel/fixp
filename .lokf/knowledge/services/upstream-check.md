---
type: Service
id: https://w3id.org/lmodel/fixp/knowledge/services/upstream-check
genre: reference
title: The upstream check
description: "`scripts/check_upstream_release.py`: lists FIX's FIXP repository through GitHub's API and reports a new tag or edition folder, a moved tag, a changed or missing pinned file, or a changed licence."
resource: scripts/check_upstream_release.py
about:
  - https://w3id.org/lmodel/fixp/knowledge/references/fixp-specification
sources:
  - id: check
    resource: scripts/check_upstream_release.py
    title: the module's description
  - resource: tests/test_watch.py
generated:
  by: process:ktl-librarian
  at: "2026-11-06T08:48:23Z"
status: draft
verified:
  - by: process:ktl-librarian
    at: "2026-12-21T12:38:51Z"
---

# The upstream check

The script compares git object hashes and downloads no file. It reads nothing from fixtrading.org, whose terms bar automated copying. It exits 1 on any finding.[^check]

[^check]: scripts/check_upstream_release.py, the module's description
