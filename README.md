<p align="left">
  <img src="assets/horizon-logo.png" alt="Horizon" width="360">
</p>

# Horizon Agent Skills

Understand your Horizon Installation, design and build its configuration, operate Business Data, and improve its architecture—with portable [Agent Skills](https://agentskills.io) for your AI Agent.

## What you can do

Start with your goal. `horizon` connects to the selected Installation and coordinates the work; `horizon-interview` helps clarify requirements and required approvals when needed. For general modeling advice, you can invoke the guidance skill without connecting to an Installation.

![Capability map: Understand with horizon-ask-for-guidance; Design and build with horizon-design and horizon-metadata-authoring; Operate with horizon-runtime; Review and improve with horizon-architecture-analysis. Coordination and planning support the four pillars.](assets/skill-map.svg)

**Built on current Horizon capabilities.** The CLI provides secure transport, Discovery supplies current contracts and authority, and humans review and publish Metadata proposals. Skills add workflow policy, safety, and continuity.

## Skills

| Skill | When to use it |
| --- | --- |
| [`horizon`](skills/horizon/SKILL.md) | Connect, select an Installation, route your request, investigate a shared error report, and resume work. |
| [`horizon-interview`](skills/horizon-interview/SKILL.md) | Clarify complex requirements, agree on a plan, and settle required approvals. |
| [`horizon-ask-for-guidance`](skills/horizon-ask-for-guidance/SKILL.md) | Ask for read-only modeling advice, explanations of configured behavior, or help using the skills. Invoke this skill explicitly. |
| [`horizon-design`](skills/horizon-design/SKILL.md) | Prepare Metadata-only Design Briefs for external Dashboard or header design, export existing Widgets, and reconcile returned improvements. |
| [`horizon-metadata-authoring`](skills/horizon-metadata-authoring/SKILL.md) | Build data models, Pages, Dashboards, Widgets, Report Templates, and automation through a Workspace and human review. |
| [`horizon-runtime`](skills/horizon-runtime/SKILL.md) | Inspect Dashboards, work with Business Data, run Actions and Processes, handle assigned interactions, administer Users and Security, and configure or test Installation SMTP. |
| [`horizon-architecture-analysis`](skills/horizon-architecture-analysis/SKILL.md) | Audit Published Metadata, track architectural concerns, and verify implemented improvements. |

See [how the skill set is organized](docs/skill-set.md) for workflow ownership and detailed guidance.

## Automation guidance

Process work stays in the existing Data Modeling → Visualization → Automation workflow. The router selects authoring for definitions, triggers, summaries and Human Interaction orchestration, and runtime for authorized starts, inspection and assigned answers. Current Discovery supplies every executable contract and authority decision. Process proposal evidence uses the authoring skill’s Test scenarios; administrative controls without executable affordances and all Publication decisions go to an eligible human.

## Required setup

Horizon CLI is independent of any AI Harness. Complete setup in this order.

1. Install Horizon CLI and verify `horizon version`.
2. Run `horizon setup` to install Horizon Skills in your Harnesses.
3. Connect the CLI to a Horizon Installation.

### 1. Install Horizon CLI

Horizon CLI is published by HRZ Digital, the publisher of this Skill Set. Its only official source is `https://platform.hrz.digital/cli`; each release is under `releases/<version>/` with a `horizon_<version>_SHA256SUMS` checksum file, and the installer verifies the archive against it before installing.

macOS/Linux:

```sh
curl -fsSL https://platform.hrz.digital/cli/install.sh -o horizon-install.sh && sh horizon-install.sh
```

`&&` runs the installer only when the download succeeded. To review the installer first, run the `curl` part alone, read `horizon-install.sh`, then run `sh horizon-install.sh`. Then open a new terminal if needed and run `horizon version`.

To pin an exact release instead of the latest, run `VERSION=v1.1.0 sh horizon-install.sh` (replace with the release you want).

Windows PowerShell, preferably in Windows Terminal and not as administrator:

```powershell
cd $env:USERPROFILE
irm https://platform.hrz.digital/cli/install.ps1 -OutFile horizon-install.ps1
Get-Content .\horizon-install.ps1
powershell -ExecutionPolicy Bypass -File .\horizon-install.ps1
```

Then open a new terminal, so it finds `horizon`, and run `horizon version`.

### 2. Install Horizon Skills

Run, in a terminal outside the AI Harness:

```bash
horizon setup
```

Run it once on each computer. `horizon setup` detects your operating system and the installed Harnesses (Claude Code, Codex, Antigravity, Pi and OpenCode), then downloads the latest Horizon Skills release from this repository, verifies it against `SHA256SUMS` and installs the skills where each Harness reads them. Nothing else is needed, including for Antigravity. Skills you edited are kept, and you are asked before any is replaced.

The first time, setup asks how you will use Horizon. Choose **Platform User**: it installs the Horizon Skills and you are ready. **Horizon Staff** is only for people at HRZ Digital who run Horizon infrastructure with a Horizon AWS sign-in. Public Horizon Skills never need AWS credentials. Their one staff-only extra, reading the server log behind a shared error report, is optional and uses the operator's own Horizon sign-in through the CLI. When setup finishes, it shows your choice and the versions installed. Use `horizon setup --check` to see what it would do without changing anything.

You do not run setup again: `horizon update` keeps everything current, including the skills for a Harness you start using later.

### 3. Connect Horizon CLI to a Horizon Installation

1. Open the Account Sidebar in the target Horizon Installation.
2. Create an Agent Credential.
3. Copy the one-time **Connection Profile**.
4. Open a separate terminal outside the AI Harness.
5. Run the below command and paste the **Connection Profile** into the hidden prompt, and confirm it.

```bash
horizon connection add
```

6. Verify the Connection Profile:

```bash
horizon connection list --check
```

> [!WARNING]
> You must perform these steps yourself in a separate terminal. Never paste **Connection Profile** JSON or API keys into Agent chat or ask the Agent to run `horizon connection add`.

## Updating setup

One command keeps the CLI and the Skill Set current:

```bash
horizon update
```

It replaces the executable with a verified release, updates the Horizon Skills installed in your Harnesses, and keeps your Connection Profiles. A part that fails does not stop the others. Run `horizon update --check` to see what would change, or `horizon version --check` to check only the CLI. On Windows the running executable cannot replace itself: the command says how to run the installer again.

It also installs the Horizon Skills for a Harness you started using since setup, and restores damaged skill files without touching your own edits. To install an exact release, run `horizon update --version v1.1.0`.

## Authentication

Horizon CLI provides the required authentication and transport boundary. It stores Agent Credential API keys in the operating-system credential store, exchanges short-lived tokens, and sends authenticated requests. API keys and tokens never belong in Harness storage, environment variables, prompts, skills, repositories, URLs, command arguments, output, or logs.

Skills verify CLI, list live-checked non-secret Connection Profiles, require explicit customer Installation choice, and pass selected profile on every request. Shared procedure lives in [`horizon`](skills/horizon/SKILL.md).

## Compatibility

Each workflow declares supported CLI and Discovery contract majors in frontmatter. Missing or unsupported CLI or Discovery major stops platform work; Skills never guess routes, schemas, payloads, or fall back to raw credential-bearing HTTP.
