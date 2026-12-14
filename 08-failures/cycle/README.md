# A → B → A cycle

**Shows:** the call chain recursively resolves A → B → A.

**Run:** Push `08-failures/cycle/pipeline.yml` to the shared `08 Failure Cases` pipeline and start it. See [failure-case instructions](../README.md#8-readable-preparation-failures).

**Expected result:** Preparation fails with a cycle problem before regular jobs start.
