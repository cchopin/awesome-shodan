# Shodan Usage by APT Groups

This section documents the use of Shodan and similar tools by APT (Advanced Persistent Threat) groups, with official sources (CISA, FBI, Mandiant, etc.).

## Overview

APT groups use Shodan and equivalent tools in their reconnaissance phase to identify vulnerable targets. This practice is documented by several government agencies and threat intelligence companies.

## APT41 (China)

### Profile

- **Attribution**: Chinese state (Ministry of State Security)
- **Aliases**: Winnti, BARIUM, Double Dragon
- **Targets**: Healthcare, technology, telecommunications, video games, governments

### Use of Reconnaissance Tools

APT41 uses **FOFA.su**, the Chinese equivalent of Shodan, for passive reconnaissance:

> "To search for and exploit vulnerabilities, the group uses popular tools such as Acunetix, Nmap, JexBoss, sqlmap, and **fofa.su** (a Chinese equivalent of Shodan)."

> "fofa.su scans the Internet and collects information about open ports and services running on them, which enables attackers to determine their targets and conduct attacks more effectively."

### Sources

- [Group-IB: 4 malicious campaigns and a new wave of APT41 attacks](https://www.group-ib.com/blog/apt41-world-tour-2021/)
- [HHS HC3: China-based Threat Actor Profiles (August 2023)](https://www.hhs.gov/sites/default/files/apt41-recent-activity.pdf)
- [Mandiant: APT41 Has Arisen From the DUST (July 2024)](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust)

## Pioneer Kitten / Fox Kitten (Iran)

### Profile

- **Attribution**: Iranian state
- **Aliases**: UNC757, Parisite, RUBIDIUM, Lemon Sandstorm, Br0k3r, xplfinder
- **Targets**: US critical infrastructure (healthcare, government, finance, education)

### Documented Use of Shodan

The FBI and CISA have explicitly documented this group's use of Shodan:

> "The actors have been observed using the **Shodan search engine** to identify and enumerate IP addresses that host devices vulnerable to a particular CVE."

Targeted CVEs include:
- CVE-2024-24919 (Check Point Security Gateways)
- CVE-2024-3400 (Palo Alto PAN-OS)
- CVE-2019-19781 (Citrix Netscaler)
- CVE-2023-3519 (Citrix Netscaler)
- CVE-2022-1388 (BIG-IP F5)

### Source

- [CISA Advisory AA24-241A: Iran-based Cyber Actors Enabling Ransomware Attacks on US Organizations](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-241a)

## Cyber Av3ngers / IRGC (Iran)

### Profile

- **Attribution**: IRGC (Islamic Revolutionary Guard Corps)
- **Targets**: Critical infrastructure (water, energy), ICS/SCADA systems
- **Notable Incident**: Compromise of Municipal Water Authority of Aliquippa (Pennsylvania) in November 2023

### Use of Shodan and Censys

> "Cyber Av3ngers' likely use of digital reconnaissance techniques such as searching internet survey services (e.g., **Shodan, Censys**) to identify vulnerable Unitronics devices is also similar to tactics used by Iranian groups."

The attack targeted Unitronics Vision PLCs exposed on the internet.

### Sources

- [Secureworks: Iranian Cyber Av3ngers Compromise Unitronics Systems](https://www.secureworks.com/blog/iranian-cyber-av3ngers-compromise-unitronics-systems)
- [CISA Alert: Exploitation of Unitronics PLCs](https://www.cisa.gov/news-events/alerts/2023/11/28/exploitation-unitronics-plcs-used-water-and-wastewater-systems)

## Aria Sepehr Ayandehsazan / ASA (Iran)

### Profile

- **Attribution**: Iranian state (formerly Emennet Pasargad)
- **Aliases**: Cotton Sandstorm, Marnanbridge, Haywire Kitten
- **Targets**: Elections, media, 2024 Olympics
- **Notable Incident**: Compromise of a French digital signage provider during the Paris 2024 Olympics

### Use of Shodan

> "When conducting target reconnaissance and enumeration against organizations, ASA uses open source resources such as **Shodan**, IP2location, and [other tools]."

### Source

- [FBI IC3 / Joint Advisory: New Tradecraft of Iranian Cyber Group Aria Sepehr Ayandehsazan (October 2024)](https://www.ic3.gov/CSA/2024/241030.pdf)

## Iranian Actors (General)

### CISA Alert July 2025

A joint FBI/CISA/NSA alert from July 2025 confirms widespread use of Shodan by Iranian actors:

> "Attackers often start with reconnaissance tools like **Shodan** to find vulnerable internet-facing devices, especially in industrial control system (ICS) environments."

> "The attacks begin with reconnaissance using **Shodan or similar tools** to identify vulnerable public-facing infrastructure, particularly ICS/SCADA systems."

### Sources

- [CISA Joint Advisory (July 2025)](https://www.cisa.gov/news-events/cybersecurity-advisories)
- [The Hacker News: US Agencies Warn of Rising Iranian Cyber Attacks](https://thehackernews.com/2025/06/us-agencies-warn-of-rising-iranian.html)

## Andariel / DPRK (North Korea)

### Profile

- **Attribution**: RGB 3rd Bureau (Reconnaissance General Bureau)
- **Aliases**: Onyx Sleet, DarkSeoul, Silent Chollima, Stonefly
- **Targets**: Defense, aerospace, nuclear, healthcare sectors

### Use of Internet Scanning Tools

> "While there is limited available information on the group's initial reconnaissance methods, the actors likely identify vulnerable systems using **publicly available internet scanning tools** that reveal information such as vulnerabilities in public-facing web servers."

Although Shodan is not explicitly named, the CISA advisory indicates the use of similar reconnaissance tools.

### Source

- [CISA Advisory AA24-207A: North Korea Cyber Group Conducts Global Espionage Campaign](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-207a)

## GhostSec (Pro-Ukraine Hacktivists)

### Profile

- **Type**: Hacktivist group (non-state)
- **Affiliation**: "The Five Families" collective
- **Targets**: Russian infrastructure (energy, transport)

### Documented Use of Shodan

GhostSec used Shodan to identify exposed Russian ICS systems:

> "This exceptionally powerful search engine has also been used to identify and map critical industrial control systems, such as **Modbus devices**, which are often used in the energy and transportation industries. For example, the control panel for Russia's Metrospetstekhnika's IT system for their railway infrastructure was discoverable through Shodan."

> "In June 2022, GhostSec's attack against the **Gysinoozerskaya hydroelectric power plant** in Russia, which resulted in a maxi-explosion, is also attributed to discoverable Modbus devices being searchable on Shodan."

### Source

- [Cybernews: Shodan: where hacktivism meets internet intelligence](https://cybernews.com/editorial/shodan-hacktivism-internet-intelligence/)

## Summary Table

| Group | Country | Tool | Target Types | Source |
|-------|---------|------|--------------|--------|
| APT41 | China | FOFA.su | Multi-sector | Group-IB, HC3 |
| Pioneer Kitten | Iran | Shodan | US critical infrastructure | CISA AA24-241A |
| Cyber Av3ngers | Iran | Shodan, Censys | ICS/SCADA (water) | Secureworks |
| ASA | Iran | Shodan | Media, elections | FBI IC3 |
| Iranian actors | Iran | Shodan | ICS/SCADA | CISA 2025 |
| Andariel | North Korea | Similar tools | Defense, nuclear | CISA AA24-207A |
| GhostSec | Hacktivists | Shodan | Russian ICS | Cybernews |

## Defensive Implications

This information about APT use of Shodan has several defensive implications:

1. **Proactive Monitoring**: Use Shodan Monitor to see what attackers see of your infrastructure

2. **Attack Surface Reduction**: Identify and secure unnecessarily exposed services

3. **CVE Monitoring**: APTs rapidly target new vulnerabilities, monitor your exposed products

4. **ICS/OT Segmentation**: Industrial systems should never be directly accessible from the internet

5. **Threat Hunting**: Search for indicators of compromise related to these groups in your logs

## Additional Resources

- [CISA: Iran Cyber Threat Overview](https://www.cisa.gov/topics/cyber-threats-and-advisories/advanced-persistent-threats/iran)
- [CISA: North Korea Threat Overview](https://www.cisa.gov/topics/cyber-threats-and-advisories/advanced-persistent-threats/north-korea)
- [MITRE ATT&CK: T1595 Active Scanning](https://attack.mitre.org/techniques/T1595/)
- [MITRE ATT&CK: T1596 Search Open Technical Databases](https://attack.mitre.org/techniques/T1596/)

---

[← Previous: Offensive Dorks](03_offensive_dorks.md) | [Next: Defensive Usage and API →](05_defensive_api.md)
