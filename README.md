# Template Engineer

**Framework for managing dynamic content pipelines, agent interactions, and structural component testing.**

---

## Overview

`Template-Engineer` is a robust framework designed to orchestrate complex operations involving dynamic content generation, intelligent agent interactions, and the structural testing of resulting components. It serves as a cohesive system for managing the full content pipeline, from template selection and agent orchestration to network operations and stringent component validation.

This repository provides the tools and utilities necessary to build dynamic content workflows by:
1. Managing agent interaction and command execution.
2. Handling complex sequence processing and rate limiting.
3. Structuring data management (e.g., UUID generation).
4. Facilitating structural testing across components and interactions.

## Features

### Agent Interaction & Orchestration
The system centers around specialized agents capable of exploring content, compiling templates, and coordinating complex sequences. Agents interact with external APIs and runtime environments, integrated via components like `google_sheets_disconnect` and browser runtime functions.

### Dynamic Content Pipelines
Provide a unified manner to define content flows using template picker functionality (`template_picker.tsx`) and specialized agents (`template_compiler.ts`) to transform raw data into structured, deployable content.

### Structural Component Testing
Comprehensive testing suite (`tests/*` directory) ensures the reliability of the pipeline. Testing covers agent interactions (`gemini_agent_rpc_dispatcher_test.ts`), data integrity checks, static styling, and various complex sequencing logic.

### Utility & Infrastructure
Core utilities ensure reliable performance and data handling:
*   **Rate Limiting:** Controlled system operations via dedicated rate limiter utilities.
*   **Sequencing:** Manages complex operational flow via sequence handlers.
*   **Data Integrity:** Robust unique ID handling for content tracking.
*   **Worker Processing:** Dedicated parsers and workers for asynchronous content processing.

## Setup

The repository is designed for environments utilizing TypeScript and potentially a Node.js runtime.

**Prerequisites:**
*   Node.js (or suitable execution environment)
*   npm (or Yarn)

**Installation:**

1. Clone the repository:
   ```bash
   git clone https://github.com/thedungeater129/template-engineer.git
   cd template-engineer
   ```
2. Install dependencies:
   *(Note: Dependency files are assumed to exist, typically managed via a package.json setup)*
   ```bash
   npm install
   ```

**Running the Application:**

The primary workflow typically involves running the agent explorer or initiating a sequence handler to begin the content generation process. Specific entry points and dependencies are defined within `src/index.ts` or module definitions.

## Project Structure

The project is organized to separate agent logic, utility functions, network operations, components, and automated testing:

- **`src/agent/`**: Contains logic for custom agents, such as `explorer_agent.ts` and `template_compiler.ts`.
- **`src/utils/`**: Houses shared functions, including rate limiters and URI testing utilities.
- **`src/network/`**: Manages external communication and runtime interactions (e.g., `browser_runtime.ts`, `google_sheets_disconnect.ts`).
- **`src/sequence_handler.ts`**: Coordinates complex multi-step operational workflows.
- **`src/components/`**: Frontend interface components for state and rendering (e.g., `avatar-group.tsx`).
- **`tests/`**: Contains comprehensive unit and integration tests for the agents, utilities, and pipeline components.