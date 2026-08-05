# 📐 Dimensionnement Core Network 4G/5G

## 📋 Description
Dimensionnement complet d'un Core Network 4G/5G 
pour un opérateur de 2 millions d'abonnés en 
Côte d'Ivoire.

## 📊 Hypothèses de dimensionnement

| Paramètre | Valeur |
| **Nombre abonnés** | 2 000 000 |
| **Taux d'activité** | 15% |
| **Abonnés simultanés** | 300 000 |
| **Trafic data moyen** | 2 Go/mois/abonné |
| **Trafic voix moyen** | 120 min/mois/abonné |

## 🏗️ Dimensionnement MME
Abonnés simultanés : 300 000
Capacité MME unitaire : 100 000 abonnés
Nombre MME nécessaires : 3 MME

1 MME redondance = 4 MME total

## 🏗️ Dimensionnement HSS
Total abonnés : 2 000 000
Capacité HSS unitaire : 1 000 000 abonnés
Nombre HSS nécessaires : 2 HSS

1 HSS redondance = 3 HSS total

## 🏗️ Dimensionnement SGW
Sessions simultanées : 300 000
Débit total : 300 000 x 2 Mbps = 600 Gbps
Capacité SGW unitaire : 200 Gbps
Nombre SGW nécessaires : 3 SGW

1 SGW redondance = 4 SGW total

## 🏗️ Dimensionnement PGW
Débit internet total : 600 Gbps
Capacité PGW unitaire : 300 Gbps
Nombre PGW nécessaires : 2 PGW

1 PGW redondance = 3 PGW total
## 📈 Récapitulatif

| Composant | Quantité | Redondance |
|---|---|---|
| **MME** | 3 | 1 spare |
| **HSS** | 2 | 1 spare |
| **SGW** | 3 | 1 spare |
| **PGW** | 2 | 1 spare |
| **PCRF** | 2 | 1 spare |

## 🛠️ Technologies utilisées
- **Excel** : Calculs dimensionnement
- **Draw.io** : Schémas architecture
- **Open5GS** : Validation simulation

## 🎯 Compétences démontrées
- Dimensionnement Core Network 4G/5G
- Calcul capacité équipements
- Planification redondance réseau
- Justification technique choix architecture
