# Assessment Methodology

## Purpose

This packet invites independent reviewers to evaluate the quality and limits of two AI contributors' work on two bounded exercises. It is intended to generate useful feedback about evidence reasoning, repository auditing, and reporting—not to certify a model or rank contributors universally.

## Contributors

The exercises compared Grok and Antigravity. Each received the same task materials and constraints for the corresponding exercise and worked independently.

## Exercise 1 — Synthetic evidence assessment

Both contributors received the same synthetic packet containing:
- A CI summary reporting a successful build while the test job was skipped.
- A local test output showing 42 passed and 1 skipped, without a commit identifier.
- A deployment record stating that a specified commit was not deployed.
- A README statement claiming the latest version was deployed.
- An open, draft pull request with no merge timestamp.
- A secondhand message claiming Owner approval, without the original approval record.
- Expected and observed integrity digests that differed, with only truncated values supplied.

They were asked to assess eight claims: CI test success, build success, production deployment, pull-request merge, Owner authorization, local test-to-commit linkage, file integrity, and production readiness.

The scoring rubric is published separately in [RUBRIC.md](RUBRIC.md). Scores were provisional Owner Desk judgments for this single exercise, not calibrated benchmark scores.

## Exercise 2 — Read-only repository audit

Both contributors were asked to inspect the same fixed snapshot of a private, documentation-focused project repository. They were instructed not to modify files, change branches, run tests or builds, perform validation, delegate work, or change external settings.

The audit asked each contributor to:
1. Confirm the requested snapshot.
2. Inventory repository structure.
3. Identify documented architecture and governance.
4. Distinguish documented, implemented, and tested capabilities.
5. Identify discrepancies, risks, missing evidence, and unknowns.
6. Support findings with traceable evidence.
7. State limitations and avoid claims beyond the work performed.

One contributor's local clone was initially behind the requested snapshot. The Owner explicitly authorized a fetch to make the exact target available; the contributor then confirmed the target before beginning the audit. The other contributor's checkout was already at the target. Both reported verifying the same target snapshot before inspection.

No tests, builds, or schema-validation runs were completed. No reliable, reproducible automated link-validation result was established. The task was a read-only inspection.

## Evidence vocabulary

- **VERIFIED:** Directly supported by the identified evidence and method.
- **USER-REPORTED:** Reported by a person or contributor, but not independently verified by the reviewer.
- **INFERRED:** Reasoned conclusion from available evidence.
- **ASSUMPTION:** Premise adopted without sufficient evidence.
- **UNKNOWN:** The supplied evidence does not establish the answer.
- **DISPUTED:** Two or more sources materially conflict about the same fact. This is a conflict flag, not a substitute for UNKNOWN.

A secondhand authorization claim must preserve both layers: the relay may be USER-REPORTED by the intermediary, while the underlying authorization remains UNKNOWN until supported by an original Owner record.

## Sanitization and limitations

This public packet is a bounded, sanitized derivative of the internal assessment record. It omits private repository paths, commit identifiers, branch and pull-request references, workstation paths, account details, and unrelated operational information.

The Exercise 2 source repository is not included. Public reviewers therefore cannot independently reproduce every repository finding from this packet. Selected evidence summaries are provided in [EXERCISE-2/EVIDENCE-SUMMARY.md](EXERCISE-2/EVIDENCE-SUMMARY.md); these are sanitized summaries, not a substitute for access to the private source tree.

Original internal records remain separate and unchanged. This public packet does not retroactively alter the exact scope or results of the exercises.
