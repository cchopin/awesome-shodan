# Introduction, How It Works and Pricing

## What is Shodan?

Shodan is a specialized search engine that indexes internet-connected devices rather than web pages. Unlike Google which crawls the World Wide Web, Shodan scans the entire internet to collect information about exposed services: servers, routers, webcams, industrial systems, databases and much more.

Created in 2009 by John Matherly, Shodan takes its name from the antagonist character in the video game System Shock. The engine works by querying open ports on public IP addresses and capturing response banners, the messages that services return when you connect to them.

## Technical Operation

### The Banner Concept

Shodan collects banners, which are responses returned by network services. A banner typically contains information about the software used, its version, and sometimes additional metadata. Here is an example of an HTTP banner:

```
HTTP/1.1 200 OK
Server: nginx/1.1.19
Date: Sat, 03 Oct 2015 06:09:24 GMT
Content-Type: text/html; charset=utf-8
```

This banner reveals that the server uses nginx version 1.1.19. For an industrial protocol like Siemens S7, the banner will be very different:

```
Copyright: Original Siemens Equipment
PLC name: S7_Turbine
Module type: CPU 313C
Firmware: v.3.3.8
Serial number: S Q-D9U083642013
```

### Data Architecture

Each Shodan result is stored in a structured object containing several properties: the IP address, port, owning organization, geographic location, detected operating system and of course the raw banner data.

## Pricing

### Free Account

The free account allows basic searches but with significant limitations. Access to advanced filters is restricted and only the first results are visible.

### Membership (One-time Payment)

Shodan membership is a one-time purchase (usually $49, sometimes on sale for $5) that permanently unlocks extended access to search results, monitoring of a few IP addresses and basic API access. This is an interesting option for individuals and students. Universities can obtain free access with an academic email address.

### API Plans (Monthly Subscription)

API plans are billed monthly and based on usage rather than number of users:

**Freelancer ($59-69/month)**

This plan offers up to 1 million results per month and 5,120 IP scans. Access to most filters is included, except for the "vuln" filter for vulnerabilities.

**Small Business ($299/month)**

This plan allows up to 5 million monthly results and 26,240 IP scans. The "vuln" filter becomes accessible, allowing you to search for vulnerable systems by CVE.

**Corporate ($899-1,099/month)**

The enterprise offering unlocks up to 50 million results and 256,000 IP scans per month. The "tag" filter and all advanced features are available.

### Enterprise Offering

For massive data download needs, real-time feed access or custom internet scanning, Shodan offers enterprise licenses on request.

### Summary Table

| Plan | Price | Results/month | IP Scans | Vuln Filter |
|------|-------|---------------|----------|-------------|
| Free | $0 | Limited | No | No |
| Membership | $49 (one-time) | Extended | Limited | No |
| Freelancer | $59-69/mo | 1M | 5,120 | No |
| Small Business | $299/mo | 5M | 26,240 | Yes |
| Corporate | $899-1099/mo | 50M | 256K | Yes |
| Enterprise | Custom | Unlimited | Unlimited | Yes |

---

[Next: Search Syntax and Filters →](02_search_syntax.md)
