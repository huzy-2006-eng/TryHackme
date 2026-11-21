# Alert Reporting
Before closing or passing the alert to L2, you might have to report it. Depending on team standards and alert severity, instead of a short alert comment, you can be required to document your investigation in detail, ensuring all relevant evidence is included. This is especially important for True Positives, which require escalation.

# Alert Escalation
If the True Positive alert requires additional actions or deeper investigation, escalate it to the L2 analyst for further review following the agreed procedures. That's where your alert report comes in handy since L2 will use it to get the initial context and spend less on the analysis from scratch.

# Communication
You may also need to communicate with other departments during or after the analysis. For example, ask the IT team if they confirm granting administrative privileges to some users or contact HR to get more information about the newly hired employee.

# Reporting Guide

| Alert Report Purpose | Explanation |
| :--- | :--- |
| Provide context for escalation | • A well-written report saves lots of time for L2 analysts<br>• Also, it helps them quickly understand what happened |
| Save findings for the records | • Raw SIEM logs are stored for 3-12 months, but alerts are kept indefinitely<br>• As a result, it's better to keep all the context inside the alert, just in case |
| Improve investigation skills | • If you can't explain it simply, you don't understand it well enough<br>• Report writing is a great way to boost L1 skills by summarizing alerts |

### Report Format
Imagine yourself as an L2 analyst, a DFIR team member, or an IT professional who needs to understand the alert. What would you want to see in the report? We recommend you follow the Five Ws approach and include at least these items in the report:

Who: Which user logs in, runs the command, or downloads the file
What: What exact action or event sequence was performed
When: When exactly did the suspicious activity start and ended
Where: Which device, IP, or website was involved in the alert
Why: The most important W, the reasoning for your final verdict

# Escalation Guide
After you have made a verdict and written your alert report, you must choose whether to escalate the alert to L2. Again, the answer may differ from team to team, but the following recommendations would generally fit most SOC teams. You should escalate the alerts if:

The alert is an indicator of a major cyberattack requiring deeper investigation or DFIR
Remediation actions like malware removal, host isolation, or password reset are required
Communication with customers, partners, management, or law enforcement agencies is required
You just do not fully understand the alert and need some help from more senior analysts

# Communication cases
1. You need to escalate an urgent, critical alert, but L2 is unavailable and does not respond for 30 minutes.
Ensure you know where to find emergency contacts. First, try to call L2, then L3, and finally your manager.

2. The alert about Slack/Teams account compromise requires you to validate the login with the affected user.
Do not contact the user through the breached chat - use alternative contact methods like a phone call.

3. You receive an overwhelming number of alerts during a short period of time, some of which are critical.
Prioritise the alerts according to the workflow, but inform your L2 on shift about the situation.

4. After a few days, you realise that you misclassified the alert and likely missed a malicious action.
Immediately reach out to your L2 explaining your concerns. Threat actors can be silent for weeks before impact.

5. You can not complete the alert triage since the SIEM logs are not parsed correctly or are not searchable.
Do not skip the alert - investigate what you can and report the issue to your L2 on shift or SOC engineer.

# Identity Inventory
entity inventory is a catalogue of corporate employees (user accounts), services (machine accounts), and their details like privileges, contacts, and roles within the company. 

### Sources of Identities

| Solution | Examples | Description |
| :--- | :--- | :--- |
| Active Directory | On-prem AD, Entra ID | AD itself is an identity database, and it is commonly used by SOC |
| SSO Providers | Okta, Google Workspace | Cloud alternative for AD, an easy way to manage and search the users |
| HR Systems | BambooHR, SAP, HiBob | Limited to employees only, but usually provides full employee data |
| Custom Solution | CSV or Excel Sheets | It is common for IT or security teams to maintain their own solutions |

# Asset Inventory
Asset inventory, also called asset lookup, is a list of all computing resources within an organisation's IT environment. 

### Sources of Assets

| Solution | Examples | Description |
| :--- | :--- | :--- |
| Active Directory | On-prem AD, Entra ID | AD is not only an identity but also a solid asset inventory database |
| SIEM or EDR | Elastic, CrowdStrike | Some SIEM or EDR agents collect information about the monitored hosts |
| MDM Solution | MS Intune, Jamf MDM | A dedicated class of solutions created to list and manage assets |
| Custom Solution | CSV or Excel Sheets | Same as with the identity inventory, custom solutions are common |

# SOC Workbooks
SOC workbook, also called playbook, runbook, or workflow, is a structured document that defines the steps required to investigate and remediate specific threats efficiently and consistently. Since L1 analysts are considered junior specialists and are not expected to triage every possible attack scenario perfectly, senior analysts often prepare workbooks to support their less experienced teammates. L1 analysts are recommended and sometimes even required to triage the alerts precisely according to workbooks to avoid mistakes and streamline the analysis.

