# Cline Cloud Service Plan (云服务化方案)

## 1. Executive Summary (摘要)

This document outlines the architectural roadmap to evolve Cline from a local-first VS Code extension into a robust cloud-native platform ("Cline Cloud"). The goal is to enhance user experience through synchronization, collaboration, managed infrastructure, and enterprise-grade security, while maintaining the privacy and autonomy that Cline users love.

## 2. Strategic Pillars (战略支柱)

1.  **Identity & Sync (身份与同步)**: Seamless experience across devices.
2.  **Managed Intelligence (托管智能)**: Optimized, low-latency, and cost-effective LLM access.
3.  **Cloud Runtime (云端运行时)**: Secure remote execution for sensitive or resource-intensive tasks.
4.  **Collaboration (协作)**: Team-based workflows, shared contexts, and governance.

## 3. Architecture Overview (架构概览)

The proposed architecture adopts a Hybrid approach: keeping the Extension as the primary interface (Frontend) while offloading state, compute, and proxying to a new Cloud Backend.

```mermaid
graph TD
    User[Developer] --> Extension[VS Code Extension]

    subgraph "Cline Cloud Platform"
        API_Gateway[API Gateway]

        Auth[Auth Service]
        Sync[Sync Service]
        Proxy[LLM Proxy Service]
        Runtime[Remote Runtime (Sandboxed)]

        DB[(Postgres)]
        Cache[(Redis)]
        Storage[(Object Storage)]
    end

    subgraph "External Providers"
        LLMs[Anthropic / OpenAI / Gemini]
        OAuth[GitHub / Google / SSO]
    end

    Extension -->|Auth & Sync| API_Gateway
    Extension -->|LLM Requests| API_Gateway
    Extension -->|Offload Task| API_Gateway

    API_Gateway --> Auth
    API_Gateway --> Sync
    API_Gateway --> Proxy
    API_Gateway --> Runtime

    Auth --> OAuth
    Proxy --> LLMs

    Sync --> DB
    Proxy --> Cache
```

## 4. Key Components (核心组件)

### 4.1. Identity & Access Management (IAM)
*   **Current**: Single API Key (`clineApiKey`).
*   **Target**: OAuth 2.0 based login (GitHub, Google, Microsoft).
*   **Features**:
    *   **User Profiles**: Persistent preferences across machines.
    *   **Organizations/Teams**: Shared billing, policy enforcement (e.g., "Max $50/day"), and audit logs.
    *   **Role-Based Access Control (RBAC)**: Admin vs. Developer roles.

### 4.2. Synchronization Service (Sync)
*   **Goal**: Enable users to switch machines and pick up where they left off.
*   **Data to Sync**:
    *   **Configuration**: `.clinerules`, custom instructions, MCP server configs.
    *   **Chat History**: Encrypted storage of past tasks and conversations.
    *   **Custom Tools**: User-defined MCP tools.
*   **Security**: End-to-End Encryption (E2EE) option for sensitive chat history.

### 4.3. Intelligent LLM Proxy (Managed Access)
*   **Goal**: Simplify API management and optimize costs.
*   **Features**:
    *   **Unified Billing**: One subscription for access to Claude 3.5, GPT-4, etc.
    *   **Smart Routing**: Automatically route requests to the fastest/cheapest provider if models are equivalent.
    *   **Caching**: Cache common queries/responses to reduce latency and cost.
    *   **Compliance/Redaction**: Enterprise PII redaction before sending prompt to LLM providers.

### 4.4. Cloud Runtime (Remote Execution)
*   **Problem**: Local execution carries risk (rm -rf /) and resource limits.
*   **Solution**: Ephemeral Cloud Containers (Sandboxes).
*   **Usage**:
    *   **Secure Execution**: Run "dangerous" terminal commands in a throwaway cloud container.
    *   **Heavy Compute**: Run build processes, tests, or data analysis without freezing the local IDE.
    *   **Browser Agnostic**: Hosted headless browser for web tasks, independent of local Chrome installation.

### 4.5. MCP Marketplace & Registry
*   **Goal**: Allow users to discover and deploy Model Context Protocol (MCP) servers easily.
*   **Features**:
    *   **Hosted MCP**: One-click deploy of MCP servers (e.g., Jira, Slack, Postgres connectors) on Cline Cloud.
    *   **Private Registry**: Companies can host internal MCP tools for their developers.

## 5. Technical Roadmap (技术路线图)

### Phase 1: Foundation (Foundation)
*   [x] Basic Credit System (`ClineAccountService` - Existing)
*   [ ] **User Accounts**: Migrate from simple API Keys to JWT/OAuth based auth.
*   [ ] **Settings Sync**: Simple KV store to sync preferences.

### Phase 2: Collaboration & History (Growth)
*   [ ] **Cloud History**: Store task history in the cloud with search capabilities.
*   [ ] **Team Billing**: Allow organizations to purchase credits for employees.
*   [ ] **Shared `.clinerules`**: Centralized management of agent instructions for teams.

### Phase 3: Advanced Compute (Enterprise)
*   [ ] **Remote Sandbox**: Docker-based execution environment API.
*   [ ] **Hosted MCP Servers**: Managed platform for custom tools.
*   [ ] **Enterprise SSO**: SAML/OIDC integration.

## 6. Implementation Notes (实施说明)

*   **Backend Stack**: Node.js/Go, Kubernetes, Postgres, Redis.
*   **Security**: All user data (prompts/code) must be encrypted at rest. SOC2 compliance roadmap.
*   **Migration**: Backward compatibility for users bringing their own API keys (BYOK) is essential.

## 7. Business Model (商业模式)

*   **Free Tier**: BYOK (Bring Your Own Key), local execution.
*   **Pro Tier**: Monthly subscription. Includes managed LLM access (no keys needed), cloud sync, history.
*   **Team/Enterprise**: Centralized billing, SSO, shared tools, priority support, Hosted MCP.

---
*Drafted by Cline Engineering Team*
