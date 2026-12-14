# Missing file at a pinned revision

**Shows:** the caller requests a file absent at commit `44f4b1805c496872bf9edb0c092b1668275095cf`.

**Run:** Push `08-failures/missing-file/pipeline.yml` to the shared `08 Failure Cases` pipeline and start it. See [failure-case instructions](../README.md#8-readable-preparation-failures).

**Expected result:** Preparation reports the missing definition at that revision.
