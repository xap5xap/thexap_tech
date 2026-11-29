# Release readiness worksheet

Use this worksheet before widening access to a release. Bring the release candidate, one important user journey, the proposed change and the service's support and recovery limits.

## 1. Decide whether to release

**Candidate and schema** ____________________  **Audience and window** ____________________

**Decision owner** ____________________  **Who can pause** ____________________

For each row, name a person and record a dated result, evidence location or open check. Set a due time for each open required check.

| Required check | Owner and evidence to collect | Observed result or open check |
| --- | --- | --- |
| Verify the user journey | Save, reopen and inspect with the intended account. | |
| Confirm an actionable alert | Deliver a test alert and locate its instructions. | |
| Confirm support coverage | Check the contact, hours and next update owner. | |
| Rehearse stop and recovery | Verify pause, rollback compatibility and usable recovery. | |
| Confirm retention and exit | Check export access, retention and an account backup owner. | |

**Allowable data loss** ____________________  **Time to usable service** ____________________

**Decision** Release / Hold / Reduce scope ____________________  **Time** ____________________

**Open risk, impact, owner and next check** ______________________________________________

## 2. Rehearse one failure

**Failure and test scope** ____________________  **Operator** ____________________

Use a controlled environment and permitted test data. Measure from the simulated failure until the important journey works. Record the recovery point and work that may be missing.

| Step | What to record | Your observation |
| --- | --- | --- |
| Detect failed saves | Failure and alert times, recipient and impact | |
| Pause new writes | Scope, operator and time | |
| Verify recovery | Recovery point, elapsed time, save and reopen | |
| Tell affected users | What works, possible gaps and next update | |

## 3. Fictional tracker example

A pilot changes how the tracker saves an assignee. This tabletop example specifies planned checks.

| Evidence | Illustrative result | Decision |
| --- | --- | --- |
| Two failed synthetic saves | Planned alert to the operator | Confirm on a test request |
| Incompatible migration | Recovery time and data loss unmeasured | Hold the migration |
| Next user update | Support owner states which actions work | Name the next update time |

**Completion check** Someone else can name the decision, locate the evidence and act on the first failed check. Assign a cleanup owner and verify the test environment is gone.

**Smallest useful version** Keep one row for the user journey, one for response and one for recovery. For a disposable prototype, verify that you can rebuild from synthetic data and clear its resources.
