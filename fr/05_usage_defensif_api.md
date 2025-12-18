# Usage défensif, API et scripts

## Utilisation défensive

### Surveillance de sa surface d'attaque

Shodan Monitor permet aux organisations de surveiller leur exposition internet. En configurant ses plages IP, on reçoit des alertes automatiques lorsque de nouveaux services sont détectés ou que des changements surviennent.

Requêtes pour auditer son périmètre :

```
net:votre.plage.ip.0/24
org:"Votre Organisation"
hostname:votredomaine.com
ssl.cert.subject.cn:votredomaine.com
```

### Détection de fuites

```
# Rechercher ses certificats SSL
ssl.cert.subject.cn:votredomaine.com

# Détecter des services non autorisés
org:"Votre Org" -port:80 -port:443 -port:22

# Trouver des sous-domaines exposés
hostname:*.votredomaine.com

# Bases de données exposées
org:"Votre Org" product:MongoDB
org:"Votre Org" product:Elasticsearch
org:"Votre Org" product:Redis
```

### Veille sur les vulnérabilités

En surveillant les CVE affectant vos technologies, vous pouvez identifier rapidement les systèmes à patcher :

```
# Vos serveurs Apache vulnérables
org:"Votre Org" product:apache vuln:CVE-2021-41773

# Vos Exchange vulnérables
org:"Votre Org" product:"Microsoft Exchange" vuln:CVE-2021-26855

# Vos Citrix vulnérables
org:"Votre Org" vuln:CVE-2019-19781

# Log4Shell sur votre périmètre
org:"Votre Org" vuln:CVE-2021-44228
```

### Checklist de sécurité

Questions à se poser régulièrement :

- [ ] Quels services sont exposés sur mon périmètre ?
- [ ] Y a-t-il des services avec authentification désactivée ?
- [ ] Des certificats sont-ils expirés ?
- [ ] Des versions vulnérables sont-elles exposées ?
- [ ] Des services de développement/test sont-ils accessibles publiquement ?
- [ ] Des bases de données sont-elles exposées ?
- [ ] Des interfaces d'administration sont-elles accessibles ?

## API Python

### Installation

```bash
pip install shodan
```

### Initialisation

```python
from shodan import Shodan

# Clé API disponible sur https://account.shodan.io
api = Shodan('VOTRE_CLE_API')
```

### Méthodes principales

**Informations sur un hôte**

```python
# Récupérer les informations d'une IP
host = api.host('8.8.8.8')

print(f"IP: {host['ip_str']}")
print(f"Organisation: {host.get('org', 'N/A')}")
print(f"Pays: {host.get('country_name', 'N/A')}")
print(f"Ports ouverts: {host.get('ports', [])}")

for service in host['data']:
    print(f"  Port {service['port']}: {service.get('product', 'inconnu')}")
```

**Recherche**

```python
# Recherche simple
results = api.search('apache country:FR')

print(f"Résultats totaux: {results['total']}")

for result in results['matches']:
    print(f"{result['ip_str']}:{result['port']}")
```

**Comptage avec facettes**

```python
# Statistiques sans consommer de crédits de requête
stats = api.count('nginx', facets=['country:10', 'org:10'])

print(f"Total: {stats['total']}")

for facet in stats['facets']['country']:
    print(f"  {facet['value']}: {facet['count']}")
```

**Itération sur tous les résultats**

```python
# Parcourir tous les résultats (consomme des crédits)
for banner in api.search_cursor('product:mongodb country:FR'):
    print(f"{banner['ip_str']}:{banner['port']}")
```

**Flux temps réel (Streaming API)**

```python
from shodan import Shodan

api = Shodan('VOTRE_CLE_API')

# Écouter les bannières en temps réel
for banner in api.stream.banners():
    print(f"{banner['ip_str']}:{banner['port']}")
```

**Scan à la demande**

```python
# Lancer un scan sur des IPs spécifiques
scan = api.scan(['203.0.113.1', '203.0.113.2'])
print(f"Scan ID: {scan['id']}")

# Vérifier le statut
status = api.scan_status(scan['id'])
print(f"Statut: {status['status']}")
```

## Script complet : scanner de réseau

```python
#!/usr/bin/env python3
"""
Scanner de surface d'attaque utilisant l'API Shodan
Permet d'auditer rapidement l'exposition d'un réseau
"""

import shodan
import json
import sys
from datetime import datetime

# Configuration
SHODAN_API_KEY = "VOTRE_CLE_API"

def init_api():
    """Initialise la connexion à l'API Shodan"""
    try:
        api = shodan.Shodan(SHODAN_API_KEY)
        api.info()  # Test de connexion
        return api
    except shodan.APIError as e:
        print(f"[ERREUR] Connexion API impossible: {e}")
        sys.exit(1)

def scan_network(api, query):
    """
    Scanne un réseau selon la requête fournie
    Retourne une liste de services découverts
    """
    services = []
    
    try:
        results = api.search(query)
        print(f"[INFO] {results['total']} résultats trouvés")
        
        for result in results['matches']:
            service = {
                'ip': result['ip_str'],
                'port': result['port'],
                'protocol': result.get('transport', 'tcp'),
                'product': result.get('product', 'inconnu'),
                'version': result.get('version', ''),
                'os': result.get('os', 'inconnu'),
                'org': result.get('org', 'N/A'),
                'hostnames': result.get('hostnames', []),
                'vulns': list(result.get('vulns', {}).keys()),
                'last_update': result.get('timestamp', '')
            }
            services.append(service)
            
    except shodan.APIError as e:
        print(f"[ERREUR] Recherche échouée: {e}")
        
    return services

def analyze_host(api, ip):
    """
    Analyse détaillée d'un hôte spécifique
    """
    try:
        host = api.host(ip)
        
        analysis = {
            'ip': host['ip_str'],
            'organisation': host.get('org', 'N/A'),
            'isp': host.get('isp', 'N/A'),
            'asn': host.get('asn', 'N/A'),
            'pays': host.get('country_name', 'N/A'),
            'ville': host.get('city', 'N/A'),
            'ports_ouverts': host.get('ports', []),
            'os': host.get('os', 'inconnu'),
            'vulnérabilités': list(host.get('vulns', {}).keys()),
            'services': []
        }
        
        for service in host['data']:
            svc = {
                'port': service['port'],
                'product': service.get('product', 'inconnu'),
                'version': service.get('version', ''),
                'banner': service.get('data', '')[:200]  # Tronqué
            }
            analysis['services'].append(svc)
            
        return analysis
        
    except shodan.APIError as e:
        print(f"[ERREUR] Analyse de {ip} impossible: {e}")
        return None

def generate_report(services, output_file):
    """
    Génère un rapport JSON des services découverts
    """
    report = {
        'date_scan': datetime.now().isoformat(),
        'nombre_services': len(services),
        'services': services,
        'résumé': {
            'ports_uniques': list(set(s['port'] for s in services)),
            'produits': list(set(s['product'] for s in services if s['product'] != 'inconnu')),
            'vulnérabilités': list(set(v for s in services for v in s['vulns']))
        }
    }
    
    with open(output_file, 'w', encoding='utf-8') as f:
        json.dump(report, f, indent=2, ensure_ascii=False)
    
    print(f"[INFO] Rapport sauvegardé: {output_file}")
    return report

def print_summary(report):
    """
    Affiche un résumé du scan
    """
    print("\n" + "="*60)
    print("RÉSUMÉ DU SCAN")
    print("="*60)
    print(f"Services découverts: {report['nombre_services']}")
    print(f"Ports uniques: {len(report['résumé']['ports_uniques'])}")
    print(f"Produits identifiés: {len(report['résumé']['produits'])}")
    print(f"Vulnérabilités: {len(report['résumé']['vulnérabilités'])}")
    
    if report['résumé']['vulnérabilités']:
        print("\nVulnérabilités détectées:")
        for vuln in report['résumé']['vulnérabilités'][:10]:
            print(f"  - {vuln}")
    
    print("\nPorts les plus fréquents:")
    port_count = {}
    for s in report['services']:
        port_count[s['port']] = port_count.get(s['port'], 0) + 1
    
    for port, count in sorted(port_count.items(), key=lambda x: -x[1])[:10]:
        print(f"  Port {port}: {count} occurrences")

def main():
    """
    Point d'entrée principal
    """
    if len(sys.argv) < 2:
        print("Usage: python shodan_scanner.py <requête>")
        print("Exemples:")
        print('  python shodan_scanner.py "org:\\"Ma Société\\" country:FR"')
        print('  python shodan_scanner.py "net:203.0.113.0/24"')
        print('  python shodan_scanner.py "hostname:mondomaine.com"')
        sys.exit(1)
    
    query = sys.argv[1]
    print(f"[INFO] Requête: {query}")
    
    # Initialisation
    api = init_api()
    
    # Scan
    print("[INFO] Scan en cours...")
    services = scan_network(api, query)
    
    if not services:
        print("[INFO] Aucun service découvert")
        sys.exit(0)
    
    # Rapport
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    output_file = f"shodan_report_{timestamp}.json"
    report = generate_report(services, output_file)
    
    # Résumé
    print_summary(report)

if __name__ == "__main__":
    main()
```

## CLI Shodan

Shodan fournit également un outil en ligne de commande :

```bash
# Installation
pip install shodan

# Configuration de la clé API
shodan init VOTRE_CLE_API

# Obtenir son IP publique
shodan myip

# Informations sur une IP
shodan host 8.8.8.8

# Recherche
shodan search "apache country:FR"

# Télécharger des résultats
shodan download --limit 500 results.json.gz "product:mongodb"

# Parser les résultats
shodan parse --fields ip_str,port results.json.gz

# Compter les résultats
shodan count "nginx"

# Scanner une IP (consomme des crédits)
shodan scan submit 203.0.113.1

# Statistiques
shodan stats --facets country:10 "product:nginx"

# Alertes
shodan alert create "Mon Réseau" 203.0.113.0/24
shodan alert list
shodan alert info <alert_id>
```

## Bonnes pratiques et éthique

### Cadre légal

L'utilisation de Shodan pour scanner des systèmes dont vous n'êtes pas propriétaire ou sans autorisation explicite peut constituer une infraction. En France, l'article 323-1 du Code pénal sanctionne l'accès frauduleux à un système informatique.

Shodan ne fait que collecter des informations publiquement accessibles. Cependant, exploiter ces informations pour accéder à des systèmes sans autorisation reste illégal.

### Ce qui est autorisé

- Utiliser Shodan pour auditer vos propres systèmes
- Effectuer de la veille sécurité
- Rechercher des informations dans le cadre d'un pentest autorisé
- Faire de la recherche académique
- Surveiller votre surface d'attaque

### Ce qui est interdit

- Tenter de se connecter à des systèmes sans autorisation (même avec des identifiants par défaut)
- Exploiter des vulnérabilités découvertes
- Utiliser les données pour du harcèlement ou des activités malveillantes
- Scanner agressivement des systèmes tiers

### Divulgation responsable

Si vous découvrez une vulnérabilité critique sur un système via Shodan, la bonne pratique consiste à :

1. Contacter l'organisation concernée de manière responsable
2. Laisser un délai raisonnable pour la correction (généralement 90 jours)
3. Ne pas exploiter la faille
4. Ne pas divulguer publiquement avant correction

## Ressources

| Ressource | URL |
|-----------|-----|
| Site principal | https://www.shodan.io |
| Documentation API | https://developer.shodan.io |
| Centre d'aide | https://help.shodan.io |
| Blog | https://blog.shodan.io |
| Shodan Images | https://images.shodan.io |
| Ship Tracker | https://shiptracker.shodan.io |
| Maps | https://maps.shodan.io |
| Python SDK | https://github.com/achillean/shodan-python |
| Documentation Python | https://shodan.readthedocs.io |

---

[← Précédent : Utilisation par les APT](04_apt_threat_intel.md) | [Retour au sommaire](README.md)
