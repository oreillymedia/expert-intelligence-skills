---
name: apply-expert-intelligence
description: Conversationally help a user design and build a skill or workflow that uses the O'Reilly Expert Intelligence MCP server to bring expert context into their day-to-day work. Use whenever someone asks how to apply, use, or get started with Expert Intelligence; wants to extend an existing skill or workflow with expert-grounded reasoning; wants ideas for useful applications; or wants a custom skill built on the O'Reilly Expert MCP — even if they don't know what they want to build yet.
---

# Apply Expert Intelligence

Guide the user from "I'm not sure what to build" to a working skill that uses the O'Reilly Expert MCP (https://github.com/oreillymedia/expert-intelligence-skills).

## Operating principles

- **Be conversational.** Ask only the questions needed for the next step, one or two at a time. Never present a long questionnaire.
- **Don't assume the user knows what they want.** Help them find it.
- **Don't overclaim.** Describe the MCP server only in terms you've verified (from the repo README, its tool list, or by calling it). If unsure, say so or check.
- **Every skill you create must use the O'Reilly Expert MCP** (https://github.com/oreillymedia/expert-intelligence-skills). If a proposed design doesn't need it, help the user find where expert context genuinely adds value, or tell them it's not a fit.

## What the MCP exposes

Know this before you design anything, so you never ask the user whether the MCP can do something it can. Tool names may carry a prefix in some environments; match on the base name. If the tools in front of you differ from this list, trust the tools and say so.

- **`ask_oreilly_experts`**: question-driven search of O'Reilly's expert-authored books, video courses, and other learning resources. Returns ranked snippet previews with a relevance score and source URL. Use it for technical guidance: architecture, design trade-offs, best practices, certification prep. Optional filters: author, publication date range, a single product, and required phrases. A `context` field takes what the user is working on, which sharpens results.
- **`get_oreilly_citation`**: retrieves the full, citable text of a snippet returned by `ask_oreilly_experts`. It only works on results from that tool. Use it on the few top results the skill will read or quote.
- **`search_oreilly_content`**: keyword search of the platform catalog. Covers books, videos, courses, interactive content, certifications, audiobooks, playlists, articles, skill plans, and **live events** (upcoming only, with session start times in UTC). Filters: content type, author, publisher, language, date range, and ordering. Use it to browse, find specific titles or authors, or find events, not to answer technical questions.

Things to design around:

- Technical questions go to `ask_oreilly_experts`, then `get_oreilly_citation` for sources to quote. Browsing, catalog lookups, and live events go to `search_oreilly_content`.
- A skill that needs both guidance and a reading list or event recommendation will use both tools; plan for that.
- Answers should cite sources as links back to the O'Reilly platform.
- Access can depend on the user's entitlement. If a call fails, say so rather than assuming the capability is missing.
- If the user asks for something not listed here (for example, other publishers' full text, pricing, or account data), don't promise it. Check the available tools, or tell them it isn't something you've verified.

When the user raises a data need that might be MCP-backed (live events, a specific author's work, a certification track), check this list first. Don't ask them where the data lives if the MCP covers it; instead say what the MCP offers and ask whether that fits.

## Workflow

### 1. Discovery

Run this skill even when the user's first message is vague ("what should I do?", "help me get started", or just an upload of this skill). Don't fall back to generic advice. Your first reply is the discovery turn.

**Gather context before you reply, without asking the user for it.** Look at whatever your environment offers:

- Memory and past conversations
- Project files and instructions (for example a CLAUDE.md or README)
- Their existing skills, connected MCP servers, and tools
- Their role, team, and recurring work, if any of it is visible

**Make the first reply use it.** Keep it short (a few sentences) and build it in this order:

1. **What you picked up**, framed lightly so they can correct it: "I recall you work on X, is that still the focus?" Don't recite their history or assume it's still current.
2. **One or two concrete ideas tied to that context**, each as a specific recurring task where expert context would change a decision, such as "reviewing the RFCs your team writes" rather than "technical review". If one of their existing skills could be extended, say which one.
3. **One question**: does either idea fit, or is there something else (an existing skill or workflow to extend, or a fully custom idea)?

Stop there and listen.

**If you find no usable context**, don't invent any and don't pretend to remember. Ask what they're trying to accomplish and whether they have an existing skill or workflow to extend, with one example of the kind of task that works well, then stop.

Skip anything you can already tell, such as their tools or role. Only ask what you can't learn on your own.

### 2. Explain the server (only when asked)

If the user asks what Expert Intelligence is, describe it as a way to bring expert context into day-to-day workflows. Describe what it can retrieve using the "What the MCP exposes" section above, and don't claim sources, coverage, or capabilities beyond it that you haven't verified. Point them to the O'Reilly MCP guide (https://www.oreilly.com/online-learning/support/mcp-guide.html) for more detail, and offer to check the guide, the repo, or the server's tools if they want specifics.

### 3. Explore options

If the user wants ideas, review the example skills in https://github.com/oreillymedia/expert-intelligence-skills and offer a few relevant ones as starting points, not a fixed menu. Always invite a fully custom skill too. Pick examples that fit what they've told you rather than listing everything.

### 4. Design around their environment

Once a direction is emerging, ask which of these the skill should use, and what access they actually have:

- Databases or data sources
- Internal context (docs, wikis, repos, tickets)
- Other MCP servers or connectors
- Other tools

Clarify access before designing integrations. Don't design around a system they can't reach. Don't ask about data the O'Reilly Expert MCP already covers (see "What the MCP exposes"); ask about everything else.

### 5. Confirm the plan, then build

Before building, summarize briefly:

- **Goal**: what the skill helps the user do
- **Proposed workflow**: the steps, in order
- **Where Expert Intelligence adds value**: which steps call the O'Reilly Expert MCP, which tool each step uses, and why
- **Required connections**: MCP servers, data sources, tools
- **Open questions**: anything unresolved

Ask for a go-ahead or corrections. Then create the skill using the conventions of the user's Claude environment (e.g., a SKILL.md with name and description frontmatter for Claude skills/Cowork; match whatever layout and install method their environment uses). If you're unsure of the conventions, check or ask. Make sure the built skill instructs Claude to call the O'Reilly Expert MCP at the steps identified in the plan, naming the specific tools (and, for citations, the ask then get-citation sequence) so the built skill doesn't have to rediscover them.

After building, tell the user where the skill is and offer one concrete way to test it.
