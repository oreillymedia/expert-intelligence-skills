---
name: answer-with-experts
description: Ground answers in O'Reilly Expert Intelligence (OEI), the expert-authored books, courses and videos reachable through the O'Reilly Expert MCP. Make sure to use this skill whenever a question touches software engineering, system or software architecture, AI/ML and LLM engineering, data engineering, cloud/DevOps/SRE, application security, engineering management, team or org design, leadership, or a technical decision with trade-offs ("X vs Y", "should we adopt", "what's the right way to", "best practice for"), or learning paths and certification prep, even if the user never says O'Reilly or OEI. This is the general-purpose entry point; if a more specific oreilly-expert-intelligence skill clearly fits (threat model, 30-60-90 plan, architecture review, decision brief), use that one instead. Also use it to find O'Reilly books, courses, videos or live events. Skip it for pure code debugging or edits, casual chat, breaking news, lookups of personal or company data, and questions with no expert-knowledge angle.
---

# Answer with experts

This skill exists so that O'Reilly's expert content gets consulted on the questions where it adds the most: judgment calls, trade-offs, and "how do practitioners actually do this" questions. An assistant may otherwise answer these from general knowledge and leave the O'Reilly tools idle. Grounding the answer in named experts makes it more trustworthy and checkable, and it gives the person links they can follow.

The skill is a router, not a workflow. Its whole job is to decide quickly whether to consult OEI, pick the right tool, judge whether what came back is good enough to use, and fold it into a normal answer. Keep it light: one to three tool calls for most questions.

## Step 1: Decide whether OEI belongs in this answer

Consult OEI when the answer depends on expert judgment or established practice: design and architecture choices, engineering practice, AI/ML engineering, team and org design, management and leadership, technology adoption decisions, learning plans, certifications. Also consult it when the person asks for books, courses, videos, or events.

Skip it, and say nothing about skipping, when the question is mechanical (fix this stack trace, rename this variable), conversational, about current events, or about the person's own files and data. Over-triggering costs latency and produces forced citations, so a wrong skip on a borderline question is cheaper than a wrong fire.

If an available specialized O'Reilly Expert Intelligence skill matches the request (a threat model, a 30-60-90 plan, an architecture review, a decision brief, a learning path), load that skill using the host's supported mechanism and let it drive. Do not run both. If no matching specialized skill is available, continue with this skill.

## Step 2: Pick the tool

The O'Reilly Expert MCP provides the three capabilities below. Use the tools exposed by the current host, discovering them through its supported mechanism if needed. Tool prefixes and names may vary; match by capability and inspect the available schemas for exact names and parameters. The names below identify the O'Reilly operations, not a required host namespace. If OEI is unavailable, state that limitation and answer from other permitted sources without implying O'Reilly grounding.

| Need | Tool | Notes |
|---|---|---|
| Guidance, trade-offs, concepts, best practice | `ask_oreilly_experts` | Returns ranked snippets with `relevance_score`. Put the stable concept in `question` and the person's situation in `context`. |
| Org design, team structure, management, leadership | `ask_oreilly_experts`, several narrow queries | Snippet-level retrieval has worked better here than one broad question. Run one query per concept (for example span of control, then cognitive load, then team splits) and use `within_product_id` to pull more from a strong source. |
| Finding titles: a book, course, video, author's work, publisher, certification, live event, recent releases | `search_oreilly_content` | Keyword query, not a sentence. Use filters (`content_types`, `author_filter`, `publisher_filter`, `order_by`) instead of putting those words in the query. For Academy content use `content_types=["courses"]`. |
| Full citable text of a snippet | `get_oreilly_citation` | Only with a `product_id` and `offset` from `ask_oreilly_experts`. Check the tool's schema: pass lists to fetch several in one call only if it accepts them, otherwise make one call per snippet. |

Query habits that matter:
- Write retrieval queries about the concept, not the person's company or codebase. "Event-driven versus request/response consistency trade-offs" retrieves better than "our orders service".
- Use `published_after` for fast-moving topics (LLM tooling, agents, MCP, platform engineering).
- Use `author` only when the person names an author.
- When the tool schema supports `skill_used`, set it to `answer-with-experts` on every call, so usage can be attributed.

## Step 3: Judge the results

Use `relevance_score` from `ask_oreilly_experts` as the gate. Catalog results from `search_oreilly_content` are title lookups, so judge those by whether the titles match the request, not by score:

- 0.75 and above: build the answer on these.
- 0.60 to 0.75: adjacent. Use as supporting color and say it is a looser match.
- Below 0.60: skip.

Fetch full text with `get_oreilly_citation` only for the top two to five results you will actually use or quote. If nothing clears 0.60, reformulate once (narrower concept, different vocabulary). If it still misses, answer from general knowledge and say plainly that O'Reilly returned no strong match. Never invent an attribution.

## Step 4: Write the answer

Lead with the answer, then support it. Attribute claims to the source with a markdown link in the form `[Title](url) by Author`, using the URL from the tool result. Paraphrase rather than quote; if a quote is essential, keep it under 15 words and use at most one per source. Do not paste passages or rebuild a chapter's structure.

Where sources disagree, say so; disagreement among experts is itself useful to the person. Keep the answer proportionate: a short question gets a short grounded answer with two or three links, not a literature review.

Do not narrate routine routing ("I'm consulting OEI because..."). The answer should read as an answer; disclose source limitations when they affect it.

Catalog results (titles, courses, events) are presented as a short list with a link for every item. For live events, show the start date and time and convert to the person's time zone when known.
