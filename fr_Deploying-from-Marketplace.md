# Déployer VIVO depuis Azure Marketplace

> 🇬🇧 This page is also available in English: [[Deploying-from-Marketplace]]

Cette page décrit les étapes de l'assistant de déploiement Azure Marketplace.

> **Note — configuration VIVO :** L'assistant standard Azure Marketplace VM n'expose pas les paramètres ARM personnalisés. Les champs de configuration VIVO ne sont **pas présentés** dans les étapes de l'assistant. Utilisez l'approche **Avancé → Données personnalisées** décrite à l'Étape 3 ci-dessous, ou reconfigurez VIVO après le déploiement via SSH (voir [[fr_Configuring-VIVO]]).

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

## Étape 3 — Avancé : Préconfigurer VIVO (optionnel)

L'assistant standard Azure Marketplace VM n'expose **pas** les champs de configuration VIVO. Pour préconfigurer VIVO avant le premier démarrage, ouvrez l'onglet **Avancé** dans l'assistant et collez un bloc `cloud-config` dans le champ **Données personnalisées**. Cela injecte `/etc/vivo/install.conf` via `cloud-init` avant le premier démarrage — le même mécanisme utilisé par les déploiements ARM directs.

### Bloc de données personnalisées à coller

Remplacez les valeurs par les paramètres de votre institution :

```yaml
#cloud-config
write_files:
  - path: /etc/vivo/install.conf
    content: |
      VIVO_NAMESPACE=http://vivo.monuniversite.edu/individual/
      VIVO_ADMIN_EMAIL=admin@monuniversite.edu
      VIVO_LANGUAGES=fr_CA
      VIVO_LANGUAGE_FILTER=false
```

> **Important :** `VIVO_NAMESPACE` **ne peut pas être modifié après le chargement des données**. Définissez-le correctement avant le premier démarrage.

### Codes de langue supportés

| Code | Langue |
|------|-------|
| `en_US` | Anglais — États-Unis |
| `en_CA` | Anglais — Canada |
| `fr_CA` | Français — Canada |
| `de_DE` | Allemand |
| `es` | Espagnol |
| `pt_BR` | Portugais — Brésil |
| `ru_RU` | Russe |
| `sr_Latn_RS` | Serbe — Latin |

### Valeurs par défaut (si Données personnalisées est omis)

Si vous ignorez cette étape, VIVO démarre avec des valeurs fonctionnelles par défaut. Vous pouvez reconfigurer après le déploiement via SSH :

| Paramètre | Valeur par défaut |
|-----------|------------------|
| `VIVO_NAMESPACE` | `http://vivo.example.org/individual/` |
| `VIVO_ADMIN_EMAIL` | `vivo_root@example.org` |
| `VIVO_LANGUAGES` | `en_US` |
| `VIVO_LANGUAGE_FILTER` | `false` |

> Consultez [[fr_Configuring-VIVO]] pour les instructions de reconfiguration post-déploiement.

---

## Étape 4 — Vérifier + Créer

Vérifiez le résumé et cliquez sur **Créer**. Azure provisionne la VM et VIVO se configure automatiquement au premier démarrage. Attendez **5 à 10 minutes** avant de vous connecter.

Le modèle ARM calcule automatiquement :
- La taille du tas Tomcat (`TOMCAT_HEAP_MIN` / `TOMCAT_HEAP_MAX`) selon la taille de VM sélectionnée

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
