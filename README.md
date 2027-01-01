# Raza Jahangir

**AI Systems Engineer** · agents, RAG, and self-hosted AI infrastructure for production use.

**Build → Evaluate → Deploy → Monitor**

I'm a freelance AI engineer. I build [AI agents](https://razajahangir.dev/services/ai-agent-development/), [RAG systems](https://razajahangir.dev/services/rag-consulting/), and [private AI assistants](https://razajahangir.dev/services/private-llm-deployment/), and I work across the full lifecycle. That means designing the agent or retrieval pipeline, testing it against real data before release, running it as a reliable service, and tracking quality, cost, and latency once it's live.

I have been a backend engineer since 2012, and before AI I built PHP applications, WordPress plugins, CodeIgniter apps, APIs, and databases, plus web scraping in Python. That background shapes how I build AI systems: clean data pipelines, stable integrations, and code that is easy to maintain after launch.

**Need this built or reviewed?** [Book a technical consultation](https://calendly.com/raza-jahangir/technical-consultation)

---

### Focus

- **Agents** — multi-step workflows with tool calling, state, memory, and human-in-the-loop steps (LangGraph)
- **RAG** — ingestion, chunking, hybrid search, re-ranking, cited answers (pgvector)
- **Evaluation** — test sets and regression checks before release (LangSmith)
- **Deployment** — FastAPI services, self-hosted models, tracing, cost and latency tracking

### Stack

**AI / Python:** `Python` `LangGraph` `LangChain` `LangSmith` `FastAPI` `LiteLLM` `Ollama`<br>
**Data:** `PostgreSQL + pgvector` `Supabase` `MySQL`<br>
**Web & infra:** `Node.js` `Next.js` `PHP` `WordPress` `Docker` `Cloudflare Tunnel`

---

### Got a question? There's a repo for that

| You're asking... | Open this | Read more |
|---|---|---|
| Can my team use AI without our files leaving the building? | [inhouse-ai](https://github.com/razajahangir/inhouse-ai) | [Case study](https://razajahangir.dev/work/inhouse-ai/) |
| Will it run on the laptop I already have? | [The benchmark](https://github.com/razajahangir/inhouse-ai/blob/main/docs/benchmarks.md) | [Two laptops, tested](https://razajahangir.dev/stories/on-premise-ai-hardware-laptop-tests/) |
| Can my app search our documents without a GPU? | [ragferret](https://github.com/razajahangir/ragferret) | [How it works](https://razajahangir.dev/work/ragferret/) |
| My RAG demo looks great. Where will it break? | [llm-evals](https://github.com/razajahangir/llm-evals) | [What it tests](https://razajahangir.dev/work/llm-evals/) |
| Can AI answer the phone without the cloud? | [dialocal](https://github.com/razajahangir/dialocal) | [What happens on a call](https://razajahangir.dev/work/dialocal/) |
| Can AI write my blog drafts and leave the publish button to me? | [DraftCraft](https://github.com/ArtisansWP/DraftCraft) | [Case study](https://razajahangir.dev/work/draftcraft/) |
| Can Claude handle a refund request without the final say? | [orders-mcp](https://github.com/razajahangir/orders-mcp) | [How I build AI agents](https://razajahangir.dev/services/ai-agent-development/) |

Three of them work as a set. One finds the answer, one says it out loud, and one tries to catch it out:

```mermaid
flowchart LR
    D["Your documents"] --> R["RagFerret<br/>finds the right passages"]
    R --> C["Dialocal<br/>answers the phone"]
    E["LLM Evals<br/>266 test questions"] -. "tests" .-> R
```

---

### Projects

#### [inhouse-ai](https://github.com/razajahangir/inhouse-ai) · open source
A self-hosted, private AI stack for teams that want to run AI on their own hardware without sending data to third parties.
Runs on anything from a CPU-only laptop to large GPU servers.

- One Docker Compose file: Open WebUI, LiteLLM gateway, Ollama, PostgreSQL + pgvector, Cloudflare Tunnel
- Document Q&A with citations; each user's knowledge bases are isolated
- No inbound ports open; identity check before the login page
- Python benchmark tool measuring time to first token and tokens/s on your own hardware
- Upgrade path to vLLM on bigger GPUs by changing only the gateway config
- Started as a demo for a client: [read the case study](https://razajahangir.dev/work/inhouse-ai/)

#### [ragferret](https://github.com/razajahangir/ragferret) · open source
A self-hosted retrieval service. Send it documents, ask a question, get back the best passages for whichever model you use.

- Searches by meaning (BGE-M3 vectors) and by keyword (Postgres full-text), then merges both rankings
- Built-in localhost dashboard: search lab, settings lab, and benchmarks
- Four switchable chunking strategies, compared on llm-evals
- Retrieval ok 85.3% at top_k 5 and 92.4% at top_k 10 on 224 graded questions (retrieval only, not answer accuracy)
- Runs on a CPU with an optional reranker; one install serves several projects, each with its own API keys
- [How it works, and what it does not do](https://razajahangir.dev/work/ragferret/)

#### [dialocal](https://github.com/razajahangir/dialocal) · open source
Dial an extension and a voice answers from your own documents. No cloud AI API, and call audio is not saved.

- Asterisk, Whisper, a local Qwen3 model and Kokoro, all on one machine with an NVIDIA GPU
- You can interrupt it mid-sentence, like a real call
- [Follow one call from ring to reply](https://razajahangir.dev/work/dialocal/)

#### [llm-evals](https://github.com/razajahangir/llm-evals) · open source
266 questions and 16 documents for finding out where a RAG system breaks, before your users do.

- Traps included: outdated documents, a look-alike company, hidden instructions inside files
- Markdown and CSV only, so there is nothing to install
- [What the traps catch](https://razajahangir.dev/work/llm-evals/)

#### [orders-mcp](https://github.com/razajahangir/orders-mcp) · open source
A sample MCP server that lets Claude act as a support assistant. It looks up orders, searches the policies and prepares refunds. A person approves each one.

#### [ARWP Agents](https://wordpress.org/plugins/arwp-agents/) · open source
WordPress plugin that puts an AI chat on any page with a shortcode, using your own OpenRouter key. Conversations are stored in your own database.

#### [DraftCraft](https://wordpress.org/plugins/draftcraft) · open source
WordPress plugin that generates scheduled blog drafts in a site's brand voice.

- Bring-your-own-key through OpenRouter
- Review queue: nothing publishes without approval
- SEO sync with Rank Math, Yoast, and AIOSEO
- [Why nothing publishes by itself](https://razajahangir.dev/work/draftcraft/)

#### [Atlas Planner](https://www.upwork.com/freelancers/developerraza?p=2113898981690503168) · client work
AI goal-planning platform for a coaching membership community (WordPress + BuddyBoss). Members take a life & business assessment, get AI-recommended focus areas and goals, and turn them into scheduled actions. MVP built in 8 weeks, then developed in weekly releases for seven more months.

<details><summary>Details</summary>

**AI layer**
- A model called through OpenRouter ranks focus areas from assessment scores and proposes SMART goals and actions, retrieved from the client's goal and action library
- Weekly check-in analysis that generates short nudges and reschedule suggestions
- Every response follows a JSON schema, is validated in PHP before saving, and is retried if invalid; tool calling for goal selection
- All calls go through a server-side proxy; prompts and schemas are versioned in the repo with unit tests
- Cost controls: per-call token budgets, input truncation, retries with backoff on 429/500
- Telemetry per call (model, tokens, latency, estimated cost) in an admin view
- AI kill switch that falls back to rules-based suggestions; PII stripped before sending, plus a "delete my AI data" option

**Platform**
- Recurring actions with RRULE, timezone and DST safe; due date and recurrence rule enforced as mutually exclusive at the API and database layers
- Background jobs with Action Scheduler: hourly reminders, daily digests, weekly check-ins
- REST API, custom database tables, Elementor widgets
- Integrations: BuddyBoss notifications, ActiveCampaign email/SMS and CRM sync, GamiPress points and streaks
- Exports to PDF, iCal, and CSV

</details>

[Read the Atlas Planner case study](https://razajahangir.dev/work/atlas-planner/)

#### [Custom GPT Manager](https://www.upwork.com/freelancers/developerraza?p=2113899795565277184) · client work
WordPress plugin for building and deploying multiple custom GPTs from wp-admin, each with its own knowledge base, access rules, and ChatGPT-style chat UI. Built end to end, then extended over six months.

<details><summary>Details</summary>

**AI layer**
- Per-GPT configuration: system prompt, model, temperature, token limit, and output format (text or JSON)
- Provider abstraction layer; any major model through OpenRouter
- Knowledge bases per GPT: file ingestion (PDF, DOCX, CSV, TXT) and URL/sitemap crawling, processed in background jobs
- Retrieval-grounded answers with citations; a content coach agent that parses the site's Elementor pages and links back to its sources
- Streaming responses through a server-side proxy; API keys never reach the browser
- Moderation filters before and after each response: blocklists, regex rules, jailbreak protection

**Platform**
- Access by role or membership level; rate limits and quotas per user, role, and GPT, with cool-downs
- Analytics per GPT and per user: conversations, tokens, spend, response time, errors, with CSV export
- Email and Slack alerts for error spikes and quota thresholds
- Data retention windows and deletion of a user's conversations
- Config import/export; multiple GPTs per page with isolated state, embedded via shortcode

</details>

[Read the Custom GPT Manager case study](https://razajahangir.dev/work/custom-gpt-manager/)

<!-- verify on Upwork: all four contracts are 5 stars -->
<sub>Client code is private. Both projects were delivered across four contracts, all rated 5★ on [Upwork](https://www.upwork.com/freelancers/developerraza).</sub>

---

### Also live

- **[Intelara](https://razajahangir.dev/work/intelara/)** — bring-your-own-key LLM app with a custom RAG pipeline built without frameworks · `Next.js` `Supabase` `pgvector`

---

### Worth a read

- [Running an LLM on a laptop](https://razajahangir.dev/stories/on-premise-ai-hardware-laptop-tests/): a story with real test results, including a 106-second wait
- [My AI coding workflow](https://razajahangir.dev/stories/ai-coding-workflow-claude-code-copilot/): Claude Code and GitHub Copilot, side by side
- [AI Systems Engineering](https://razajahangir.dev/reference/): a free 42-page visual desk reference, one diagram per page

---

### Contact

[Book a call](https://calendly.com/raza-jahangir/technical-consultation) · [razajahangir.dev](https://razajahangir.dev/) · [LinkedIn](https://www.linkedin.com/in/raza-jahangir) · [Upwork](https://www.upwork.com/freelancers/developerraza)
