# Runbook: HR-to-Identity Lifecycle Automation

## Purpose
Synchronize employee identities and access permissions between OrangeHRM and Authentik using Joiner, Mover, and Leaver automation.

## Execution Schedule
Scripts are executed manually through the IAM Lab Dashboard. In production, automation should run on a recurring schedule or be triggered by HR lifecycle events to minimize access discrepancies.

## Pre-Execution Checks
- Verify OrangeHRM and Authentik are accessible.
- Review the HR vs Identity dashboard for discrepancies.
- Confirm employee termination statuses and department assignments.

## Execution Order
1. **joiner.py:** Provision new employee accounts and assign department access.
2. **mover.py:** Update department permissions and revoke outdated access.
3. **leaver.py:** Disable terminated employee accounts and remove group memberships.

## Validation
- Confirm active employees have the appropriate accounts and department access.
- Verify terminated employee accounts are disabled.
- Confirm outdated group memberships have been removed.
- Verify the HR vs Identity dashboard reports zero findings.
- Re-run the scripts to confirm no unnecessary changes occur (idempotency).

## Troubleshooting and Recovery
If an account is incorrectly disabled:
- Stop further automation.
- Verify the employee's status in OrangeHRM.
- Navigate to Directory > Users in Authentik.
- Reactivate the account and restore authorized group memberships after verification.
- Investigate the root cause and notify the appropriate IAM or security team in a production environment.

## Environment
Personal IAM lab using Python, OrangeHRM, Authentik, and the provided helper module.
