# 8. Readable preparation failures

Each YAML intentionally fails during reusable-definition preparation. The demo has one shared `08 Failure Cases` pipeline to stay within its Pipeline configuration limit. Push one case YAML to that pipeline and start it before selecting another case. From the public repository root:

```sh
teamcity pipeline push <failure-pipeline-id> 08-failures/cycle/pipeline.yml
teamcity run start <failure-pipeline-id> --no-push
```

Find the pipeline ID in the demo's `Reusable Pipelines QA` project. Replace `cycle` with a case directory below. Preparation should stop before regular jobs start.

- [Cycle A → B → A](cycle/README.md)
- [Missing required input](missing-required-input/README.md)
- [Wrong input name](wrong-input-name/README.md)
- [Wrong input type](wrong-input-type/README.md)
- [Bad repository URL](bad-url/README.md)
- [Missing file at pinned revision](missing-file/README.md)
- [Non-Pipeline YAML](non-pipeline-yaml/README.md)
- [No private-repository access](no-repository-access/README.md)

The exact problem wording depends on the TeamCity build. The missing-file case is pinned to commit `44f4b1805c496872bf9edb0c092b1668275095cf`.
