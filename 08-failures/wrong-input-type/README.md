# Wrong input type

**Shows:** the callee declares `token` as a secret input; the caller provides an ordinary literal.

**Run:** Push `08-failures/wrong-input-type/pipeline.yml` to the shared `08 Failure Cases` pipeline and start it. See [failure-case instructions](../README.md#8-readable-preparation-failures).

**Expected result:** Preparation rejects the secret input binding without printing its value.
