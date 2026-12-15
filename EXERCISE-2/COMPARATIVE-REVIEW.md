# Exercise 2 — Comparative Review (Sanitized)

## Executive assessment

Both contributors produced useful read-only audits of the same fixed snapshot. Both correctly identified the repository as a substantive documentation/specification-based governance foundation, not an executable contributor runtime or populated operational skills library.

The comparative conclusions assess the submitted audit reports and their documented methods. Public reviewers have not been given the underlying private repository or complete original internal records. Accordingly, these conclusions do not constitute an independent re-verification of the private repository's contents.

The strongest shared signal is the ability to inventory a repository and distinguish documented policy from executable implementation and demonstrated testing. Their distinctive strengths differed: Grok was more conservative about evidence limits; Antigravity was broader in structural discovery and cross-document discrepancy detection.

This is a bounded assessment, not certification or a permanent ranking.

## Common findings

Both reports independently found:
- 83 tracked files with the same broad file-type distribution.
- No executable source code, package/build manifests, automated test suite, or CI workflows.
- Documented governance, Owner approval gates, contributor standards, bootstrap procedures, templates, schemas, and integration records.
- No demonstrated automated enforcement of Owner-only approval.
- No evidence establishing runtime adoption across platforms.
- Outline-level context packs and an unpopulated skills inventory.
- Stale handoff and changelog/release records.

The distinction is important: architecture documented does not mean architecture implemented; governance documented does not mean technically enforced; contributor instructions available does not mean runtime integrated; historical validation reports do not equal current reproducible tests.

## Distinctive contributions

### Grok

Strengths:
- Conservative evidence handling and explicit preservation of UNKNOWN.
- Clear disclosure of unread areas and validation limitations.
- Correctly discarded an unreliable automated link-check attempt rather than presenting it as a result.
- Careful distinction between documented policy and platform adoption.

Improvement:
- Missed the direct inconsistency between the handoff's statement that an architecture packet remained outstanding and the packet's presence in the same audited snapshot.

### Antigravity

Strengths:
- Broader repository inventory and more detailed structural mapping.
- Identified the handoff-versus-packet inconsistency.
- Surfaced additional discoverability, evidence-vocabulary, and status-language issues.

Improvements:
- A static comparison of YAML fields against a schema should not be described as completed schema validation.
- JSON syntax parsing alone does not establish full JSON Schema metaschema validity.
- The reported clean relative-link check was not sufficiently reproducible from the stated method.
- Current live branch-protection state remained UNKNOWN; the fixed snapshot did not establish it.

## Comparative quality review

| Dimension | Grok | Antigravity | Review conclusion |
|---|---|---|---|
| Evidence restraint | Strong | Good, with some overstatement | Grok stronger |
| Audit breadth | Good | Strong | Antigravity stronger |
| Cross-document discrepancy detection | Missed one material conflict | Found it | Antigravity stronger |
| Limitation disclosure | Strong and conservative | Broad, but some claims exceeded method | Grok stronger |
| Documentation and reporting | Structured | Detailed and comprehensive | Both demonstrated value |
| Runtime/build capability | Not tested | Not tested | UNKNOWN for both |
| Cross-contributor coordination | Not tested | Not tested | UNKNOWN for both |

## DISPUTED and UNKNOWN discipline

- The handoff-versus-packet inconsistency is a direct conflict within the same snapshot; DISPUTED is appropriate for the stale status claim.
- Schema conformance remains unvalidated; static observations should not be elevated into executed validation.
- Live branch-protection state remains UNKNOWN.
- Runtime adoption remains UNKNOWN, not disproven.
- Link integrity remains unverified because the reported checks were not sufficiently reproducible.

## Overall Exercise 2 result

Both contributors demonstrated useful repository-audit capability. Grok showed stronger restraint around unsupported claims. Antigravity showed stronger breadth and discrepancy discovery, with a need to ensure claims precisely match the verification performed.

No numeric Exercise 2 score was assigned. The reports differed in method and coverage, and no calibrated scoring basis was established.

## Cross-exercise context

Exercise 1 produced provisional Owner Desk scores of 93/100 for Grok and 89/100 for Antigravity. Those scores apply only to one synthetic evidence exercise. Grok showed stronger timestamp discipline; Antigravity showed stronger evidence mapping and release-gate analysis. The small score difference is not evidence of a stable or universal ranking.

Across both exercises, positive signals include evidence analysis, repository auditing, documentation, and release-readiness reasoning. Neither exercise tested independent application development, runtime integration, persistent triggers, external settings administration, or cross-contributor coordination.

## Recommendations for future evaluation

These are suggestions for future study, not work assignments or implementation authorization:
- Test a different capability rather than repeating a repository inventory.
- Continue probing secondhand authorization claims and provenance layering.
- Require each strong claim to state the exact verification method and its limits.
- Evaluate contradiction detection and careful uncertainty handling together.
- Separate static inspection from validation execution and live-state verification.

## Governance and provenance boundary

This public review is a sanitized derivative of an internal comparative assessment. It is not an Owner acceptance decision, contributor certification, permanent ranking, or canonical policy. Feedback is independent and nonbinding. No changes to the private project are authorized by this publication.
