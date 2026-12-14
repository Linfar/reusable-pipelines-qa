# Wrong input type

**Shows:** the callee declares `token` as a secret input; the caller provides an ordinary literal.

**Run:** The callee declares `token` as a secret input; the caller provides an ordinary literal. Start the `08 Wrong Input Type` pipeline.

**Expected result:** Preparation rejects the secret input binding without printing its value.
