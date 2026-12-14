# 8. Readable preparation failures

**Shows:** eight independent invalid-call cases. They are separate pipelines because definition preparation stops before jobs start when a call is invalid.

**Run:** start one pipeline at a time: `08 Cycle`, `08 Missing Required Input`, `08 Wrong Input Name`, `08 Wrong Input Type`, `08 Bad URL`, `08 Missing File`, `08 Non-Pipeline YAML`, or `08 No Repository Access`.

**Expected:** each run fails during preparation with a build problem that identifies the call or source problem without exposing input values. The cycle case identifies the recursive call path; the private-source case reports inaccessible repository/file access. The missing-file case is pinned to commit `44f4b1805c496872bf9edb0c092b1668275095cf` so its source revision stays fixed. The exact wording depends on the server build.
