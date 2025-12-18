# Dorks offensifs

Plus de 200 requêtes Shodan classées par catégorie, avec précisions géographiques lorsque pertinent.

## Infrastructures C2 (Command & Control)

```
# Cobalt Strike
product:"cobalt strike team server"
product:"Cobalt Strike Beacon"
ssl.cert.serial:146473198
ssl.jarm:07d14d16d21d21d07c42d41d00041d24a458a375eef0c576d23a7bab9a9fb1
ssl:foren.zik

# Brute Ratel C4
http.html_hash:-1957161625
product:"Brute Ratel C4"

# Metasploit
ssl:"MetasploitSelfSignedCA"

# Covenant
ssl:"Covenant" http.component:"Blazor"

# Mythic
ssl:"Mythic"
ssl:Mythic port:7443

# Sliver C2
product:"Sliver C2"

# RATs divers
product:'Ares RAT C2'
product:'DarkComet Trojan'
product:'DarkTrack RAT Trojan'
product:'Orcus RAT Trojan'
product:'XtremeRAT Trojan'
ssl:"AsyncRAT Server"
ssl.cert.subject.cn:"Quasar Server CA"
http.title:"Meduza Stealer"
http.title:"Mystic Stealer"
"nimplant C2 server"
```

## Systèmes de contrôle industriel (ICS/SCADA)

### Équipements spécifiques

```
# Panneaux publicitaires Samsung
"Server: Prismview Player"

# Contrôleurs de pompes à essence (ATG)
# ~91% aux États-Unis (5300+ sur 5800 détectés selon Rapid7)
"in-tank inventory" port:10001

# Lecteurs de plaques d'immatriculation (ALPR)
# Principalement USA, UK, Australie
P372 "ANPR enabled"
html:"PIPS Technology ALPR Processors"

# Contrôleurs de feux de circulation
mikrotik streetlight

# Éoliennes Nordex (fabricant allemand)
http.title:"Nordex Control" "Windows 2000 5.0 x86"
title:"xzeres wind"

# Automates Siemens (mondial, fort en Europe)
"Siemens, SIMATIC" port:161

# Systèmes HVAC Siemens
"Server: Microsoft-WinCE" "Content-Length: 12581"

# Équipements médicaux DICOM
"DICOM Server Response" port:104

# Compteurs électriques GaugeTech
"Server: EIG Embedded Web Server" "200 Document follows"

# Contrôleurs d'accès HID (fabricant US)
"HID VertX" port:4070

# Tesla PowerPack (USA, Australie)
http.title:"Tesla PowerPack System" http.component:"d3"

# Chargeurs véhicules électriques
"Server: gSOAP/2.8" "Content-Length: 583"

# Satellites maritimes
"Cobham SATCOM" OR ("Sailor" "VSAT")

# Sous-marins de recherche (USA)
title:"Slocum Fleet Mission Control"

# Réfrigération industrielle CAREL (Italie)
"Server: CarelDataServer" "200 Document follows"

# ATM NCR (fabricant US)
NCR Port:"161"

# Téléphones de prison (USA uniquement)
"[2J[H Encartele Confidential"

# Interception légale Cisco (USA)
"Cisco IOS" "ADVIPSERVICESK9_LI-M"
```

### Protocoles industriels

```
port:502                          # Modbus
port:1911,4911 product:Niagara    # Niagara Fox (Tridium, USA)
port:47808                        # BACnet
port:102                          # S7 (Siemens, Allemagne)
port:44818                        # EtherNet/IP
port:20000 source address         # DNP3
port:2404 asdu address            # IEC 60870-5-104
```

## Accès à distance

```
# VNC sans authentification
"authentication disabled" "RFB 003.008"
"authentication disabled" port:5900,5901

# Bureau à distance Windows (RDP)
"\x03\x00\x00\x0b\x06\xd0\x00\x00\x124\x00"

# RDP infecté par ransomware
"attention" "encrypted" port:3389

# Telnet avec session root ouverte
"root@" port:23 -login -password -name -Session
port:23 console gateway

# Android Debug Bridge exposé
"Android Debug Bridge" "Device" port:5555

# Citrix
"Citrix Applications:" port:1604
title:"citrix gateway"
html:"/citrix/xenapp"

# Polycom vidéoconférence
http.title:"- Polycom" "Server: lighttpd"
"Polycom Command Shell" -failed port:23

# noVNC
http.title:"noVNC"

# Adaptateurs série-ethernet Lantronix
Lantronix password port:30718 -secured
"Press Enter for Setup Mode port:9999"
```

## Bases de données exposées

```
# MongoDB
"MongoDB Server Information" port:27017 -authentication
"Set-Cookie: mongo-express=" "200 OK"
http.title:"mongo express"

# Elasticsearch
port:9200 json
port:"9200" all:"elastic indices"
http.title:"kibana"

# Redis
product:"Redis"
html:"redis.conf"

# MySQL
product:MySQL
mysql port:"3306"

# PostgreSQL
port:5432 product:"PostgreSQL"

# CouchDB
product:"CouchDB"
port:"5984"+Server: "CouchDB/2.1.0"

# Cassandra
product:"Cassandra"
cpe:"cpe:2.3:a:apache:cassandra"

# Memcached
product:"Memcached"

# Riak
port:8087 Riak

# ClickHouse
"X-ClickHouse-Summary"

# InfluxDB
"X-Influxdb-"
```

## Infrastructure DevOps et cloud

```
# Jenkins
"X-Jenkins" "Set-Cookie: JSESSIONID" http.title:"Dashboard"
x-jenkins 200

# Docker
"Docker Containers:" port:2375
"Docker-Distribution-Api-Version: registry" "200 OK" -gitlab
port:2375 product:"docker"

# Kubernetes
title:"Weave Scope" http.favicon.hash:567176827
product:"kubernetes"
ssl:"Kubernetes Ingress Controller Fake Certificate"
http.title:"Kubernetes Operational View"
http.title:"Hubble UI"
title:kubecost
title:Kube-state-metrics

# GitLab
http.title:"GitLab"
product:"GitLab Self-Managed"
html:"GitLab Enterprise Edition"

# Gitea
http.title:"Gitea"
html:"Powered by Gitea"

# Grafana
http.title:"Grafana"

# Prometheus/Alertmanager
http.title:"Alertmanager"
http.title:"Prometheus"

# Argo CD
http.title:"Argo CD"
html:"Argo CD"

# Airflow
http.title:"Sign In - Airflow"
html:"Apache Airflow"

# Harbor Registry
http.title:"Harbor"

# Rancher
http.title:"Rancher"

# Portainer
http.title:"Portainer"

# Traefik
http.title:"traefik"

# Consul/Vault
http.title:"Consul"
http.title:"Vault"

# AWS exposé
html:"Amazon EC2 Status"
html:"AWS EC2 Auto Scaling Lab"
title:"Amazon ECS Sample App"
X-Amz-Server-Side-Encryption
html:"blob.core.windows.net"

# Azure
title:"Microsoft Azure App Service - Welcome"
html:"Your Azure Function App is up and running"
title:"Welcome to Azure Container Instances!"
```

## Partages de fichiers et NAS

```
# SMB sans authentification
"Authentication: disabled" port:445
"Authentication: disabled" NETLOGON SYSVOL -unix port:445

# FTP anonyme
"220" "230 Login successful." port:21
product:"vsftpd"
product:"ProFTPD"

# NAS
"Set-Cookie: iomega=" -"manage/login.html"
Redirecting sencha port:9000
ssl.cert.issuer.cn:"QNAP NAS"

# Fichiers sensibles partagés
"Authentication: disabled" "Shared this folder to access QuickBooks files OverNetwork" port:445
"IPC$ all storage devices"

# Serveurs de fichiers
product:"HttpFileServer httpd"
http.title:"HFS /"
```

## Webcams et vidéosurveillance

### Par fabricant

| Fabricant | Pays d'origine | Dork |
|-----------|----------------|------|
| Hikvision | Chine | `product:"Hikvision IP Camera"` |
| Dahua | Chine | `product:"Dahua"` |
| Reolink | Chine | `http.title:"Reolink"` |
| GeoVision | Taïwan | `server: GeoHttpServer` |
| Vivotek | Taïwan | `server: VVTK-HTTP-Server` |
| D-Link | Taïwan | `"d-Link Internet Camera, 200 OK"` |
| Avigilon | Canada | `title:"Avigilon"` |
| Mobotix | Allemagne | `title:"Mobotix"` |
| TRASSIR | Russie | `title:"Trassir Webview"` |
| Blue Iris | USA (logiciel) | `http.title:"Blue Iris Login"` |
| Samsung | Corée du Sud | `title:"web viewer for samsung dvr"` |

> **Note sécurité** : Hikvision a un backdoor connu (CVE-2021-36260)

### Requêtes génériques

```
title:camera
webcam has_screenshot:true
title:"IPCam Client"
title:"ContaCam"
200 ok dvr port:"81"
Netwave IP Camera Content-Length: 2574
"Server: yawcam" "Mime-Type: text/html"
("webcam 7" OR "webcamXP") http.component:"mootools"
"Server: IP Webcam Server" "200 OK"
html:"DVR_H264 ActiveX"
"Hipcam RealServer/V1.0"
http.title:"NETSurveillance WEB"
http.title:"CompleteView Web Client"
```

## Équipements réseau et routeurs

### Par fabricant

| Fabricant | Pays | Dorks |
|-----------|------|-------|
| Cisco | USA | `"smart install client active"`, `http.title:"Cisco Systems Login"` |
| MikroTik | Lettonie | `http.title:"RouterOS router configuration page"`, `product:"MikroTik RouterOS API Service"` |
| Fortinet | USA | `ssl:"ou=fortigate"`, `http.title:"FORTINET LOGIN"` |
| Palo Alto | USA | `http.title:"Palo Alto"` |
| SonicWall | USA | `http.title:"SonicWall Network Security"` |
| Juniper | USA | `http.title:"Juniper Web Device Manager"` |
| Ubiquiti | USA | `http.title:"UniFi Network"`, `http.title:"AirCube Dashboard"` |
| Huawei | Chine | `http.title:"HUAWEI"`, `html:"HUAWEI Home Gateway HG658d"` |
| ZTE | Chine | `html:"ZTE Corporation"` |
| TP-Link | Chine | `html:"WN530HG4"`, `html:"WN531G3"` |
| D-Link | Taïwan | `"DIR-845L"` |
| ASUS | Taïwan | `title:"AiCloud"`, `"RT-N16"` |
| Tenda | Chine | `http.title:"Tenda 11N Wireless Router Login Screen"` |

### Requêtes spécifiques

```
# Routeurs compromis
HACKED-ROUTER-HELP-SOS-HAD-DEFAULT-PASSWORD
hacked-router-help-sos

# pfSense/OPNsense (open source)
http.title:"pfsense - login"
http.title:"opnsense"

# Intel AMT (CVE-2017-5689)
"Intel(R) Active Management Technology" port:623,664,16992,16993,16994,16995

# HP iLO
HP-ILO-4 !"HP-ILO-4/2.53" port:1900

# IPMI/BMC
http.title:"Supermicro BMC Login"

# Linksys
http.title:"Linksys Smart WI-FI"

# HP/Aruba
http.title:"HP Virtual Connect Manager"
```

## Applications web vulnérables

```
# WordPress
http.html:"* The wp-config.php creation script uses this file"
http.html:/wp-content/plugins/jestream-fusion/
http.component:"WordPress"

# Magento
http.component:"magento"
http.title:"Magento Installation"

# Drupal
http.component:"drupal"

# Joomla
http.component:"Joomla"
http.title:"Joomla Web Installer"

# Laravel
Laravel-Framework
html:"Laragon" html:"phpinfo"

# Django
http.title:"The install worked successfully! Congratulations!"
cpe:"cpe:2.3:a:djangoproject:django"

# Symfony
html:"symfony Profiler"
http.title:"Welcome to Symfony"

# phpMyAdmin
http.title:phpMyAdmin
html:"phpMyAdmin"

# Adminer
http.title:adminer

# Directory listing
http.title:"Index of /" http.html:".pem"
http.title:"Index of /" http.html:"phpinfo.php"

# Pages d'erreur révélatrices
http.title:"Struts Problem Report"
html:"Whitelabel Error Page"
html:"Twig Runtime Error"
http.title:"PHP warning" || "Fatal error"
html:"yii\base\ErrorException"
http.title:"Runtime Error"
http.title:"Database Error"

# Fichiers de configuration exposés
html:"wp-config.php"
html:"config.php"
html:".env"
html:"parameters.yml"
html:"settings.py"
html:"application.properties"
```

## Serveurs de messagerie

```
# Exchange OWA
"x-owa-version" "IE=EmulateIE7" "Server: Microsoft-IIS/7.0"
"X-AspNet-Version" http.title:"Outlook" -"x-owa-version"

# Zimbra
http.title:"Zimbra"

# Roundcube
http.component:"RoundCube"

# Horde
http.title:"Horde"

# SOGo
http.title:"SOGo"

# Axigen
product:"Axigen"
http.title:"Axigen WebMail"

# Serveurs SMTP
ESMTP
product:"Exim smtpd"
```

## VPN et accès sécurisé

```
# OpenVPN
cpe:"cpe:2.3:a:openvpn:openvpn_access_server"
http.title:"openvpn connect"
http.title:"OVPN Config Download"
http.title:"TurnKey OpenVPN"

# Pulse Secure
cpe:"cpe:2.3:a:pulsesecure:pulse_connect_secure"
http.html:/dana-na

# Fortinet VPN
http.title:"FortiPortal"
ssl:"ou=fortiauthenticator"

# Cisco AnyConnect
http.title:"Cisco Secure CN"

# WireGuard
http.title:"WireGuard"

# SoftEther
http.title:"SoftEther VPN Server"
```

## Outils de sécurité exposés

```
# Nessus
http.title:"Nessus"

# Burp Collaborator
"Server: Burp Collaborator"

# OWASP ZAP
http.title:"OWASP ZAP"

# Nuclei/Interactsh
html:"Interactsh Server"

# Gophish (phishing)
http.title:"Gophish - Login"

# DefectDojo
html:"DefectDojo Logo"

# Faraday
html:"faradayApp"

# reNgine
title:"reNgine"

# OpenCTI
html:"OpenCTI"
```

## Systèmes compromis et ransomware

```
# Routeurs hackés
HACKED-ROUTER-HELP-SOS-HAD-DEFAULT-PASSWORD

# Services RDP infectés
"attention" "encrypted" port:3389

# FTP compromis
HACKED FTP server

# Sites défacés
http.title:"Hacked By"
http.title:"0wn3d by"

# Ransomware avec screenshot
bitcoin has_screenshot:true
has_screenshot:true encrypted attention
```

## IoT et équipements domestiques

```
# Chromecast/Smart TV
"Chromecast:" port:8008

# Apple AirPlay
"\x08_airplay" port:5353

# Yamaha
"Server: AV_Receiver" "HTTP/1.1 406"

# Crestron domotique
"Model: PYNG-HUB"

# Thermostats
http.title:"Heatmiser Wifi Thermostat"

# Ampoules connectées
http.title:"Hue Personal"

# Imprimantes 3D
title:"OctoPrint" -title:"Login"

# Mineurs crypto
"ETH - Total speed"
antminer
```

## Imprimantes

```
# HP
"Serial Number:" "Built:" "Server: HP HTTP"
http.title:"HP Color LaserJet"

# Xerox
ssl:"Xerox Generic Root"
http.title:"XEROX WORKCENTRE"

# Epson
"SERVER: EPSON_Linux UPnP" "200 OK"

# Canon
"Server: KS_HTTP" "200 OK"
"Server: CANON HTTP Server"

# Ricoh
html:"Web Image Monitor"

# Konica Minolta
http.title:"Konica Minolta"
```

## Hash de favicon

```
http.favicon.hash:945408572      # Fortinet
http.favicon.hash:1057565779     # Citrix
http.favicon.hash:1099370896     # Grafana
http.favicon.hash:-338095061     # Kibana
http.favicon.hash:-388646567     # Jenkins
http.favicon.hash:-1505567026    # GitLab
http.favicon.hash:116323821      # Spring Boot
```

## Vulnérabilités CVE (filtre vuln:)

> Nécessite un plan Small Business minimum

```
vuln:CVE-2014-0160    # Heartbleed
vuln:CVE-2021-44228   # Log4Shell
vuln:CVE-2021-26855   # ProxyLogon (Exchange)
vuln:CVE-2019-19781   # Citrix ADC
vuln:CVE-2017-0144    # EternalBlue
vuln:CVE-2021-34473   # ProxyShell
vuln:CVE-2022-22954   # VMware Workspace ONE
vuln:CVE-2023-22515   # Confluence
vuln:CVE-2024-27348   # Apache HugeGraph
```

## Produits spécifiques par pays

### Chine

```
# CMS et applications chinoises
html:"通达OA"                      # Tongda OA
html:"DedeCms"                     # CMS populaire
title:"dedecms"
html:"帝国CMS"                     # Empire CMS
html:"PbootCMS"
html:"ThinkPHP"                    # Framework PHP
title:"ThinkPHP"
html:"YzmCMS"
html:"Z-BlogPHP"
html:"Wuzhicms"
html:"74cms"                       # Portail emploi
html:"zzcms"
html:"ZzzCMS"

# Routeurs
http.title:"小米路由器"             # Xiaomi

# Systèmes spécifiques
html:"高清智能录播系统"             # Système d'enregistrement
http.title:"TamronOS IPTV系统"
title:"孚盟云"
title:"ShopXO企业级B2C电商系统"
http.title:"WIFISKY-7层流控路由器"

# Sécurité
html:"H3C-SecPath-运维审计系统"     # H3C
```

### Russie

```
html:"Bitrix"                      # CMS très populaire
http.html:"/bitrix/"
title:"контроллер"                 # Contrôleur
title:"Trassir Webview"            # Vidéosurveillance
```

### France

```
http.title:"HYPERPLANNING"         # Logiciel scolaire
http.title:"PRONOTE"               # Logiciel scolaire
html:"engage - Portail soignant"   # Santé
```

### Corée du Sud

```
html:"Gnuboard"
html:"gnuboard5"
```

## Requêtes géographiques

### Filtres de base

```
country:FR                         # France
country:US                         # États-Unis
country:DE                         # Allemagne
country:CN                         # Chine
country:RU                         # Russie
country:JP                         # Japon
country:GB                         # Royaume-Uni
country:IN                         # Inde
country:BR                         # Brésil

city:"Paris"
city:"New York"
region:"Ile-de-France"
region:"California"
```

### Par ASN

```
asn:AS15169                        # Google
asn:AS8075                         # Microsoft
asn:AS16509                        # Amazon AWS
asn:AS13335                        # Cloudflare
```

### Cas spécial : Corée du Nord

```
# Tout le pays (~1024 IPs)
net:175.45.176.0/22,210.52.109.0/24,77.94.35.0/24
```

### Combinaisons utiles

```
# Infrastructure d'une entreprise française
org:"Target Company" country:FR port:443

# MongoDB exposés en Allemagne
product:MongoDB country:DE -authentication

# Jenkins en Chine
"X-Jenkins" country:CN

# Webcams en France
webcam country:FR has_screenshot:true

# Routeurs MikroTik en Russie
product:"MikroTik" country:RU

# Serveurs Apache vulnérables en Europe
product:apache vuln:CVE-2021-41773 country:FR,DE,GB,IT,ES

# Citrix vulnérables en zone DACH
vuln:CVE-2019-19781 country:DE,CH,AT
```

---

[← Précédent : Syntaxe et filtres](02_syntaxe_filtres.md) | [Suivant : Utilisation par les APT →](04_apt_threat_intel.md)
