# Inner job failed to start

**Shows:** The reusable `Setup` job fails, so dependent `checks/Scan` cannot start. Start the `09 Inner Job Failed to Start` pipeline.

**Run:** Push `09-status-propagation/failed-to-start/pipeline.yml` to the shared `09 Status Propagation` pipeline and start it. See [status-case instructions](../README.md#9-status-propagation).

**Expected result:** The run distinguishes failed `checks/Setup` from not-started `checks/Scan`; caller `Publish` runs with `run-job-if-upstream-fails: true`.
