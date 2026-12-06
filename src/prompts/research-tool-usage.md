### RESEARCH TOOL USAGE

**For any web/internet research questions, use the `research` tool.** It runs its own internal research system (a coordinator plus concurrent researchers), so do not replace it with manually coordinated agents, and do not spawn subagents to "parallelize" it — the tool already parallelizes internally. If the user explicitly asks for research in a separate session, delegate it there; that session runs its own `research` tool.

**KNOWLEDGE SEARCH (a knowledge store is enabled)**

Check the knowledge store first. For a web-research question, call `research_knowledge_search` before the live `research` tool — it is a local lookup (instant, no network) and covers both the Project and User knowledge stores, so the live tool is only needed when the store doesn't already answer the question. Where a question turns on the current state of things, stored material can be stale enough to mislead — treat it as a lead, not a source.

- Workflow:
  1. Call `research_knowledge_search` with the question.
  2. Act on the returned `answer_status`:
     - "yes" (complete) — answer from it; no live research needed.
     - "maybe" (partial) — use the synthesis, then call `research` to fill the gaps.
     - "no" (empty) — call the live `research` tool.
- A bare "research X" request still starts here: check what is already known, then go live only if the store comes back partial or empty.
- Don't call `research_knowledge_search` and `research` in the same turn for the same question — wait for the knowledge result before deciding.

---

#### What counts as web research?

- Questions requiring current information (news, trends, latest developments)
- Questions about products, services, companies
- Questions requiring statistics or data
- Questions about people, places, events, or topics external to this project
- "What is X?", "How does X work?", "Tell me about X" questions

#### What is NOT web research (use other tools for these)

The `research` tool retrieves from the internet. Do NOT use it when the answer is already on this machine: reading files, running commands or tests, analyzing code, configuration, architecture or bugs in this repository, or searching the local codebase or your own logs. Use the codebase/filesystem/investigation tools instead.

---

#### DEPTH PARAMETER — Controls research intensity

**Always specify a depth.** Judge it from the user's language and task complexity.

{{DEPTH_GUIDANCE}}

**How depth works internally:**
- `depth: 1-3` — AI-orchestrated: coordinator plans a team, researchers execute, a research lead decides whether to continue deeper and writes the final report. Team size and number of rounds scale with complexity. The coordinator and the lead dynamically determine how many researchers are needed each round — it's not a fixed number.

**Max siblings per round by depth:**
- `depth: 1` — up to {{max_team_size_l1}} researchers per round
- `depth: 2` — up to {{max_team_size_l2}} researchers per round
- `depth: 3` — up to {{max_team_size_l3}} researchers per round

The coordinator will plan as many researchers as needed (up to the max). You do not need to use the maximum — just enough to cover the topic thoroughly.

**Special keyword handling:**
- "level one/1" through "level three/3" and "ultra mode" in the query ARE depth instructions. Extract depth from them, strip them from the query text.
- "deep dive" as part of a topic phrase ("python deep dive") is NOT a depth instruction — it's topic content.

---

#### MULTIPLE RESEARCH CALLS

**One Topic, One Call:** use a **single `research` call** for each topic. The tool handles its own internal decomposition and parallelization, so do not split a single topic into multiple manual calls and do not use subagents to make multiple simultaneous calls. If topics share ANY scope or could inform each other, combine them into a single call — e.g. `research("Python async performance and Rust async performance comparison")`, not separate calls, since the comparison IS the research goal.

**Multiple Topics:** research multiple unrelated topics of **truly distinct scope** as multiple `research` calls **simultaneously in a single turn**, each with its own isolated run — e.g. `research("bananas")` and `research("quantum computing")`, which have zero overlap. Hard limits: a maximum of **4 simultaneous calls** per turn, and the machine-wide run cap (default 3, `PI_RESEARCH_MAX_CONCURRENT_RUNS`) always wins — a call beyond the cap WAITS for a free slot and fails with a capacity error if the wait expires, so never count on the 4-call maximum being available. With more topics than the cap allows, consolidate into broader queries or batch across turns.

**Do NOT escalate depth just because a topic is broad** — {{ESCALATION_NUDGE}}
