---
description: Two ways to spend Day 2. Track A continues multi-agent systems in Python with Claude. Track B continues the Spring Boot and React app with an Antigravity agent team. Compare them and pick one.
---

## What you are choosing

- **Track A: Python + Claude.** You continue in the `C:\mas-course` repo from Day 1 with game theory, learning agents, tool access, security and deployment.
- **Track B: Google Antigravity.** You continue the **TicketBoard** app from Day 1. Your agent team ships bigger features in parallel, you compare your own orchestration with Antigravity's built-in swarm, you add review and security gates, and you package the whole agent setup as a plugin.

If you join Track B on Day 2 without doing it on Day 1, the trainer gives you the finished Day 1 project and `.agents/` folder to start from.

## Side-by-side comparison

| | Track A: Python + Claude | Track B: Google Antigravity |
|---|---|---|
| What you build | Multi-agent labs in Python | New features for the Spring Boot and React app |
| Where you work | VS Code and PowerShell on the lab VM | Antigravity IDE and the `agy` CLI on the lab VM |
| Account | Trainer's Claude API key (provided) | Your own personal Google account |
| Model | Claude Haiku 5.5 | Gemini models on Antigravity's free plan |
| Coordination | Game theory and auctions between agents you code | Parallel subagents, then Antigravity's `/swarm` |
| Quality and safety | Python checks against prompt injection | A read-only reviewer agent, a security skill and hooks that run the tests |
| Deployment | Agents as separate services with Docker Compose | Your agent setup packaged as an Antigravity plugin and reused on a new project |
| What you take home | A Python repo with all labs | A finished app and an installable plugin for your own team |

## Day 2 agenda for each track

| Block | Track A: Python + Claude | Track B: Google Antigravity |
|---|---|---|
| 1 | Day 1 recap | Day 1 recap: review yesterday's agent log |
| 2 | Game theory and decision making | Running agents in parallel: isolated workspaces and merging their work |
| 3 | **Lab 3:** equilibria with nashpy and a Prisoner's Dilemma tournament | **Lab B5:** one feature end to end, with back end and front end built in parallel |
| 4 | Learning in multi-agent systems | Built-in orchestration: what `/swarm` does and when to use it |
| 5 | **Lab 4:** two Q-learners on a coordination game | **Lab B6:** the same kind of feature built with `/swarm`, then compare the two logs |
| 6 | LLM-based multi-agent systems: patterns, A2A and MCP | Code review and security with agents |
| 7 | **Lab 5:** an MCP server for your agents | **Lab B7:** a reviewer agent, a security-review skill and a test gate |
| 8 | Challenges: scale, trust, prompt injection, POPIA | Sharing an agent setup across a team: plugins |
| 9 | **Lab 6:** block a poisoned message, then deploy with Docker Compose | **Lab B8:** package the setup as a plugin, install it in a new workspace and start a second app |
| 10 | Summary and next steps | Summary and next steps |

## Track B in more detail

```mermaid
flowchart LR
    D1[Day 1 TicketBoard and .agents] --> B5[B5 parallel feature]
    B5 --> B6[B6 the same with /swarm]
    B6 --> B7[B7 review and test gate]
    B7 --> B8[B8 plugin]
    B8 --> N[New workspace, same agent team]
    classDef green fill:#c8e6c9,stroke:#2e7d32,color:#1a1a1a
    classDef blue fill:#bbdefb,stroke:#1565c0,color:#1a1a1a
    classDef red fill:#ffcdd2,stroke:#c62828,color:#1a1a1a
    classDef purple fill:#e1bee7,stroke:#6a1b9a,color:#1a1a1a
    class D1 green
    class B5,B6 blue
    class B7 red
    class B8,N purple
```

### Lab B5: one feature, built in parallel

The feature is **assign a ticket to an engineer**. The `architect` agent updates `docs/api.md` first. Then the main agent starts `backend-dev` and `frontend-dev` at the same time. Each works in its own git branch, using the subagent workspace mode `branch`, so they cannot overwrite each other's files. Finally `qa` checks the result in the browser through Playwright MCP.

You merge the two branches, fix any mismatch between what the API returns and what the UI expects, and add a rule to `AGENTS.md` so the mismatch does not happen again.

### Lab B6: your team vs /swarm

You build a second feature, **search and paging on the board**, with Antigravity's `/swarm` command. It starts named workers and a verifier that share a message board. Then you compare the hook log from Lab B5 with the one from this lab: how many steps each run took, how much was duplicated, and whose code you would rather review.

### Lab B7: review, security and a test gate

- A `reviewer` agent whose `tools` list contains only read tools, so it can comment but cannot change code
- A `security-review` skill that checks the new endpoints for missing input validation, SQL injection and secrets in code
- A `Stop` hook that runs `.\mvnw.cmd test` and `npm test` when the agent finishes, so a failing test shows up straight away

You then plant a bug (an endpoint without validation) and check that the reviewer and the skill both find it.

### Lab B8: ship the agent team as a plugin

You move your agents, skills, rules, hooks and MCP config into a plugin folder with a `plugin.json`. You check it with `agy plugin validate --strict`. Then you install it with `agy plugin install` into a new empty workspace and ask it to start a second small Spring Boot and React app. The same agent team works on a new project without copying anything by hand.

## Prerequisites

### Track A

The same VM and repo as Day 1. Lab 6 needs Docker Desktop on the VM, and the trainer will confirm it is installed.

### Track B

Everything from Day 1, plus:

| You need | How to check |
|---|---|
| The Antigravity CLI (`agy`) | Install it in PowerShell with `irm https://antigravity.google/cli/install.ps1 \| iex`, then run `agy --version`. It uses the same Google account and quota. |
| Your Day 1 project | Keep the TicketBoard folder with its `.agents/` directory. If you lost it, ask the trainer for the finished Day 1 version. |
| The project under Git | `git status` in the project folder works. Lab B5 needs it for the parallel branches. |
| Quota left for the week | Day 2 runs more agent turns than Day 1. If your quota runs out, pair with someone who still has some. |

## How to choose

Stay on **Track A** for the theory and mechanics of multi-agent systems: game theory, learning agents and deploying agents as services.

Choose **Track B** to finish the app and leave with an agent setup your team can install on its own Java and React projects.

## Official docs

- Antigravity subagents: https://antigravity.google/docs/subagents/
- Antigravity skills: https://antigravity.google/docs/skills/
- Antigravity rules: https://antigravity.google/docs/rules/
- Antigravity hooks: https://antigravity.google/docs/hooks/
- Antigravity MCP: https://antigravity.google/docs/mcp/
- Building Antigravity plugins: https://antigravity.google/docs/build-plugins/
