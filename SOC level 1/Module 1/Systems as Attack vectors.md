# Definition of System
Where do the banks store your cards, or where are your emails stored? The answer - on a system: a physical server, a lab machine, or a cloud platform like Microsoft 365. Protecting such systems is crucial: if the attackers breach one user's mailbox via phishing, they compromise a single mailbox, but if they breach a mail server, they now control all thousands of mailboxes. Each system type can have a different value for threat actors, for example:

| Breached System | Attack Value |
| :--- | :--- |
| A personal laptop of a school student | Steal Steam profile and add the PC to a botnet |
| A laptop of the bank's senior IT administrator | Get access to the internal banking systems |
| A mail server of a criminal law company | Dump all mailboxes and blackmail the victim |
| A server at the heart of an industrial network | Encrypt the whole network with ransomware |
| A government website management panel | Damage the website content (defacement / activism) |

# Attacks on Systems
## 1. Human-Led Attacks
It's no surprise that system users are often those who start the attack: By inserting a malicious USB found on a street, downloading malware from pirated resources, or simply reusing a weak password everywhere. 81% of breaches involve stolen or breached passwords - check out your passwords too!

## 2. Vulnerabilities
Every piece of software can have security flaws. In 2024, over 40,000 software vulnerabilities were published and more than 300 were actively exploited in major attacks. Moreover, IT administrators often increase the risks by setting weak passwords and allowing unrestricted access to their systems.

# Supply Chain
1. Your PC is home to hundreds of apps, including web browsers, messengers, development, and entertainment software. Every app depends on thousands of libraries. If threat actors manage to breach one of the apps or libraries and push an update to all its users, all of them will be compromised. This technique is called a supply chain attack. The most famous examples are the SolarWinds and 3CX breaches which affected thousands of companies.

2. It is hard to protect from supply chain attacks since you can't always control all the software present on your laptops, servers, and web apps. Even TryHackMe once fell victim to a supply chain in Lottie Player, a library used for room animations. As a SOC analyst, you must be ready for such scenarios and know how to respond!

# Software Vulnerabilities
1. Every piece of software has flaws, but some take years to be discovered. For example, Shellshock, a major Linux vulnerability, existed since 1992 but wasn't found until 2014. In the worst-case scenario, attackers discover the vulnerability before anyone else. This is known as a zero-day, and only your SOC skills can determine whether it gets detected in time.

2. Once a vulnerability is made public, it is assigned a Common Vulnerabilities and Exposures (CVE) number. From that moment, it's a race: attackers develop exploits while defenders rush to update their systems.

# Misconfigurations
On the other hand, a misconfiguration isn't a bug in the software but a mistake in how the system was set up, often by the IT team. These errors happen frequently, usually to make things simpler, like using "1111" instead of typing a long password every time. Let's take a look at some real-world examples.

1. How "123456" password exposed chats for 64 million McDonald's job applications
2. How a misconfigured AWS cloud resulted in a breach of 106 million bank customers
3. How improperly configured smart fridges are silently used in full-scale botnet attacks

Another common scenario is when the IT department unknowingly introduces new flaws into secure systems.

# Responding to Misconfigurations
Misconfigurations do not require a software update - just a better setup. As a SOC analyst, you'll often spot them only after threat actors exploit them. However, in smaller companies, you might also be responsible for a more proactive response, for example:

1. **Penetration Testing:** Hire ethical "hackers" who simulate an attack and report on discovered security flaws
2. **Vulnerability Scans:** Periodically run tools that can detect default passwords or outdated software
3. **Configuration Audits:** Manually review the systems to match best practices like CIS benchmarks


