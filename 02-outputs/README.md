# 2. Declared outputs

**Shows:** a reusable Pipeline publishing a declared `verdict` output and a caller reading it through `%job.Checks.verdict%`.

**Run:** start the `02 Outputs` pipeline from TeamCity.

**Expected:** `Publish` logs `checks-strict-passed`, returned by the shared `Test` job.
