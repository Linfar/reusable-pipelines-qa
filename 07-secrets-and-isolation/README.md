# 7. Secret input and caller-scope isolation

**Shows:** an explicitly passed secret input and a caller-only parameter that is not part of the called definition's declared inputs.

**Run:** configure the TeamCity project password parameter `demoSecret` with a disposable value, then start `07 Secrets and Isolation`.

**Expected:** the shared job reports that the secret was received without printing it. Its log shows `teamcity.pipeline.call.output.outerScopeProbe` as undefined; the callee did not receive the caller-only `outerOnly` value. Never put the secret value in YAML or logs.
