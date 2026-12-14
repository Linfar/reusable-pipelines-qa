# Inner job cancelled

**Shows:** The reusable definition runs `checks/Long` for up to ten minutes. Start the `09 Cancelled Inner Job` pipeline, then cancel `checks/Long` from its run view while it is active.

**Run:** Push `09-status-propagation/cancelled/pipeline.yml` to the shared `09 Status Propagation` pipeline and start it. Cancel `checks/Long` while active. See [status-case instructions](../README.md#9-status-propagation).

**Expected result:** `checks/Long` is cancelled. The caller's `Publish` job is marked failed-to-start because `run-job-if-upstream-fails: true` only covers upstream failure status; it does not apply when the upstream job is cancelled. The pipeline reports the cancellation as a build problem.
