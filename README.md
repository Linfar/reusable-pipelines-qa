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

The `no-repository-access` failure intentionally references the private repository without credentials. It is expected to fail. Do not put credentials in these files.
