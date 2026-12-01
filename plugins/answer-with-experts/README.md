# Answer with Experts

Version 0.1.0-alpha.1

A general-purpose router that grounds answers in O'Reilly Expert Intelligence. When a question calls for expert judgment, it consults the O'Reilly Expert MCP, checks that what came back is relevant, and folds the result into a normal answer with links to the sources. You don't need to mention O'Reilly for it to fire.

## What it does

- Decides whether a question benefits from expert content: design and architecture choices, engineering practice, AI/ML and data engineering, cloud/DevOps/SRE, security, team and org design, leadership, technology adoption, learning paths, certification prep. It skips mechanical, conversational, news, and personal-data questions without comment.
- Hands off to a more specific O'Reilly Expert Intelligence skill (threat model, 30-60-90 plan, architecture review, decision brief, learning path) when one clearly fits, and doesn't run both.
- Picks the right MCP tool: `ask_oreilly_experts` for guidance and trade-offs, `search_oreilly_content` for finding books, courses, videos, authors, and live events, and `get_oreilly_citation` for the full text of the few snippets it uses.
- Gates results by relevance score. It builds on strong matches, labels looser ones as such, drops weak ones, and reformulates once if nothing clears the bar.
- Writes the answer first, then supports it. Sources are cited as `[Title](url) by Author`, paraphrased rather than pasted. It points out where experts disagree.
- Is honest when O'Reilly has no strong match: it answers from general knowledge and says so. It never invents an attribution.
- Keeps it light: one to three tool calls for most questions.

## Before you start

- O'Reilly Expert MCP access is required. See the MCP guide to connect it: https://www.oreilly.com/online-learning/support/mcp-guide.html
- Results can depend on your O'Reilly entitlement. If OEI is unavailable, the skill says so rather than implying O'Reilly grounding.

## Install

The folder is `answer-with-experts`. It holds `SKILL.md` and this README. Keep `SKILL.md` directly inside the folder.

1. **Make the folder available to your AI tool.**
   - **Upload:** if your tool has a skills or customization page, upload the zip (or the folder) and make sure the skill is enabled.
   - **Copy:** if your tool reads skills from a folder, copy `answer-with-experts` into that tool's skills directory, for one project or all projects. Check your tool's documentation for the location.
2. **Open a fresh session** so the tool picks it up.
3. **Check it's there.** Ask a question it should catch (see below). If it doesn't fire, make sure `SKILL.md` isn't inside a second, nested folder. If your organization manages your AI tool, you may need an administrator to allow custom skills.

Examples (locations change, so check your tool's documentation):

| Tool | Where it goes | Invoke |
|---|---|---|
| Claude.ai / Claude Desktop | Upload the zip in Customize > Skills and enable it | Ask a question; it triggers on its own |
| Claude Code | `.claude/skills/answer-with-experts/` (project) or `~/.claude/skills/answer-with-experts/` (all projects) | `/answer-with-experts` or just ask |
| Codex | `.agents/skills/answer-with-experts/` | `$answer-with-experts` followed by your question |

## Try it

> Event-driven or request/response for our order service? What do experts say about the consistency trade-offs?

> How should I think about span of control as my team grows from 8 to 15?

> What are good O'Reilly courses to prep for the AWS Solutions Architect exam?

> Are there any live events on platform engineering coming up?

## What it won't do

- Debug or edit your code, chat casually, cover breaking news, or look up your personal or company data.
- Replace a specialized skill when one fits. It defers to it.

## Give feedback

Send what you tried, what you expected, and what happened (redact private content) to the person who gave you this skill. Nothing is collected automatically.

This is an alpha. It hasn't been verified on every environment, so tell us what breaks.
