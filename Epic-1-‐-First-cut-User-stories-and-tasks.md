Excellent idea. Consolidating everything into a final, comprehensive version of Epic 1 is the perfect way to create a master blueprint for the foundational phase of your project.

Here is the complete and detailed breakdown of Epic 1, incorporating all the User Stories and Tasks we've discussed, including the crucial additions for CI and service health checks.

---

## Epic 1: Foundational Infrastructure, Environment, & Conventions

*   **Goal:** To create a consistent, containerized, and reproducible local development environment, and to establish the core project conventions, documentation, and automated guardrails necessary for efficient and consistent development by both humans and AI agents.
*   **Labels:** `epic`

---

### User Story 1.1: Establish Project Structure & Conventions

*   **Title:** `[Story] Establish Project Structure & Conventions`
*   **As a:** Project Maintainer
*   **I want:** A clear and enforceable set of rules for repository layout, code style, and contribution workflow
*   **So that:** All contributors (human or AI) can work efficiently and produce code that is consistent, readable, and easy to maintain.
*   **Labels:** `story`, `documentation`, `epic: foundational-infrastructure`
*   **Acceptance Criteria:**
    *   An `AGENTS.md` file providing an operating manual for AI contributors exists.
    *   A `CONVENTIONS.md` file defining the repository layout and naming standards exists.
    *   Automated code formatting and linting are configured for both the Java and Python codebases.
    *   A `CONTRIBUTING.md` file details the end-to-end development workflow.
    *   GitHub Issue Templates for `Task` and `Bug Report` are created.

---
#### **Tasks for Story 1.1:**

*   **► Task 1.1.1: Create `CONVENTIONS.md` Document**
    *   **Title:** `Task: Create CONVENTIONS.md document`
    *   **Objective:** To create the single source of truth for repository structure and naming conventions.
    *   **Definition of Done:** The `CONVENTIONS.md` file exists and contains sections for Directory Structure, Naming Conventions, Code Style Guidelines, and API Design.

*   **► Task 1.1.2: Configure Linters and Formatters**
    *   **Title:** `Task: Configure linters and formatters`
    *   **Objective:** To create configuration files that will automatically enforce code style.
    *   **Definition of Done:** `checkstyle.xml` (Java) and `pyproject.toml` (Python) files are created and integrated into their respective build/validation tools.

*   **► Task 1.1.3: Create `CONTRIBUTING.md` Guide**
    *   **Title:** `Task: Create CONTRIBUTING.md guide`
    *   **Objective:** To document the complete step-by-step development workflow.
    *   **Definition of Done:** The `CONTRIBUTING.md` file exists and contains a clear, step-by-step guide for developers.

*   **► Task 1.1.4: Create GitHub Issue Templates**
    *   **Title:** `Task: Create GitHub Issue Templates`
    *   **Objective:** To structure all new issues for maximum clarity and context.
    *   **Definition of Done:** The `.github/ISSUE_TEMPLATE/` directory contains `task.md` and `bug_report.md` templates, and they are available on the GitHub UI.

*   **► Task 1.1.5: Create `AGENTS.md` Operating Manual**
    *   **Title:** `Task: Create AGENTS.md operating manual`
    *   **Objective:** To create a dedicated instruction manual for AI coding agents.
    *   **Definition of Done:** An `AGENTS.md` file exists and contains sections for High-Level Directive, Command Reference, Architectural Patterns, and Security Constraints.

---

### User Story 1.2: Configure Data Stores

*   **Title:** `[Story] Configure Data Stores`
*   **As a:** Developer
*   **I want:** The database schema and search index to be correctly initialized
*   **So that:** The application has the necessary structures to store and search for action embeddings.
*   **Labels:** `story`, `database`, `epic: foundational-infrastructure`
*   **Acceptance Criteria:**
    *   The `actions` table in the MariaDB database contains an `embedding` column of type `BLOB`.
    *   The `actions-index` exists in Elasticsearch with the correct mapping for a `dense_vector` field.

---
#### **Tasks for Story 1.2:**

*   **► Task 1.2.1: Write SQL Migration for MariaDB Schema**
    *   **Title:** `Task: Write SQL migration for MariaDB schema`
    *   **Objective:** Create a script to add the `embedding` column to the `actions` table.
    *   **Definition of Done:** The SQL migration script exists and can be applied successfully against the database. The `embedding` column is confirmed to exist.

*   **► Task 1.2.2: Create Script for Elasticsearch Index Mapping**
    *   **Title:** `Task: Create script for Elasticsearch index mapping`
    *   **Objective:** Create a script to initialize the Elasticsearch index with the correct mapping.
    *   **Definition of Done:** A shell script exists that successfully creates the Elasticsearch index with the correct `dense_vector` mapping.

---

### User Story 1.3: Setup Core Application Containers

*   **Title:** `[Story] Setup Core Application Containers`
*   **As a:** Developer
*   **I want:** A single command to start all required backend services (Quarkus, Python, DB, Search) in my local environment
*   **So that:** I can build and test the complete system reliably and consistently without complex manual setup.
*   **Labels:** `story`, `ops`, `epic: foundational-infrastructure`
*   **Acceptance Criteria:**
    *   A `docker-compose up` command successfully builds and starts all required containers.
    *   The Quarkus and Python application containers start and can communicate with each other.
    *   The database and search engine containers start and persist data between restarts.
    *   The main `README.md` file clearly documents the setup process.

---
#### **Tasks for Story 1.3:**

*   **► Task 1.3.1: Create Dockerfile for Quarkus Application**
    *   **Title:** `Task: Create Dockerfile for Quarkus application`
    *   **Objective:** Create a multi-stage `Dockerfile` for the Java/Quarkus backend.
    *   **Definition of Done:** The `Dockerfile` exists and successfully builds a runnable container image.

*   **► Task 1.3.2: Create Dockerfile for Python FastAPI Application**
    *   **Title:** `Task: Create Dockerfile for Python FastAPI application`
    *   **Objective:** Create a `Dockerfile` for the Python Embedding Service.
    *   **Definition of Done:** The `Dockerfile` exists and successfully builds a runnable container image.

*   **► Task 1.3.3: Create `docker-compose.yml` for Local Development**
    *   **Title:** `Task: Create docker-compose.yml for local development`
    *   **Objective:** Create a `docker-compose.yml` file to define and orchestrate all services.
    *   **Definition of Done:** The `docker-compose.yml` file exists and successfully starts all four containers (`quarkus-app`, `embedding-app`, `mariadb`, `elasticsearch`).

*   **► Task 1.3.4: Update `README.md` with Setup Instructions**
    *   **Title:** `Task: Update README.md with Setup Instructions`
    *   **Objective:** Create a clear, concise guide for developers on how to start the local environment.
    *   **Definition of Done:** The `README.md` file contains the specified "Local Development Setup" section and commands.

---

### User Story 1.4: Implement Service Health Checks

*   **Title:** `[Story] Implement Service Health Checks`
*   **As a:** Developer / DevOps Engineer
*   **I want:** Each microservice to expose a standardized health check endpoint
*   **So that:** The container orchestrator (`docker-compose`, Kubernetes) can automatically determine if the service is running correctly.
*   **Labels:** `story`, `ops`, `epic: foundational-infrastructure`
*   **Acceptance Criteria:**
    *   The Quarkus application responds with a `200 OK` on a `GET /q/health/live` request.
    *   The Python FastAPI application responds with a `200 OK` on a `GET /health` request.
    *   The `docker-compose.yml` file uses these health check endpoints to determine service readiness.

---
#### **Tasks for Story 1.4:**

*   **► Task 1.4.1: Verify Quarkus Health Check Endpoint**
    *   **Title:** `Task: Verify Quarkus Health Check Endpoint`
    *   **Objective:** Ensure the default Quarkus health check is enabled and accessible.
    *   **Definition of Done:** The `quarkus-smallrye-health` dependency is confirmed to be present in the `pom.xml`.

*   **► Task 1.4.2: Implement Health Check Endpoint in FastAPI**
    *   **Title:** `Task: Implement Health Check Endpoint in FastAPI`
    *   **Objective:** Add a simple `/health` endpoint to the Python service.
    *   **Definition of Done:** The `/health` endpoint is implemented and returns a `{"status": "ok"}` JSON response.

*   **► Task 1.4.3: Update `docker-compose.yml` with Health Checks**
    *   **Title:** `Task: Update docker-compose.yml with Health Checks`
    *   **Objective:** Use the new health check endpoints to make the local environment startup more reliable.
    *   **Definition of Done:** The `docker-compose.yml` file contains a `healthcheck` section for both application services, and `depends_on` uses `service_healthy`.

---

### User Story 1.5: Establish Continuous Integration Pipeline

*   **Title:** `[Story] Establish Continuous Integration Pipeline`
*   **As a:** Developer
*   **I want:** A CI pipeline that automatically builds and tests the applications on every pull request
*   **So that:** We can ensure code quality, prevent regressions, and have confidence that the `main` branch is always stable.
*   **Labels:** `story`, `ci-cd`, `ops`, `epic: foundational-infrastructure`
*   **Acceptance Criteria:**
    *   A GitHub Actions workflow is triggered automatically on every Pull Request against the `main` branch.
    *   The workflow runs all linter, formatter, and unit test checks for both applications.
    *   The workflow builds the Docker images for both applications.
    *   The status of the CI check (pass/fail) is clearly visible on the Pull Request.

---
#### **Tasks for Story 1.5:**

*   **► Task 1.5.1: Create GitHub Actions Workflow for PR Validation**
    *   **Title:** `Task: Create GitHub Actions Workflow for PR Validation`
    *   **Objective:** Create the main YAML file for the CI workflow.
    *   **Definition of Done:** The `.github/workflows/pr-validation.yml` file is created with the correct `on: [pull_request]` trigger and job structure.

*   **► Task 1.5.2: Implement CI Job for Java/Quarkus Validation**
    *   **Title:** `Task: Implement CI Job for Java/Quarkus Validation`
    *   **Objective:** Add a job to the workflow file that validates the Quarkus application.
    *   **Definition of Done:** The `validate-quarkus` job exists and contains steps to lint, test, and build the Docker image for the Java service.

*   **► Task 1.5.3: Implement CI Job for Python/FastAPI Validation**
    *   **Title:** `Task: Implement CI Job for Python/FastAPI Validation`
    *   **Objective:** Add a job to the workflow file that validates the Python application.
    *   **Definition of Done:** The `validate-fastapi` job exists and contains steps to lint, test, and build the Docker image for the Python service.