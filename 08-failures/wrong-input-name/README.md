# Wrong input name

**Shows:** the callee declares `mode`; the caller passes the misspelled `mdoe`.

**Run:** Push `08-failures/wrong-input-name/pipeline.yml` to the shared `08 Failure Cases` pipeline and start it. See [failure-case instructions](../README.md#8-readable-preparation-failures).

**Expected result:** Preparation rejects the unknown input name.
