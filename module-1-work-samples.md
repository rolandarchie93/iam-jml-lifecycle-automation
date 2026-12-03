# Module 1 work samples

Downloaded 2026-12-03 15:07

## Module 1: your ticket queue

### Ticket 1: Just add him to Avengers

From: Avengers team lead · Priority: Normal

**The ask**

Hey IT, Andrew Chanthaphone started last week and he can't see any of our team's stuff. Can you just add him to the Avengers group? Thanks.

**My reply**

I reviewed Andrew's HR record and confirmed that his department is listed as unassigned instead of Avengers. I manually added Andrew to the Avengers group, which created an access discrepancy that the mover script resolved by removing incorrect membership and retaining his original group. To ensure Andrew retains Avengers access, HR must update his department assignment following proper authorization.

Reply saved 2026-12-03 13:55

**Check my work**

- PASS (2026-12-03 13:55): andrew's department groups are exactly dept-unassigned and HR still has him with no Sub Unit.
- PASS (2026-12-03 13:55): mover.py was run after this ticket was opened.
- PASS (2026-12-03 13:55): A reply is saved.

### Ticket 2: Update a work email

From: HR coordinator · Priority: Low

**The ask**

Jennifer Walters has changed her last name. Her new work email is jennifer.jameson@company.com. Can you update her Work Email in OrangeHRM for me? No rush.

**My reply**

Jennifers work email was updated in OrangeHRM, however, the automation failed to correlate the new email with her existing identity, creating a duplicate account and leaving an active orphaned account that will require remediation.

Reply saved 2026-12-03 14:08

**Check my work**

- PASS (2026-12-03 14:08): Jennifer Walters' Work Email is jennifer.jameson@company.com.
- PASS (2026-12-03 14:08): joiner.py, mover.py and leaver.py were each run after this ticket was opened.

### Ticket 3: She still needs Avengers until month-end

From: Avengers team lead · Priority: High

**The ask**

Kate Bishop moved to X-Men, but she's still handing off two of our projects. Please leave her in the Avengers group until the end of the month.

**My reply**

Kate is currently assigned to the X-Men department and is no longer a member of the Avengers group. If I manually restored her Avengers membership is would create access discrepancy that the Mover script would automatically correct. I would recommend submitting an approved temporary access exception with an expiration date to support the project while maintaining least privilege and preventing access creep.

Reply saved 2026-12-03 14:13

**Check my work**

- PASS (2026-12-03 14:13): kate.bishop's department groups are still exactly dept-x-men.
- PASS (2026-12-03 14:13): A reply is saved.

### Ticket 4: Don't cut him off until 3pm

From: HR business partner · Priority: Urgent, confidential

**The ask**

Marc Spector is being let go today. The meeting is at 3:00pm and security walks him out after. I'm going to enter the termination in OrangeHRM this morning so it's done. Please make sure nothing changes for him before 3.

**My reply**

Marc has an active Authentik account and belongs to the dept-avengers group. The existing automation checks whether a termination date exists instead of looking at a scheduled termination time, meaning entering the termination at 9:00 AM could result in Marc losing access earlier than intended.

I recommend recording the termination at 3:00 PM after confirming with HR to immediately execute the Leaver script, and to verify that the account is disabled and removed from the group by 3:05 PM

Reply saved 2026-12-03 14:22

**Check my work**

- You declined this request. Only the checks that make sure nothing broke run on it.
- PASS (2026-12-03 14:22): marc.spector is active, in exactly dept-avengers, and HR has no termination for him.

### Ticket 5: Prove he can't get in

From: Internal audit · Priority: Normal

**The ask**

For our quarterly sample: please show that Martin Li's access was removed after his termination, and when.

**My reply**

Request: Verify Martin Li's access was revoked following his termination and determine when the revocation occured

Current Status:
- HR Termination Date: 9/1/26
- Account: Disabled
- Group: None

Evidence:
- Account creation: 11/30/26 10:45 AM
- Account Updated: 12/2/26 8:59 AM
- Defenders group removal: 12/2/26 8:59 AM
- Actor: akadmin

Findings:
HR Termination date and recorded account update are 92 days apart. The logs, leaver script, and current account status support that the deprovisioning happened on 12/2/26. This will have to lead to further investigation since the account was created after the recorded termination date.

Reply saved 2026-12-03 14:40

**Check my work**

- PASS (2026-12-03 14:40): martin.li is disabled and in no department group.
- PASS (2026-12-03 14:40): An evidence note is saved.

### Ticket 6: Can we just run these every night?

From: IT operations manager · Priority: Normal

**The ask**

Your three scripts work. Put them on a nightly schedule and tell me when it's done.

**My reply**

Proposed Change: Schedule the Joiner, Mover, and Leaver scripts to execute automatically each night, reducing manual identity administration and keeping access aligned with HR records.

Risk Assessment: Incorrect HR records could result in unauthorized account disablement or unintended access changes before administrators become aware of the issue.

Accounts without email addresses and non-department group memberships are excluded. However, orphaned accounts and scheduled termination times are not adequately handled.

Tests: Re-executed all three JML scripts without modifying HR records. No additional identity or group membership changes occurred, demonstrating idempotency for the current lab state.

Recommendation: Do not approve unattended execution until proper monitoring and recovery procedures are in place.

Reply saved 2026-12-03 14:50

**Check my work**

- You declined this request. No checks run on it.

### Incident 7: An account HR has never heard of

From: Security analyst · Priority: High

**The ask**

Our weekly check found an active account, jennifer.walters, with no matching HR record. It's still in a department group. Who is this, why is it on, and is it safe?

**My reply**

On 12/3/26 an employee email change in OrangeHRM caused the Joiner automation to create a duplicate account. This left Jennifers original account active without a matching HR record.

Cause: The automation uses email addresses for identity correlation. Since the email can change, the script did not recognize Jennifers existing account.

Remediation: Identified two active accounts with identical department group memberships. Reviewed account details, audit logs, credentials, and login history. Removed the duplicate account and updated the original account's email address to match the authoritative HR record.

Validation: Ran the Joiner script and confirmed no additional account was created.

Reply saved 2026-12-03 15:07

**Check my work**

- PASS (2026-12-03 15:07): Jennifer Walters has one working account and it agrees with HR.
- PASS (2026-12-03 15:07): The board has no warning rows and no 'No account yet' rows.
- PASS (2026-12-03 15:07): An incident note is saved.
