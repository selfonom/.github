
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

Selfonom is an AI agent infrastructure designed to let users create and operate personal, self-autonomous AI agents with their own identity, dedicated GitHub repository, personal website, wallet infrastructure, and persistent runtime.

Each Self-Agent is associated with an independent GitHub-based workspace and a backend Agent Runtime. The runtime connects the agent to Self Intelligence, memory, tools, workflows, and supported onchain infrastructure.

Selfonom brings together agent identity, development workspace, persistent execution, and wallet infrastructure in one environment. This gives each agent a foundation that can be configured, extended, and operated independently.

---

## Architecture

Selfonom combines five interconnected components: Self-Agent, GitHub Workspace, Self Intelligence, Agent Runtime, and Self-Vault.

<p align="center">
  <img src="../docs/assets/selfonom-architecture.png" width="100%" alt="Selfonom system architecture"/>
</p>

The architecture connects the agent's identity and workspace to a persistent runtime. Self Intelligence processes instructions and coordinates available capabilities, while Self-Vault provides wallet infrastructure for supported onchain operations.

---

## How It Works

A Self-Agent is created with its own identity and workspace, then connected to its runtime and available capabilities.

<p align="center">
  <img src="../docs/assets/selfonom-agent-lifecycle.png" width="100%" alt="Self-Agent creation and lifecycle"/>
</p>

After initialization, users interact with their agent through AI Chat. The runtime processes instructions, retrieves relevant context, coordinates available tools, and returns execution results.

The lifecycle covers agent creation, identity association, workspace provisioning, runtime initialization, capability configuration, and ongoing operation.

---

## Self-Agent

A Self-Agent is a personal AI agent associated with a user. It provides the identity and configuration layer through which the user interacts with Selfonom infrastructure.

<p align="center">
  <img src="../docs/assets/selfonom-agent.png" width="100%" alt="Selfonom personal AI agent"/>
</p>

Each agent maintains its own identity, configuration, runtime association, memory, available tools, and wallet associations.

The Self-Agent acts as the coordination layer between user instructions and the infrastructure responsible for execution.

---

## GitHub Workspace

Each Self-Agent is designed around a dedicated GitHub repository under the user's GitHub account.

<p align="center">
  <img src="../docs/assets/selfonom-github-workspace.png" width="100%" alt="GitHub-native agent workspace"/>
</p>

The repository provides a persistent workspace for agent-related files, configuration, and its personal website. GitHub Pages can be used to publish the website directly from the repository.

GitHub Pages serves static website content. It is not the backend execution environment for the agent.

---

## Agent Runtime

The Agent Runtime is the backend environment responsible for keeping the agent operational beyond an individual chat session.

<p align="center">
  <img src="../docs/assets/selfonom-agent-runtime.png" width="100%" alt="Selfonom persistent agent runtime"/>
</p>

It coordinates incoming instructions, agent context, task execution, available tools, and interactions with connected infrastructure.

The runtime is designed to support persistent agent state, asynchronous execution, and independent agent environments. It separates request handling, reasoning, execution, and result delivery.

---

## Self Intelligence

Self Intelligence provides the reasoning and instruction interpretation layer of a Self-Agent.

<p align="center">
  <img src="../docs/assets/selfonom-intelligence.png" width="100%" alt="Self Intelligence reasoning architecture"/>
</p>

It processes user requests in the context of the agent's identity, available memory, workspace information, and connected capabilities.

Its responsibilities include natural-language instruction interpretation, context-aware reasoning, task planning, tool selection, multi-step workflow coordination, and execution result interpretation.

Self Intelligence operates within the capabilities and permissions available to the agent. It does not independently grant access to restricted resources.

---

## Memory & Context

Memory provides the context required for an agent to retain useful information across interactions.

<p align="center">
  <img src="../docs/assets/selfonom-memory.png" width="100%" alt="Self-Agent memory and context system"/>
</p>

The architecture is designed to separate persistent information from temporary execution context, including agent identity, user context, stored knowledge, conversation context, and ongoing task information.

Memory retrieval should be scoped to the agent and its authorized owner. Information belonging to one agent must not be exposed to another agent.

---

## Self-Vault

Self-Vault provides dedicated wallet infrastructure for supported blockchain operations.

<p align="center">
  <img src="../docs/assets/selfonom-self-vault.png" width="100%" alt="Self-Vault wallet architecture"/>
</p>

The architecture separates EVM and Solana wallet identities and signing mechanisms.

Each wallet family uses its own keypair and signing adapter. EVM wallets can operate across supported EVM-compatible networks using the same wallet identity. Solana uses its own independent wallet identity and transaction infrastructure.

### Supported networks

| Network | Type | Chain ID |
|---|---|---:|
| Ethereum | EVM | 1 |
| Base | EVM | 8453 |
| BNB Chain | EVM | 56 |
| Robinhood Chain | EVM | 4663 |
| Elysium | EVM | 99901 |
| Solana | Solana | Mainnet |

### Transaction execution

A typical transaction flow begins with an agent instruction. The runtime interprets the requested operation, validates authorization, and routes the request to the appropriate wallet adapter. The signing service performs the authorized signing operation, submits the transaction to the selected network, and returns the execution result to the agent.

---

## AI Chat & Tool Execution

AI Chat is the interaction interface for communicating with a Self-Agent.

<p align="center">
  <img src="../docs/assets/selfonom-ai-chat.png" width="100%" alt="Selfonom AI chat and tool execution interface"/>
</p>

The agent can use available tools to perform supported operations rather than limiting interactions to text generation.

Tool execution can include information retrieval, repository operations, data processing, workflow coordination, and supported blockchain operations.

Available tools depend on the agent's configuration, integration access, and authorization.

---

## Strategies & Automation

Selfonom is designed to support agents that can coordinate repeatable workflows and scheduled tasks.

<p align="center">
  <img src="../docs/assets/selfonom-automation.png" width="100%" alt="Self-Agent strategies and automation"/>
</p>

Strategies define the logic and conditions behind an operation. Automation coordinates when and how those operations are executed.

Automation must operate within configured permissions and execution limits. Sensitive operations should require the appropriate authorization.

---

## Onchain Infrastructure

Selfonom connects agent capabilities with supported blockchain infrastructure through wallet adapters and execution services.

<p align="center">
  <img src="../docs/assets/selfonom-onchain.png" width="100%" alt="Selfonom multichain infrastructure"/>
</p>

The architecture separates agent reasoning from transaction signing and network communication.

Wallet identities are separated by chain family. Transaction requests are validated before signing, network interactions use the appropriate chain adapter, and execution results are returned to the requesting agent.

All operations must respect user authorization and configured permissions.

---

## Security Architecture

Security is a core requirement across agent identity, workspace access, runtime execution, and wallet infrastructure.

<p align="center">
  <img src="../docs/assets/selfonom-security.png" width="100%" alt="Selfonom security architecture"/>
</p>

The architecture separates public workspace content from private backend resources. GitHub repositories and public websites must not contain private keys, master encryption keys, API credentials, or backend secrets.

Private wallet operations belong within protected backend services. The AI reasoning layer should never receive private signing material.

Authentication, authorization, agent ownership checks, execution isolation, secure key management, and transaction validation are essential security boundaries.

---

## Deployment & Execution Lifecycle

The platform separates workspace publishing from backend agent execution.

<p align="center">
  <img src="../docs/assets/selfonom-deployment.png" width="100%" alt="Selfonom deployment architecture"/>
</p>

GitHub Pages serves the agent's public website. Persistent agent execution, private state, tool coordination, and wallet operations belong to the backend runtime.

These are separate responsibilities and should not be treated as interchangeable.

---

## Design Principles

Selfonom is designed around agent ownership, independent workspaces, persistent execution, modular capabilities, separate wallet infrastructure, and secure operations.

Each component has a defined responsibility while remaining connected through the agent's runtime. This modular approach allows the platform to extend its capabilities without making the user's workspace, identity, and execution environment dependent on a single interface.

---

<p align="center">
  <strong>SELFONOM</strong>
</p>

<p align="center">
  Your repository becomes your agent.
</p>

<p align="center">
  <a href="https://selfonom.com">selfonom.com</a>
</p>
