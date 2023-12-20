# Artifact-Grid

Artifact-Grid defines the core services for orchestrating workspace file actions, agent communication, and end-to-end operation testing within complex environments. It serves as the backbone for managing agent workflows, state checkpointing, artifact monitoring, and defining operational schemas.

## Features

*   **Workspace Orchestration:** Manages file actions and state for entire workspace operations.
*   **Agent Communication:** Provides robust mechanisms for communicating with internal agents, handling instructions, and collecting operational results.
*   **End-to-End Testing:** Implements service-level testing modules, including real-time client updates and differential comparison tools, allowing for rigorous validation of operational flows.
*   **Artifact and Schema Management:** Defines clear contracts for data handling via JSON schemas (`schema.yaml`, `user_schema.ts`) and manages operational checkpoints (`cache_cleanup.ts`, `snapshot_resolver.ts`).
*   **Frontend Integration:** Designed with interactive components for visualizing agent context, file operations, and session history.
*   **Service Layer:** Provides a RESTful interface built with Fastify to expose core functionalities and service communication.

## Getting Started

### Prerequisites

Ensure you have Node.js and npm/yarn installed. Dependencies for development setup are defined through installation scripts, though the core setup relies heavily on the provided configuration files.

### Setup Instructions

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/benman1928/Artifact-Grid.git
    cd Artifact-Grid
    ```

2.  **Configure Environment:** Review and adjust the following configuration files to align with your operational needs:
    *   `spark_properties.yaml`: Defines core operational parameters for the system.
    *   `schema.yaml`: Defines the structure for artifact and data management.
    *   `agent_instructions.yaml`: Specifies the command formats and interaction rules for orchestrating agents.
    *   `cd.yml`: Configuration for command or workflow definitions.

3.  **Start the Service:** The core API server is run using the Fastify implementation.
    ```bash
    npm run start:server
    ```
    The operational services are orchestrated through the configured paths (e.g., Agent communication via `agent_*` files, operation flow control via `sequence_flow_handler.ts`).

4.  **Development:** UI and frontend components can be developed by integrating with router events and state management utilities (`src/angular_router_events.ts`, `src/etc_test.ts`).

## Core Concepts

### Agent & Workspace Core
The system manages state persistence (`src/ichat_session_worktree_checkpoint_service.ts`), file hashing and artifact resolution (`src/file_hashing.ts`, `src/snapshot_resolver.ts`), and structured instructions for AI agents (`src/agent_instructions.yaml`). All interaction flows are handled by centralized components like `src/workspace_connector.ts` and the main orchestrating layer (`src/e2e_runner.ts`).

### Data Integrity and Validation
Data schemas are strictly enforced using `src/user_schema.ts` and related forms/data handlers. Operations are validated against defined contracts, supporting verifiable execution and robust testing across all pipeline stages.

### Service Architecture
The core logic is decoupled into file operation components (`src/file_pusher.ts`, `src/cache_cleanup.ts`), interface definitions (`src/db/src_storage_interface.ts`), and a communication layer that binds actions and tests to the server (`src/fastify_server.ts`).