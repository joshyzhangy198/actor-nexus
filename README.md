# actor-nexus

A modular framework for coordinating specialized agents, managing object states, and streamlining operational workflows through defined data pipelines and command flows.

Actor-Nexus provides the infrastructure necessary to manage complex operational workflows by allowing specialized agents to interact, execute commands, process data flows, and maintain object states cohesively. It establishes a centralized hub for coordinating numerous independent agents, providing robust logging, metadata management, and operational tools for workflow orchestration.

## Features

*   **Agent Coordination:** A centralized hub for managing, delegating commands, and coordinating interactions among specialized agents.
*   **Object State Management:** Mechanisms to track and persist the states of various objects and operational entities.
*   **Data Pipelines and Workflows:** Defined pipelines enabling structured data flow and complex operational workflows using defined command flows.
*   **Skill Management:** Framework for defining, registering, and utilizing specialized skills possessed by agents.
*   **Dynamic System Interaction:** Tools for handling file input/output, browsing capabilities, asset management, and implementing complex logic checks and filters.
*   **API & Reporting:** Dedicated endpoints for ingest operations, handling commands, command logging, metadata tracking, and report rendering.
*   **Rule and Configuration Driven:** Use of TOML files for clear configuration and rule manifest definitions to govern operational flow.

## Architecture

Actor-Nexus is designed around a modular, Go-centric architecture, allowing specialized components (actors) to be seamlessly stitched together by the central Nexus hub.

### Core Components:

*   **The Hub (`src/hub.go`):** Serves as the central coordinating mechanism, directing tasks, managing agent routing, and processing flows.
*   **Actors and Skills (`src/actor.go`, `src/skills.go`, `src/delegate_to_agent.go`):** Represents the specialized agents, defining their abilities and allowing the system to delegate tasks effectively.
*   **Data & State Management (`src/data_model.go`, `src/metadata.go`, `src/db/webhook_store_impl.go`):** Defines the data structures and handles persistence for object states and operational metadata through a webhook-based store mechanism.
*   **Execution Layer (`src/core/err.go`, `src/log_wrapper.go`):** Provides robust error handling and centralized logging for every executed command and workflow step.
*   **I/O and External Services (`src/file_io.go`, `src/asset_handler.go`, `src/network/browse_tools.go`):** Interfaces for interacting with the external environment and managing file operations.

## Getting Started

Due to its nature as a framework, the primary setup involves managing configuration and deploying the core services.

### Prerequisites

*   Go programming environment

### Installation

1.  Clone the repository:
    ```bash
    git clone https://github.com/joshyzhangy198/actor-nexus.git
    cd actor-nexus
    ```

2.  Configure Settings:
    Define agent roles, rules, and system configurations using the TOML manifest files.
    *   Review and update `config.toml`.
    *   Configure operational rules in `rules_manifest.toml`.

### Conceptual Workflow

The typical operational flow involves:

1.  **Configuration:** Define agent skills (`src/skills.go`) and operational rules (`rules_manifest.toml`).
2.  **Ingestion:** Receive input (e.g., via `src/api/ingest.go`).
3.  **Processing:** The Hub coordinates the input, utilizing specialized tools (`src/network/browse_tools.go`, `src/file_io.go`) and processing logic (`src/scanner_logic.go`, `src/checkfilter.go`).
4.  **Action:** Delegate the required actions to specialized agents via command flows managed by the `mcp_handler` and `delegate_to_agent`.
5.  **State Update:** Monitor and persist all operational results and metadata using the webhook store mechanism implemented by `webhook_store_impl`.

## API Endpoints Reference

The core functionality is exposed via several API handlers:

*   `/api/ingest`: Handles initial data intake.
*   `/api/frontdoor_parser`: Processes incoming data structures.
*   `/api/command_comment`: Logs detailed information about executed commands.
*   `/api/report_renderer`: Generates and renders operational reports.
*   `/api/install_cmd`: Provides utility commands related to installation or setup (e.g., specific to frontdoor components).