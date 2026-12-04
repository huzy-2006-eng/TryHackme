# Capabilities of an SOC:
1. **Monitoring and Detection:** This focuses on continuously scanning and flagging suspicious activities within a network environment. It leads to awareness of emerging threats and how to prevent them in their early stages. The monitoring is mainly done through the SIEM. 
For example, detecting numerous failed login attempts on a critical workstation, or detecting a login from an unknown location, etc.

2. **Recovery and Remediation:** Organisations rely on their SOC to provide a hub for recovery and remediation when incidents occur. SOC teams operate as first responders when cyber threats are identified. They perform operations such as isolating or shutting down infected endpoints, removing malware, and stopping malicious processes. During this process, they often utilize other security solutions like EDR, firewalls, IAM, etc. 
For example, isolating an endpoint through EDR, blocking an IP on the firewall, disabling a user on the IAM, etc. 

4. **Threat Intelligence:** Monitoring environments continuously requires a constant flow of threat intelligence. This ensures that SOC teams have continuous and the latest feeds of threat data, such as IP addresses, hashes, domains, and other indicators. 
For example, blocking a malicious domain flagged by the threat intelligence feeds.

5. **Communication:** The SOC teams not only detect and respond to threats but also coordinate with IT teams and management to effectively communicate the threats and ensure that the incidents are addressed.
For example, generating a ticket for the IT team to verify a recently deployed patch.

# Challenges Faced by SOCs
1. **Alert Fatigue:** Using numerous security tools triggers a large number of alerts within an SOC. Many of these alerts are false positives or insufficient for an investigation, leaving analysts overwhelmed and unable to address any serious security events.

2. **Too many Disconnected Tools:** Security tools are often deployed without integration within an organisation. Security teams are tasked with navigating through firewall logs and rules, which are handled independently from endpoint security logs. This also leads to an overload of tools.

3. **Manual Processes:** SOC investigation procedures are often not documented, leading to inefficient means of addressing threats. Most rely on established tribal knowledge built by experienced analysts, and the processes are never documented. This results in slowing down the investigation and increasing response times.

4. **Talent Shortage:** SOC teams find recruiting and expanding their talent pool difficult to address the growing security landscape and sophisticated threats. Combining this with the alert overload teams face, security analysts become more overwhelmed with the responsibilities they have to undertake, resulting in less efficient work and extended incident response times that allow adversaries to wreak havoc within an organisation.

# SOAR
## 1. Orchestration
Traditionally, while investigating an alert, a SOC analyst has to switch between multiple security tools for the analysis. For example, during a VPN brute force, the analyst typically switches between the following tools:

1. SIEM to check if the user usually uses the subject IP for logging
2. Threat Intelligence (TI) platforms to verify the IP's reputation
3. IAM tool to disable the user if there was any successful attempt
4. Ticketing system to open and track the incident

This manual switching between different tools slows down the process. Orchestration solves this problem by coordinating all these tools together inside the SOAR. It connects different tools from various vendors within the unified SOAR interface. It defines workflows for investigating various types of alerts, known as Playbooks. These playbooks are predefined steps that tell the SOAR how to investigate an alert.

For example, the VPN brute force alert we discussed above would have the following playbook:

1. Received alert from SIEM
2. Query SIEM to check if the User normally uses the IP
3. Check TI platforms for the IP's reputation 
4. Query SIEM for any successful logins 
5. Escalate to containment actions

# 2. Automation
The art of coordinating with multiple tools through predefined actions (Playbooks), which we studied in Orchestration, can be automated. Automation means no more manual clicks needed from SOC analysts. SOAR will itself follow the playbooks. Let's resume the playbook for VPN brute force alert combined with the Automation.

1. SOAR receives the alert from SIEM
2. It automatically queries the SIEM for the user's historical logins
3. It automatically verifies the IP's reputation through TI platforms
4. If the IP is malicious, it automatically disables the user from the IAM
5. Lastly, it automatically opens a ticket in the ticketing system with all the details to initiate an investigation

This saves a tremendous amount of time for SOC analysts. They can handle hundreds of alerts without burning out.

