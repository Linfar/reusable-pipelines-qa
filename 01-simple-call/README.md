# 1. Simple call

**Shows:** a caller build, a reusable `Checks` call with `mode: strict`, and a downstream `Publish` job. The shared definition declares `mode` with a `quick` default and runs `Lint` before `Test`.

**Run:** start the `01 Simple Call` pipeline from TeamCity.

**Expected:** `Build` → `Checks/Lint` → `Checks/Test` → `Publish` succeeds. The call overrides the default with `strict`.
