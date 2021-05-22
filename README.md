# traceparent-navigator

A system for orchestrating hardware data acquisition, secure token management, and real-time tracing across distributed processing workflows.

`traceparent-navigator` is a robust system designed to manage complex data pipelines by integrating hardware interfaces, implementing secure state persistence through token management, and providing holistic real-time tracing across distributed systems. It serves as an intermediary layer, ensuring reliable data acquisition and tracing of execution paths through various processing steps.

## Features

*   **Hardware Data Orchestration:** Manages the acquisition and processing of data from external hardware sources, including specialized clients for tracking and provider integration.
*   **Secure Token Management:** Implements a comprehensive system for generating, storing, and persisting secure tracking tokens, ensuring data integrity and access control within distributed workflows.
*   **Real-time Tracing:** Provides end-to-end tracing capabilities (`traceparent` infrastructure) to monitor and visualize the flow of execution and data acquisition across complex, distributed jobs.
*   **Distributed Workflow Management:** Handles event triggers, goal routing, and file operations to coordinate complex steps in distributed processing systems.
*   **Plugin Architecture:** Features flexible networking components (`aws_provider`, `plugin_service`) allowing connection and operation with external distributed services.
*   **Data Persistence:** Implements dedicated database subsystems (`journal_system`, `indexer`) for reliably logging weights, tokens, and status information.

## Installation

This project is written in Rust.

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/josephsmith682/traceparent-navigator.git
    cd traceparent-navigator
    ```

2.  **Build the project:**
    ```bash
    cargo build
    ```

## Setup and Usage

The system is designed to be used as a core engine for orchestrating data workflows. Usage typically involves defining goals, triggering acquisition processes, and monitoring the resulting trace:

### Tracing Workflows

The core mechanism relies on `traceparent_injection_hook` and specialized event triggers to log the lifecycle of hardware data acquisition and distributed calculation requests.

**Orchestration Steps:**

1.  **Configure Connections:** Establish connections to necessary external services (e.g., telemetry via `aws_provider`, location data via `garmin_client`).
2.  **Acquire Data:** Initiate hardware data acquisition through the configured network drivers and injector modules (`gps_spike_injector`).
3.  **Token Synchronization:** Tokens are generated, persisted (`token_persistence`), and used to secure derived data sets during distribution.
4.  **Event Routing:** Use the core routing system (`goals_router`, `event_triggers`) to manage conditional execution based on acquired data or system status changes.
5.  **Trace Compilation:** Trace data is captured via various modules (`data_extractor`, `core`) and injected via the `traceparent_injection_hook` to maintain a traceable path across the entire process.

### Architecture Overview

The system architecture is separated into dedicated modules for core logic, network communication, database management, and utilities:

*   **`core/`**: Contains the central event and workflow logic (e.g., `goals_router`, `data_extractor`, `architecture`).
*   **`network/`**: Interfaces handling external communication, hardware connectivity, and cloud provider interactions (e.g., `garmin_client`, `aws_provider`).
*   **`db/`**: Handles all state management, journaling, and persistence (e.g., `token_persistence`, `journal_system`).
*   **`utils/`**: Provides helper functionalities for file operations, format generation, and common utility tasks (e.g., `file_operations`, `template_loader`).