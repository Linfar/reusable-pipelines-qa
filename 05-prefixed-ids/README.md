# 5. Same job ID in caller and reusable Pipeline

**Shows:** the caller and callee both contain a job named `scan`; the expanded reusable job receives the `checks/scan` ID.

**Run:** start the `05 Prefixed IDs` pipeline from TeamCity.

**Expected:** the run shows both root `scan` and nested `checks/scan`. `Publish` logs the caller result and the output declared by `checks` separately.
