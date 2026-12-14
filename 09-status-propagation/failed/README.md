# Inner job failed

**Shows:** The reusable `checks/Test` job exits with status 1. Start the `09 Inner Job Failed` pipeline.

**Run:** start the `09 Inner Job Failed` pipeline in TeamCity.

**Expected result:** The call reports failure and caller `Publish` runs with `run-job-if-upstream-fails: true`.
