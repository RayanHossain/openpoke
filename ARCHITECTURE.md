# Architecture

A map of OpenPoke: what each folder does, how a request moves through the system, and the parts that are easy to lose track of. For setup, see the [README](README.md).

## The big picture

OpenPoke has two running processes and two offline toolkits:

- **`web/`**: a Next.js chat UI. The browser only talks to Next's own API routes, which forward every call to the Python server.
- **`server/`**: a FastAPI backend. A single user-facing **interaction agent** talks to you and hands work to persistent **execution agents** (`ea_1`, `ea_2`, …) that use Gmail (through Composio) and reminders ("triggers"). Every LLM call goes through OpenRouter.
- **`routing_eval/`**: an offline research harness that compares three ways of routing a request to the right agent. The running app does not use it.
- **`tests/`**: an offline pytest suite that runs against a sandboxed copy of `server/`.

```mermaid
flowchart LR
  subgraph Browser
    UI["web/ chat UI<br/>(page.tsx, components/)"]
  end
  subgraph Next["web/app/api (Next route handlers)"]
    Proxy["proxy to PY_SERVER_URL<br/>(default :8001)"]
  end
  subgraph Server["server/ (FastAPI)"]
    Routes["routes/<br/>/api/v1/*"]
    IA["Interaction agent<br/>agents/interaction_agent"]
    EA["Execution agents ea_N<br/>agents/execution_agent"]
    Reg["Agent registry + routing cards<br/>services/execution"]
    Conv["Conversation log + summaries<br/>services/conversation"]
    Gmail["Gmail via Composio<br/>services/gmail"]
    Trig["Triggers (reminders)<br/>services/triggers"]
    Sched["TriggerScheduler<br/>(every 10 s)"]
    Watch["Important-email watcher<br/>(every 60 s)"]
    LLM["openrouter_client"]
    Data[("server/data/<br/>runtime state, gitignored")]
  end
  UI --> Proxy --> Routes
  Routes --> Conv --> IA
  IA -- "reads cards, picks ea_N" --> Reg
  IA -- "dispatch" --> EA
  EA -- "batched results" --> IA
  EA --> Gmail
  EA --> Trig
  EA -- "records what it owns" --> Reg
  Sched -- "fires due trigger as its owner" --> EA
  Watch -- "important email" --> IA
  Watch --> Gmail
  IA & EA & Watch --> LLM
  Reg & Conv & Trig & Gmail --> Data
  UI -. "polls chat history" .-> Proxy
```

## Folders

| Path | What it is |
|---|---|
| `server/server.py`, `app.py`, `config.py` | Entry point (`python -m server.server`), app wiring, settings. `app.py` starts and stops the trigger scheduler and email watcher. |
| `server/routes/` | Thin HTTP layer under `/api/v1` (`chat`, `gmail`, `meta`). Delegates to services. |
| `server/models/` | Pydantic request and response schemas. |
| `server/openrouter_client/` | The only LLM gateway. Every model call in the server goes through it. |
| `server/agents/interaction_agent/` | The user-facing agent: system prompt, prompt assembly (history plus routing cards), tool loop, and its tools (`send_message_to_user`, `send_message_to_agent`, `create_agent`). |
| `server/agents/execution_agent/` | Worker agents: runtime, the **batch manager** that runs agents and reports back to the interaction agent, end-of-run report parsing. |
| `…/execution_agent/tools/` | Direct tools: Gmail actions, triggers, and the tool registry. |
| `…/execution_agent/tasks/search_email/` | A tool that runs its own nested LLM loop to search Gmail. |
| `server/services/conversation/` | The user↔assistant transcript (`log.py`), the chat entry point, and `summarization/` (rolling "working memory" that keeps the prompt bounded). |
| `server/services/execution/` | Agent identity and memory: **registry** (IDs, owned keys, briefs), key extraction, **routing cards**, per-agent journals. `roster.py` is a legacy shim. |
| `server/services/gmail/` | Composio Gmail client, email parsing, the importance classifier and watcher, seen-email store. |
| `server/services/triggers/` + `trigger_scheduler.py` | Reminders owned by an `agent_id`, stored in SQLite, fired by the scheduler. |
| `server/services/routing/` | The RAG router. **Used only by `routing_eval/`**; the running server never imports it. |
| `server/data/` | Runtime state, created on first run and gitignored. See "Where state lives". |
| `web/app/page.tsx`, `web/components/` | The single chat page, Settings modal (Gmail connect, timezone), and chat components. |
| `web/app/api/` | Route handlers that proxy to the Python server (`chat`, `chat/history`, `gmail/*`, `timezone`). |
| `routing_eval/` | Eval harness: generates synthetic "worlds" (`catalog`, `generator`, `schema`), renders them for each router (`views`), runs paid or free rounds (`tier_a`, `round2`, `smoke`, `briefs_lite*`), and scores them (`scorer`, `analysis`, `posthoc*`, `headlines`). |
| `tests/` | Offline suite. `harness.py` and `conftest.py` sandbox a temp copy of `server/` with a scripted LLM and fake Gmail. |
| `scripts/` | `setup_routing_eval_baseline.sh` (checks out the original 5b5f635 for comparison) and `eval_scenarios.py`. |
| `docs/` | Write-ups (`routing-changes-detailed.md`, `tests-*.md`, `demo-old-vs-new.md`), the eval README and INDEX in `docs/routing-eval/`, and committed raw results in `docs/evaluation-data/`. |

### Test groups

| Pattern | Purpose |
|---|---|
| `test_spec_*.py` | Spec tests for ID-based routing (decision D-004): registry, keys, cards, tools, reports, prompts, create token. |
| `test_f*.py` | Characterization tests named after findings (F4, F7, F23, F33, F34, F37/F31). **For findings still open, these pass while the bug exists**, so read the routing summary printed at the end of the run. |
| `test_routing_eval_*.py` | Tests for the eval harness: worlds, fairness, labels, scoring, recording, headline numbers, baseline. |
| `tests/compare/`, `demo_alice_e2e.py`, `eval_routing_compliance.py` | Live, opt-in tools that make real model calls. pytest does not collect them. |

## How things flow

### A chat message

1. `ChatInput` → `page.tsx` sends `POST /api/chat`.
2. `web/app/api/chat/route.ts` forwards it to `POST /api/v1/chat/send`.
3. `server/routes/chat.py` → `chat_handler.handle_chat_request()` starts an interaction-agent turn in the background and **returns `202` with an empty body**.
4. `interaction_agent/runtime.py` logs the message, then builds the prompt: history, routing cards in `<active_agents>`, and the new message.
5. It runs a tool loop (up to 8 steps) through `openrouter_client`.
6. `send_message_to_user` appends the reply to the conversation log. Messages to agents dispatch execution agents.
7. The page **polls** `/api/chat/history` until the reply appears. There's no streaming.

### Choosing an agent (routing)

1. `routing_cards.select_candidates()` shows all agents when there are 8 or fewer. With more, it shows agents whose keys match the request (people, threads, drafts, triggers) plus the 5 most recently active.
2. Each card is one line: `ea_17 | label | address | open: draft/trigger | age [status] | brief`.
3. The interaction agent either calls `send_message_to_agent(agent_id)` (unknown IDs are rejected) or creates an agent in two steps: `create_agent(confirm=false)` returns existing owners and a single-use token, then `create_agent(confirm=true, token)` assigns a new `ea_N`.

### An execution agent run

1. `interaction_agent/tools._dispatch()` → `ExecutionBatchManager.execute_agent()`, with a 90 s timeout per agent.
2. The system prompt is `system_prompt.md` plus that agent's journal (`ea_N.log`). The available tools are Gmail, triggers and email search.
3. After each successful tool call, `keys.py` records what the agent now owns (addresses, threads, drafts, triggers) in the registry.
4. The agent ends with `<report status="…">brief</report>`, which becomes its card's brief and status.
5. When every agent in the batch is done, the batch manager sends one combined message back to the interaction agent, which tells the user.

### A reminder firing

`createTrigger` → `TriggerService` → `server/data/triggers.db`. `TriggerScheduler` (started in `app.py`) polls every 10 s, runs the **owning** agent with the trigger's payload, then schedules the next occurrence or marks it complete.

### An important email

After Gmail is connected in Settings, `ImportantEmailWatcher` polls the inbox every 60 s. The first poll only marks existing mail as seen. After that, an LLM classifies each new email, and important ones are sent to the interaction agent, which tells you.

### The routing evaluation

`catalog` + `generator` build a world → `views` renders it for each router (original baseline, registry, RAG) → `tier_a` / `round2` run one real interaction-agent turn per probe → results go to `docs/evaluation-data/routing-eval-*/` → `scorer`, `analysis` and `posthoc*` score them. `python -m routing_eval.headlines` recomputes every headline number offline.

## Where state lives

Everything persistent is under `server/data/` (gitignored, created at runtime):

| File | Contents |
|---|---|
| `conversation/poke_conversation.log` | The user↔assistant transcript |
| `conversation/poke_working_memory.log` | Rolling summary plus recent messages, which the interaction agent reads |
| `execution_agents/registry.db` | Agents, owned keys, people aliases, briefs, statuses |
| `execution_agents/*.log` | Each agent's journal (`ea_N.log`), plus pseudo-journals for `gmail-execution-agent` and email search |
| `triggers.db` | Reminders |
| `gmail_seen.json` | Emails the watcher has already seen |
| `timezone.txt` | Your timezone |

`DELETE /api/v1/chat/history` wipes all of it: conversation, journals, registry and triggers.

## Glossary

| Term | Meaning |
|---|---|
| Interaction agent (IA) | The one user-facing agent. It talks and routes, and doesn't do the work itself. |
| Execution agent (EA) | A persistent worker with a permanent `agent_id` (`ea_N`) and its own journal. |
| `agent_id` vs label | The ID is the real identity and is never reused. The label (e.g. "Alice lunch") is display-only. |
| Key | Something an agent owns: an address, thread, draft or trigger. Recorded from the agent's actual tool calls. |
| Alias | Maps a person's name to an email address, so "Alice" in a message resolves to her address. |
| Routing card | The one-line summary of an agent that the IA sees when choosing where to send work. |
| Hot set | The 5 most recently active agents, always shown when there are more than 8. |
| Brief / status | The end-of-run report (`active`, `waiting_user`, `waiting_external` or `done`) shown on the card. |
| Dry-run token | The single-use token from `create_agent(confirm=false)` that's required to actually create an agent. |
| Batch | Execution agents running at the same time. The IA gets one combined result. |
| Task | A tool backed by its own nested LLM loop (currently only email search). |
| Trigger | A reminder or scheduled job owned by an agent, fired by the scheduler. |
| D-004 | The design decision that moved routing from names to IDs and the registry. |
| Baseline (5b5f635) | The original name-based version, used as the "old" side in evals. |
| Arm / world / probe | Eval terms: a router being compared, a generated set of agents and history, and a test message with acceptable answers. |
| Finding F*n* | A numbered problem in the original code, tracked by `tests/test_f*.py`. |

## Easy to get confused by

- **Replies aren't streamed.** `POST /chat/send` returns an empty `202`, and the UI polls chat history every 1.5 s.
- **Three different "logs":** `services/conversation/log.py` (your chat transcript), `services/execution/log_store.py` (agent journals), and `summarization/working_memory_log.py` (what the IA actually reads when summarization is on).
- **`roster.py` is legacy.** Identity lives in `agent_registry.py`. The IA sees routing cards, not a roster.
- **`server/services/routing/rag_router.py` is eval-only.** Changing it doesn't affect the running app.
- **Gmail connection is held in memory.** After a server restart, Gmail tools report "not connected" and the watcher does nothing until the UI checks `/gmail/status`, which happens when you open Settings, or until you reconnect.
- **Gmail calls are synchronous** and run on the event loop, so a slow Composio call blocks the server (F37). A batch waits for its slowest agent.
- **Trigger firings skip the normal dispatch path,** so no request line is written to the owning agent's journal (F34).
- **Gmail actions are journaled under `gmail-execution-agent`,** not the calling `ea_N` (F23).
- **Model settings per role** (`OPENPOKE_INTERACTION_AGENT_MODEL`, `_EXECUTION_AGENT_MODEL`, `_EXECUTION_AGENT_SEARCH_MODEL`, `_SUMMARIZER_MODEL`, `_EMAIL_CLASSIFIER_MODEL`) aren't listed in `.env.example`. All default to `anthropic/claude-haiku-5.5`.
- **The interaction agent and the batch manager import each other.** A lazy import inside the batch manager prevents the cycle.
- **`next-env.d.ts` exists twice,** at the repo root and in `web/`. The root copy is stray.
