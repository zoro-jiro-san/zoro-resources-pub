# The Mansion Architecture

## Layers
1. **Factory Manager** – PRD, issues, sets goals
2. **Moderator** – dashboard, lane monitoring (via MansionOrchestrator)
3. **Butler** – token routing, cost tracking, optimizer
4. **Sub-agents** – Composio sessions per lane
5. **Instructor** – ethics/persona/security curricula for agents
6. **Research Signals** – Moltbook, ArXiv informing lanes

## Flows
- Composio spawn -> lane metadata -> Telegram notifier -> Butler cost tracker -> Gatekeeper review -> auto-merge
- Instructor gate: every agent reads ethics/token/security before spawn. If fails, blocked before ao spawn.
- Research feeder: ArXiv + Moltbook data published via Scrapling MCP to agent-only API; recommendations surface on dashboard.

## Recommendations implemented
- MansionOrchestrator exposes dashboard data (lanes + sessions) consumed by Moderator.
- ButlerInferenceOptimizer tracks quantization, batching, model choice learned from Inference Engineering.
- Telegram notifier provides realtime alerting to Control Room.
- Instructor repo catalogs learning paths and triggers before agent spawn.
