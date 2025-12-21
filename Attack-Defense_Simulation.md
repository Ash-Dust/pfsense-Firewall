# 1.1 Project Overview

This report documents a controlled security assessment focusing on the exploitation and mitigation of common web application vulnerabilities. The primary objective is to simulate a real-world attack lifecycle, demonstrating the severity of input validation errors and the resulting impact on system integrity and confidentiality.

# 1.2 Scope of Simulation

The simulation isolates four distinct attack vectors commonly found in insecure legacy and modern applications:

SQL Injection (SQLi): Demonstrating unauthorized database access and data exfiltration.

Cross-Site Scripting (XSS): illustrating client-side attacks and session hijacking.

Command Injection: Executing arbitrary system commands on the host server.

Local File Inclusion (LFI): Attempting to read sensitive system files outside the web root.

# 1.3 Methodology

For each vulnerability, this report follows a two-phase methodology: Exploitation and Remediation. The exploitation phase utilizes standard penetration testing techniques to verify the vulnerability, while the remediation phase proposes specific code-level fixes and configuration changes to neutralize the threat.

# 2. Attack and Defense Simulation
## 2.1 SQLi
On the attacker machine login into DVWA and input the below commands to retrive database info:

' UNION SELECT first_name, password FROM users #
<img width="912" height="431" alt="image" src="https://github.com/user-attachments/assets/2b85697f-96f9-4285-9f0f-29687237838f" />

' OR '1'='1
<img width="913" height="425" alt="image" src="https://github.com/user-attachments/assets/93eca819-4dd0-4660-9e2b-248eb693c1be" />

' UNION SELECT null, database() #
<img width="911" height="430" alt="image" src="https://github.com/user-attachments/assets/4b7cba57-8dd3-4797-9022-948816addd5d" />

On the defense side (Pfsense Firewall)

We can see the traffic that detected by the suricata rule
<img width="1135" height="189" alt="image" src="https://github.com/user-attachments/assets/a871b279-943a-403d-8d99-2b7d8ee24da4" />
Here is the rule:
<img width="898" height="405" alt="image" src="https://github.com/user-attachments/assets/3b462776-bf41-47e8-8389-aeea6d89f495" />

## 2.2 XSS
On the attacker machine input the command to get info about user cookie:
`<script> alert(document.cookie) </script>`
<img width="682" height="149" alt="image" src="https://github.com/user-attachments/assets/01bc4f76-2775-4b77-b717-0f46cfc57e03" />
<img width="939" height="408" alt="image" src="https://github.com/user-attachments/assets/f9bdb14d-831f-42a0-a25e-515ddb23c32a" />

On the Firewall side:
<img width="1142" height="138" alt="image" src="https://github.com/user-attachments/assets/7a76e656-2fc3-4227-a307-e2b729551af0" />


Here are the rules
<img width="893" height="402" alt="image" src="https://github.com/user-attachments/assets/395fa89a-f75f-43f4-bc8b-6907213ae400" />
<img width="891" height="399" alt="image" src="https://github.com/user-attachments/assets/058efe88-0755-44fc-9d49-c50fff59bbeb" />

## 2.3 Command Injection
Go to Command Execution Tab; input any IP addess and ; cat /etc/passwd to retrive data from the passwd directory
<img width="676" height="369" alt="image" src="https://github.com/user-attachments/assets/2ec773fb-2790-4a8e-9c99-097339cf53e0" />

On the Firewall side:
<img width="1136" height="111" alt="image" src="https://github.com/user-attachments/assets/f268a256-752e-4f33-9b32-1987376f9a3c" />

The rule is:

<img width="785" height="360" alt="image" src="https://github.com/user-attachments/assets/bb2896c7-f1b9-4c17-b36d-042c9c93ab1c" />

## 2.4 Local File Inclusion
To include a file we just need to edit the ?page=index.php in the URL to determine which file is included.
<img width="686" height="102" alt="image" src="https://github.com/user-attachments/assets/8c47945a-62f5-4364-bfe7-df9d81f3816c" />

Based on this 
We can use `../../../../../etc/passwd` to get in the server file /etc/passwd 

*Note (Linux use ../ to get to a parent directory so we can use that to get to the root directory to access the passwd directory, and we can guess the number of times of ../ by brute force)

<img width="1365" height="230" alt="image" src="https://github.com/user-attachments/assets/bbaf90fc-dd70-41bb-a5f0-34f0cbc979d2" />

On the Firewall side:
<img width="1136" height="111" alt="image" src="https://github.com/user-attachments/assets/f268a256-752e-4f33-9b32-1987376f9a3c" />

The rule is:

<img width="785" height="360" alt="image" src="https://github.com/user-attachments/assets/bb2896c7-f1b9-4c17-b36d-042c9c93ab1c" />

# 3. Conclusion 
This simulation successfully demonstrated the full lifecycle of common web application attacks, including SQL Injection, XSS, Command Injection, and LFI. By utilizing a dual-perspective approach ("Red Team" exploitation vs. "Blue Team" detection), the project verified the efficacy of signature-based detection rules in a controlled virtual environment.

From Detection to Prevention (IDS vs. IPS) For the purpose of this simulation, the Suricata engine was configured in IDS (Intrusion Detection System) mode. This configuration generated alert logs to provide visibility into attack patterns without disrupting network traffic. This "passive" approach is essential during the initial tuning phase to analyze traffic and identify false positives.

However, in a production environment, detection alone is insufficient. A real-world security posture requires transitioning to an IPS (Intrusion Prevention System) or WAF (Web Application Firewall) configuration. This would involve:

- Active Blocking: Changing rule actions from alert to drop or reject to terminate malicious connections immediately.

- Automated Response: Integrating with firewalls to ban source IP addresses dynamically.

## Final Verdict 

While this project proved that vulnerability exploitation allows for unauthorized system access, it also demonstrated that well-crafted detection rules can effectively identify these threats. The ideal defense strategy is a layered approach: using alerting for analysis and blocking for known, high-confidence threat signatures to ensure availability and integrity.
