# Vulnerability Scan Report (Sample)

**Scanner used:** Nessus Essentials (sample)
**Target:** 192.168.1.22 (example local machine)

## Top Findings (example)
1. **Critical** - Outdated OpenSSH version allows user enumeration (CVE-XXXX-YYYY)
   - **Description:** The installed OpenSSH version is vulnerable to a remote user enumeration exploit.
   - **Severity:** Critical
   - **Remediation:** Update OpenSSH to the latest vendor release; apply security patches.

2. **High** - SMBv1 enabled
   - **Description:** SMBv1 is an outdated protocol with multiple severe vulnerabilities.
   - **Severity:** High
   - **Remediation:** Disable SMBv1 and enable SMBv2/3. Apply OS updates.

3. **Medium** - Missing OS patches
   - **Description:** Several OS patches are missing that address privilege escalation issues.
   - **Severity:** Medium
   - **Remediation:** Apply pending OS updates and reboot.

## Notes
- These findings are example entries. Replace this file with real findings exported from your scanner.
- Always verify each finding manually before remediating in production.
