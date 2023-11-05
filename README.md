# reaction-bus

A high-performance, event-driven framework designed for complex financial system orchestration. `reaction-bus` serves as the central nervous system for executing orders, monitoring system state in real-time, and efficiently indexing all related data structures using sophisticated graph-based search techniques.

## ✨ Features

*   **Event-Driven Execution:** Implements a core message bus (`Order Execution Bus`) that manages system events and command processing in an asynchronous, high-performance manner.
*   **Real-Time State Monitoring:** Tracks and manages the complete state of the system (`Reactor Service State`) allowing for efficient, instantaneous monitoring of execution status and global system statistics.
*   **High-Performance Indexing:** Utilizes algorithms (leveraging approximate nearest neighbors, such as HNSW) to provide extremely fast indexing and retrieval of related data structures critical for pattern matching and lookup.
*   **Robust Networking:** Provides integrated network capabilities for external communication, including HTTPS communication, HTTP parsing, and UDP socket communication.
*   **Modular Design:** Organized into dedicated core modules for execution, statistics, network communication, and utilities.

## 🚀 Architecture Overview

`reaction-bus` is structured around a modular design to ensure performance, scalability, and maintainability, relying heavily on optimized C++ implementations.

| Module | Description | Key Functionality |
| :--- | :--- | :--- |
| **Core** | The heart of the system, handling business logic, execution, and data indexing. | `Order Execution Bus`, `Reactor Service State`, `Stats`, `HNSW Index Construction`. |
| **Network** | Handles all external communication protocols for state reporting and data input. | HTTPS Client, HTTP Parser, UDP Socket. |
| **Utilities** | Provides essential tools and specialized handling for complex data processing and resource management. | Exception handling utilities, Gaussian X functions, Performance logging. |

## ⚙️ Installation

This project is written in C++ and requires a standard C++ build environment.

**Prerequisites:**
*   A C++ compiler (e.g., GCC, Clang).

**Building:**
Due to the performance-critical nature, compilation requires the appropriate dependency configuration using `launch_settings.json` to manage build settings effectively.

1. **Locate:** Ensure the repository root is set, typically defined by settings in `launch_settings.json`.
2. **Compile:** Compile the source files located within the `src/` directory.
3. **Run Tests:** Execute the included testing suite (`tests/*.cpp`) to ensure functional integrity and performance benchmarks.

## 🛣️ Usage

The framework is designed to be integrated into larger applications that require sophisticated handling of order processing and data analytics. Integration involves setting up listeners for the event bus, managing system state using the reactor service, and utilizing the indexing services for fast data lookups.