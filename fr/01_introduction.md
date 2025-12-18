# Introduction, fonctionnement et tarifs

## Qu'est-ce que Shodan ?

Shodan est un moteur de recherche spécialisé qui indexe les appareils connectés à internet plutôt que les pages web. Contrairement à Google qui parcourt le World Wide Web, Shodan scanne l'ensemble de l'internet pour collecter des informations sur les services exposés : serveurs, routeurs, webcams, systèmes industriels, bases de données et bien plus encore.

Créé en 2009 par John Matherly, Shodan tire son nom du personnage antagoniste du jeu vidéo System Shock. Le moteur fonctionne en interrogeant les ports ouverts des adresses IP publiques et en capturant les bannières de réponse, ces messages que les services renvoient lorsqu'on s'y connecte.

## Fonctionnement technique

### Le concept de bannière

Shodan collecte des bannières, qui sont les réponses renvoyées par les services réseau. Une bannière contient généralement des informations sur le logiciel utilisé, sa version, et parfois des métadonnées supplémentaires. Voici un exemple de bannière HTTP :

```
HTTP/1.1 200 OK
Server: nginx/1.1.19
Date: Sat, 03 Oct 2015 06:09:24 GMT
Content-Type: text/html; charset=utf-8
```

Cette bannière révèle que le serveur utilise nginx version 1.1.19. Pour un protocole industriel comme Siemens S7, la bannière sera très différente :

```
Copyright: Original Siemens Equipment
PLC name: S7_Turbine
Module type: CPU 313C
Firmware: v.3.3.8
Serial number: S Q-D9U083642013
```

### Architecture des données

Chaque résultat Shodan est stocké dans un objet structuré contenant plusieurs propriétés : l'adresse IP, le port, l'organisation propriétaire, la localisation géographique, le système d'exploitation détecté et bien sûr les données brutes de la bannière.

## Grille tarifaire

### Compte gratuit

Le compte gratuit permet d'effectuer des recherches basiques mais avec des limitations importantes. L'accès aux filtres avancés est restreint et seuls les premiers résultats sont visibles.

### Membership (paiement unique)

Le membership Shodan est un achat unique (généralement 49 dollars, parfois en promotion à 5 dollars) qui débloque de manière permanente l'accès étendu aux résultats de recherche, la surveillance de quelques adresses IP et l'accès basique à l'API. C'est une option intéressante pour les particuliers et les étudiants. Les universités peuvent obtenir des accès gratuits avec une adresse email académique.

### Plans API (abonnement mensuel)

Les plans API sont facturés mensuellement et basés sur l'utilisation plutôt que le nombre d'utilisateurs :

**Freelancer (59 à 69 dollars/mois)**

Ce plan offre jusqu'à 1 million de résultats par mois et 5 120 scans d'IP. L'accès à la plupart des filtres est inclus, à l'exception du filtre "vuln" pour les vulnérabilités.

**Small Business (299 dollars/mois)**

Ce plan permet jusqu'à 5 millions de résultats mensuels et 26 240 scans d'IP. Le filtre "vuln" devient accessible, permettant de rechercher des systèmes vulnérables par CVE.

**Corporate (899 à 1 099 dollars/mois)**

L'offre entreprise débloque jusqu'à 50 millions de résultats et 256 000 scans d'IP par mois. Le filtre "tag" et toutes les fonctionnalités avancées sont disponibles.

### Offre Enterprise

Pour les besoins de téléchargement massif de données, d'accès au flux temps réel ou de scan internet personnalisé, Shodan propose des licences enterprise sur devis.

### Tableau récapitulatif

| Plan | Prix | Résultats/mois | Scans IP | Filtre vuln |
|------|------|----------------|----------|-------------|
| Gratuit | 0$ | Limité | Non | Non |
| Membership | 49$ (unique) | Étendu | Limité | Non |
| Freelancer | 59-69$/mois | 1M | 5 120 | Non |
| Small Business | 299$/mois | 5M | 26 240 | Oui |
| Corporate | 899-1099$/mois | 50M | 256K | Oui |
| Enterprise | Sur devis | Illimité | Illimité | Oui |

---

[Suivant : Syntaxe de recherche et filtres →](02_syntaxe_filtres.md)
