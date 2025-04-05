# agentflow-forge

A framework for defining, executing, and tracking complex agent-based workflows within a collaborative workspace environment.

**agentflow-forge** is a comprehensive framework designed to provide structure, accountability, and control over complex agent-based workflows in a shared context. It empowers developers and teams to define sophisticated agent logic, manage state, execute distributed tasks, integrate custom skills, and track the execution history in a highly collaborative environment.

---

## ✨ Features

*   **Agent Workflow Definition:** Define sophisticated, multi-step workflows for complex tasks orchestrated by autonomous or collaborative agents.
*   **Collaborative Workspace:** Facilitate shared execution and state management across multiple agents and users within a central workspace.
*   **Execution Tracking:** Comprehensive logging of workflow executions, decisions, and history for debugging, auditing, and analysis.
*   **Plugin and Skill Integration:** Mechanism for defining, resolving, and integrating custom agent skills and plugins to extend agent capabilities.
*   **Real-time State Management:** Track and synchronize the state of agents and interactions through various modules (`peer_state`, `sessions_history`).
*   **System Integrity Checks:** Logic for monitoring usage, reconciling resource consumption, and managing system commands (`pipelines_delete_command`).
*   **Networking Capabilities:** Support for broadcast server mechanisms to enable distributed communication of workflow events.

## 🚀 Setup and Installation

Due to its architecture focusing on client-side SDK demonstrations, workspace services, and API scaffolding, the project primarily involves bundling modules, and integration must follow the provided documentation and restructuring notes.

### Prerequisites

*   Node.js environment (for TypeScript execution)
*   npm or yarn (for dependency management)

### Installation Steps

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/stevadora-harrison3/agentflow-forge.git
    cd agentflow-forge
    ```

2.  **Install Dependencies:**
    Install required dependencies defined in `package.json`.
    ```bash
    npm install
    ```

3.  **Configure Workspace:**
    Use the configuration files to define environment settings and schema rules:
    *   Review `cd.yml` for directory and operational settings.
    *   Review `refactoring_instructions.yaml` for migration guides.
    *   Review `documentation.yaml` for API and workflow explanations.

4.  **Execute Tests (Optional but Recommended):**
    Run the defined end-to-end and agent discovery tests to validate the framework integrity.
    ```bash
    npm test -- --watch
    # Or run specific tests:
    ./tests/e2e_harness_test.ts
    ./tests/agent_discovery_test.ts
    ```

## 🧭 Architecture Overview

The `agentflow-forge` framework is built upon several core functional layers that handle coordination, definition, tracking, and presentation of agent logic:

*   **Workspace Service:** Core module responsible for orchestrating workflows and managing workspace state (`src/workspace_service.ts`).
*   **Agent Capabilities:** Definitions for various abstract components, including Prompt Elements, Decisions Logs, and Contact sequence models (`src/prompt_element.ts`, `src/contact_on_sequence_model.ts`).
*   **Execution History:** Components dedicated to persisting the history and logs of all workflow executions and system activities (`src/workflow_execution_history.ts`, `src/decisions_log.ts`).
*   **Skill & Plugin Resolution:** Logic supporting the dynamic lookup and execution of custom skills and plugins (`src/skill_resolver.ts`, `src/plugin_definition.ts`).
*   **Peer and Network States:** Management of synchronization and peer communication, including broadcast capabilities (`src/peer_state.ts`, `src/network/broadcast_server.ts`).
*   **Data Management:** Utility functions for file system interaction and entity lookups (`src/file_system_utils.ts`, `src/contacts_on_sequence.ts`).

## 📖 Getting Started with Agents

Agents within this framework operate by defining roles via SDK patterns and executing planned sequences:

1.  **Define the Interaction:** Use concepts like the Prompt Element structure to define inputs and outputs that guide the agent.
2.  **Establish Sequence:** Implement state management via Sequence Models to define the intended flow and required contacts between steps.
3.  **Resolve Skills:** Integrate custom capabilities by registering skills with the resolver system, allowing agents to acquire necessary functions from the workspace.
4.  **Execute:** Trigger workflow execution via the Workspace Service, which initiates distributed monitoring and logging across the entire execution path.