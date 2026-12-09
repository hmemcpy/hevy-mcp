# Gym Log 2.0 integration guide

Workout Progress owns the hosted workout draft, exercise and routine identity, history, revisions, timestamps, finish preview and save result. Hevy stores completed workouts. Its official connector can independently read those workouts and show native routine or plan previews. A native routine-save control approves a different operation.

The client owns coaching, presentation and the user’s approval. Keep those responsibilities in the client if the provider changes. The Worker can validate a payload against the draft. Only the client knows whether the user approved it.

## Deployment and recovery

In the reviewed setup, the standalone server deploys to the existing Workout Progress Worker. It uses Hevy's public developer API. The official Hevy connector is a separate client integration used for independent readback and native routine previews. Its exposed tools do not cover this guide's hosted draft and exact-finish lifecycle.

The earlier deployment workflow is manual and can still deploy a pinned standalone release or roll back the same Worker. Removing that workflow is a separate maintenance change. First verify equivalent rollback and private catalog recovery from the maintained deployment path, and check for remaining operators or clients. Preserve the production Worker, active draft storage and OAuth bindings through any retirement.

## Start or recover a session

In a fresh conversation, load this guide and any governing coaching instructions, then call `get_active_workout_session`. Resume an existing draft from its returned state. Count a set as performed only when it has a `completedAt`. A planned weight or rep count can already be present on an untouched set.

For a new workout, inspect `list_routines`, `get_routine`, `get_recent_workouts` and relevant `get_exercise_history` results before calling `start_workout_session`. Confirm the returned start time in the user's time zone. Treat the routine as an exercise bank and compare like machines, settings and grips. Hosted updates stay in the draft until finish publishes a single completed workout. Discard requires separate explicit approval of the current draft revision.

## Log a set

Use the latest successful draft response or read the session before each write. Pass its revision to `update_workout_session`. Template IDs identify movements for catalog and history lookups. Draft exercise instance IDs identify individual rows, even when two rows share a template. Set indices start at zero.

Search the catalog or custom templates before adding a movement. After `AddExercise`, take the instance ID and revision from the response for the next operation. Use `StartSet` when the start is reported and `CompleteSet` when the set is done. Use the returned timestamps and elapsed time where available. For timed movements, record `durationSeconds` and leave inapplicable weight and reps null. Preserve notes, rest configuration, set type and equipment details through edits. Use `EditSet` for a correction and reconcile any affected notes.

An explicit weight overrides the target. Resolve an omitted weight only when the agreed target is unambiguous. Leave unreported RPE null. If a revision is stale or a response is lost, reread the session, identify the intended row and inspect its sets before applying any outstanding change. Confirm the set only after verifying it was recorded.

### Example live card

**Cable row · Set 1 logged ✓**

| Set | Load | Reps | RPE |
| --- | ---: | ---: | ---: |
| ✓ 1 | 25 kg | 9 | 7 |
| 2 · target | 25 kg | 10 | 8 target |

**Next set 25 kg × 10 · Aim for RPE 8 · Rest 2 min**

Use the same compact card across Push, Pull and Legs. Show comparable history when changing exercises and give one cue or reason for the next target. Keep a coaching rest recommendation separate from stored `restSeconds`, including when the stored value is zero.

## Preview, approve and save

1. On “done”, call `preview_finish_workout_session({})`. Retain the complete returned object. It excludes incomplete sets and rows with no completed sets. Use the draft to explain omissions.
2. Display the title, local date and start/end times, duration, exercise count and completed-set count. List every completed set in order with exact values, units, reported RPE and relevant setup notes. Show the sharing settings for review and one or two performance highlights when supported by comparable history. Mark this state **Awaiting approval**.
3. Where supported, put a functional **Approve & save workout** control beneath the preview. Its only action is submitting a new user turn that identifies the displayed preview. Generate the message from that preview. If the host cannot submit a user turn, ask for explicit text approval of the identified preview. A button click that merely updates local UI supplies no approval.
4. After the approval turn, retrieve the retained preview and call `preview_finish_workout_session({endTime: approved.endTime})`. Compare the entire returned payload, including IDs, revision, routine association, flags, nulls, notes, ordered exercises and sets, timing and metadata. Matching totals alone cannot detect a changed note or RPE. If the original is missing or the draft changed, stop and present a fresh preview for approval when available.
5. On an exact match, call `finish_workout_session({preview: approved})` with the retained object. The inspected server also checks session ID, revision and the regenerated preview using the supplied end time. A stale-preview rejection requires a new preview and approval.
6. Verify `saved: true` and the returned workout. Use its permanent ID for history, corrections and the link `https://hevy.com/workout/{permanentId}`. Keep the draft workout ID and permanent ID distinct. Report the saved duration and counts from the verified result, a compact set summary and any readback discrepancies. Distinguish response-local timing from independently readable Hevy fields.

Example approval turn using synthetic values:

> Approve saving the displayed Demo Pull preview for session demo-session, workout demo-draft, revision demo-r3, ending 2030-04-02T10:12:30.000Z, duration 750 seconds, two exercises and two completed sets.

After an error, timeout or ambiguous response, inspect completed history and the active draft before considering another create. Match the returned permanent ID when available, then check content and workout times. The inspected server attempts history reconciliation on ambiguous create failures. If the reads still leave the outcome uncertain, report that uncertainty and withhold another write. A missing draft alone does not prove persistence.

## What was observed

The source runbook reports an approved finish using a new-turn button, revalidation with a fixed end time, and a successful save under a different permanent ID. An independent official Hevy readback matched the recorded sets, reported RPEs, notes and workout times to the second. It returned a null routine association. Per-set timing and configured rest were available separately in the Workout Progress response. The upstream readback did not expose those fields. The public adapter also documents loss of volume-doubling metadata. Report only the fields each source can verify.

Evidence consists of the Gym Log 2.0 runbook, governing project instructions, bounded conversation excerpts and a review of the matching public implementation. No full historical transcript was accessible. The reported session was not replayed. The button is a host capability, not a feature established by the MCP tool definitions.

## Other permanent changes

Inspect history before routine progression. Show exact before/after values from `preview_routine_progression` and apply the unchanged approved preview via `apply_routine_progression`. For completed workouts, pair `preview_completed_workout_edit` with `apply_completed_workout_edit`, and `preview_completed_workout_exercise_insert` with `apply_completed_workout_exercise_insert`. Show inserted exercises, sets, rest metadata and timestamps before approval. An edit with an exercise ID, set index and empty values can remove only the final set of a multi-set row. For deletion, show workout identity, revision and counts from `preview_completed_workout_delete` before `delete_completed_workout`. Each operation needs its own explicit approval for the unchanged preview.

## Regression acceptance cases

These are proposed client and integration checks. Use a fake clock, synthetic identifiers and a stub Hevy backend. Existing server tests in `test/workout-lifecycle.test.ts` cover timing, preview serialization, recovery matching and altered previews. Exercise host approval behavior separately.

| Scenario | Fixture and expected result |
| --- | --- |
| Resume | Seed a draft with a planned row. Reopen the chat. Start calls = 0, completed sets = 0. |
| Identity and revision | Add two rows sharing a template. Update the second instance using its returned revision. A write using the previous revision is rejected and reread leaves the first row untouched. |
| Log and render | Complete a 25 kg × 9 row at RPE 7 and a 20-second hold with null weight, reps and RPE. Leave a second cable-row set pending and a third exercise empty. Cards distinguish pending targets from confirmed sets. Coaching rest leaves configured rest intact. |
| Finish | Start at 10:00:00 UTC and preview at 10:12:30 UTC on the fixture date above. Expect 12:30, two exercises and two completed sets. Show the timed hold in the preview. Describe the pending set and empty exercise separately. |
| Approve | Capture the host action. Clicking submits one user turn identifying the preview, with zero save calls during the click. Without host support, text approval works. “Done” alone produces zero saves. |
| Revalidate | Advance the clock before approval. Re-preview with the original endTime and submit the original unchanged payload once. Mutate a note, flag, RPE, null or timestamp while keeping counts constant, change revision, or lose the retained preview. Each case requires fresh approval and makes zero save calls under the old approval. |
| Verify and reconcile | Return permanent ID demo-saved for demo-draft. Link and read back demo-saved. Return a null routine association and omit rest on readback. Attribute rest to the save response only. Simulate a timeout after creation and recover from history without a duplicate POST. Ambiguous readback leaves status unconfirmed. |
