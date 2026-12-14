# 9. Status propagation

Each caller has a following `Publish` job with `run-job-if-upstream-fails: true`. The demo has one shared `09 Status Propagation` pipeline. Push one case YAML to it and start it before selecting another case. From the public repository root:

```sh
teamcity pipeline push <status-pipeline-id> 09-status-propagation/failed/pipeline.yml
teamcity run start <status-pipeline-id> --no-push
```

Find the pipeline ID in the demo's `Reusable Pipelines QA` project. Replace `failed` with a case directory below. For the cancellation case, cancel the active `checks/Long` run from the run view.

- [Cancelled inner job](cancelled/README.md)
- [Inner job failed to start](failed-to-start/README.md)
- [Inner job failed](failed/README.md)
