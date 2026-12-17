SOC Incident Report — Suspected Corporate Network Breach

Incident Type: Account Compromise and Suspected Data Exfiltration
Affected System: Employee Workstation
Severity: High
Status: Contained — Incident Response Ongoing

1. Incident Summary

A compromised employee account was used to access confidential company documents. Malicious PowerShell activity was identified on the employee's workstation, followed by the transfer of approximately 1.8 GB of data to an external IP address.

2. Evidence Discovered

Evidence Source: Findings
Authentication logs: Unusual login to the employee account from an unfamiliar IP.
File activity logs: Confidential company documents were accessed.
Process logs: Malicious PowerShell process was executed.
Network logs: Approximately 1.8 GB of data was transferred to an external IP.
EDR alerts: Suspicious activity detected on the employee's workstation.

3. Containment Actions Taken

The compromised employee account was temporarily disabled, and all active sessions were revoked. The affected workstation was isolated from the network, and communication with the suspicious external IP was blocked.

4. Current Incident Status

The attack has been contained through the implementation of immediate containment measures. However, incident response remains ongoing, with eradication, recovery, and post-incident monitoring still pending.

5. Outstanding Investigation Items

- Establish exactly which confidential documents were transferred.
- Complete eradication of malware and persistence mechanisms.
- Verify that affected systems are clean.
- Restore affected systems safely.
- Monitor for recurring malicious activity.

Prepared by: SOC Analyst
Report Status: Initial Incident Report
