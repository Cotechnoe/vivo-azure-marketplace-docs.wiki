# VIVO Knowledge Graph — Documentation Azure Marketplace

Bienvenue dans la documentation officielle de **VIVO Knowledge Graph** déployé via le Microsoft Azure Marketplace.

VIVO est une plateforme open source de mise en réseau de la recherche, utilisée par les universités et les institutions de recherche pour représenter, gérer et partager des données scientifiques sous forme de graphe de connaissances sémantique.

> 🇬🇧 This page is also available in English: [[Home]]

---

## Démarrage rapide

Vous souhaitez vérifier l'offre avant de planifier un déploiement complet ? Commencez par l'[[Évaluation rapide|fr_Quick-Start-Evaluation]]. Elle utilise un environnement temporaire, réservé aux tests, et inclut l'étape de suppression.

Pour un deploiement complet, VIVO est disponible directement depuis le [Microsoft Azure Marketplace](https://azuremarketplace.microsoft.com). Suivez ces etapes :

| Étape | Description | Page |
|-------|-------------|------|
| 1 | Déployer VIVO et remplir les paramètres de configuration | [Déployer VIVO depuis Azure Marketplace](fr_Deploying-from-Marketplace) |
| 2 | Se connecter à la VM via SSH | [Connexion SSH](fr_SSH-Connection) |
| 3 | Vérifier que les services sont en cours d'exécution | [Vérification post-déploiement](fr_Post-Deployment-Verification) |
| 3 | Confirmer que le certificat HTTPS est actif | [Certificat HTTPS / TLS](fr_HTTPS-TLS-Certificate) |
| 4 | Configurer les paramètres VIVO | [Configuration de VIVO](fr_Configuring-VIVO) |
| 5 | Charger des données d'exemple pour explorer les fonctionnalités | [Chargement des données d'exemple](fr_Loading-Sample-Data) |
| 6 | Explorer l'interface VIVO | [Explorer VIVO](fr_Exploring-VIVO) |
| 7 | Résoudre les problèmes courants | [Dépannage](fr_Troubleshooting) |

---

## Vue d'ensemble de l'architecture

```
Internet (HTTPS 443 / HTTP 80)
        │
     nginx  ──  proxy inverse + TLS (Let's Encrypt peut être tenté; certificat de secours possible)
        │
     Tomcat 9  (port 8080 — interne uniquement)
        │
     Application VIVO  (ROOT.war)
        │
     Apache Solr  (port 8983 — interne uniquement)
        │
     /data  ──  Disque de données géré Azure  (triplestore TDB1, index Solr, journaux)
```

> **Sécurité :** Les ports **8080** (Tomcat) et **8983** (Solr) sont bloqués au niveau du NSG.
> Seuls les ports **80** (HTTP → redirection HTTPS) et **443** (HTTPS) sont accessibles publiquement.

---

## Paramètres de déploiement

Ces noms de paramètres proviennent du modèle de déploiement de référence; ils ne constituent pas une liste vérifiée des champs de l'assistant Marketplace actuel. Consultez [[fr_Deploying-from-Marketplace]] pour les limites de vérification et [[fr_Post-Deployment-Verification#première-connexion-de-ladministrateur-vivo]] pour la première connexion.

| Paramètre | Description | Exemple |
|-----------|-------------|---------|
| `adminUsername` | Nom d'utilisateur administrateur SSH de la VM | `azureuser` |
| `adminPublicKey` | Clé publique SSH (format OpenSSH) | `ssh-ed25519 AAAA...` |
| `vmSize` | Taille de la VM Azure | `Standard_D2s_v3` |
| `dataDiskSizeGB` | Taille du disque de données pour le stockage VIVO | `64` |
| `sshSourceIP` | CIDR autorisé pour l'accès SSH | `203.0.113.0/32` ou `*` |
| `vivoNamespace` | URI de base RDF pour les entités VIVO | `http://vivo.monuniversite.ca/individual/` |
| `vivoAdminEmail` | Courriel de connexion de l'administrateur VIVO | `vivo_root@monuniversite.ca` |
| `vivoLanguages` | Langue(s) supportée(s) | `en_US` ou `en_US,fr_CA` |
| `vivoLanguageFilter` | Activer le filtre de langue RDF | `false` |

---

## Pages du wiki

- [[Évaluation rapide|fr_Quick-Start-Evaluation]] — Déployer un environnement de test temporaire et vérifier que VIVO s'ouvre
- [[Connexion SSH|fr_SSH-Connection]] — Comment se connecter à la VM avec une clé PEM
- [[Vérification post-déploiement|fr_Post-Deployment-Verification]] — Valider que tous les services fonctionnent correctement
- [[Certificat HTTPS / TLS|fr_HTTPS-TLS-Certificate]] — Provisionnement du certificat TLS, Let's Encrypt, renouvellement et certificats personnalisés
- [[Configuration de VIVO|fr_Configuring-VIVO]] — Mettre à jour l'espace de noms, le courriel admin, les langues et autres paramètres
- [[Chargement des données d'exemple|fr_Loading-Sample-Data]] — Charger le jeu de données d'exemple VIVO (avec et sans i18n)
- [[Explorer VIVO|fr_Exploring-VIVO]] — Naviguer dans l'interface, rechercher, parcourir les profils et utiliser l'administration du site
- [[Dépannage|fr_Troubleshooting]] — Erreurs courantes et leurs solutions
- [[Support|fr_Support]] — Canaux de support de l'éditeur et de la communauté, coordonnées

---

## Langues disponibles

Les pages suivantes sont également disponibles en anglais / The following pages are also available in English:

| Page (français) | English |
|-----------------|---------|
| [Accueil](fr_Home) | [Home](Home) |
| [Évaluation rapide](fr_Quick-Start-Evaluation) | [Quick Start Evaluation](Quick-Start-Evaluation) |
| [Déployer VIVO depuis Azure Marketplace](fr_Deploying-from-Marketplace) | [Deploying from Marketplace](Deploying-from-Marketplace) |
| [Connexion SSH](fr_SSH-Connection) | [SSH Connection](SSH-Connection) |
| [Vérification post-déploiement](fr_Post-Deployment-Verification) | [Post-Deployment Verification](Post-Deployment-Verification) |
| [Certificat HTTPS / TLS](fr_HTTPS-TLS-Certificate) | [HTTPS / TLS Certificate](HTTPS-TLS-Certificate) |
| [Configuration de VIVO](fr_Configuring-VIVO) | [Configuring VIVO](Configuring-VIVO) |
| [Chargement des données d'exemple](fr_Loading-Sample-Data) | [Loading Sample Data](Loading-Sample-Data) |
| [Explorer VIVO](fr_Exploring-VIVO) | [Exploring VIVO](Exploring-VIVO) |
| [Dépannage](fr_Troubleshooting) | [Troubleshooting](Troubleshooting) |
| [Support](fr_Support) | [Support](Support) |

---

## Ressources

- [VIVO Project](https://vivoweb.org/)
- [Documentation VIVO](https://wiki.lyrasis.org/display/VIVODOC)
- [Azure Marketplace](https://azuremarketplace.microsoft.com)
- [Support](https://github.com/Cotechnoe/vivo-azure-marketplace-docs/wiki/fr_Support) — Contacter l'éditeur ou la communauté VIVO
