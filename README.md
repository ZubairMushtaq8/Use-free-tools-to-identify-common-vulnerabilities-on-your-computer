# Use-free-tools-to-identify-common-vulnerabilities-on-your-computer
A vulnerability assessment project using Nessus Essentials to scan, analyze, and document security issues on a local Windows system.

Vulnerability Assessment Using Nessus Essentials

This repository contains the documentation, screenshots, and report for a vulnerability assessment performed on a Windows system using Tenable Nessus Essentials.
The objective of this task was to learn how to identify vulnerabilities, understand their severity, and apply basic mitigation techniques.

**Objective**

Use a free vulnerability scanning tool (Nessus Essentials or OpenVAS) to:

Install and set up the scanner

Configure the scan target

Perform a full vulnerability scan

Analyze results and identify weaknesses

Document and report findings
Tools Used

Nessus Essentials (Free version)

Windows 10/11 (Scan Target System)

Command Prompt (for IP configuration)

Screenshots for evidence

**Scan Target**

The target for the scan was the local machine.

Local system IP (obtained using ipconfig):
IPv4 Address: 192.168.152.151
This IP was entered as the scan target in Nessus.
Steps Performed
**1. Installed Nessus Essentials**

Downloaded from Tenable website

Activated using free Essentials code

Waited for plugin initialization

**2. Configured Scan Target**

Identified local IP

Created a Basic Network Scan

Added target: 192.168.152.151

**3. Performed Full Vulnerability Scan**

Ran a comprehensive vulnerability scan

Scan duration: ~30–45 minutes
**4. Reviewed and Analyzed Results**

Total Findings: 18

Medium Severity: 1

Informational: 17

High/Critical: 0

**5. Documented Critical Vulnerability**

SMB Signing Not Required (Medium)

Can allow MITM attacks

Fix: Enable SMB signing in Local Group Policy

**6. Documented Informational Findings**

Netstat port scan

DCE/RPC service enumeration

Open ports on system

**7. Included Screenshots**
**8. All relevant scan results, plugin details, and vulnerability evidence are added in the repository.**

**Included in This Repository**

**Detailed Vulnerability Assessment Report (PDF)**

**Screenshots of Nessus scan results**

**README.md (this file)**
Key Findings
Medium Severity
Vulnerability	Severity	Description
SMB Signing Not Required	Medium	Allows MITM attacks on SMB traffic
Informational Findings

Open ports (123/udp, 135/tcp, 445/tcp, 49664–49666/tcp)

RPC service enumeration

Netstat-based open port listing

These findings do not pose immediate risks.
Mitigation

To fix the primary vulnerability:

Open gpedit.msc

Navigate to:
Computer Configuration > Windows Settings > Security Settings > Local Policies > Security Options

Enable:

Digitally sign communications (client/server) – Always

Restart system
Learning Outcome

This project helped understand:

How to run a professional vulnerability scan

How to interpret Nessus plugin results

Basics of mitigating security risks

Documentation and reporting of vulnerabilities
Contributions

Feel free to fork this repository or suggest improvements through pull requests.

Contact

Zubair Mushtaq
For questions or collaboration, feel free to reach out!
