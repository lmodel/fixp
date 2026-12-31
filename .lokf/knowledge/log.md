# Change Log

## 2026-12-21

* **Changed**: README.md now adds that most of the five SSSOM sets' named classes no longer exist; the page said only that the rows were guesses.
* **Changed**: dropped `just lint` from the regenerate step; CONTRIBUTING.md's edit-the-schema bullet no longer names it, and only CI's own, separate lint step does.
* **Changed**: added the release job's Environment gating, the no-branch-rule note and the below-1.0.0 baseline-tag step, and the pull-request title rule; CONTRIBUTING.md's Releasing section now states all four, and links to SECURITY.md for the Environment.
* **Changed**: added that required reviewers and secret scanning are not yet enforced, and that AI_COVENANT.md, not this gate, answers for the bundle's truth; both are in SECURITY.md's current text. Linked to the workflows and the covenant that section names.
* **Changed**: `website/site.toml` no longer redirects `/elements`; only `/about` and the schema pages redirect now.
* **Changed**: added that an exchange's messages stay values inside it, and the Obsidian *Known LOKF types* setting README.md now names.
* **Changed**: added that the covenant binds the scheduled knowledge-librarian agent as it binds a person, per CONTRIBUTING.md's Using AI tools section, and linked the two concepts; the covenant had no relation to another concept.
* **Changed**: linked the licence policy to the upstream copy dataset, which its own text already names as where FIX's unchanged files sit; the policy had no relation to another concept.
* **Changed**: linked lint-and-docs to the security policy, since its own text says the workflow holds SECURITY.md to a word budget; the workflow had no relation to another concept.

## 2026-11-15

* **Changed**: sources and text follow the move of `.github/release` to `.release`.
* **Changed**: The concepts that state the project's Python floor or its test matrix say 3.11, since the project no longer supports Python 3.10.
* **Changed**: The concepts that cite the knowledge website describe the Hugo site that replaced the Astro one, set by `website/site.toml`.

## 2026-11-06

* **Changed**: `lokf.yaml` and `fixp.yaml` moved into `.lokf/schema/`, where KTL v0.62.0 keeps a sidecar's schema files, and the concepts that name them follow.
* **Changed**: the licence page says FIX also publishes the SBE schema under the Apache License 2.0.
* **Changed**: the page on what the model leaves out says where a firm's own text goes.
* **Changed**: the engagement module's page names the credentials' form, the keep-alive range and the resend limit a stack profile now holds.
* **Changed**: fix-sbe, fix-orchestra and fix-protocol have released, so their copies are pinned beside the others and the mapping checks no longer skip.
* **Changed**: the rules page counts twenty-two rules, and says steps the specification allows break none of them.
* **Changed**: no concept pins a commit any more. A rebase had left every pin naming a commit GitHub does not hold, and the branch will be squash-merged.
* **Prose**: reworded 8 concept bodies in plain English. No fact, link, number or frontmatter changed.
* **Changed**: What FIX's files show no longer says the faults were reported; docs/about.md now says the project leaves them as they are.
* **Added**: Knowledge sources map, with the bundle's other first concepts, derived from the repository by a bootstrap pass.

## 2026-11-05

* **Initialization**: Scaffolded the LOKF bundle for fixp. Real concepts to follow.
