# Reusable Pipelines QA examples

Small, runnable YAML examples for TeamCity reusable Pipelines. Every case has a README with the purpose, run instructions, and expected result. The public fixtures cover supported GitHub repository URLs; the private-source success example is in the separate private repository.

## Cases

1. [Simple call](01-simple-call/README.md)
2. [Declared outputs](02-outputs/README.md)
3. [Two calls with scoped outputs](03-repeat-call/README.md)
4. [Nested output forwarding](04-nested-output/README.md)
5. [Same job IDs in caller and callee](05-prefixed-ids/README.md)
6. [Commit, branch, and tag pinning](06-pinning/README.md)
7. [Secret input and caller-scope isolation](07-secrets-and-isolation/README.md)
8. [Readable preparation failures](08-failures/README.md)
9. [Status propagation](09-status-propagation/README.md)

The [no-repository-access](08-failures/no-repository-access/README.md) case targets `Linfar/ci-demo-project`, a private repository outside the configured GitHub App installation, so it is expected to fail. The successful private-source walkthrough uses [`Linfar/reusable-pipelines-private-qa`](https://github.com/Linfar/reusable-pipelines-private-qa). Do not put credentials in these files.

## Running the examples in the demo

The demo has one shared `08 Failure Cases` pipeline and one shared `09 Status Propagation` pipeline. Push one case YAML to the matching pipeline, then start that pipeline. Run failure and status cases one at a time so their results remain easy to identify. From this repository's root:

```sh
teamcity pipeline push <failure-pipeline-id> 08-failures/cycle/pipeline.yml
teamcity run start <failure-pipeline-id> --no-push
teamcity pipeline push <status-pipeline-id> 09-status-propagation/failed/pipeline.yml
teamcity run start <status-pipeline-id> --no-push
```

Find the two pipeline IDs in the demo's `Reusable Pipelines QA` project. Replace each YAML path with the case you want to run. The seven success examples each have their own pipeline. The private-source example and repository credential setup are documented in the private repository.
