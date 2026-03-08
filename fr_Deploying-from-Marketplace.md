# Déployer VIVO depuis Azure Marketplace

> 🇬🇧 This page is also available in English: [[Deploying-from-Marketplace]]

Cette page décrit les étapes de configuration de l'assistant de déploiement Azure Marketplace.

---

## Prérequis

Vous devez disposer d'une clé publique SSH avant de commencer. Consultez [[SSH-Connection]] pour en générer une.

---

## Étape 1 — Paramètres de base

| Champ | Description | Exemple |
|-------|-------------|---------|
| **Nom d'utilisateur administrateur** | Identifiant SSH pour la VM | `azureuser` |
| **Clé publique SSH** | Collez votre clé publique OpenSSH | `ssh-ed25519 AAAA...` |

---

## Étape 2 — Configuration de la VM

| Champ | Description | Recommandé |
|-------|-------------|------------|
| **Taille de la VM** | Capacité de calcul | `Standard_D4s_v3` (production) |
| **Taille du disque de données** | Stockage pour les données VIVO (TDB1, Solr, journaux) | `128 Go` minimum / `512 Go` pour la production |
| **Adresse IP SSH autorisée** | Plage CIDR pour l'accès SSH | Votre IP, ex. `203.0.113.42/32` |

> Définir l'adresse IP SSH à `*` autorise l'accès depuis n'importe quelle IP — acceptable pour les tests uniquement.

---

## Étape 3 — Configuration VIVO

| Champ | Description | Exemple |
|-------|-------------|---------|
| **Espace de noms RDF** | URI de base pour toutes les entités VIVO. Doit se terminer par `/`. **Ne peut pas être modifié après le chargement des données.** | `http://vivo.monuniversite.edu/individual/` |
| **Courriel administrateur** | Identifiant pour le compte administrateur VIVO | `vivo_root@monuniversite.edu` |
| **Langue(s)** | Un ou plusieurs codes de langue. Le premier sélectionné est la langue par défaut. | `fr_CA` |
| **Activer le filtre de langue RDF** | Filtre le contenu RDF selon les balises de langue | `Non` (recommandé) |

### Langues supportées

| Code | Langue |
|------|--------|
| `en_US` | Anglais — États-Unis |
| `en_CA` | Anglais — Canada |
| `fr_CA` | Français — Canada |
| `de_DE` | Allemand |
| `es` | Espagnol |
| `pt_BR` | Portugais — Brésil |
| `ru_RU` | Russe |
| `sr_Latn_RS` | Serbe — Latin |

### Guide du filtre de langue

| Scénario | Filtre de langue |
|----------|-----------------|
| Déploiement unilingue | `Non` |
| Multilingue avec données RDF non balisées | `Non` |
| Multilingue avec données RDF systématiquement balisées | `Oui` |

> Consultez [[Configuring-VIVO#internationalization-i18n]] pour le comportement détaillé de l'internationalisation.

---

## Étape 4 — Vérifier + Créer

Vérifiez le résumé et cliquez sur **Créer**. Azure provisionne la VM et VIVO se configure automatiquement au premier démarrage. Attendez **5 à 10 minutes** avant de vous connecter.

Le modèle ARM calcule automatiquement :
- La taille du tas Tomcat (`TOMCAT_HEAP_MIN` / `TOMCAT_HEAP_MAX`) selon la taille de VM sélectionnée
- Le FQDN VIVO à partir du nom de projet + région (utilisé pour HTTPS / TLS)

---

## Après le déploiement

Connectez-vous via SSH et vérifiez :

```bash
sudo cat /etc/vivo/install.conf        # confirmer que la configuration a été appliquée
sudo cat /var/log/vivo-first-boot.log  # journal de provisionnement
curl -sk https://localhost/ | grep -i vivo
```

> Consultez [[Post-Deployment-Verification]] pour une liste de vérification complète.

---

## Références

- [[SSH-Connection]] — Générer et utiliser votre clé SSH
- [[Post-Deployment-Verification]] — Vérifications après le déploiement
- [[Configuring-VIVO]] — Espace de noms, i18n et modifications post-déploiement
- [[Troubleshooting]] — Problèmes courants et solutions
