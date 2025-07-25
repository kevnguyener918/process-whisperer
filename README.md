# process-whisperer

A comprehensive framework designed for orchestrating distributed agent operations, streaming complex data, and managing remote endpoints, all powered by integrated AI and SQL backends.

This framework provides the necessary tools to coordinate complex workflows, handle asynchronous data streams, and manage remote execution efficiently, making it ideal for managing distributed AI agents and data processes.

## Features

*   **Agent Orchestration:** Manages the lifecycle and interaction of distributed agents.
*   **Distributed Operations:** Facilitates the orchestration of complex tasks across multiple entities.
*   **AI Integration:** Leverages AI components for advanced data processing and remote handling.
*   **Database Backend:** Uses SQL-based backends for persistence and relation extraction tasks.
*   **Stream Data Management:** Handles real-time streaming of data feeds.
*   **Remote Endpoint Management:** Provides systems for interacting with and managing remote endpoints via secure connections (e.g., SSH).
*   **Data Processing Utilities:** Includes specialized tools for parsing, reading, and analyzing various data formats and source information.

## Architecture Overview

`process-whisperer` operates by combining powerful modular components:

1.  **Agent Core:** Manages agents, their directories, and defines actor behaviors (`src/core/actor.go`, `src/core/agent_directory.go`).
2.  **Data and Communication Layer:** Handles networking, streaming, and communication protocols (`src/network/stream_flusher.go`, `src/network/ssh_client.go`, `src/api/adapter_interface.go`).
3.  **Database Operations:** Integrates SQL capabilities for relation extraction and error handling (`src/db/postgres_relation_extraction.go`, `src/db/pg_error_handler.go`).
4.  **AI Backend:** Interfaces with external AI services to drive complex logic (`src/network/gemini_client.go`).
5.  **Utilities:** Provides generalized tools for file system interaction, parsing (e.g., AST, tar files), and notification systems.

## Setup Instructions

To set up and run the `process-whisperer` framework, follow these general steps:

1.  **Prerequisites:** Ensure you have necessary build tools (e.g., Rust/Cargo, Go environment) and a configured PostgreSQL or compatible SQL backend.
2.  **Configuration:** Configure environment variables and application parameters using the provided configuration file (`config.toml`).
3.  **Environment Setup:** Use Docker to easily provision the execution environment, defined by `dockerfile`.
4.  **Dependency Management:** Dependencies for the core project are managed via `Cargo.toml` (suggesting Rust/Cargo usage).

**Environment Configuration**

The system relies on various configuration settings, including base paths and service configurations. Relevant configuration files include `config.toml` and `supabase_config.toml` for specific service connections.