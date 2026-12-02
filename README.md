# HR-Driven IAM Lifecycle Automation

## Project Overview
Implemented HR-driven identity lifecycle automation using Python, OrangeHRM, and Authentik to streamline user provisioning, access management, and deprovisioning.

## Key Features
- **Joiner:** Automates account creation and department-based access assignment for new employees.
- **Mover:** Updates access permissions during department transfers and removes outdated group memberships.
- **Leaver:** Disables terminated employee accounts and revokes group memberships.

## Technologies Used
- Python
- Authentik (Identity Provider)
- OrangeHRM (Authoritative HR Source)
- REST API

## Security and Business Impact
- Enforces least-privilege access through department-based group assignments.
- Prevents access creep by removing outdated permissions.
- Reduces the risk of unauthorized access from terminated employees.
- Demonstrates how automation can reduce manual identity administration.

## Technical Challenges
Implemented conditional logic, loops, and function calls to automate identity lifecycle operations. Troubleshot Python syntax and indentation errors, reinforcing the importance of accurate control flow and validating access changes against authoritative HR records.

## Production Improvements
Implement centralized audit logging, scheduled execution, and error handling to improve operational reliability, security visibility, and compliance.
