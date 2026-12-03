
<p align="center">
  <img src="../docs/assets/selfonom-banner.png" width="100%" alt="Selfonom banner"/>
</p>

<h1 align="center">SELFONOM</h1>

> **selfonom** — your repository becomes your agent. Personal AI agent infrastructure built around GitHub, with its own identity, workspace, intelligence, persistent runtime, and wallet infrastructure.

<p align="center">
  <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"/>
  <img src="https://img.shields.io/badge/Ethereum-627EEA?style=flat-square&logo=ethereum&logoColor=white" alt="Ethereum"/>
  <img src="https://img.shields.io/badge/Base-0052FF?style=flat-square&logo=coinbase&logoColor=white" alt="Base"/>
  <img src="https://img.shields.io/badge/BNB_Chain-F0B90B?style=flat-square&logo=binance&logoColor=white" alt="BNB Chain"/>
  <img src="https://img.shields.io/badge/Solana-9945FF?style=flat-square&logo=solana&logoColor=white" alt="Solana"/>
  <img src="https://img.shields.io/badge/Robinhood_Chain-00C805?style=flat-square&logo=robinhood&logoColor=white" alt="Robinhood Chain"/>
</p>

<p align="center">
  <a href="https://selfonom.com">selfonom.com</a>
</p>

---

## Overview

Selfonom is an AI agent infrastructure that enables users to create and operate personal AI agents with their own identity, dedicated GitHub repository, workspace, memory, and persistent runtime.

Each Self-Agent is associated with a GitHub-based workspace that provides a place to configure its identity, organize capabilities, manage knowledge, and maintain project files. A personal website can also be published through GitHub Pages.

The Selfonom infrastructure connects the agent workspace to Self Intelligence and the backend Agent Runtime, providing the foundation for instruction processing, tool execution, persistent context, workflows, and supported onchain operations.

## Core Architecture

Selfonom is organized around five main components:

| Component | Description |
|---|---|
| Self-Agent | Personal agent identity, configuration, and coordination |
| GitHub Workspace | Dedicated repository and agent workspace |
| Self Intelligence | Intelligence layer for understanding instructions and coordinating tasks |
| Agent Runtime | Backend environment for agent execution |
| Self-Vault | Wallet infrastructure for supported EVM and Solana operations |

These components form the foundation of an independent agent environment that can be configured and extended through its own workspace.

## Self-Agent

A Self-Agent is a personal AI agent associated with a user. It acts as the coordination layer between user instructions and the infrastructure responsible for execution.

Each agent is designed to maintain its own:

- Identity and configuration
- GitHub repository and workspace
- Runtime association
- Memory and contextual information
- Available tools and integrations
- Wallet associations
- Workflow and task configuration

The agent processes user instructions and coordinates operations through its available runtime capabilities.

## GitHub Workspace

Each Self-Agent is designed around a dedicated GitHub repository under the user's GitHub account.

The repository serves as the agent's workspace and provides a version-controlled environment for its configuration, skills, tools, documentation, and website source.

A workspace may contain directories and files such as:

```text
agent-repository/
├── agent.yml
├── SOUL.md
├── context.md
├── memory/
├── skills/
├── tools/
├── workflows/
├── knowledge/
├── website/
└── README.md
```

The exact structure depends on the agent configuration and enabled capabilities.

### Workspace Capabilities

- Version-controlled agent configuration
- Organized skills and tool definitions
- Persistent project documentation
- Structured knowledge files
- Website source management
- Git-based change history

GitHub Pages can be used to publish the agent's public website from its repository.

The repository is the workspace layer. Backend execution and private operational data remain separate from public repository content.

## Self Intelligence

Self Intelligence is the intelligence layer responsible for interpreting instructions and coordinating agent behavior.

Its responsibilities include:

- Understanding user instructions
- Interpreting agent identity and configuration
- Working with available context and knowledge
- Planning multi-step tasks
- Selecting relevant tools
- Coordinating execution
- Producing responses and execution results

The capabilities available to an agent depend on its configuration and connected infrastructure.

## Agent Runtime

The Agent Runtime is the backend execution environment responsible for running agent operations beyond the static GitHub workspace.

It connects the agent's configuration and intelligence layer to the services required for execution.

Runtime responsibilities include:

- Processing agent tasks
- Coordinating tool execution
- Managing execution state
- Handling workflows
- Maintaining persistent context
- Communicating with supported services
- Managing execution results and activity

The runtime is separate from the public GitHub Pages website. A static website does not execute private backend operations.

## Memory and Knowledge

Memory provides a way for an agent to retain relevant context across interactions and execution sessions.

Knowledge provides an organized structure for information that an agent can reference when working on tasks.

| Layer | Purpose |
|---|---|
| Memory | Retain relevant context across sessions |
| Knowledge | Organize reference material and structured information |
| Context | Provide information relevant to the current task |
| Activity | Record agent operations |

Together, these layers are intended to support continuity and contextual reasoning.

## Self-Vault

Self-Vault is the wallet infrastructure associated with a Self-Agent.

It is designed to support separate wallet identities for EVM-compatible networks and Solana.

| Wallet | Network Support |
|---|---|
| EVM Wallet | Supported EVM-compatible networks |
| Solana Wallet | Solana |

The wallet layer provides the foundation for supported onchain operations.

### Security Principles

- Private keys must never be exposed to the AI model.
- Private keys must not be stored in public repositories.
- Sensitive signing operations must remain server-side.
- Wallet access must be isolated by user and agent.
- Transaction execution must follow authorization requirements.

Wallet availability and network support depend on the corresponding integration being implemented and verified.

## AI Chat and Tool Execution

AI Chat is the interaction interface between users and their Self-Agent.

Users communicate with their agent through natural-language instructions. The agent interprets requests and coordinates available tools through its runtime.

The execution process follows these stages:

1. The user submits an instruction.
2. The agent interprets the request and relevant context.
3. The agent determines the required operation.
4. The runtime coordinates the selected tools or services.
5. The execution result is returned to the user.
6. Relevant context and activity can be retained for future interactions.

Available tools depend on the agent configuration and enabled integrations.

## Skills and Workflows

Skills define reusable capabilities that an agent can use to perform specific tasks.

Workflows organize multiple operations into a defined execution sequence.

A workspace can organize these capabilities independently:

```text
agent-repository/
├── skills/
│   ├── research/
│   ├── analysis/
│   └── development/
├── workflows/
│   ├── research.yml
│   └── automation.yml
└── tools/
    ├── integrations/
    └── services/
```

Actual execution depends on the tools and workflow capabilities available to the agent.

## Onchain Infrastructure

Selfonom is designed to connect personal AI agents with supported blockchain infrastructure.

The onchain layer is intended to support wallet-based operations through the agent's associated wallet identities and backend execution services.

Potential operation categories include:

- Reading supported onchain data
- Checking wallet balances
- Interacting with supported contracts
- Preparing transactions
- Executing authorized transactions

Network integrations are treated independently. A network should only be presented as supported when its integration has been implemented and verified.

## Security Architecture

Selfonom separates public workspace content from private runtime infrastructure.

The GitHub repository can contain agent configuration, public documentation, skills, website source, and other non-sensitive project files.

Private operational data must remain in protected backend infrastructure.

### Security Requirements

- No private keys or API credentials in public repositories.
- No secrets embedded in frontend bundles.
- No private signing material exposed to AI models.
- User and agent ownership must be verified for private operations.
- Sensitive operations must follow authorization requirements.
- Backend services must enforce access control independently of frontend behavior.

### Wallet Key Protection

Wallet signing should be performed by secure backend services. Private key material must remain isolated from agent prompts, public files, browser storage, and application logs.

Encryption, access control, and key management must be enforced by the backend infrastructure.

## Video Guides

Practical video walkthroughs for using Selfonom will be published in this section.

### Getting Started

Creating a Self-Agent and completing the initial setup.

*Video guide coming soon.*

### GitHub Workspace

Understanding the dedicated repository, agent configuration, and workspace structure.

*Video guide coming soon.*

### AI Chat and Agent Runtime

Interacting with a Self-Agent and using available runtime capabilities.

*Video guide coming soon.*

### Self-Vault

Understanding wallet setup and supported onchain functionality.

*Video guide coming soon.*

## Getting Started

The initial workflow is designed around these steps:

1. Open the Selfonom platform.
2. Connect your GitHub account.
3. Create a Self-Agent.
4. Set up its dedicated workspace.
5. Configure the agent identity and available capabilities.
6. Access the agent through its supported interface.

Available onboarding steps and capabilities depend on the current platform release.

## Development Principles

Selfonom is built around the following architectural principles:

- **Agent ownership:** Each agent has its own identity and workspace.
- **GitHub-native organization:** Agent configuration and project files are organized through dedicated repositories.
- **Persistent execution:** Agent operations are handled by backend runtime infrastructure.
- **Modular capabilities:** Skills, tools, and integrations can be organized independently.
- **Context continuity:** Memory and knowledge provide context across interactions.
- **Security separation:** Public workspace content and private operational infrastructure remain separate.
- **Verifiable integrations:** Network and service capabilities are only presented as supported after implementation and verification.

## Website

https://selfonom.com
