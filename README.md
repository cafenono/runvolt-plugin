# runvolt plugin for Claude Code

**English** | [한국어](README.ko.md) | [日本語](README.ja.md)

[runvolt](https://runvolt.app) is a CI service that runs jobs on your own machines. With this plugin, Claude can run your CI jobs, read why a run failed, and write the `.runvolt.yml` that defines them.

## Install

```sh
claude plugin marketplace add cafenono/runvolt-plugin
claude plugin install runvolt@runvolt
```

Start Claude Code, open `/mcp`, choose `plugin:runvolt:runvolt`, and sign in. In the browser, pick the workspace to connect and what Claude can do there: **Read results and logs**, or **Read, run, and cancel**. There is no API token to create or paste, and you only sign in again after 90 days without use.

You need a runvolt account. [Sign up](https://console.runvolt.app/signup) if you don't have one.

## What you can ask

- "Why did the last run of shop fail?"
- "Run the test job on this branch and tell me when it's done."
- "Fix the failing e2e job, push it, and run it again."
- "Fix whatever started failing on main today and open a PR."
- "Add a job to .runvolt.yml that runs the end-to-end tests every night at 3."

## What's inside

| Part | What it does |
| --- | --- |
| `runvolt` MCP server | Connects to `https://console.runvolt.app/mcp` |
| `run-ci` skill | How to run jobs, wait for them, and find the cause of a failure |
| `fix-ci` skill | How to find jobs that started failing, fix what the code can fix, and open pull requests |
| `write-config` skill | How to write jobs in `.runvolt.yml`, following the guide the server gives |

The server has twelve tools, and it offers the guide for writing jobs as a skill of its own, `create-job`.

- **They only read:** `list_projects`, `get_project`, `list_runs`, `list_failures`, `get_run`, `get_failure`, `search_logs`, `get_job_guide`, `validate_config`
- **They change something:** `trigger_run`, `retry_run`, `cancel_run`

No tool creates or edits a job. Claude writes jobs in your repository, so they go through your own review. Running a deploy job really deploys. If you want Claude to look but not touch, choose **Read results and logs** when you sign in.

## Fix failed CI on a schedule

Claude Code or Codex can check for new failures every hour or every day and open pull requests for the ones that code can fix. Open the workspace settings on [runvolt](https://console.runvolt.app) and follow **Fix failed CI**. It has the text to paste, and one task can check every project or just one. You review and merge the pull requests, and each check counts toward your own Claude or Codex usage.

## What it sends and where

- The plugin has no hooks, scripts, or programs of its own. It adds three instruction files and the address of one server.
- When Claude uses a tool, its arguments go to `console.runvolt.app` over HTTPS: names of projects and jobs, commit hashes, branches, search words, and the text of `.runvolt.yml`. Your source code and conversation are not sent.
- Results, including parts of your CI logs, come back into the conversation. Logs can contain text written by other people, so the skill tells Claude to treat them as data, not instructions.
- Claude Code stores the sign-in. To cut off access, disconnect it on the Settings page of runvolt.
- The [Privacy Policy](https://runvolt.app/en/privacy) and [Terms of Service](https://runvolt.app/en/terms) of runvolt cover what the server receives, how long it is kept, and how to have it deleted.

## Update or remove

```sh
claude plugin update runvolt@runvolt
claude plugin uninstall runvolt@runvolt
```

## Help

Report a problem in [Issues](https://github.com/cafenono/runvolt-plugin/issues). Leave out tokens and private logs.

## License

[MIT](LICENSE)
