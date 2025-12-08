summary of project :

Desktop Autonomous Tester (DAT) – LLM-Optimized Comprehensive Architecture Prompt
Goal:
Describe the full pipeline, agent roles, technical connections, data flows, and extensibility points for the DAT system, using terminology and structuring accessible to any advanced LLM or AI agent.

1. Project & Test Suite Creation

Project Initialization:
Users create and manage projects, each associated with a specific application context.

Endpoints: Create/list applications (GET /applications, POST /projects), fetch/update project details (GET/PUT /projects/:id), assign user ownership.


Test Suite Management:
Users upload or auto-generate structured Test Suites (Excel: test_suite.xlsx) per project. Each test suite consists of test cases that describe vague, high-level actions.

Endpoints: Create, link, update, and fetch test suites and test cases (POST /test-suites, POST /test-cases, etc.).




2. Orchestration & Backend Flow

User uploads a Test Suite through the DAT Desktop App (Electron-based UI).
Backend Layer (Python/FastAPI):

Receives Test Suite files and user actions from the desktop client.
May fetch additional test cases and defect data from Jira (Defect & Test Management integration).




3. Agent-Centric Test Execution Pipeline
Reflective Prompt Builder Agent

Invocation: Always processes input test case descriptions first.
Function:

Refines vague, natural language action descriptions from test cases (Excel/Jira) into precise, context-enriched prompts.
Ensures prompts are clear for both planning (reasoning) and UI grounding.
Applies Criticism Agent logic for fallback, error handling, and deterministic prompt rewriting when needed.
Saves finalized, execution-ready prompts in the Test Cases & Results DB to enable prompt versioning, deduplication, and auditability.



CUA Agent (Contextual UI Agent)

Role:

Receives only finalized prompts from the Reflective Prompt Builder Agent.
Responsible for robust, context-aware UI automation.


Architecture:

Reasoning/Planning Module: Utilizes a powerful LLM (e.g., Claude, GPT-4) for decomposing tasks, execution planning, and sequencing.
Grounding Module: Uses specialized models (e.g., GTA, OpenCUA, OmniParser) for UI element/coordinate detection, actionable step mapping, and screenshot capture.


Framework Features:

Modular selection/mixing of LLMs: Compose reasoning models with UI grounding models for best-in-class automation.
Optimized for robust navigation, UI accessibility, and error resilience.


Reference: CUA documentation’s complex UI navigation.


4. Execution, Storage, and Reporting

Execution Triggers & Monitoring:

Test runs are managed via backend endpoints (POST /test-executions, etc.).
Execution status, errors, and results are traceable via API and UI.


Result and Prompt Storage:

All finalized prompts and test results are persisted in PostgreSQL (Test Cases & Results DB).
Screenshots, UI visual proofs, and debugging images are stored in Google Cloud.


Report Generation:

The Report Generator Agent aggregates results, prepares summaries/diagnostics, and exposes report metadata and run details to the user (via API endpoints).


Defect Handling & Retry:

Failed tests are flagged in system status, moved to the defect center, and are available for user-triggered re-runs after remediation.




5. Extensibility and Custom Logic

Extensible Backend:
Architecture includes hooks and APIs for the addition of plugins, custom test steps, advanced reporting, or business-specific logic—referenced in detailed documentation.
Edge Case Support:
Reflection agent logic (Prompt + Criticism agent) provides deterministic fallback, lower token/cost usage, and increased resilience during ambiguous or repetitive tasks.


6. Data Flow (Per Architecture Diagram)


Test Suites uploaded via Electron App → Backend Layer → Reflective Prompt Builder Agent → Finalized prompts → CUA Agent (Reasoning + Grounding via dual LLM providers) → Automated UI Actions & screenshots → Results/Prompts to DB, Screenshots to Cloud → Report Generator → User/defect center feedback loop.


Legend:

Green: Input, Orange: Process, Blue: Optional, Yellow: Datastore, Cloud: Cloud Storage, Dotted: Optional.




Summary Prompt for LLMs:

“Simulate a desktop autonomous testing solution where users submit vague, natural language test steps through a desktop app. A reflection agent standardizes and sharpens these steps into precise prompts, leveraging fallback and criticism logic for determinism and efficiency. A contextual UI agent—composed of both reasoning and grounding LLMs—executes the specified actions on software UIs, handles navigation, element detection, and screenshotting. All actions, prompts, and results are versioned in a database, screenshots in cloud, and failed tests routed to a defect center for user-driven re-run. Backend and extensibility managed via Python/FastAPI/Jira-integrated microservices, with complete, traceable REST APIs for orchestration, execution, and reporting.”

