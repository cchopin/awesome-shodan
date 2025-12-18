# Syntaxe de recherche et filtres

## Principes de base

Par défaut, une recherche textuelle ne parcourt que le contenu de la bannière (propriété "data"). Pour cibler d'autres propriétés, il faut utiliser des filtres au format `filtre:valeur`. Si la valeur contient des espaces, elle doit être entourée de guillemets.

Plusieurs filtres peuvent être combinés (implicitement liés par AND). La négation s'effectue avec le préfixe moins (`-filtre:valeur`). Les filtres acceptent des listes de valeurs séparées par des virgules (interprétées comme OR).

**Exemples :**

```
# Recherche simple dans la bannière
apache

# Avec filtre
product:nginx country:FR

# Valeur avec espaces
org:"Google LLC"

# Négation
port:22 -country:CN

# Liste (OR)
country:FR,DE,GB
```

## Filtres réseau

| Filtre | Description | Exemple |
|--------|-------------|---------|
| `ip` | Adresse IP spécifique | `ip:8.8.8.8` |
| `net` | Plage CIDR | `net:192.168.0.0/24` |
| `port` | Port ouvert | `port:22` |
| `hostname` | Nom d'hôte | `hostname:example.com` |
| `org` | Organisation propriétaire | `org:"Google LLC"` |
| `asn` | Numéro de système autonome | `asn:AS15169` |

## Filtres géographiques

| Filtre | Description | Exemple |
|--------|-------------|---------|
| `country` | Code pays (ISO 3166-1 alpha-2) | `country:FR` |
| `city` | Ville | `city:Paris` |
| `region` | Région/État | `region:"Ile-de-France"` |
| `geo` | Coordonnées + rayon (km) | `geo:48.8566,2.3522,50` |

**Codes pays courants :**

| Code | Pays |
|------|------|
| FR | France |
| US | États-Unis |
| DE | Allemagne |
| GB | Royaume-Uni |
| CN | Chine |
| RU | Russie |
| JP | Japon |
| IN | Inde |
| BR | Brésil |
| KR | Corée du Sud |

## Filtres applicatifs

| Filtre | Description | Exemple |
|--------|-------------|---------|
| `product` | Produit identifié | `product:nginx` |
| `version` | Version du produit | `version:1.19.0` |
| `os` | Système d'exploitation | `os:"Windows Server 2019"` |
| `http.title` | Titre de la page web | `http.title:"Dashboard"` |
| `http.html` | Contenu HTML | `http.html:"login"` |
| `http.status` | Code HTTP | `http.status:200` |
| `http.component` | Framework/technologie détecté | `http.component:bootstrap` |
| `http.favicon.hash` | Hash MurmurHash3 du favicon | `http.favicon.hash:116323821` |

## Filtres SSL/TLS

| Filtre | Description | Exemple |
|--------|-------------|---------|
| `ssl` | Service SSL actif | `ssl:true` |
| `ssl.cert.subject.cn` | Common Name du certificat | `ssl.cert.subject.cn:*.google.com` |
| `ssl.cert.issuer.cn` | Émetteur du certificat | `ssl.cert.issuer.cn:"Let's Encrypt"` |
| `ssl.version` | Version TLS/SSL | `ssl.version:tlsv1.3` |
| `ssl.cert.expired` | Certificat expiré | `ssl.cert.expired:true` |
| `ssl.jarm` | Fingerprint JARM | `ssl.jarm:07d14d16d21d21d...` |

## Filtres spécialisés

| Filtre | Description | Plan requis | Exemple |
|--------|-------------|-------------|---------|
| `vuln` | CVE vulnérable | Small Business+ | `vuln:CVE-2021-44228` |
| `tag` | Tag Shodan | Corporate+ | `tag:ics` |
| `has_screenshot` | Screenshot disponible | Membership+ | `has_screenshot:true` |
| `screenshot.label` | Classification ML du screenshot | Membership+ | `screenshot.label:ics` |
| `before` | Indexé avant date | Tous | `before:01/01/2024` |
| `after` | Indexé après date | Tous | `after:01/06/2024` |

## Opérateurs avancés

**Combinaison implicite (AND) :**
```
product:apache country:FR port:443
# Équivalent à : apache ET France ET port 443
```

**Négation :**
```
product:nginx -country:CN
# nginx SAUF en Chine
```

**Liste (OR) :**
```
country:FR,DE,GB
# France OU Allemagne OU Royaume-Uni
```

**Ports multiples :**
```
port:80,443,8080
# Port 80 OU 443 OU 8080
```

## Hash de favicon

Le hash de favicon permet d'identifier rapidement des technologies spécifiques. Pour calculer le hash d'un favicon :

```python
import mmh3
import requests
import codecs

response = requests.get('https://example.com/favicon.ico')
favicon = codecs.encode(response.content, 'base64')
hash = mmh3.hash(favicon)
print(hash)
```

**Hash courants :**

| Technologie | Hash |
|-------------|------|
| Spring Boot | 116323821 |
| Jenkins | -388646567 |
| Grafana | 1099370896 |
| Kibana | -338095061 |
| GitLab | -1505567026 |
| Fortinet | 945408572 |
| Citrix | 1057565779 |

## Exemples de requêtes combinées

```
# Infrastructure d'une entreprise en France
org:"Ma Société" country:FR

# MongoDB exposés sans authentification en Allemagne
product:MongoDB country:DE -authentication

# Serveurs Apache vulnérables à Log4Shell
product:apache vuln:CVE-2021-44228

# Webcams avec screenshot disponible
webcam has_screenshot:true country:FR

# Jenkins exposés en Chine
"X-Jenkins" country:CN

# Certificats expirés sur le port 443
ssl.cert.expired:true port:443

# Routeurs MikroTik en Europe de l'Est
product:"MikroTik" country:RU,UA,BY,PL
```

---

[← Précédent : Introduction](01_introduction.md) | [Suivant : Dorks offensifs →](03_dorks_offensifs.md)
