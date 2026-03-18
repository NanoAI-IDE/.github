# NanoAI-IDE: The Hyper-Cognitive AI Code Editor 🧠⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub Issues](https://img.shields.io/github/issues/NanoAI-IDE/NanoAI-IDE)](https://github.com/NanoAI-IDE/NanoAI-IDE/issues)
[![GitHub Stars](https://img.shields.io/github/stars/NanoAI-IDE/NanoAI-IDE)](https://github.com/NanoAI-IDE/NanoAI-IDE/stargazers)

**NanoAI-IDE** is not just another code editor. It's a revolutionary development environment powered by a dynamic **team of AI agents** that collaborate, learn, and adapt to supercharge your workflow. Experience the future of coding with an interface you know and a mind that thinks with you.

![NanoAI-IDE Banner](link-to-your-awesome-screenshot.png)
*Screenshot showing the main editor interface with the AI chat panel active.*

## ✨ Key Features

*   **Familiar, Powerful Interface:** A clean, modern editor layout with all the tools you expect: Explorer, Search, Source Control, Extensions, and a full-featured menu system (File, Edit, Selection, View, Go, Run, Terminal, Help).
*   **Dual-Mode AI Assistance:** Choose how you want to work:
    *   **🚀 Single Mode:** Fast, direct access to top-tier models (like Gemini, GPT-4) for quick questions and simple tasks.
    *   **🤖 Agent Team Mode:** Unleash a full hyper-cognitive multi-agent system for complex goals. Decompose problems, research, design, code, and test collaboratively.
*   **Integrated AI Chat Panel:** Your primary interface to the AI. Features include:
    *   Context-aware input (`@` to mention agents, `Ctrl+L` to add code selection).
    *   Model selector and token counter.
    *   One-click suggestion buttons for common tasks (e.g., "Summarize my codebase").
*   **Deep Codebase Understanding:** Attach screenshots, select code, and ask high-level questions. The agent team analyzes structure, researches best practices, and generates comprehensive solutions.
*   **Built for Privacy & Performance:** Our architecture is designed to be efficient, with options to run local models, ensuring your code stays on your machine.

## 🏗️ The Architecture: A Team of Agents

At its core, NanoAI-IDE runs on a sophisticated multi-agent system. When you ask a question in **Agent Team Mode**, here’s the kind of collaboration that happens behind the scenes:

```mermaid
graph TD
    Human([You]) -->|Ask a Question or Give a Goal| MAA[Master Architect Agent]
    MAA -->|Spawns & Manages| PA[Project Agent]
    MAA -->|Checks| ECE[Ethical Constraint Engine]

    PA -->|Decomposes Goal| SA[Structure Analyzer]
    PA -->|Uses| MS[(Memory System)]
    PA -->|Posts Tasks to| STL[Shared Task List]

    subgraph MS [Memory System]
        WM[(Working Memory)]
        EM[(Episodic Memory)]
        SM[(Semantic Memory)]
        PM[(Procedural Memory)]
        MI[Memory Indexer & RAG]
    end

    SA -->|Uses Reasoning| Thinker[Thinker Agent]
    Thinker -->|Queries| MI
    Thinker -->|Uses| MRoute[Model Router]

    STL -->|Task: UI Analysis| UIA[UI Design Analyzer]
    STL -->|Task: Research| Thinker
    STL -->|Task: Design| DA[Designer Agent]
    STL -->|Task: Code| Dev[Developer Agent]
    STL -->|Task: Test| TA[Tester Agent]

    UIA -->|Uses Vision Model| MRoute
    DA -->|Uses Image Model| MRoute
    Dev -->|Uses Code Model| MRoute
    Thinker -->|Uses Web Search| Web[Internet]

    MRoute -->|Selects Best Model| VModel[Vision / Code / Image Models]

    PA -->|Compiles Final Result| Deliverable[Answer / Code / Design]
    Deliverable -->|Shows in Chat| Human
