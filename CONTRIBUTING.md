# Contributing to android-agent-workflow

Thank you for your interest in contributing to **android-agent-workflow**! This library provides the official on-device autonomous AI agent reasoning loop, mobile context distillation engine, and battery-safe background scheduler for Android, powering the flagship [Local AI](https://localai.shanaka.dev/) application on [Google Play](https://play.google.com/store/apps/details?id=dev.shanaka.localai).

We welcome contributions from the community—whether you are implementing new execution tier optimizations, refining context compaction algorithms, enhancing background worker resilience, expanding documentation, or reporting issues.

For general inquiries, community feedback, or questions, reach out to us at [contact@shanaka.dev](mailto:contact@shanaka.dev) or explore our GitHub organization at [github.com/local-ai-mobile](https://github.com/local-ai-mobile).

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Development Environment Setup](#development-environment-setup)
- [Repository Structure](#repository-structure)
- [Architectural & Engineering Principles](#architectural--engineering-principles)
- [Testing Standards](#testing-standards)
- [Contribution Workflow](#contribution-workflow)
- [Commit Message Conventions](#commit-message-conventions)
- [Security Disclosures](#security-disclosures)
- [Official Resources](#official-resources)

---

## Code of Conduct

We are committed to providing a welcoming, inclusive, and harassment-free environment for all contributors. We expect all community members to interact with empathy, mutual respect, and professionalism across issues, pull requests, discussions, and code reviews.

---

## Development Environment Setup

### 1. Prerequisites
- **JDK**: Java Development Kit (JDK) 17 or higher (JDK 22 is fully supported). Eclipse Temurin 17 or OpenJDK 17 recommended.
- **Android SDK**: API Level 35 (Android 15) platform and Build-Tools `35.0.0` installed via SDK Manager.
- **Gradle**: The project includes the Gradle wrapper (`./gradlew`), configured with Gradle 9.3.1.
- **IDE**: Android Studio (Ladybug 2024.2+ or Meerkat) or IntelliJ IDEA with the Kotlin 2.2 plugin.

### 2. Cloning the Repository
```bash
git clone https://github.com/local-ai-mobile/android-agent-workflow.git
cd android-agent-workflow
```

### 3. Building the Project
Verify your local toolchain by assembling all modules:
```bash
./gradlew assemble
```

### 4. Running the Test Suite
Execute the unit and Robolectric test suites across all modules:
```bash
./gradlew test
```

---

## Repository Structure

The project is structured into two Gradle modules:

```text
android-agent-workflow/
├── agent-workflow/                 # Core agent library published to Maven Central
│   └── src/
│       ├── main/java/dev/localai/agent/workflow/
│       │   ├── compaction/         # ContextDistiller, ThinkingTagStripper (summarization)
│       │   ├── core/               # AgentWorkflowEngine, AgentExecutionTier, AgentApprovalMode
│       │   ├── model/              # AgentSession, 8 sealed AgentStep types, AgentSessionStatus
│       │   ├── prompt/             # GemmaToolPromptFormatter, ScopedPromptBuilder, SlashCommandParser
│       │   ├── store/              # AgentSessionStore, SQLiteAgentSessionStore
│       │   ├── tool/               # AgentTool, AgentToolCall, AgentToolRegistry, AgentToolResult
│       │   └── worker/             # AgentWorkScheduler, PeriodicAgentWorker, PowerConstraintGuard
│       └── test/java/dev/localai/agent/workflow/
│           ├── AgentWorkflowEngineTest.kt   # Core loop and step execution tests
│           ├── ApprovalGateTest.kt          # 4-tier user approval mode tests
│           ├── ContextCompactionTest.kt     # Salient distillation and token limit tests
│           ├── ExecutionTierTest.kt         # Tier 1, Tier 2, and Tier 3 classification tests
│           ├── PeriodicWorkerTest.kt        # WorkManager background scheduling tests
│           ├── SessionStoreTest.kt          # SQLite multi-turn session persistence tests
│           └── SlashCommandTest.kt          # /plan, /boost, and /swarm command tests
└── sample-app/                     # Demonstrative Android application
    └── src/main/java/dev/localai/agent/workflow/sample/
        └── SampleMainActivity.kt   # Interactive UI for execution, approvals, and step logging
```

---

## Architectural & Engineering Principles

All contributions must adhere to the following architectural standards:

### 1. Strict Immutability & Copy-on-Write Semantics
`AgentSession` and its constituent step models (`AgentStep`) are strictly immutable data classes. State transitions must produce new session instances via `.copy()` or dedicated updater methods (such as `appendScratchpad()`). Never expose mutable collections in public API boundaries.

### 2. Isolated Scratchpads & Zero Chat Token Pollution
On-device models operate within constrained context windows (typically 2K–4K tokens). 
- Intermediate reasoning thoughts, raw tool schemas, and unparsed tool outputs must remain strictly confined to `AgentSession.isolatedScratchpad`.
- The final response delivered to the user must maintain `mainChatTokensPolluted == 0`.
- All observation text injected back into subsequent prompt turns must pass through `ContextDistiller.distillObservation()` to enforce length clamping.

### 3. Pluggable Tool & Inference Interfaces
- Never hardcode concrete tool logic inside `AgentWorkflowEngine`. All capabilities must implement the `AgentTool` contract and register dynamically with `AgentToolRegistry`.
- Inference engines must interface via the functional `AgentInferenceClient` suspend lambda (`suspend (String) -> String`), ensuring zero coupling to specific on-device LLM engines (llama.cpp, LiteRT, or Gemini Nano).

### 4. Battery-First Mobile Resource Governance
Background tasks must never compromise battery health or trigger thermal throttling:
- All WorkManager background requests must specify `setRequiresBatteryNotLow(true)`.
- Background worker execution must inspect `PowerConstraintGuard.isLowBatteryOrSaver()` prior to invoking LLM inference, immediately yielding if the device is below 15% battery or in system power-saver mode.

### 5. Deterministic Serialization & Schema Evolution
`SQLiteAgentSessionStore` serializes polymorphic `AgentStep` instances using Kotlinx Serialization (`@SerialName`). When introducing new step types, ensure backward compatibility with existing SQLite database rows.

---

## Testing Standards

Quality and reliability are paramount for on-device agent runtimes. Every pull request must include tests demonstrating correctness:

- **Robolectric Integration**: Test Android-dependent components (SQLite session store, WorkManager, Context-based guards) using Robolectric (`@RunWith(RobolectricTestRunner::class)`).
- **Coroutines & Asynchronous Flows**: Use `runTest` and `TestDispatcher` from `kotlinx-coroutines-test` for deterministic concurrency testing.
- **Regression Defense**: When fixing a bug, first author a failing test case that reproduces the issue, then apply the fix.

To run all unit tests locally:
```bash
./gradlew test
```

---

## Contribution Workflow

1. **Fork & Branch**: Fork the repository on GitHub and create a topic branch from `main`:
   ```bash
   git checkout -b feature/my-new-feature
   ```
2. **Develop**: Implement your changes following our architectural principles and Kotlin coding standards.
3. **Verify**: Ensure that `./gradlew assemble` and `./gradlew test` pass without warnings or errors.
4. **Commit**: Craft clear, atomic commit messages following conventional standards (see below).
5. **Open a Pull Request**: Submit your pull request to `main`. Include a descriptive summary of the problem, the architectural rationale, and verification steps.

---

## Commit Message Conventions

We follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

- `feat:` A new feature or capability (e.g. `feat(compaction): add adaptive sliding window for observations`).
- `fix:` A bug fix (e.g. `fix(store): handle null slashCommand deserialization in SQLite`).
- `docs:` Documentation improvements (e.g. `docs(readme): expand 3-tier coordinator explanations`).
- `test:` Adding or updating unit tests (e.g. `test(worker): add low battery guard verification`).
- `refactor:` Code refactoring that neither fixes a bug nor adds a feature.
- `chore:` Maintenance tasks, dependency bumps, or build script updates.

---

## Security Disclosures

If you discover a security vulnerability or potential threat in `android-agent-workflow`, please disclose it responsibly.

> [!CAUTION]
> **Do not report security vulnerabilities via public GitHub issues, discussions, or pull requests.**

Please report vulnerabilities directly to:
- **Security Contact**: [security@shanaka.dev](mailto:security@shanaka.dev)
- **General Maintainer**: [contact@shanaka.dev](mailto:contact@shanaka.dev)

For detailed information on our security model and disclosure timeline, please review our [Security Policy](SECURITY.md).

---

## Official Resources

- **Official Web Portal**: [localai.shanaka.dev](https://localai.shanaka.dev/)
- **Get Local AI on Google Play**: [dev.shanaka.localai](https://play.google.com/store/apps/details?id=dev.shanaka.localai)
- **GitHub Organization**: [github.com/local-ai-mobile](https://github.com/local-ai-mobile)
- **General Inquiries**: [contact@shanaka.dev](mailto:contact@shanaka.dev)
- **License**: [Apache 2.0](LICENSE)
