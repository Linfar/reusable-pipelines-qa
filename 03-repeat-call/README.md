# 3. Call the same reusable Pipeline twice

**Shows:** two caller jobs using the same definition with different `mode` inputs. Each call has its own output namespace, keyed by its caller job ID.

**Run:** start the `03 Repeat Call` pipeline from TeamCity.

**Expected:** the `Publish` log contains `checks-strict-passed` for `lint` and `checks-quick-passed` for `audit`; the two calls do not overwrite each other's output.
