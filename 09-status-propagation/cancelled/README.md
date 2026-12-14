# Inner job cancelled

**Shows:** The reusable definition runs `checks/Long` for up to ten minutes. Start the `09 Cancelled Inner Job` pipeline, then cancel `checks/Long` from its run view while it is active.

**Run:** start the `09 Cancelled Inner Job` pipeline in TeamCity.

**Expected result:** The call reports cancellation and the caller’s `Publish` job runs because its dependency has `run-job-if-upstream-fails: true`.
