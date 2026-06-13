# Agent Harness Architecture

> Agent = Model + Harness

A modern AI agent is much more than a Large Language Model (LLM). The real power comes from the **Agent Harness** — the orchestration layer that enables an LLM to plan, use tools, maintain context, execute actions, observe results, and iteratively improve.

This repository explains the concept of Agent Harnesses used by systems such as Claude Code, Codex, Cursor Agent, OpenHands, and other autonomous AI agents.

---

## What is an Agent Harness?

An Agent Harness is the software layer surrounding an LLM that provides:

- Memory & State Management
- Planning & Task Decomposition
- Context Management
- Tool Calling
- File System Access
- Terminal Execution
- API Integration
- Observation & Feedback Loops
- Error Handling & Guardrails

Without a harness, an LLM can only generate text.

With a harness, an LLM can perform real-world actions.

---

## Architecture Overview

```text
                    USER GOAL
                          │
                          ▼
        ┌─────────────────────────────────┐
        │         AGENT HARNESS           │
        └─────────────────────────────────┘
                          │

     ┌────────────┬────────────┬────────────┐
     │            │            │            │
     ▼            ▼            ▼            ▼

  Memory      Planner      Context      Safety
  & State   & Reasoning    Manager    Guardrails

                          │
                          ▼

                 ┌────────────────┐
                 │      LLM       │
                 │ Claude / GPT   │
                 │ Gemini / etc.  │
                 └────────────────┘
                          │
                          ▼

      ┌────────────┬────────────┬─────────────┐
      │            │            │             │
      ▼            ▼            ▼             ▼

    Files      Terminal     Browser       APIs
    Access     Execute      Search        Calls

                          │
                          ▼

                Observation & Results
                          │
                          ▼

                   Feedback Loop
```

---

## Why Agent Harnesses Matter

Traditional Chatbot:

```text
User → LLM → Response
```

Agent-Based System:

```text
User
  ↓
Agent Harness
  ↓
LLM
  ↓
Tools
  ↓
Observation
  ↓
Feedback
  ↓
Improved Action
```

The harness transforms an LLM from a text generator into an autonomous system capable of solving complex tasks.

---

## Core Components

### 1. Memory & State

Stores:

- Conversation history
- Previous actions
- Intermediate results
- Long-term knowledge

Examples:

- Vector Databases
- Knowledge Graphs
- Persistent Agent Memory

---

### 2. Planner & Reasoner

Responsible for:

- Goal decomposition
- Task planning
- Decision making
- Selecting next actions

Example:

```text
Goal: Fix login bug

1. Find authentication code
2. Analyze error logs
3. Modify implementation
4. Run tests
5. Verify results
```

---

### 3. Context Manager

Handles:

- Prompt construction
- Context window limitations
- Retrieval-Augmented Generation (RAG)
- Relevant information selection

---

### 4. Tool Layer

Provides access to external systems.

Examples:

| Tool Type | Examples |
|------------|-----------|
| Filesystem | Read/Write Files |
| Terminal | Run Commands |
| Browser | Search Web |
| APIs | REST / GraphQL |
| Database | SQL / Vector DB |
| IDE Tools | Code Navigation |

---

### 5. Observation Layer

Collects:

- Command output
- Test results
- API responses
- Errors
- Logs

---

### 6. Feedback Loop

Allows the agent to:

- Analyze outcomes
- Correct mistakes
- Retry failed steps
- Improve future actions

This is what makes modern coding agents highly effective.

---

## Example: Claude Code / Codex Workflow

```text
User:
"Fix the failing authentication test"

        ↓

Agent Harness

1. Search repository
2. Read relevant files
3. Create execution plan
4. Modify code
5. Run tests
6. Analyze failures
7. Retry if needed
8. Create final patch

        ↓

LLM Reasoning

        ↓

Working Solution
```

---

## Real-World Agent Systems

Examples of systems using sophisticated harness architectures:

- Claude Code
- OpenAI Codex
- Cursor Agent
- OpenHands
- Devin
- Cline
- Roo Code

Although these systems may use similar LLMs, their capabilities differ significantly because of the quality of their harness implementation.

---

## Agent Harness vs LLM

| Capability | LLM Only | Agent Harness |
|------------|-----------|---------------|
| Generate Text | ✅ | ✅ |
| Use Tools | ❌ | ✅ |
| Execute Commands | ❌ | ✅ |
| Access Files | ❌ | ✅ |
| Multi-Step Planning | Limited | ✅ |
| Memory | Limited | ✅ |
| Self-Correction | Limited | ✅ |
| Autonomous Workflows | ❌ | ✅ |

---

## Key Insight

> The next breakthrough in AI is not only better models.
>
> It is better Harness Engineering.

As foundation models become increasingly powerful, competitive advantage shifts toward how effectively we orchestrate reasoning, memory, tools, context, and feedback loops.

---

## Repository Structure

```text
.
├── README.md
├── images/
│   └── agent-harness-architecture.png
├── docs/
│   ├── architecture.md
│   ├── planning.md
│   ├── memory.md
│   ├── tools.md
│   └── feedback-loops.md
└── examples/
    ├── coding-agent/
    ├── rag-agent/
    └── multi-agent-system/
```

---

## References

- Anthropic Claude Code
- OpenAI Codex
- Cursor Agent
- OpenHands
- Agent Engineering Patterns
- Tool Calling Architectures
- RAG Systems
- Multi-Agent Systems

---

## License

MIT License

Feel free to use this repository for learning, research, presentations, and educational content.
