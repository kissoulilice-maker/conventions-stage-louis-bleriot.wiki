# Comparaison des hébergeurs

## Objectif

Pour le projet DocuBlériot, plusieurs solutions d'hébergement ont été étudiées afin de pouvoir rendre l'application accessible depuis Internet.

L'objectif est de ne plus dépendre uniquement du serveur XAMPP installé sur le PC du lycée.

Le serveur distant devra pouvoir accueillir :

- l'application PHP
- l'API utilisée par l'application Android
- la base de données MySQL/MariaDB
- DocuSeal
- les documents générés
- le service HTTPS

L'application pourra ainsi être utilisée depuis :

- le lycée
- la maison
- un téléphone portable
- un autre réseau Internet

---

## Solutions étudiées

Les principaux fournisseurs étudiés sont :

- OVHcloud
- LWS
- Scaleway
- IONOS

Les critères utilisés pour la comparaison sont :

- nombre de vCore
- mémoire RAM
- espace de stockage
- débit réseau
- trafic disponible
- accès administrateur
- localisation du serveur
- prix

---

## Comparatif des hébergeurs

| Choix | Fournisseur | Offre | CPU | RAM | Stockage | Débit réseau | Trafic | Prix indicatif HT/mois | France |
|---|---|---|---:|---:|---:|---:|---|---:|---|
|  | [OnetSolutions](https://onetsolutions.net/serveur-vps) | **GP-8** | 4 vCPU Intel Xeon | 8 Go DDR4 | 80 Go NVMe ou 160 Go SSD | 250 Mbit/s | Illimité | **12,79 €** | 🇫🇷 ✅ |
|  | [LWS](https://www.lws.fr/serveur-dedie-infogere.php) | **VPS M** | 4 vCores Intel Xeon | 8 Go ECC | 150 Go | 200 Mbit/s | Illimité | **19,99 €** | 🇫🇷 ✅ |
|  | [LWS](https://www.lws.fr/serveur-dedie-infogere.php) | **VPS L** | 6 vCores Intel Xeon | 12 Go ECC | 200 Go | 300 Mbit/s | Illimité | **29,99 €** | 🇫🇷 ✅ |
|  | [Scaleway](https://www.scaleway.com/fr/tarifs/virtual-instances/) | **DEV1-L** | 4 vCPU | 8 Go | SSD / stockage bloc | 400 Mbit/s | Trafic sortant inclus | **~31,27 €** | 🇫🇷 ✅ |

**Tarifs et caractéristiques vérifiés le 06/10/2026. Les prix peuvent évoluer après cette date.**

**Légende :**
- ✅ Bonne / Très bonne : ressources suffisantes pour l'architecture prévue de DocuBlériot.
- ⚠️ Limitée : suffisante pour commencer, mais moins de marge pour plusieurs utilisateurs ou services.

---

## Comparaison générale

| Critère | [OVHcloud](https://www.ovhcloud.com/fr/) | [OnetSolutions](https://onetsolutions.net/) | [LWS](https://www.lws.fr/) | [Scaleway](https://www.scaleway.com/fr/) |
|---|---|---|---|---|
| Serveur en France | **Oui** | **Oui** | **Oui** | **Oui** |
| Offre 4 Go RAM | 3,81 € HT | — | 9,99 € HT | ~14,74 € HT |
| Offre 8 Go RAM | **7,21 € HT** | 12,79 € HT* | 19,99 € HT | ~31,27 € HT |
| Stockage | 40 à 75 Go SSD NVMe | 80 Go NVMe | 100 à 150 Go SSD/NVMe | Selon l'offre |
| Débit réseau | 500 Mbit/s à 1 Gbit/s | 250 Mbit/s à 1 Gbit/s | 100 à 300 Mbit/s | 200 à 400 Mbit/s |
| Trafic | Illimité | Illimité | Illimité | Trafic sortant inclus |
| Accès administrateur | Root | Root | Root / Infogéré selon l'offre | Root |

* Tarif OnetSolutions selon l'offre retenue.
* Le tarif OnetSolutions de 12,79 € correspond au tarif annuel indiqué dans leur comparatif.

\* Tarif promotionnel susceptible d'évoluer.

---

## Comparaison pour DocuBlériot

| Besoin du projet | [OVHcloud](https://www.ovhcloud.com/fr/) | [LWS](https://www.lws.fr/) | [Scaleway](https://www.scaleway.com/fr/) | [IONOS](https://www.ionos.fr/) | [OnetSolutions](https://onetsolutions.net/) |
|---|---|---|---|---|---|
| Application PHP | Oui | Oui | Oui | Oui | Oui |
| Base de données MySQL/MariaDB | Oui | Oui | Oui | Oui | Oui |
| API Android | Oui | Oui | Oui | Oui | Oui |
| DocuSeal | Oui | Oui | Oui | Oui | Oui |
| HTTPS | Oui | Oui | Oui | Oui | Oui |
| Accès depuis Internet | Oui | Oui | Oui | Oui | Oui |
| Hébergement en France | Oui | Oui | Oui | Selon l'offre | Oui |
| Accès administrateur | Oui | Oui | Oui | Oui | Oui |
| Adapté à DocuBlériot | Très bien | Très bien | Très bien | Très bien | Très bien |

**Vérification effectuée le 06/10/2026.**

---

# OVHcloud

OVHcloud est une solution envisagée pour héberger DocuBlériot sur un serveur distant.

L'intérêt d'un VPS est de disposer d'un serveur avec un accès administrateur permettant d'installer les différents composants nécessaires au projet.

### Exemple d'offre étudiée

**OVHcloud VPS-2**

- 4 vCore
- 8 Go de RAM
- 75 Go de stockage NVMe
- jusqu'à 1 Gbit/s
- trafic illimité
- serveur hébergé en France

Cette configuration offre suffisamment de ressources pour faire fonctionner les différents services du projet.

---

# LWS

LWS a également été étudié comme solution d'hébergement.

LWS propose plusieurs offres VPS avec différentes quantités de RAM, de stockage et de ressources processeur.

### Exemple d'offre étudiée

**LWS VPS M**

- 4 vCore
- 8 Go de RAM ECC
- 150 Go de stockage NVMe
- 250 Mbit/s
- trafic illimité

LWS possède également l'avantage de proposer des solutions avec différentes options d'administration du serveur.

---

# Scaleway

Scaleway est une entreprise française proposant notamment des serveurs et des instances hébergées dans différentes régions, dont Paris.

Cette solution peut être intéressante pour un projet nécessitant un serveur en France.

Les offres étudiées proposent notamment :

- des processeurs virtuels
- de la mémoire RAM
- du stockage NVMe
- une connexion réseau adaptée à une application web

---

# IONOS

IONOS propose également des VPS pouvant être utilisés pour héberger une application web.

Les offres étudiées disposent notamment de :

- plusieurs vCore
- différentes quantités de RAM
- du stockage NVMe
- une connexion réseau pouvant atteindre 1 Gbit/s
- du trafic illimité selon l'offre

Les tarifs promotionnels doivent cependant être vérifiés avant de choisir définitivement cette solution.
