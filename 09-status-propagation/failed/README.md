# Inner job failed

**Shows:** The reusable `checks/Test` job exits with status 1. Start the `09 Inner Job Failed` pipeline.

**Run:** Push `09-status-propagation/failed/pipeline.yml` to the shared `09 Status Propagation` pipeline and start it. See [status-case instructions](../README.md#9-status-propagation).

**Expected result:** The call reports failure and caller `Publish` runs with `run-job-if-upstream-fails: true`.
