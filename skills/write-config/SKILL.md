---
name: write-config
description: Write, change, or check .runvolt.yml, the file that defines CI jobs for runvolt. Use when the user wants to add or edit a runvolt job, trigger, schedule, cache, or secret, move a workflow from another CI to runvolt, or fix a .runvolt.yml error.
---

# Write .runvolt.yml

`.runvolt.yml` sits at the root of the repository and defines its CI jobs.

```yaml
jobs:
  test:
    on: [push, pull_request]
    steps:
      - { name: Install, run: bun install --frozen-lockfile }
      - run: bun test
    cache:
      - { path: node_modules, key: bun.lock }
    timeout: 15m
  deploy:
    needs: [test]
    on: { push: { branches: [main] } }
    concurrency: production
    secrets: [DEPLOY_KEY]
    run: ./deploy.sh
  nightly:
    on: { schedule: "0 3 * * *", timezone: Asia/Seoul }
    run: bun run test:e2e
```

## Steps to follow

1. Read the existing `.runvolt.yml`, if there is one, and the project's own scripts (`package.json`, `Makefile`, other CI files). Use the commands the project already has.
2. Make the change. Unknown fields are errors, so use only the fields in the table below.
3. Pass the whole file to the `validate_config` tool of the `runvolt` MCP server, and fix what it reports. If that tool isn't available and the `runvolt` CLI is installed, run `runvolt validate`.
4. Tell the user what will start the job. A pushed change to a job with `on: push` takes effect on that same push.

## Job fields

A job needs either `run` or `steps`, not both. Everything else is optional.

| Field | Value |
| --- | --- |
| `run` | A script, run with `bash -eo pipefail`. Windows runners use Git Bash |
| `steps` | A list of `{ name, run }`. They run in order and stop at the first failure. `name` is optional |
| `on` | What starts the job. See [Triggers](#triggers). Without it, the job runs only when someone starts it or another job needs it |
| `branch` | The branch that schedules and manual runs use. Default: the repository's default branch |
| `needs` | Jobs in this file that must succeed first |
| `runs_on` | Labels the runner must have, all of them. Every runner has its OS (`linux`, `macos`, `windows`) and CPU (`x64`, `arm64`) as labels |
| `timeout` | Such as `30s`, `15m`, or `2h`, covering all steps together. Default: 1 hour |
| `env` | Environment variables |
| `secrets` | Names of secrets saved in the project settings. The job gets each one as an environment variable of the same name |
| `cache` | A list of `{ path, key }`. `path` is a folder in the repository, and it is reused while the files in `key` (one or a list) stay the same |
| `concurrency` | Jobs that share this name run one at a time |
| `slots` | How many of the runner's slots the job takes. Default: 1 |
| `workspace` | `job` (default) reuses the folder from this job's last run, `clean` starts in a new folder every time, and `{ path: /srv/app }` runs in a folder that is already on the runner, without a checkout |
| `github` | Permissions for a short-lived `GITHUB_TOKEN`, such as `{ contents: write }` |
| `aws` | The name of an AWS role registered in the project settings. The job gets temporary AWS credentials |

Job names use letters, digits, `-`, and `_`, up to 64 characters.

## Triggers

```yaml
on: [push, pull_request]                                # every push and pull request
on: { push: { branches: [main, "release/*"] } }         # only these branches
on: { pull_request: { branches: [main] } }              # pull requests into main
on: { schedule: "0 3 * * *", timezone: Asia/Seoul }     # five-field cron, UTC without timezone
on: { paused: true, push: {} }                          # keeps the trigger but doesn't start on its own
```

These work only when the project is connected to GitHub. Pull requests from forks don't run. Schedules use the file on the default branch.

## Things that are easy to get wrong

- **Each step is a new shell.** Files stay, but `cd`, `export`, and shell functions don't carry over. To pass values on, append `NAME=value` to the file `$GITHUB_ENV`, or a folder to `$GITHUB_PATH`.
- **Runners are the user's own machines.** Tools such as Node.js, Bun, or Docker have to be installed there already. Don't add steps that install them system-wide without asking.
- **Never put a secret's value in the file.** Write its name under `secrets` and ask the user to save the value in the project settings.
- **Deploy jobs** usually need `needs` on the tests, a `branches` filter, and a `concurrency` name, so that two deploys don't overlap.
- **Cache keys:** if a tool's version changes the result, add the file that sets the version to `key`, such as `[Cargo.lock, rust-toolchain.toml]`.
- **Not supported:** job matrices, passing artifacts or outputs between jobs, service containers, and running a job inside a container image. Write separate jobs or do the work inside one job, and tell the user about the difference.

## Built-in variables

Every job gets `BUILD_NUMBER`, `BUILD_URL`, `JOB_NAME`, `WORKSPACE`, `NODE_NAME`, `GIT_COMMIT`, `GIT_BRANCH`, and `CI=true`, with the same meaning as in Jenkins. `GITHUB_SHA`, `GITHUB_REF_NAME`, `GITHUB_REPOSITORY`, and `GITHUB_WORKSPACE` also exist, so most scripts from GitHub Actions work without changes. On pull requests, `CHANGE_ID` is the number and `CHANGE_TARGET` is the target branch.
