# No access to a private repository outside the app grant

**Shows:** a caller requests a pipeline from `Linfar/ci-demo-project`, a private repository that is not included in the GitHub App installation. The app installation is limited to `Linfar/reusable-pipelines-private-qa`.

**Run:** Push `08-failures/no-repository-access/pipeline.yml` to the shared `08 Failure Cases` pipeline and start it. See [failure-case instructions](../README.md#8-readable-preparation-failures).

**Expected result:** Preparation cannot read `.teamcity.yml` because TeamCity's GitHub App has no access to `Linfar/ci-demo-project`. The [private-source success walkthrough](https://github.com/Linfar/reusable-pipelines-private-qa) uses the repository included in the app installation.
