---
name: write-config
description: Write, change, or check .runvolt.yml, the file that defines CI jobs for runvolt. Use when the user wants to add or edit a runvolt job, trigger, schedule, cache, or secret, move a workflow from another CI to runvolt, or fix a .runvolt.yml error.
---

# Write .runvolt.yml

`.runvolt.yml` sits at the root of the repository and defines its CI jobs. The `runvolt` MCP server that comes with this plugin has the current guide to it.

1. Call `get_job_guide` before you write or edit the file, and follow it. It lists every field and trigger, the steps to follow, and what to check before pushing. Skip this if you already loaded the server's `create-job` skill, which is the same text.
2. Call `get_project` to see which secrets, AWS roles, and runner labels exist, so that the job uses real names.
3. Pass the whole file to `validate_config`, and fix what it reports.

Unknown fields are errors, so don't fill in fields from memory or from another CI's syntax.

No tool saves a job. The file goes through the repository's own review.

## When the tools aren't there

Ask the user to open `/mcp` in Claude Code, choose the runvolt server, and sign in. "Read results and logs" is enough for writing jobs. If they can't sign in now, work from the jobs already in the file, check it with `runvolt validate` if the `runvolt` CLI is installed, and say what you couldn't check.
