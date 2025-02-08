# AgentMatrix-Control

The comprehensive stateful control and interaction module for coordinating heterogeneous agents, data workflows, and system integration.

AgentMatrix-Control is designed to serve as the central hub for managing complex, multi-agent systems. It orchestrates interactions between various agents, manages system states, handles complex data workflows, and provides robust integration capabilities with external services and data repositories. The system focuses on ensuring coordinated state propagation, efficient data handling, and accessible user interactions.

## Features

*   **Stateful Agent Coordination:** Manages the complete lifecycle and state propagation for heterogeneous agents (via `session_manager` and `broadcast_model`).
*   **Deep System Integration:** Provides modules for connecting to external services, including GraphQL scanning, GitHub pull request providers, and potential system endpoints (`mcp_server_connector`).
*   **Data and Workflow Management:** Includes dedicated logic for database operations, tracking sequence statistics, and handling dynamic system outputs.
*   **Advanced Interaction Layer:** Facilitates user-to-agent interaction through services, inline editing triggers, and comprehensive input handling.
*   **Visualization & Frontend Components:** Supplies sophisticated UI components for managing agent panels, task properties, scheduling controls, and task views.
*   **System Utilities:** Features extended utilities for environment variable detection, caching, notification handling, date formatting, and documentation for effective development workflow.

## Setup

This module is designed as a backbone for complex control systems, typically executed within a Node.js/TypeScript environment requiring configuration for agent initialization and database connectivity.

### Prerequisites

*   Node.js runtime environment
*   npm or yarn for dependency management

### Installation

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/mohakim1928/AgentMatrix-Control.git
    cd AgentMatrix-Control
    ```

2.  **Install Dependencies:**
    Refer to `package.json` for explicit dependencies. If following standard practice, run:
    ```bash
    npm install
    ```

3.  **Configuration:**
    Environment variables and data files must be configured for linking to external systems (database endpoints, API keys, etc.) as defined within the service layer files (e.g., `src/core/session_manager.ts`, `src/network/mcp_server_connector.ts`).

## Modules Overview

The repository is structured into three main operational layers:

### 📦 Core Logic (`src/core/`)
This layer houses the brain of the system, managing state, control flow, and agent coordination.
*   **Agent Management:** `session_manager.ts`, `broadcast_model.ts`, `contact_on_sequence_model.ts`
*   **Interaction Services:** `user_interaction_service.ts`, `inline_edit_triggerer.ts`, `input_handler.ts`
*   **Analysis & Control:** `project_analyzer.ts`, `global_mix_coordinator.ts`
*   **System Hooks:** `resource_hooks.ts`

### 🔌 API & Networking (`src/api/`, `src/network/`)
Handles all external data retrieval and system communication.
*   **API Endpoints:** Integrations for GraphQL scanning (`graphql_scanner.ts`), User Routes (`user_routes.ts`), and GitHub interaction (`github_pull_request_providers.ts`).
*   **Connectivity:** MCP server connection via `mcp_server_connector.ts`.

### 💾 Data & Persistence (`src/database/`)
Manages persistent data storage for agent status and sequence metrics.
*   **Storage:** Low-level data structures via `terminal_store.ts`.
*   **Analytics:** Tracking data through `sequence_stats_repository.ts`.

### 🖥️ UI Components (`src/components/`)
Provides the functional front-end elements for agent oversight and user input.
*   **Agent Panels:** `agent_panel.tsx`, `agent_stateful_domain_propagation_test.ts`
*   **Information Display:** `instagram_manage.tsx`, `task_properties.tsx`, `page_icon.tsx`
*   **Interaction Controls:** `schedule_buttons.tsx`, `checkbox.tsx`, `drag_view.tsx`

### ⚙️ Utilities (`src/utils/`)
Provides essential functions for external operations, state management, and logging.
*   **Temporal & Caching:** `date_formatter.ts`, `cache_utils.ts`, `event_loader.ts`
*   **External Mocking:** `mock_notifications.ts`
*   **System Awareness:** `shell_env_detection_capability.ts`
*   **Documentation/Messaging:** `spine_documentation.ts`, `toast_manager.ts`