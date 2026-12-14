# 6. Pinning a reusable definition

**Shows:** calls pinned to a full commit SHA, a branch, and a tag.

**Run:** start the `06 Pinning` pipeline from TeamCity.

**Expected:** all three calls resolve `shared/checks.yml` and complete. `byCommit` uses the full source commit recorded below, `byBranch` follows `main`, and `byTag` uses `v1.0`. The pinned commit is `44f4b1805c496872bf9edb0c092b1668275095cf`. The branch and tag references can move independently of the pinned commit.
