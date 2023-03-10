# workflow-orchestrator

A complete automation pipeline for provisioning systems, executing complex workflows, and establishing authenticated control plane infrastructure.

This repository provides the full automation framework necessary to provision target systems, execute defined operational workflows, and secure the control plane environment using Infrastructure as Code (IaC) principles combined with comprehensive shell scripting for execution and configuration management.

## Overview

The `workflow-orchestrator` is designed to manage the entire lifecycle of system preparation and control plane deployment. It leverages core configuration files (Terraform) and granular execution logic (shell scripts) to ensure reproducible, automated, and audited provisioning processes.

Key functionalities include:

*   **Infrastructure Provisioning:** Defining and provisioning required systems using IaC (Terraform configuration).
*   **System Setup and Installation:** Automated installation and setup of dependencies (e.g., utilizing `fzf_installer.sh`).
*   **Workflow Execution:** Running detailed, multi-stage operational workflows managed by specification files (e.g., `workflow_specification.sh`).
*   **Control Plane Establishment:** Setting up the authenticated core infrastructure (`hermit_bootstrap.sh`).
*   **Security and Auditing:** Implementing setup procedures for control plane elements (e.g., keychain setup, signing guides).
*   **CI/CD Integration:** Tools for building, configuration, and verification (CI scripts, Dockerfiles).

## Installation and Setup

The setup process involves defining the underlying infrastructure architecture and executing the orchestrated series of automation steps within the workflow directory.

### Prerequisites

*   A Linux environment
*   Terraform (for infrastructure management)
*   Bash Shell (for executing workflow scripts)
*   Required system dependencies (as defined within `.tf` files)

### Workflow Execution

To initialize and execute the full automation pipeline, execute the primary install and orchestration scripts sequentially.

1.  **Initialize Infrastructure:** Run infrastructure provisioning commands to establish the base system.
    ```bash
    ./infrastructure.tf plan
    ./infrastructure.tf apply
    ```

2.  **Execute Workflow Phases:** Launch the primary system setup and configuration workflow scripts.
    ```bash
    ./src/install_script.sh
    ./src/hermit_bootstrap.sh
    # Follow specific workflow definitions outlined in src/workflow_specification.sh
    ```

3.  **Complete Setup:** Run subsequent steps to finalize configuration, testing, and control plane configuration.
    ```bash
    ./src/setup_ingress_controller.sh
    ./src/keychain_setup.sh
    ./src/protocol_test_guide.md # Review testing and verification procedures
    ```

Follow the specific run sequences detailed in the `PROTOCOL_TEST_GUIDE.md` for successful deployment and final verification of the provisioned environment.