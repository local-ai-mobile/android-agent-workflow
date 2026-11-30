# android-agent-workflow: On-Device AI Agent Reasoning Loop for Android

[![Maven Central](https://img.shields.io/badge/Maven_Central-0.1.0-orange.svg?style=flat-square)](https://central.sonatype.com)
[![Website](https://img.shields.io/badge/Website-localai.shanaka.dev-blue.svg?style=flat-square)](https://localai.shanaka.dev/)
[![Google Play](https://img.shields.io/badge/Google_Play-Local_AI-414141.svg?style=flat-square&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=dev.shanaka.localai)
[![GitHub](https://img.shields.io/badge/GitHub-local--ai--mobile-181717.svg?style=flat-square&logo=github&logoColor=white)](https://github.com/local-ai-mobile)
[![License](https://img.shields.io/badge/License-Apache_2.0-green.svg?style=flat-square)](LICENSE)
[![Android API](https://img.shields.io/badge/API-26%2B-brightgreen.svg?style=flat-square)](https://android-arsenal.com/api?level=26)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF.svg?style=flat-square&logo=kotlin&logoColor=white)](https://kotlinlang.org)
[![Gradle](https://img.shields.io/badge/Gradle-9.3.1-02303A.svg?style=flat-square&logo=gradle&logoColor=white)](https://gradle.org)
[![WorkManager](https://img.shields.io/badge/AndroidX-WorkManager-3DDC84.svg?style=flat-square&logo=android&logoColor=white)](https://developer.android.com/topic/libraries/architecture/workmanager)
[![Build Status](https://img.shields.io/badge/CI-Passing-brightgreen.svg?style=flat-square)](https://github.com/local-ai-mobile/android-agent-workflow/actions)

> **The enterprise-grade, 100% on-device autonomous AI agent reasoning loop, mobile context distillation runtime, and battery-safe background scheduler for Android applications.**

`android-agent-workflow` provides an enterprise-ready framework for executing autonomous **Plan-Execute-Observe-Verify (ReAct)** agent workflows natively on Android hardware. It bridges local Large Language Models (such as Gemma, Llama, DeepSeek, and Phi) with native mobile device capabilities while overcoming key hardware constraints: limited context windows, battery depletion, and token pollution.

Featuring an **Intelligent 3-Tier Execution Coordinator**, a heuristic **Context Distiller**, isolated reasoning scratchpads, a persistent SQLite session store, and battery-guarded AndroidX WorkManager scheduling, `android-agent-workflow` enables private, offline, multi-turn agentic task orchestration.

---

## 📱 The Local AI Ecosystem

`android-agent-workflow` serves as the core orchestration and reasoning engine powering the **Local AI** mobile ecosystem. To experience autonomous agents running natively on your handset:

- 🌐 **Official Web Portal**: [https://localai.shanaka.dev/](https://localai.shanaka.dev/)
- 📲 **Download on Google Play**: [Local AI on Google Play Store](https://play.google.com/store/apps/details?id=dev.shanaka.localai)
- 🐙 **GitHub Organization**: [https://github.com/local-ai-mobile](https://github.com/local-ai-mobile)

---

## Table of Contents

- [Why On-Device AI Agents on Android?](#why-on-device-ai-agents-on-android)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [How It Works](#how-it-works)
  - [1. Autonomous ReAct Reasoning Loop](#1-autonomous-react-reasoning-loop)
  - [2. Intelligent 3-Tier Execution Coordinator](#2-intelligent-3-tier-execution-coordinator)
  - [3. Mobile Context Distillation & Zero Token Pollution](#3-mobile-context-distillation--zero-token-pollution)
  - [4. Security Governance & 4-Tier Approval Modes](#4-security-governance--4-tier-approval-modes)
  - [5. Battery-Conscious Background Scheduling](#5-battery-conscious-background-scheduling)
  - [6. Persistent SQLite Session Store](#6-persistent-sqlite-session-store)
- [Getting Started](#getting-started)
  - [Adding the Dependency](#adding-the-dependency)
  - [Quickstart: Initialize & Execute an Objective](#quickstart-initialize--execute-an-objective)
  - [Defining Custom Tools](#defining-custom-tools)
- [Ecosystem Integration](#ecosystem-integration)
- [Sample Application](#sample-application)
- [SEO & Developer Keywords](#seo--developer-keywords)
- [Contributing & Security](#contributing--security)
- [Contact & Support](#contact--support)
- [License](#license)

---

## Why On-Device AI Agents on Android?

Traditional AI agent frameworks (such as LangChain, AutoGPT, or CrewAI) are designed for cloud environments with unlimited RAM, persistent mains power, and massive LLM context windows (128K+ tokens). Deploying these directly to mobile devices leads to severe operational bottlenecks:

1. **Context Window Saturation**: Mobile SLMs and LLMs (1B–7B parameters) operate best within constrained context windows (2K–4K tokens). Raw tool outputs—such as telemetry logs, file dumps, or calendar listings—instantly overflow these limits.
2. **Main-Chat Token Pollution**: If intermediate reasoning thoughts and tool schemas are appended directly to the user's conversation history, context fills up rapidly and the model loses coherence.
3. **Battery Depletion & Thermal Throttling**: Running multi-turn generative reasoning loops in the background can drain mobile batteries and induce device overheating without strict power guards.
4. **Data Privacy**: Routing personal device telemetry, notes, clipboard data, and files to cloud servers violates user privacy.

`android-agent-workflow` solves these problems by providing an architecture engineered specifically for the constraints of mobile operating systems.

---

## Key Features

- **Autonomous ReAct Reasoning Loop**: Multi-step Plan-Execute-Observe-Verify cycle that dynamically determines next actions until objectives are resolved.
- **Intelligent 3-Tier Coordinator**:
  - **Tier 1 (Instant Chat)**: Zero-tool conversational fast-path bypassing agent overhead (<10ms).
  - **Tier 2 (Single-Tool Fast Path)**: Direct execution for deterministic tasks (clock, math) or focused single-step tool queries (<15ms).
  - **Tier 3 (Multi-Step Pipeline & Slash Commands)**: Staged DAG execution with built-in commands: `/plan` (two-phase user approval gate), `/boost` (deep thinking across up to 10 iterations), and `/swarm` (sub-agent delegation).
- **Mobile Context Distillation**: Salient observation summarization with a 320-character pass-through threshold, max 350-character fact extraction, and a 4-observation rolling window.
- **Zero Chat Token Pollution**: All intermediate thoughts, schemas, and raw outputs are strictly quarantined in `isolatedScratchpad`, keeping `mainChatTokensPolluted == 0`.
- **4-Tier User Governance**: Configurable approval policies (`ALWAYS_ASK`, `SENSITIVE_ONLY`, `AUTO_DECIDE`, `NEVER_ASK`) with two-phase plan staging.
- **Battery-Safe Background Scheduling**: WorkManager periodic execution protected by `battery-not-low` constraints and runtime battery-saver guards (<15% unplugged).
- **Persistent SQLite Session Store**: Full serialization of multi-turn sessions with 8 polymorphic `AgentStep` types, pinning, and resume capabilities.

---

## System Architecture

The following diagram illustrates how objectives flow through the `android-agent-workflow` runtime:

```mermaid
flowchart TD
    subgraph ClientLayer ["Client Application Layer"]
        UI["Android UI / ViewModel<br/>(SampleMainActivity)"]
        Scheduler["Background Worker<br/>(WorkManager / PeriodicAgentWorker)"]
    end

    subgraph CoreEngine ["android-agent-workflow Engine"]
        Coordinator["3-Tier TierCoordinator<br/>(Tier 1 Chat | Tier 2 Single Tool | Tier 3 Pipeline)"]
        ReActLoop["ReAct Reasoning Loop<br/>(Plan -> Execute -> Observe -> Verify)"]
        PromptEngine["ScopedPromptBuilder<br/>(Gemma Tool Schema & Instruction Formatter)"]
    end

    subgraph MemoryOptimization ["Context & Memory Management"]
        Distiller["ContextDistiller<br/>(320ch Pass-Through | 350ch Summarizer | Window=4)"]
        Scratchpad["Isolated Scratchpad<br/>(mainChatTokensPolluted = 0)"]
    end

    subgraph GovernanceStorage ["Security Governance & Persistence"]
        ApprovalGate["Approval Gate<br/>(ALWAYS_ASK | SENSITIVE_ONLY | AUTO_DECIDE)"]
        SessionStore["SQLiteAgentSessionStore<br/>(8 Sealed AgentStep Types)"]
        PowerGuard["PowerConstraintGuard<br/>(Battery & Thermal Monitoring)"]
    end

    UI --> Coordinator
    Scheduler --> PowerGuard
    PowerGuard --> Coordinator

    Coordinator --> ReActLoop
    ReActLoop --> PromptEngine
    ReActLoop --> Distiller
    Distiller --> Scratchpad
    ReActLoop --> ApprovalGate
    ApprovalGate --> ReActLoop
    ReActLoop --> SessionStore
```

---

## How It Works

### 1. Autonomous ReAct Reasoning Loop

When an objective is submitted, the engine initiates a **Plan-Execute-Observe-Verify** state machine:

1. **Plan (`Planning`)**: The model evaluates the objective against available tool definitions formatted via `GemmaToolPromptFormatter`. It formulates intermediate thoughts and either outputs a structured tool call or synthesizes the final resolution.
2. **Execute (`Executing`)**: The requested tool invocation is checked against the configured `AgentApprovalMode`. Once approved, the tool runs asynchronously via Kotlin Coroutines on `Dispatchers.IO`.
3. **Observe (`Observing`)**: The raw tool result is captured. To conserve context, it is processed by `ContextDistiller`, which extracts salient facts while preserving short responses.
4. **Verify (`Verifying`)**: The engine checks whether the observation satisfies the original goal. If satisfied, it transitions to `ResolutionStep`; if incomplete, it loops back to formulate the next plan step.

### 2. Intelligent 3-Tier Execution Coordinator

Not every prompt requires a complex agent loop. The engine inspects incoming queries and automatically selects the optimal execution tier:

- **Tier 1 (Instant Chat)**: Conversational greetings, general questions, and queries requiring no tools bypass the agent loop completely. Responses are returned in under 10ms with zero tool overhead.
- **Tier 2 (Single-Tool Fast Path)**: When a query requires a single deterministic tool (such as mathematical evaluation or a clock query), the engine executes the tool directly without unnecessary multi-step reasoning cycles.
- **Tier 3 (Multi-Step Pipeline & Slash Commands)**: Reserved for complex objectives requiring sequential tool chains. Supports powerful slash commands:
  - **`/plan`**: Generates a staged plan review (`PlanReviewStep`). Autonomous tool execution pauses until the user or host application explicitly approves the plan.
  - **`/boost`**: Allocates up to 10 iterative reasoning cycles with an expanded scratchpad token budget for complex problem solving.
  - **`/swarm`**: Decomposes the primary task across delegated sub-agents (`SubAgentStep`).

### 3. Mobile Context Distillation & Zero Token Pollution

On-device LLMs suffer severe performance degradation when context windows become saturated. `android-agent-workflow` employs a multi-tiered compaction strategy:

- **Pass-Through Threshold (320 chars)**: Concise tool outputs (such as clock timestamps or short calculations) pass through untouched, eliminating summarization latency.
- **Salient Fact Distillation (max 350 chars)**: Large outputs (such as file listings or sensor dumps) are distilled into their header and key bullet points.
- **Rolling Observation Window (Size = 4)**: The prompt builder maintains only the last 4 observations in detail. Earlier steps are aggregated into milestone summaries (e.g. `"[Earlier Observations]: 3 earlier tool steps completed"`).
- **Isolated Scratchpad**: All raw tool responses, thoughts, and JSON schemas live exclusively in `AgentSession.isolatedScratchpad`. The user's main chat context receives only the final verified resolution, ensuring `mainChatTokensPolluted == 0`.

### 4. Security Governance & 4-Tier Approval Modes

Executing automated actions on a smartphone requires robust user control. The engine provides 4 approval policies:

- **`ALWAYS_ASK`**: Every tool call pauses the engine and transitions the session to `AWAITING_APPROVAL`.
- **`SENSITIVE_ONLY`** *(Recommended Default)*: Automatically runs benign read-only operations (e.g. math calculations, clock queries) while holding sensitive actions (e.g. file modifications, clipboard changes) for explicit user consent.
- **`AUTO_DECIDE`**: Heuristically validates tool arguments against safety policies prior to execution.
- **`NEVER_ASK`**: Completely autonomous execution reserved for automated testing and trusted background daemons.

### 5. Battery-Conscious Background Scheduling

Background agent automation is managed via AndroidX WorkManager through `AgentWorkScheduler`:

- **Periodic Briefings**: Schedule proactive daily briefings or maintenance audits that execute in the background.
- **Battery-Not-Low Constraints**: WorkManager requests automatically declare `setRequiresBatteryNotLow(true)`.
- **Runtime Power Guard (`PowerConstraintGuard`)**: Before dispatching compute-intensive inference, the worker inspects device telemetry. If battery capacity drops below 15% (unplugged) or if Android power-saver mode is active, the job yields immediately.

### 6. Persistent SQLite Session Store

`SQLiteAgentSessionStore` provides persistent multi-turn storage:
- Stores sessions using immutable copy-on-write `AgentSession` models.
- Serializes 8 polymorphic `AgentStep` types (`UserPromptStep`, `ThoughtStep`, `SubAgentStep`, `ToolCallStep`, `ObservationStep`, `VerificationStep`, `PlanReviewStep`, `ResolutionStep`).
- Supports session resumption, bookmarking/pinning, and history querying without external database dependencies.

---

## Getting Started

### Adding the Dependency

Add `android-agent-workflow` to your application module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("dev.localai.agent:agent-workflow:0.1.0")
}
```

Ensure your project targets `minSdk = 26` (Android 8.0+) or higher and uses Java 17 compatibility.

---

### Quickstart: Initialize & Execute an Objective

Initializing the engine and running an autonomous objective takes under 15 lines of Kotlin:

```kotlin
// 1. Build the engine with approval governance and an on-device inference client
val engine = AgentWorkflowEngine.Builder(context)
    .withApprovalMode(AgentApprovalMode.SENSITIVE_ONLY)
    .withInferenceClient { prompt ->
        // Connect to your local inference engine (llama.cpp, LiteRT, or Gemini Nano)
        localLlm.generate(prompt)
    }
    .registerTool(DeviceClockTool())
    .build()

// 2. Execute an objective and observe the resolution
lifecycleScope.launch {
    val session = engine.executeObjective("Check current time and determine if it is morning")
    println("Status: ${session.status}")
    println("Result: ${session.resolution?.finalResponse}")
}
```

---

### Defining Custom Tools

Create custom tools by implementing the `AgentTool` interface:

```kotlin
class DeviceClockTool : AgentTool {
    override val name = "device_clock"
    override val description = "Returns current local device time and timezone"
    override val parameters = emptyList<AgentToolParameter>()
    override val isSensitive = false
    override val isDeterministic = true

    override suspend fun execute(context: Context, arguments: Map<String, String>): AgentToolResult {
        val now = java.text.SimpleDateFormat("yyyy-MM-dd HH:mm:ss", java.util.Locale.getDefault()).format(java.util.Date())
        return AgentToolResult(name = name, success = true, output = "Current time is $now")
    }
}
```

---

## Ecosystem Integration

`android-agent-workflow` is designed to work seamlessly with the other core libraries in the **Local AI Mobile** suite:

1. **[`android-inference-engine`](https://github.com/local-ai-mobile/android-inference-engine)**: Provides unified high-performance on-device LLM inference across llama.cpp, LiteRT, and Gemini Nano. It supplies the `AgentInferenceClient` suspend lambda.
2. **[`android-mcp-tools`](https://github.com/local-ai-mobile/android-mcp-tools)**: Provides standard Model Context Protocol (MCP) tool runtimes, multi-channel IPC (AIDL, ContentProvider, Messenger), and 9 bundled on-device tools.
3. **`android-agent-workflow`**: Orchestrates the reasoning loop, context distillation, approval gates, and multi-turn state persistence.

---

## Sample Application

A complete reference application is included in the [`sample-app`](sample-app/) directory. It demonstrates:
- Initializing `AgentWorkflowEngine` inside an Android `Activity`.
- Registering tools and handling interactive approval dialogs (`Approve` / `Deny`).
- Executing `/plan` commands with two-phase plan staging.
- Streaming live step updates (thoughts, tool calls, observations, resolutions) to the screen.

To run the sample application on a connected device or emulator:
```bash
./gradlew :sample-app:installDebug
```

---

## SEO & Developer Keywords

`android-agent-workflow`, `on-device-ai-agents`, `react-reasoning-android`, `mobile-context-distillation`, `local-llm-workflow`, `workmanager-ai-scheduler`, `android-tool-calling`, `gemma-function-calling`, `llama-mobile-agent`, `deepseek-android-workflow`, `offline-ai-reasoning`, `token-isolation-android`, `local-ai-mobile`

---

## Contributing & Security

We welcome community contributions, bug fixes, and feature proposals!

- **Contributing**: Please review our [Contributing Guide](CONTRIBUTING.md) for toolchain setup, architecture principles, and pull request workflows.
- **Security Policy**: For responsible vulnerability disclosures, please review our [Security Policy](SECURITY.md) and email [security@shanaka.dev](mailto:security@shanaka.dev).

---

## Contact & Support

- **Official Web Portal**: [localai.shanaka.dev](https://localai.shanaka.dev/)
- **Google Play Store**: [dev.shanaka.localai](https://play.google.com/store/apps/details?id=dev.shanaka.localai)
- **GitHub Organization**: [github.com/local-ai-mobile](https://github.com/local-ai-mobile)
- **General Inquiries & Feedback**: [contact@shanaka.dev](mailto:contact@shanaka.dev)
- **Security Vulnerabilities**: [security@shanaka.dev](mailto:security@shanaka.dev)

---

## License

This project is licensed under the **Apache License 2.0** - see the [LICENSE](LICENSE) file for details.

```text
Copyright 2026 Local AI Mobile (https://github.com/local-ai-mobile)
Part of the Local AI Project (https://localai.shanaka.dev/)
```
