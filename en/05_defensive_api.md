# Defensive Usage, API and Scripts

## Defensive Usage

### Monitoring Your Attack Surface

Shodan Monitor allows organizations to monitor their internet exposure. By configuring your IP ranges, you receive automatic alerts when new services are detected or changes occur.

Queries to audit your perimeter:

```
net:your.ip.range.0/24
org:"Your Organization"
hostname:yourdomain.com
ssl.cert.subject.cn:yourdomain.com
```

### Leak Detection

```
# Search for your SSL certificates
ssl.cert.subject.cn:yourdomain.com

# Detect unauthorized services
org:"Your Org" -port:80 -port:443 -port:22

# Find exposed subdomains
hostname:*.yourdomain.com

# Exposed databases
org:"Your Org" product:MongoDB
org:"Your Org" product:Elasticsearch
org:"Your Org" product:Redis
```

### Vulnerability Monitoring

By monitoring CVEs affecting your technologies, you can quickly identify systems that need patching:

```
# Your vulnerable Apache servers
org:"Your Org" product:apache vuln:CVE-2021-41773

# Your vulnerable Exchange servers
org:"Your Org" product:"Microsoft Exchange" vuln:CVE-2021-26855

# Your vulnerable Citrix
org:"Your Org" vuln:CVE-2019-19781

# Log4Shell on your perimeter
org:"Your Org" vuln:CVE-2021-44228
```

### Security Checklist

Questions to ask yourself regularly:

- [ ] What services are exposed on my perimeter?
- [ ] Are there services with authentication disabled?
- [ ] Are any certificates expired?
- [ ] Are vulnerable versions exposed?
- [ ] Are development/test services publicly accessible?
- [ ] Are databases exposed?
- [ ] Are admin interfaces accessible?

## Python API

### Installation

```bash
pip install shodan
```

### Initialization

```python
from shodan import Shodan

# API key available at https://account.shodan.io
api = Shodan('YOUR_API_KEY')
```

### Main Methods

**Host Information**

```python
# Get information about an IP
host = api.host('8.8.8.8')

print(f"IP: {host['ip_str']}")
print(f"Organization: {host.get('org', 'N/A')}")
print(f"Country: {host.get('country_name', 'N/A')}")
print(f"Open ports: {host.get('ports', [])}")

for service in host['data']:
    print(f"  Port {service['port']}: {service.get('product', 'unknown')}")
```

**Search**

```python
# Simple search
results = api.search('apache country:US')

print(f"Total results: {results['total']}")

for result in results['matches']:
    print(f"{result['ip_str']}:{result['port']}")
```

**Count with Facets**

```python
# Statistics without consuming query credits
stats = api.count('nginx', facets=['country:10', 'org:10'])

print(f"Total: {stats['total']}")

for facet in stats['facets']['country']:
    print(f"  {facet['value']}: {facet['count']}")
```

**Iterate Over All Results**

```python
# Browse all results (consumes credits)
for banner in api.search_cursor('product:mongodb country:US'):
    print(f"{banner['ip_str']}:{banner['port']}")
```

**Real-time Feed (Streaming API)**

```python
from shodan import Shodan

api = Shodan('YOUR_API_KEY')

# Listen to banners in real-time
for banner in api.stream.banners():
    print(f"{banner['ip_str']}:{banner['port']}")
```

**On-demand Scan**

```python
# Launch a scan on specific IPs
scan = api.scan(['203.0.113.1', '203.0.113.2'])
print(f"Scan ID: {scan['id']}")

# Check status
status = api.scan_status(scan['id'])
print(f"Status: {status['status']}")
```

## Complete Script: Network Scanner

```python
#!/usr/bin/env python3
"""
Attack surface scanner using the Shodan API
Allows quick auditing of network exposure
"""

import shodan
import json
import sys
from datetime import datetime

# Configuration
SHODAN_API_KEY = "YOUR_API_KEY"

def init_api():
    """Initialize connection to Shodan API"""
    try:
        api = shodan.Shodan(SHODAN_API_KEY)
        api.info()  # Connection test
        return api
    except shodan.APIError as e:
        print(f"[ERROR] API connection failed: {e}")
        sys.exit(1)

def scan_network(api, query):
    """
    Scan a network according to the provided query
    Returns a list of discovered services
    """
    services = []

    try:
        results = api.search(query)
        print(f"[INFO] {results['total']} results found")

        for result in results['matches']:
            service = {
                'ip': result['ip_str'],
                'port': result['port'],
                'protocol': result.get('transport', 'tcp'),
                'product': result.get('product', 'unknown'),
                'version': result.get('version', ''),
                'os': result.get('os', 'unknown'),
                'org': result.get('org', 'N/A'),
                'hostnames': result.get('hostnames', []),
                'vulns': list(result.get('vulns', {}).keys()),
                'last_update': result.get('timestamp', '')
            }
            services.append(service)

    except shodan.APIError as e:
        print(f"[ERROR] Search failed: {e}")

    return services

def analyze_host(api, ip):
    """
    Detailed analysis of a specific host
    """
    try:
        host = api.host(ip)

        analysis = {
            'ip': host['ip_str'],
            'organization': host.get('org', 'N/A'),
            'isp': host.get('isp', 'N/A'),
            'asn': host.get('asn', 'N/A'),
            'country': host.get('country_name', 'N/A'),
            'city': host.get('city', 'N/A'),
            'open_ports': host.get('ports', []),
            'os': host.get('os', 'unknown'),
            'vulnerabilities': list(host.get('vulns', {}).keys()),
            'services': []
        }

        for service in host['data']:
            svc = {
                'port': service['port'],
                'product': service.get('product', 'unknown'),
                'version': service.get('version', ''),
                'banner': service.get('data', '')[:200]  # Truncated
            }
            analysis['services'].append(svc)

        return analysis

    except shodan.APIError as e:
        print(f"[ERROR] Analysis of {ip} failed: {e}")
        return None

def generate_report(services, output_file):
    """
    Generate a JSON report of discovered services
    """
    report = {
        'scan_date': datetime.now().isoformat(),
        'service_count': len(services),
        'services': services,
        'summary': {
            'unique_ports': list(set(s['port'] for s in services)),
            'products': list(set(s['product'] for s in services if s['product'] != 'unknown')),
            'vulnerabilities': list(set(v for s in services for v in s['vulns']))
        }
    }

    with open(output_file, 'w', encoding='utf-8') as f:
        json.dump(report, f, indent=2, ensure_ascii=False)

    print(f"[INFO] Report saved: {output_file}")
    return report

def print_summary(report):
    """
    Display scan summary
    """
    print("\n" + "="*60)
    print("SCAN SUMMARY")
    print("="*60)
    print(f"Services discovered: {report['service_count']}")
    print(f"Unique ports: {len(report['summary']['unique_ports'])}")
    print(f"Products identified: {len(report['summary']['products'])}")
    print(f"Vulnerabilities: {len(report['summary']['vulnerabilities'])}")

    if report['summary']['vulnerabilities']:
        print("\nDetected vulnerabilities:")
        for vuln in report['summary']['vulnerabilities'][:10]:
            print(f"  - {vuln}")

    print("\nMost frequent ports:")
    port_count = {}
    for s in report['services']:
        port_count[s['port']] = port_count.get(s['port'], 0) + 1

    for port, count in sorted(port_count.items(), key=lambda x: -x[1])[:10]:
        print(f"  Port {port}: {count} occurrences")

def main():
    """
    Main entry point
    """
    if len(sys.argv) < 2:
        print("Usage: python shodan_scanner.py <query>")
        print("Examples:")
        print('  python shodan_scanner.py "org:\\"My Company\\" country:US"')
        print('  python shodan_scanner.py "net:203.0.113.0/24"')
        print('  python shodan_scanner.py "hostname:mydomain.com"')
        sys.exit(1)

    query = sys.argv[1]
    print(f"[INFO] Query: {query}")

    # Initialization
    api = init_api()

    # Scan
    print("[INFO] Scanning...")
    services = scan_network(api, query)

    if not services:
        print("[INFO] No services discovered")
        sys.exit(0)

    # Report
    timestamp = datetime.now().strftime("%Y%m%d_%H%M%S")
    output_file = f"shodan_report_{timestamp}.json"
    report = generate_report(services, output_file)

    # Summary
    print_summary(report)

if __name__ == "__main__":
    main()
```

## Shodan CLI

Shodan also provides a command-line tool:

```bash
# Installation
pip install shodan

# Configure API key
shodan init YOUR_API_KEY

# Get your public IP
shodan myip

# Information about an IP
shodan host 8.8.8.8

# Search
shodan search "apache country:US"

# Download results
shodan download --limit 500 results.json.gz "product:mongodb"

# Parse results
shodan parse --fields ip_str,port results.json.gz

# Count results
shodan count "nginx"

# Scan an IP (consumes credits)
shodan scan submit 203.0.113.1

# Statistics
shodan stats --facets country:10 "product:nginx"

# Alerts
shodan alert create "My Network" 203.0.113.0/24
shodan alert list
shodan alert info <alert_id>
```

## Best Practices and Ethics

### Legal Framework

Using Shodan to scan systems you do not own or without explicit authorization may constitute an offense. In the United States, the Computer Fraud and Abuse Act (CFAA) criminalizes unauthorized access to computer systems. Similar laws exist in most countries.

Shodan only collects publicly accessible information. However, exploiting this information to access systems without authorization remains illegal.

### What is Permitted

- Using Shodan to audit your own systems
- Conducting security monitoring
- Searching for information as part of an authorized pentest
- Academic research
- Monitoring your attack surface

### What is Prohibited

- Attempting to connect to systems without authorization (even with default credentials)
- Exploiting discovered vulnerabilities
- Using data for harassment or malicious activities
- Aggressively scanning third-party systems

### Responsible Disclosure

If you discover a critical vulnerability on a system via Shodan, best practice is to:

1. Contact the affected organization responsibly
2. Allow a reasonable time for correction (usually 90 days)
3. Do not exploit the vulnerability
4. Do not publicly disclose before correction

## Resources

| Resource | URL |
|----------|-----|
| Main site | https://www.shodan.io |
| API Documentation | https://developer.shodan.io |
| Help Center | https://help.shodan.io |
| Blog | https://blog.shodan.io |
| Shodan Images | https://images.shodan.io |
| Ship Tracker | https://shiptracker.shodan.io |
| Maps | https://maps.shodan.io |
| Python SDK | https://github.com/achillean/shodan-python |
| Python Documentation | https://shodan.readthedocs.io |

---

[← Previous: APT Usage](04_apt_threat_intel.md) | [Back to Table of Contents](README.md)
