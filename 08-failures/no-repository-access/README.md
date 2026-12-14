# No access to a private repository

**Shows:** the public caller requests a definition from the private repository without matching credentials.

**Run:** Push `08-failures/no-repository-access/pipeline.yml` to the shared `08 Failure Cases` pipeline and start it. See [failure-case instructions](../README.md#8-readable-preparation-failures).

**Expected result:** Preparation fails to read the private source; the private-source success walkthrough uses the authenticated private root.
