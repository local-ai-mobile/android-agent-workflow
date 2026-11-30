# Security Policy

The `android-agent-workflow` project is engineered with an on-device, privacy-first security architecture. As the autonomous agent reasoning and context distillation engine powering local mobile AI and the flagship [Local AI for Android](https://play.google.com/store/apps/details?id=dev.shanaka.localai) application, caller safety, token isolation, and user privacy are foundational to our design.

For full architectural details and ecosystem tools, visit [localai.shanaka.dev](https://localai.shanaka.dev/) and explore our open-source repositories at [github.com/local-ai-mobile](https://github.com/local-ai-mobile).

---

## Supported Versions

We release security patches, dependency updates, and stability fixes for the following active releases:

| Version | Supported | Security Maintenance Status |
|:---|:---:|:---|
| `0.1.x` | :white_check_mark: | Currently active release stream (bug fixes & security updates) |
| `< 0.1.0` | :x: | Deprecated preview builds |

We strongly advise developers integrating `android-agent-workflow` into production Android applications to track the latest release published on Maven Central or GitHub Releases.

---

## On-Device Security Architecture

`android-agent-workflow` executes 100% locally on Android devices without external network relays, cloud dependencies, or background telemetry harvesting. To safeguard the host application and user data, the engine enforces six layers of defense:

### 1. Zero Cloud Exfiltration Guarantee
All agent reasoning loops, tool invocations, intermediate thought generation, and state persistence execute entirely within the local Android process. No prompt context, private tool parameters, or session histories are ever transmitted to remote servers.

### 2. Scratchpad Token Quarantine & Prompt Injection Defense
On-device models are vulnerable to indirect prompt injection when tool outputs contain malicious instructions. To neutralize this threat:
- All intermediate reasoning steps, raw tool outputs, and tool schemas are quarantined inside `AgentSession.isolatedScratchpad`.
- The final response delivered to the user chat maintains `mainChatTokensPolluted == 0`.
- Tool outputs injected into subsequent LLM turns are distilled through `ContextDistiller.distillObservation()`, truncating and sanitizing raw outputs to prevent context hijacking.

### 3. Four-Tier Governance & User Approval Modes
The runtime enforces granular governance through `AgentApprovalMode`:
- **`ALWAYS_ASK`**: Prompts the user before dispatching any tool invocation.
- **`SENSITIVE_ONLY`** (Default): Automatically approves benign, deterministic read operations (e.g. clock queries, math computations) while halting execution for explicit user confirmation on sensitive operations (e.g. file writes, clipboard modifications, system settings).
- **`AUTO_DECIDE`**: Heuristically validates inputs against predefined safety criteria before autonomous execution.
- **`NEVER_ASK`**: Unrestricted autonomous mode reserved strictly for automated test suites and trusted headless background pipelines.

### 4. Staged Plan Review Gate (`/plan`)
When executing multi-step complex workflows triggered via the `/plan` command, the engine forces a two-phase approval gate. The engine first generates a user-readable sequence of stages (`PlanReviewStep`). Autonomous tool execution cannot commence until the host application or user explicitly invokes `engine.approvePlan(sessionId)`.

### 5. Battery, Power, and Thermal Protection
Uncontrolled background AI execution on mobile hardware can quickly deplete battery capacity or cause severe thermal throttling. `PowerConstraintGuard` continuously monitors hardware telemetry:
- WorkManager background requests strictly require `setRequiresBatteryNotLow(true)`.
- The engine actively gates execution when the device is below 15% battery (unless connected to an external charger) or when Android's system power-saver mode is active.

### 6. Application-Private SQLite Storage
The SQLite session store (`SQLiteAgentSessionStore`) persists serialized session state exclusively within the application's private internal storage (`context.getDatabasePath(...)`). Other applications on the device cannot access, read, or modify stored agent sessions without root-level privileges.

---

## Reporting a Vulnerability

If you discover a security vulnerability or potential threat in `android-agent-workflow`, please help us protect our users by responsibly disclosing it.

> [!CAUTION]
> **Do not report security vulnerabilities via public GitHub issues, discussions, or pull requests.**

### How to Report

Please report vulnerabilities directly via email:
- **Security Contact**: [security@shanaka.dev](mailto:security@shanaka.dev)
- **General Inquiries**: [contact@shanaka.dev](mailto:contact@shanaka.dev)

Please include the following details in your report to accelerate triage:
1. **Description**: A clear summary of the issue, affected component (e.g. `ApprovalGate`, `ContextDistiller`, `SQLiteAgentSessionStore`), and attack scenario.
2. **Steps to Reproduce**: Detailed reproduction steps, sample objectives, or a minimal Android proof-of-concept (PoC) project.
3. **Impact Assessment**: The potential severity (e.g., unauthorized tool execution, prompt injection, persistent denial-of-service).
4. **Proposed Fix (Optional)**: Any suggested patches, defensive checks, or configuration recommendations.

---

## Response & Disclosure Process

When a report is received at [security@shanaka.dev](mailto:security@shanaka.dev), the maintainers will:

1. **Acknowledge**: Confirm receipt of your disclosure within **48 hours**.
2. **Investigate**: Triage the vulnerability, reproduce the issue, and determine affected versions within **5 business days**.
3. **Remediate**: Develop, test, and package a fix in a private branch.
4. **Release & Notify**: Publish a patched release on Maven Central and GitHub Releases, alongside a coordinated security advisory crediting the reporter (unless anonymity is requested).

---

## Official Ecosystem & Resources

- **Official Web Portal**: [localai.shanaka.dev](https://localai.shanaka.dev/)
- **Get Local AI on Google Play**: [dev.shanaka.localai](https://play.google.com/store/apps/details?id=dev.shanaka.localai)
- **GitHub Organization**: [github.com/local-ai-mobile](https://github.com/local-ai-mobile)
- **License**: [Apache 2.0](LICENSE)
