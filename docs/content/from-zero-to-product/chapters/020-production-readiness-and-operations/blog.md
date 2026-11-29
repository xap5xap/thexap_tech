# Decide when to release and how to operate afterward

![A cobalt stopwatch lies beside a paper map with an orange path around a road closure](./images/hero.png)

The release candidate passes its tests. You can save a request, reopen it and see the change. Before inviting people in, ask what you would do if those saves started failing tomorrow. How would you find out? Who could pause the rollout? How would you tell whether people could trust their requests again?

Write a short release and operating checklist while those answers can still change your plan. Give each required check an owner, evidence you can inspect and a decision if it stays open. Use a real candidate and one important user action. By the end, someone else should be able to read the checklist and decide whether to release, hold or reduce the scope.

## Define what you are releasing and what people could lose

Write down the candidate, the audience, the rollout window and the action people will depend on. Add the previous application version, the expected database schema and any change that is hard to undo. That could be a data rewrite, a message sent to a customer or a deletion that propagates to another system. Decide who can authorize the rollout and who can stop it.

Consider a **fictional shared request tracker**. A small internal team wants to pilot a change that records an owner when someone saves a request. A failed write could leave a request unassigned. A restore to an earlier point could also remove assignments entered after that point. The release owner can keep the existing workflow open and postpone the pilot until those risks have a recovery plan.

For this pilot, the release owner would require evidence for four things.

- **The user journey works.** A tester using the intended account saves an assignment, opens the request afresh and reads the same owner. Record the version, the environment, the time and the result.
- **Someone can see and act on failure.** The operator can receive a test alert and open the instructions it points to. The product owner checks that the support contact reaches someone during the pilot window.
- **The data can be recovered within agreed limits.** The data owner records the most recent usable recovery point from a rehearsal and the measured time to verify a recovered journey. Compare both with the limits agreed for the pilot.
- **The release can pause safely.** The operator shows how to hide the new assignment action or stop the rollout. Record what happens to in-flight writes and the test used before reopening.

Write an explicit open state beside any item with missing evidence. A slower report may be an accepted limitation with an owner and review date. An unmeasured recovery path for required data is a reason to hold this pilot or limit it to synthetic records that can be discarded.

## Pick a signal someone can act on

Start with what people experience. For the tracker, look at the number of save attempts and how many fail over the same period. Check save latency and the database connection pool when you need to distinguish a slow path from a busy dependency. An alert should tell the person receiving it what to check and when to intervene. [Google SRE on monitoring distributed systems](https://sre.google/sre-book/monitoring-distributed-systems/)

Low traffic can make an error percentage jump after a single attempt. A scheduled check that creates or updates a synthetic request in a designated test area and reads it back gives the operator a separate signal. Start with a threshold that fits the pilot. For example, two consecutive failed checks during supported hours could ask the operator to confirm a manual save and review the time of the last release. Test delivery of that alert using a rehearsal channel. Give unattended hours an explicit support expectation.

Record who decides on containment, who handles the technical work and who tells affected users. One person can cover all three roles for a small pilot. Give that person a reachable contact, the authority to pause new writes and a planned time for the next update. Keep a short incident note with symptoms, time, actions and the last verified state. Keep credentials and personal details out of alert and incident summaries.

## Practice recovery with the application and its data

List what you need to recover: the database, uploaded files, settings, account access and any external service the affected action depends on. Agree on the maximum acceptable data loss and time to usable service. Express data loss as the age of the recoverable point relative to the failure, and include verification and reopening in the time estimate.

Restore a representative backup into an isolated environment using the access and instructions available to the responder. Use permitted test data. Record which recovery point you used, the time spent, the expected records you found and the app version that could read them. Then sign in, inspect an existing record, save a synthetic change and reopen it. Compare the result with the recovery goals and clean up the temporary environment. A provider's restore job and your application check give you separate evidence. [AWS Backup on validating restored resources](https://docs.aws.amazon.com/aws-backup/latest/devguide/restore-testing-validation.html)

Check the database migration separately. Try the previous app against the state the migration leaves behind before you rely on reverting the app. For a compatible change, a rollout pause and application rollback may be enough. For a destructive or incompatible change, decide in advance who can approve a repair or restore. Cover writes accepted after the chosen recovery point. Preserve the records you can account for and decide how to reconcile, re-enter or communicate any gaps before reopening.

Plan for retention and provider exit with the same detail. Record where backups and exports live, who controls the account and encryption access, how long each copy is kept and how it is removed on expiry. Try opening a small export outside the original service and check which data or permissions require separate export steps. Name a person who can recover account access or move the service if the usual operator is away.

## Rehearse one incident before the decision

![Four steps for a save failure: detect failed saves, pause new writes, verify recovery by saving and reopening, and tell users what works](./images/recovery-check.png)

Use the fictional tracker to walk through a failed-save incident. This is a tabletop example. In your own rehearsal, use authorized test accounts and record the actions you actually exercise.

1. **Detect.** Simulate two consecutive synthetic save failures. Confirm the alert reaches the operator and use a test request to see whether reads and writes are affected.
2. **Contain.** Pause the pilot or new writes using the agreed switch. Record when the errors started, which requests might be affected and when users will hear from you.
3. **Recover and verify.** Choose the compatible rollback or an isolated restore based on the migration test and data at risk. Compare the recovery point with the last accepted write. Verify existing assignments, save a synthetic assignment and reopen it with the intended account. Record elapsed time, possible missing changes and who can approve reopening.
4. **Communicate.** Tell the pilot team which action was affected, what currently works and when the next update will arrive. If some assignments still need reconciliation, name the next action and its owner.

Suppose the team can rehearse a successful application rollback, but it has no measured restore for a destructive migration and cannot account for newer writes. It records a hold for that migration, gives the data owner a rehearsal deadline and keeps the earlier workflow available. If the new feature works with an additive change, that alternative can get its own release and checks.

## Make the smallest checklist you can use again

For a small release, one page is enough. Capture the candidate and audience, the action to verify, the alert and support owner, the recovery evidence, and the release decision with any unresolved risks. Add dashboards, a broader on-call rotation or automated restore exercises when the consequences, support hours or volume justify them. A throwaway prototype with synthetic data can use a verified reset or rebuild instead of retaining backups.

Ask a teammate to read the record and answer three questions. What makes this release ready for this audience? What do we do if its important action fails? Which observation would let us tell people they can use it again? If any answer depends on evidence you still need, record the owner and the next check before you release.
