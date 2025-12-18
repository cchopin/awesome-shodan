# Utilisation de Shodan par les groupes APT

Cette section documente l'utilisation de Shodan et d'outils similaires par les groupes APT (Advanced Persistent Threat), avec des sources officielles (CISA, FBI, Mandiant, etc.).

## Vue d'ensemble

Les groupes APT utilisent Shodan et des outils équivalents dans leur phase de reconnaissance pour identifier des cibles vulnérables. Cette pratique est documentée par plusieurs agences gouvernementales et entreprises de threat intelligence.

## APT41 (Chine)

### Profil

- **Attribution** : État chinois (Ministry of State Security)
- **Alias** : Winnti, BARIUM, Double Dragon
- **Cibles** : Santé, technologie, télécommunications, jeux vidéo, gouvernements

### Utilisation d'outils de reconnaissance

APT41 utilise **FOFA.su**, l'équivalent chinois de Shodan, pour sa reconnaissance passive :

> "To search for and exploit vulnerabilities, the group uses popular tools such as Acunetix, Nmap, JexBoss, sqlmap, and **fofa.su** (a Chinese equivalent of Shodan)."

> "fofa.su scans the Internet and collects information about open ports and services running on them, which enables attackers to determine their targets and conduct attacks more effectively."

### Sources

- [Group-IB : 4 malicious campaigns and a new wave of APT41 attacks](https://www.group-ib.com/blog/apt41-world-tour-2021/)
- [HHS HC3 : China-based Threat Actor Profiles (août 2023)](https://www.hhs.gov/sites/default/files/apt41-recent-activity.pdf)
- [Mandiant : APT41 Has Arisen From the DUST (juillet 2024)](https://cloud.google.com/blog/topics/threat-intelligence/apt41-arisen-from-dust)

## Pioneer Kitten / Fox Kitten (Iran)

### Profil

- **Attribution** : État iranien
- **Alias** : UNC757, Parisite, RUBIDIUM, Lemon Sandstorm, Br0k3r, xplfinder
- **Cibles** : Infrastructure critique US (santé, gouvernement, finance, éducation)

### Utilisation documentée de Shodan

Le FBI et CISA ont explicitement documenté l'utilisation de Shodan par ce groupe :

> "The actors have been observed using the **Shodan search engine** to identify and enumerate IP addresses that host devices vulnerable to a particular CVE."

Les CVE ciblées incluent :
- CVE-2024-24919 (Check Point Security Gateways)
- CVE-2024-3400 (Palo Alto PAN-OS)
- CVE-2019-19781 (Citrix Netscaler)
- CVE-2023-3519 (Citrix Netscaler)
- CVE-2022-1388 (BIG-IP F5)

### Source

- [CISA Advisory AA24-241A : Iran-based Cyber Actors Enabling Ransomware Attacks on US Organizations](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-241a)

## Cyber Av3ngers / IRGC (Iran)

### Profil

- **Attribution** : IRGC (Islamic Revolutionary Guard Corps)
- **Cibles** : Infrastructure critique (eau, énergie), systèmes ICS/SCADA
- **Incident notable** : Compromission de la Municipal Water Authority d'Aliquippa (Pennsylvanie) en novembre 2023

### Utilisation de Shodan et Censys

> "Cyber Av3ngers' likely use of digital reconnaissance techniques such as searching internet survey services (e.g., **Shodan, Censys**) to identify vulnerable Unitronics devices is also similar to tactics used by Iranian groups."

L'attaque a ciblé des automates Unitronics Vision exposés sur internet.

### Sources

- [Secureworks : Iranian Cyber Av3ngers Compromise Unitronics Systems](https://www.secureworks.com/blog/iranian-cyber-av3ngers-compromise-unitronics-systems)
- [CISA Alert : Exploitation of Unitronics PLCs](https://www.cisa.gov/news-events/alerts/2023/11/28/exploitation-unitronics-plcs-used-water-and-wastewater-systems)

## Aria Sepehr Ayandehsazan / ASA (Iran)

### Profil

- **Attribution** : État iranien (anciennement Emennet Pasargad)
- **Alias** : Cotton Sandstorm, Marnanbridge, Haywire Kitten
- **Cibles** : Élections, médias, Jeux Olympiques 2024
- **Incident notable** : Compromission d'un fournisseur d'affichage dynamique français pendant les JO de Paris 2024

### Utilisation de Shodan

> "When conducting target reconnaissance and enumeration against organizations, ASA uses open source resources such as **Shodan**, IP2location, and [other tools]."

### Source

- [FBI IC3 / Joint Advisory : New Tradecraft of Iranian Cyber Group Aria Sepehr Ayandehsazan (octobre 2024)](https://www.ic3.gov/CSA/2024/241030.pdf)

## Acteurs iraniens (général)

### Alerte CISA juillet 2025

Une alerte conjointe FBI/CISA/NSA de juillet 2025 confirme l'utilisation généralisée de Shodan par les acteurs iraniens :

> "Attackers often start with reconnaissance tools like **Shodan** to find vulnerable internet-facing devices, especially in industrial control system (ICS) environments."

> "The attacks begin with reconnaissance using **Shodan or similar tools** to identify vulnerable public-facing infrastructure, particularly ICS/SCADA systems."

### Sources

- [CISA Joint Advisory (juillet 2025)](https://www.cisa.gov/news-events/cybersecurity-advisories)
- [The Hacker News : US Agencies Warn of Rising Iranian Cyber Attacks](https://thehackernews.com/2025/06/us-agencies-warn-of-rising-iranian.html)

## Andariel / DPRK (Corée du Nord)

### Profil

- **Attribution** : RGB 3rd Bureau (Reconnaissance General Bureau)
- **Alias** : Onyx Sleet, DarkSeoul, Silent Chollima, Stonefly
- **Cibles** : Secteur défense, aérospatial, nucléaire, santé

### Utilisation d'outils de scan internet

> "While there is limited available information on the group's initial reconnaissance methods, the actors likely identify vulnerable systems using **publicly available internet scanning tools** that reveal information such as vulnerabilities in public-facing web servers."

Bien que Shodan ne soit pas explicitement nommé, l'avis CISA indique l'utilisation d'outils de reconnaissance similaires.

### Source

- [CISA Advisory AA24-207A : North Korea Cyber Group Conducts Global Espionage Campaign](https://www.cisa.gov/news-events/cybersecurity-advisories/aa24-207a)

## GhostSec (hacktivistes pro-Ukraine)

### Profil

- **Type** : Groupe hacktiviste (non étatique)
- **Affiliation** : Collectif "The Five Families"
- **Cibles** : Infrastructure russe (énergie, transport)

### Utilisation documentée de Shodan

GhostSec a utilisé Shodan pour identifier des systèmes ICS russes exposés :

> "This exceptionally powerful search engine has also been used to identify and map critical industrial control systems, such as **Modbus devices**, which are often used in the energy and transportation industries. For example, the control panel for Russia's Metrospetstekhnika's IT system for their railway infrastructure was discoverable through Shodan."

> "In June 2022, GhostSec's attack against the **Gysinoozerskaya hydroelectric power plant** in Russia, which resulted in a maxi-explosion, is also attributed to discoverable Modbus devices being searchable on Shodan."

### Source

- [Cybernews : Shodan: where hacktivism meets internet intelligence](https://cybernews.com/editorial/shodan-hacktivism-internet-intelligence/)

## Tableau récapitulatif

| Groupe | Pays | Outil | Type de cibles | Source |
|--------|------|-------|----------------|--------|
| APT41 | Chine | FOFA.su | Multi-secteurs | Group-IB, HC3 |
| Pioneer Kitten | Iran | Shodan | Infrastructure critique US | CISA AA24-241A |
| Cyber Av3ngers | Iran | Shodan, Censys | ICS/SCADA (eau) | Secureworks |
| ASA | Iran | Shodan | Médias, élections | FBI IC3 |
| Acteurs iraniens | Iran | Shodan | ICS/SCADA | CISA 2025 |
| Andariel | Corée du Nord | Outils similaires | Défense, nucléaire | CISA AA24-207A |
| GhostSec | Hacktivistes | Shodan | ICS russes | Cybernews |

## Implications défensives

Ces informations sur l'utilisation de Shodan par les APT ont plusieurs implications pour la défense :

1. **Surveillance proactive** : Utilisez Shodan Monitor pour voir ce que les attaquants voient de votre infrastructure

2. **Réduction de la surface d'attaque** : Identifiez et sécurisez les services exposés inutilement

3. **Veille CVE** : Les APT ciblent rapidement les nouvelles vulnérabilités, surveillez vos produits exposés

4. **Segmentation ICS/OT** : Les systèmes industriels ne devraient jamais être directement accessibles depuis internet

5. **Threat hunting** : Recherchez les indicateurs de compromission liés à ces groupes dans vos logs

## Ressources complémentaires

- [CISA : Iran Cyber Threat Overview](https://www.cisa.gov/topics/cyber-threats-and-advisories/advanced-persistent-threats/iran)
- [CISA : North Korea Threat Overview](https://www.cisa.gov/topics/cyber-threats-and-advisories/advanced-persistent-threats/north-korea)
- [MITRE ATT&CK : T1595 Active Scanning](https://attack.mitre.org/techniques/T1595/)
- [MITRE ATT&CK : T1596 Search Open Technical Databases](https://attack.mitre.org/techniques/T1596/)

---

[← Précédent : Dorks offensifs](03_dorks_offensifs.md) | [Suivant : Usage défensif et API →](05_usage_defensif_api.md)
