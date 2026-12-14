# 8. Readable preparation failures

These eight pipelines intentionally fail during reusable-definition preparation. Run them one at a time; preparation stops before application jobs start.

- [Cycle A → B → A](cycle/README.md)
- [Missing required input](missing-required-input/README.md)
- [Wrong input name](wrong-input-name/README.md)
- [Wrong input type](wrong-input-type/README.md)
- [Bad repository URL](bad-url/README.md)
- [Missing file at pinned revision](missing-file/README.md)
- [Non-Pipeline YAML](non-pipeline-yaml/README.md)
- [No private-repository access](no-repository-access/README.md)

The exact problem wording depends on the TeamCity build. The missing-file case is pinned to commit `44f4b1805c496872bf9edb0c092b1668275095cf`.
