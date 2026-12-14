# YAML that is not a Pipeline

**Shows:** the source file is valid YAML but has no TeamCity Pipeline jobs.

**Run:** Push `08-failures/non-pipeline-yaml/pipeline.yml` to the shared `08 Failure Cases` pipeline and start it. See [failure-case instructions](../README.md#8-readable-preparation-failures).

**Expected result:** Preparation reports that the referenced YAML is not a valid Pipeline definition.
