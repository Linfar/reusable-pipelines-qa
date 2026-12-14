# 9. Status propagation

**Shows:** cancellation, an inner job that fails to start after its prerequisite fails, and an inner job that fails. Each caller has a following `Publish` job configured with `run-job-if-upstream-fails: true`.

**Run:** start `09 Cancelled Inner Job`, `09 Inner Job Failed to Start`, or `09 Inner Job Failed` from TeamCity. For the cancellation case, cancel the expanded `checks/Long` job while it is running; then observe `Publish`.

**Expected:** the call reflects the child status. `Publish` runs after the failed call for each case. In the failed-to-start example, `checks/Scan` is not started because `checks/Setup` failed. Cancellation is a manual action and must be applied while `checks/Long` is running.
