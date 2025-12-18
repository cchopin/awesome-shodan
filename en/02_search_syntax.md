# Search Syntax and Filters

## Basic Principles

By default, a text search only scans the banner content ("data" property). To target other properties, you must use filters in the format `filter:value`. If the value contains spaces, it must be surrounded by quotes.

Multiple filters can be combined (implicitly linked by AND). Negation is done with the minus prefix (`-filter:value`). Filters accept comma-separated value lists (interpreted as OR).

**Examples:**

```
# Simple banner search
apache

# With filter
product:nginx country:US

# Value with spaces
org:"Google LLC"

# Negation
port:22 -country:CN

# List (OR)
country:US,GB,DE
```

## Network Filters

| Filter | Description | Example |
|--------|-------------|---------|
| `ip` | Specific IP address | `ip:8.8.8.8` |
| `net` | CIDR range | `net:192.168.0.0/24` |
| `port` | Open port | `port:22` |
| `hostname` | Hostname | `hostname:example.com` |
| `org` | Owning organization | `org:"Google LLC"` |
| `asn` | Autonomous system number | `asn:AS15169` |

## Geographic Filters

| Filter | Description | Example |
|--------|-------------|---------|
| `country` | Country code (ISO 3166-1 alpha-2) | `country:US` |
| `city` | City | `city:Paris` |
| `region` | Region/State | `region:"California"` |
| `geo` | Coordinates + radius (km) | `geo:37.7749,-122.4194,50` |

**Common Country Codes:**

| Code | Country |
|------|---------|
| US | United States |
| GB | United Kingdom |
| DE | Germany |
| FR | France |
| CN | China |
| RU | Russia |
| JP | Japan |
| IN | India |
| BR | Brazil |
| KR | South Korea |

## Application Filters

| Filter | Description | Example |
|--------|-------------|---------|
| `product` | Identified product | `product:nginx` |
| `version` | Product version | `version:1.19.0` |
| `os` | Operating system | `os:"Windows Server 2019"` |
| `http.title` | Web page title | `http.title:"Dashboard"` |
| `http.html` | HTML content | `http.html:"login"` |
| `http.status` | HTTP code | `http.status:200` |
| `http.component` | Detected framework/technology | `http.component:bootstrap` |
| `http.favicon.hash` | MurmurHash3 hash of favicon | `http.favicon.hash:116323821` |

## SSL/TLS Filters

| Filter | Description | Example |
|--------|-------------|---------|
| `ssl` | Active SSL service | `ssl:true` |
| `ssl.cert.subject.cn` | Certificate Common Name | `ssl.cert.subject.cn:*.google.com` |
| `ssl.cert.issuer.cn` | Certificate issuer | `ssl.cert.issuer.cn:"Let's Encrypt"` |
| `ssl.version` | TLS/SSL version | `ssl.version:tlsv1.3` |
| `ssl.cert.expired` | Expired certificate | `ssl.cert.expired:true` |
| `ssl.jarm` | JARM fingerprint | `ssl.jarm:07d14d16d21d21d...` |

## Specialized Filters

| Filter | Description | Required Plan | Example |
|--------|-------------|---------------|---------|
| `vuln` | Vulnerable CVE | Small Business+ | `vuln:CVE-2021-44228` |
| `tag` | Shodan tag | Corporate+ | `tag:ics` |
| `has_screenshot` | Screenshot available | Membership+ | `has_screenshot:true` |
| `screenshot.label` | ML classification of screenshot | Membership+ | `screenshot.label:ics` |
| `before` | Indexed before date | All | `before:01/01/2024` |
| `after` | Indexed after date | All | `after:01/06/2024` |

## Advanced Operators

**Implicit Combination (AND):**
```
product:apache country:US port:443
# Equivalent to: apache AND USA AND port 443
```

**Negation:**
```
product:nginx -country:CN
# nginx EXCEPT in China
```

**List (OR):**
```
country:US,GB,DE
# USA OR UK OR Germany
```

**Multiple Ports:**
```
port:80,443,8080
# Port 80 OR 443 OR 8080
```

## Favicon Hash

The favicon hash allows quick identification of specific technologies. To calculate a favicon's hash:

```python
import mmh3
import requests
import codecs

response = requests.get('https://example.com/favicon.ico')
favicon = codecs.encode(response.content, 'base64')
hash = mmh3.hash(favicon)
print(hash)
```

**Common Hashes:**

| Technology | Hash |
|------------|------|
| Spring Boot | 116323821 |
| Jenkins | -388646567 |
| Grafana | 1099370896 |
| Kibana | -338095061 |
| GitLab | -1505567026 |
| Fortinet | 945408572 |
| Citrix | 1057565779 |

## Combined Query Examples

```
# Company infrastructure in the USA
org:"My Company" country:US

# MongoDB exposed without authentication in Germany
product:MongoDB country:DE -authentication

# Apache servers vulnerable to Log4Shell
product:apache vuln:CVE-2021-44228

# Webcams with screenshot available
webcam has_screenshot:true country:US

# Jenkins exposed in China
"X-Jenkins" country:CN

# Expired certificates on port 443
ssl.cert.expired:true port:443

# MikroTik routers in Eastern Europe
product:"MikroTik" country:RU,UA,BY,PL
```

---

[← Previous: Introduction](01_introduction.md) | [Next: Offensive Dorks →](03_offensive_dorks.md)
