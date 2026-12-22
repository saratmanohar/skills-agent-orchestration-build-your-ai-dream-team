# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard with this custom agent team:

| Agent | Target model | Responsibility | Agent definition |
| --- | --- | --- | --- |
| **Orchestrator** | Claude Opus 5.5 (copilot) | Coordinates the Planner, Coder, and Designer; turns the implementation plan into ordered, non-overlapping phases and verifies the integrated result. | [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md) |
| **Planner** | Claude Opus 5.5 (copilot) | Researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan with file assignments and validation expectations. | [.github/agents/planner.agent.md](../.github/agents/planner.agent.md) |
| **Designer** | Gemini 3.7 Flash (copilot) | Designs the dashboard experience, visual hierarchy, responsive behavior, accessibility, status and priority treatments, and polished Project Pulse styling. | [.github/agents/designer.agent.md](../.github/agents/designer.agent.md) |
| **Coder** | GPT-5.5 (copilot) | Implements the assigned application code and support configuration, follows repository patterns, and validates the runnable dashboard behavior. | [.github/agents/coder.agent.md](../.github/agents/coder.agent.md) |
