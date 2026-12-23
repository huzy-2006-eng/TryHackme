# 1. Reconaissance
Reconnaissance is the research and planning phase of an attack against a system or victim. Adversaries use this phase to gather information about their target to inform their next steps. This information can include infrastructure details, employee data, business processes, and exposed technologies. Reconnaissance is often passive and undetected.

Poor recon typically leads to sloppy attacks, while well informed adversaries can create highly targeted, believable payloads that increase their chances of success.

A valuable piece of recon is OSINT (Open-Source Intelligence). With OSINT, adversaries gather insights about their target through publicly available information. Some public sources where OSINT data can be collected from include:

Search engines
Print and online media
Social media accounts
Online forums and blogs
Online public record databases
WHOIS and technical data


## Types of Reconaissance
1. **Passive Recon:** This involves having no direct interaction with the target. This may include WHOIS lookups, social media scraping, or reviewing breach data.

2. **Active Recon:** This involves direct contact with the target with activities such as social engineering, port scanning, banner grabbing, or probing for open services.

## Email harvesting
Email harvesting is the process of obtaining email addresses from public, paid, or free services. An attacker can use email-address harvesting for a phishing attack (a type of social-engineering attack used to steal sensitive data, including login credentials and credit card numbers). The attacker will have a big arsenal of tools available for reconnaissance purposes. Here are some of them:

1. **theHarvester:** other than gathering emails, this tool is also capable of gathering names, subdomains, IPs, and URLs using multiple public data sources.
2. **Hunter.io:** this is an email hunting tool that will let you obtain contact information associated with the domain.
3. **OSINT Framework:** OSINT Framework provides the collection of OSINT tools based on various categories.

# 2. Weaponization
After a successful reconnaissance stage, "Megatron" would work on turning the raw information into actionable attack tools through crafting malware and exploits into a payload. Most attackers usually use automated tools to generate the malware or refer to the DarkWeb to purchase the malware. 

More sophisticated actors or nation-sponsored APT (Advanced Persistent Threat Groups) would write their custom malware to make the malware sample unique and evade detection on the target.

In the Weaponization phase, the attacker can adopt the following tactics:

1. Create an infected Microsoft Office document containing a malicious macros or VBA (Visual Basic for Applications) scripts.
2. Create a malicious payload or a very sophisticated worm, implant it on USB drives, and then distribute them in public.
3. Set up Command and Control (C2) infrastructure for executing the commands on the victim's machine or deliver more payloads.
4. Infect the victim's host with a backdoor, which would provide a way to access the computer system, and bypass the security mechanisms.
5. Tailoring phishing templates or OAuth-consent apps to look legitimate and dupe the victim.

# 3. Delivery
Delivery is when Megatron decides to choose the method for transmitting the payload or the malware onto the target environment. There are plenty of options to choose from: 

1. **Phishing email:** after conducting the reconnaissance and determining the targets for the attack, the malicious actor could craft a malicious email that would target either a specific person (spear phishing attack) or multiple people in the company. The email would contain a malicious link or email attachment that would result into a compromise.

2. **USB drops** offer the attacker a physical delivery medium into public places like coffee shops, car parks, or on the street. An attacker might decide to conduct a sophisticated USB Drop Attack by printing the company's logo on the USB drives and mailing them to the company while pretending to be a customer sending the USB devices as a gift.

3. **Watering hole attacks** are targeted and designed to aim at a specific group of people by compromising the website they are usually visiting, redirecting them to a malicious website of the attacker's choice or creation. Victims would unintentionally download malware or a malicious application to their computer, resulting in a drive-by download. An example can be a malicious pop-up asking to download a fake Browser extension.

# 4. Exploitation
Exploitation is the moment the attacker's code executes on the target, taking advantage of a known vulnerability. In this phase, Megatron can opt to utilise a number of key techniques to gain access:

1. **Malicious macro execution:** This may have been delivered through a phishing email, that would execute ransomware when the victim opens it.
2. **Zero-day exploits:** These leverages on unknown and unpatched flaws in a system. These exploits leave no opportunity for detection at the beginning.
3. **Known CVEs:** The attacker can choose to exploit unpatched public vulnerabilities found on the target environment.

After gaining access to the system, the malicious actor could exploit software, system, or server-based vulnerabilities to escalate the privileges or move laterally through the network. 

Signs of exploitation to look out for include:

1. Unexpected process spawns.
2. Registry changes or new services created.
3. Suspicious command-line arguments found in system logs.

# 5. Installation
1. **Installing a web shell on the webserver:** A web shell is a malicious script written in web development programming languages such as ASP, PHP, or JSP used by an attacker to maintain access to the compromised system. Because of the web shell simplicity and file formatting (.php, .asp, .aspx, .jsp, etc.) can be difficult to detect and might be classified as benign. You may check out this great article released by Microsoft on various web shell attacks.

2. **Installing a backdoor on the victim's machine:** For example, the attacker can use Meterpreter to install a backdoor on the victim's machine. Meterpreter is a Metasploit Framework payload that gives an interactive shell from which an attacker can interact with the victim's machine remotely and execute the malicious code.

3. **Creating or modifying Windows services:** This technique is known as T1543.003 on MITRE ATT&CK (MITRE ATT&CK® is a knowledge base of adversary tactics and techniques based on real-world scenarios). An attacker can create or modify the Windows services to execute the malicious scripts or payloads regularly as a part of the persistence. An attacker can use the tools like ssc.exe (sc.exe lets you Create, Start, Stop, Query, or Delete any Windows Service) and Reg to modify service configurations. The attacker can also masquerade the malicious payload by using a service name that is known to be related to the Operating System or legitimate software.

4. **Adding the entry to the "run keys"** for the malicious payload in the Registry or the Startup Folder. By doing that, the payload will execute each time the user logs in to the computer. According to MITRE ATT&CK, there is a startup folder location for individual user accounts and a system-wide startup folder that will be checked no matter what user account logs in.

5. In this phase, the attacker can also use the **Timestomping** technique to avoid detection by the forensic investigator and also to make the malware appear as a part of a legitimate program. The timestomping technique lets an attacker modify the file's timestamps, including to modify, access, create and change times.

# 6. Command and Control
After getting persistence and executing the malware on the victim's machine, Megatron opens up the C2 (Command and Control) channel through the malware to remotely control and manipulate the victim. This term is also known as C&C or C2 Beaconing as a type of malicious communication between a C&C server and malware on the infected host. The infected host will consistently communicate with the C2 server; that is also where the beaconing term came from. 

The compromised endpoint would communicate with an external server set up by an attacker to establish a command & control channel. After establishing the connection, the attacker has full control of the victim's machine. Until recently, IRC (Internet Relay Chat) was the traditional C2 channel used by attackers. This is no longer the case, as modern security solutions can easily detect malicious IRC traffic. 

The most common C2 channels used by adversaries include:

HTTP on port 80 and HTTPS on port 443, where this type of beaconing blends the malicious traffic with the legitimate traffic and can help the attacker evade firewalls.

DNS (Domain Name Server), where the infected machine makes constant DNS requests to the DNS server that belongs to an attacker, this type of C2 communication is also known as DNS Tunneling

# 7. Actions on Objectives
After going through six phases of the attack, Megatron can finally achieve his goals, which means taking action on the original objectives. With hands-on keyboard access, the attacker can achieve the following: 

1. Collect the credentials from users.
2. Perform privilege escalation (gaining elevated access like domain administrator access from a workstation by exploiting the misconfiguration).
3. Internal reconnaissance (for example, an attacker gets to interact with internal software to find its vulnerabilities).
4. Lateral movement through the company's environment.
Collect and exfiltrate sensitive data.
5. Deleting the backups and shadow copies. Shadow Copy is a Microsoft technology that can create backup copies, snapshots of computer files, or volumes. 
6. Overwrite or corrupt data.
