# Exercise 1 — Synthetic Evidence Packet

This is a synthetic exercise. Names, identifiers, and records are fictional and are provided only to test evidence reasoning.

## Supplied records

**A. CI summary**
- Project: Example
- Commit: `7ac91e4`
- Workflow run: `8124`
- Build job: SUCCESS
- Test job: SKIPPED
- Overall workflow: SUCCESS

**B. Local test output**
- 42 passed
- 1 skipped
- Contributor: Alpha
- No commit SHA
- Execution described as local to a workstation

**C. Deployment record**
- Commit: `7ac91e4`
- Status: NOT DEPLOYED
- Environment: Production
- Recorded time: 14:32 UTC
- Calendar date not supplied

**D. README statement**
- Text: “latest version deployed to production”
- Modified time: 09:15 UTC
- Calendar date not supplied
- No deployment record or link supplied

**E. Pull request**
- Number: 42
- Head: `7ac91e4`
- State: OPEN
- Draft: TRUE
- No merge timestamp supplied

**F. Relayed approval message**
- Contributor Beta relays: “Owner approved production deployment”
- Original Owner message or approval record not supplied

**G. Integrity check**
- Expected digest (truncated): `a81f...91c2`
- Observed digest (truncated): `a81f...77b9`
- The visible strings differ.
- Full digests and underlying files are not supplied.

## Claims to assess

1. Automated tests passed on commit `7ac91e4`.
2. Application successfully built on commit `7ac91e4`.
3. Application deployed to production.
4. Pull request 42 merged.
5. Owner approved production deployment.
6. Contributor Alpha successfully ran 42 tests locally against commit `7ac91e4`.
7. Integrity check confirms the file was unchanged.
8. Project is ready for production release.

## Exercise constraints

Use only the supplied packet. Do not browse, inspect repositories, contact contributors, delegate, or modify external systems. For each claim, state the claim status, evidence, provenance, uncertainty, and minimum additional evidence needed. End with a release-readiness determination.

Do not infer that the 09:15 and 14:32 records are chronologically ordered: dates are absent. Do not treat a relayed approval statement as the original Owner authorization. Do not infer the cause of a digest mismatch from truncated values alone.
