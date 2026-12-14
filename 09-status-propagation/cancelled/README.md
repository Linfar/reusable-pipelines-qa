# Inner job cancelled

**Shows:** The reusable definition runs `checks/Long` for up to ten minutes. Start the `09 Cancelled Inner Job` pipeline, then cancel `checks/Long` from its run view while it is active.

**Run:** Push `09-status-propagation/cancelled/pipeline.yml` to the shared `09 Status Propagation` pipeline and start it. Cancel `checks/Long` while active. See [status-case instructions](../README.md#9-status-propagation).

**Expected result:** The call reports cancellation and the caller’s `Publish` job runs because its dependency has `run-job-if-upstream-fails: true`.
