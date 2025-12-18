# Shodan : guide complet

Documentation complète sur Shodan, le moteur de recherche de l'internet des objets.

[English version](../en/README.md)

## Sommaire

### [1. Introduction, fonctionnement et tarifs](01_introduction.md)

- Qu'est-ce que Shodan ?
- Le concept de bannière
- Architecture des données
- Grille tarifaire (gratuit, membership, API, enterprise)

### [2. Syntaxe de recherche et filtres](02_syntaxe_filtres.md)

- Principes de base
- Filtres réseau (ip, net, port, hostname, org, asn)
- Filtres géographiques (country, city, region, geo)
- Filtres applicatifs (product, version, os, http.*)
- Filtres SSL/TLS
- Filtres spécialisés (vuln, tag, has_screenshot)

### [3. Dorks offensifs](03_dorks_offensifs.md)

Plus de 200 requêtes classées par catégorie :

- Infrastructures C2 (Cobalt Strike, Metasploit, RATs)
- Systèmes ICS/SCADA (avec précisions géographiques)
- Accès à distance (VNC, RDP, Telnet, ADB)
- Bases de données exposées
- Infrastructure DevOps et cloud
- Webcams et vidéosurveillance (par fabricant)
- Équipements réseau (par fabricant et pays d'origine)
- Applications web vulnérables
- Produits spécifiques par pays (Chine, Russie, France, etc.)
- Vulnérabilités CVE

### [4. Utilisation par les APT](04_apt_threat_intel.md)

Cas documentés par des agences gouvernementales :

- APT41 (Chine) et FOFA.su
- Pioneer Kitten (Iran) et Shodan
- Cyber Av3ngers / IRGC (Iran)
- Aria Sepehr Ayandehsazan (Iran)
- Andariel / DPRK (Corée du Nord)
- GhostSec (hacktivistes)

### [5. Usage défensif, API et scripts](05_usage_defensif_api.md)

- Surveillance de surface d'attaque
- Détection de fuites
- Veille vulnérabilités
- API Python (méthodes principales)
- Script complet de scanner
- CLI Shodan
- Bonnes pratiques et cadre légal

## Ressources

| Ressource | URL |
|-----------|-----|
| Site officiel | https://www.shodan.io |
| Documentation API | https://developer.shodan.io |
| Centre d'aide | https://help.shodan.io |
| Blog | https://blog.shodan.io |
| Shodan Images | https://images.shodan.io |
| Ship Tracker | https://shiptracker.shodan.io |
| Maps | https://maps.shodan.io |
| Python SDK | https://github.com/achillean/shodan-python |
