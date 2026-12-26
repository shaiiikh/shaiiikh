AI engineer in Karachi, Pakistan. I build production agents and the controls that make them safe to give real access: auth, permission boundaries, tool design, and confirmation before consequential actions.

At [Eventcombo](https://www.eventcombo.com) (US event platform, remote) since July 2025, I own the AI work end to end and ship across the stack: Python services, .NET APIs, SQL, Angular and the deploy pipeline. I also run hiring for AI roles.

### Shipped at Eventcombo

#### Agents
- Event builder: a multi-step LangGraph agent on Claude that turns a conversation into a complete, published event. Setup went from 20-25 minutes to 3-4.
- In-dashboard agent: one agent with every Eventcombo AI service as a tool. 8x cheaper per message (under $0.003), accuracy from 89% to 93%, 3.5 s median latency.
- MCP server and connectors: a 77-tool server, .NET endpoints and SQL migrations, with OAuth 2.1 (PKCE, client registration, token rotation), bringing Eventcombo into ChatGPT, Claude, Gemini and Microsoft 365 Copilot. Access is account-scoped, and risky changes wait for the user's approval.

#### Help and support
- In-product help assistant: the RAG pipeline (LlamaIndex, FAISS, BGE-M3) behind it, serving 1,000+ organizers and attendees.
- Support assistant: answers customer questions from the help center and hands the conversation to a human agent when one is needed.

#### Event features
- Agenda suggestions: ranked session recommendations for each attendee, with a summary.
- Title and description generation, Eventcombo's first production AI feature.

#### Running it
- Deploys for the AI services went from about 2 days to one click, behind 4,600+ automated tests.
- Token, cost and latency metrics per service, so model changes are decided on measured numbers.

### Building at Esportra

- Comms: an in-app agent that runs the platform for players, team captains, organizers, event staff and venue owners. It has 185 tools, from hosting a tournament to check-ins, brackets, match times and disputes. Changes are previewed first, and sensitive ones ask twice. In live evaluation it completed 77 of 83 requests (93%) in a single message, typically in 4.7 seconds.
- Comms in Claude: the same tools as a Claude connector, on an MCP server with OAuth.

### How I work

Prototype, evaluate, then harden for production. Use the smallest model the evals say still holds quality, so cost and latency stay low. Keep guardrails in code: the model proposes, a person confirms.

### What I design

Agent orchestration and tool-calling loops · MCP servers and OAuth 2.1 authorization · permission and confirmation layers for agent actions · retrieval pipelines · evals and cost and latency observability · production services in Python and .NET

### Open source

- [tripsplit-live](https://github.com/shaiiikh/tripsplit-live): group trip budget with a live projector view and two guarded AI features. Built in about 6 hours as the live demo for my SZABIST workshop. [Live](https://tripsplit-live.vercel.app)
- [paranine-quickstart](https://github.com/shaiiikh/paranine-quickstart): move an OpenAI SDK app to Paranine by changing two lines. Python, Node, LangChain RAG and OpenCode examples.
- [langgraph-ai-chatbot](https://github.com/shaiiikh/langgraph-ai-chatbot): car rental support bot on LangGraph with FAQ routing, search fallback, human escalation and SQLite memory.
- [VLM fine-tuning](https://github.com/shaiiikh/VLM-fine-tuning-and-downstream-application-development): BLIP-2 fine-tuned for detailed image descriptions, plus a speech to image Q&A to speech app.

### Talks and workshops

- Agentic Ripple 2026, Global AI Community Karachi (supported by Microsoft): workshop on building agents with CrewAI, November 2026.
- SZABIST University, Karachi: hands-on vibe coding workshop, December 2026.

### Also

- CTO (part-time) at [Esportra](https://esportra.com), where Pakistan's esports scene runs its tournaments. I ship features across the platform and own the technical roadmap.
- Before Eventcombo: Associate Software Engineer at Code District, teaching assistant at FAST-NUCES for Operating Systems and OOP, and freelance ML and full-stack work for international clients.
- BS Computer Science, FAST-NUCES, 2025. Final year project: fabric defect detection with YOLOv5, graded A+.
