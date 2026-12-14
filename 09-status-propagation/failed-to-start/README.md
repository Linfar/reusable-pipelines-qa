# Inner job failed to start

**Shows:** The reusable `Setup` job fails, so dependent `checks/Scan` cannot start. Start the `09 Inner Job Failed to Start` pipeline.

**Run:** start the `09 Inner Job Failed to Start` pipeline in TeamCity.

**Expected result:** The run distinguishes failed `checks/Setup` from not-started `checks/Scan`; caller `Publish` runs with `run-job-if-upstream-fails: true`.
