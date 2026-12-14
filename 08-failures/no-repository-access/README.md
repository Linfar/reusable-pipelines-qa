# No access to a private repository

**Shows:** the public caller requests a definition from the private repository without matching credentials.

**Run:** The public caller requests a definition from the private repository without matching credentials. Start the `08 No Repository Access` pipeline.

**Expected result:** Preparation fails to read the private source; the private-source success walkthrough uses the authenticated private root.
