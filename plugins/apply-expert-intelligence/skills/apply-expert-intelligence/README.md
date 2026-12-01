# Apply Expert Intelligence

Version 0.1.0-alpha.3

A conversational builder for skills that use O'Reilly Expert Intelligence. It helps you go from "I'm not sure what to build" to a working skill that calls the O'Reilly Expert MCP at the steps where expert context adds value.

## What it does

- Asks what you're trying to accomplish, or whether you have an existing skill or workflow to extend. If your environment has memory or past context, it uses that to make its first question specific.
- Suggests starting points from the example skills in https://github.com/oreillymedia/expert-intelligence-skills if you want ideas. A fully custom skill is always an option.
- Asks what you can actually reach (data sources, internal docs, other MCP servers, other tools) before designing around anything.
- Summarizes the plan (goal, workflow, where Expert Intelligence is used, required connections, open questions) and waits for your go-ahead.
- Builds the skill in the format your environment uses, then points you to it and offers one way to test it.
- Knows what the MCP can retrieve (expert-guidance search with citations, and catalog search including live events), so it doesn't ask you where that data lives and it names the right tool for each step.
- Answers "what is Expert Intelligence?" only in terms it can verify, and points to the O'Reilly MCP guide: https://www.oreilly.com/online-learning/support/mcp-guide.html

Every skill it builds uses the O'Reilly Expert MCP. If a design doesn't need it, the builder helps you find where it would, or tells you it isn't a fit.

## Before you start

- O'Reilly Expert MCP access is needed for the skills it builds. See the MCP guide above to connect it.
- Nothing else is required. Come with a task or a rough idea; the builder helps you narrow it down.

## Install the builder

The folder is `apply-expert-intelligence`. It holds `SKILL.md`, plus this README and `FEEDBACK.md`. Keep `SKILL.md` directly inside the folder.

1. **Make the folder available to your AI tool.**
   - **Upload:** if your tool has a skills or customization page, upload the zip (or the folder) and make sure the skill is enabled.
   - **Copy:** if your tool reads skills from a folder, copy `apply-expert-intelligence` into that tool's skills directory, for one project or all projects. Check your tool's documentation for the location.
2. **Open a fresh session** so the tool picks it up.
3. **Check it's there.** Ask your tool to use "Apply Expert Intelligence". If it doesn't appear, make sure `SKILL.md` isn't inside a second, nested folder. If your organization manages your AI tool, you may need an administrator to allow custom skills.

Examples (locations change, so check your tool's documentation):

| Tool | Where it goes | Invoke |
|---|---|---|
| Claude.ai / Claude Desktop | Upload the zip in Customize > Skills and enable it | "Use Apply Expert Intelligence to help me with [task]" |
| Claude Code | `.claude/skills/apply-expert-intelligence/` (project) or `~/.claude/skills/apply-expert-intelligence/` (all projects) | `/apply-expert-intelligence` |
| Codex | `.agents/skills/apply-expert-intelligence/` | `$apply-expert-intelligence` followed by your task |

## Start

Any of these works:

> Use Apply Expert Intelligence. I want to build a skill for [task].

> Use Apply Expert Intelligence. I have a skill for [task] and want to add expert-grounded reasoning.

> Use Apply Expert Intelligence. I'm not sure where Expert Intelligence would help in my work.

## Use the result

The builder creates a skill and tells you where it is. Install it the way you installed the builder, then run it on a real task.

## Give feedback

Fill in `FEEDBACK.md` and return it, with any output you're happy to share, to the person who gave you this kit. Nothing is collected automatically. Redact private content.

This is an alpha. It hasn't been verified on every environment, so tell us what breaks.
