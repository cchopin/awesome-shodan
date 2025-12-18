# Shodan: Complete Guide

Comprehensive documentation on Shodan, the search engine for the Internet of Things.

[Version française](../fr/README.md)

## Table of Contents

### [1. Introduction, How It Works and Pricing](01_introduction.md)

- What is Shodan?
- The banner concept
- Data architecture
- Pricing grid (free, membership, API, enterprise)

### [2. Search Syntax and Filters](02_search_syntax.md)

- Basic principles
- Network filters (ip, net, port, hostname, org, asn)
- Geographic filters (country, city, region, geo)
- Application filters (product, version, os, http.*)
- SSL/TLS filters
- Specialized filters (vuln, tag, has_screenshot)

### [3. Offensive Dorks](03_offensive_dorks.md)

Over 200 queries classified by category:

- C2 Infrastructure (Cobalt Strike, Metasploit, RATs)
- ICS/SCADA systems (with geographic details)
- Remote access (VNC, RDP, Telnet, ADB)
- Exposed databases
- DevOps and cloud infrastructure
- Webcams and video surveillance (by manufacturer)
- Network equipment (by manufacturer and country of origin)
- Vulnerable web applications
- Country-specific products (China, Russia, France, etc.)
- CVE vulnerabilities

### [4. APT Usage](04_apt_threat_intel.md)

Cases documented by government agencies:

- APT41 (China) and FOFA.su
- Pioneer Kitten (Iran) and Shodan
- Cyber Av3ngers / IRGC (Iran)
- Aria Sepehr Ayandehsazan (Iran)
- Andariel / DPRK (North Korea)
- GhostSec (hacktivists)

### [5. Defensive Usage, API and Scripts](05_defensive_api.md)

- Attack surface monitoring
- Leak detection
- Vulnerability monitoring
- Python API (main methods)
- Complete scanner script
- Shodan CLI
- Best practices and legal framework

## Resources

| Resource | URL |
|----------|-----|
| Official site | https://www.shodan.io |
| API Documentation | https://developer.shodan.io |
| Help Center | https://help.shodan.io |
| Blog | https://blog.shodan.io |
| Shodan Images | https://images.shodan.io |
| Ship Tracker | https://shiptracker.shodan.io |
| Maps | https://maps.shodan.io |
| Python SDK | https://github.com/achillean/shodan-python |
