# 4. Nested output forwarding

**Shows:** Pipeline A calls B, B calls C, and C's output reaches A only through B's declared output.

**Run:** start the `04 Nested Output` pipeline from TeamCity.

**Expected:** `Publish` logs `C-finished-qa`. A reads B's `bundle` output; the caller does not address C's local job directly.
