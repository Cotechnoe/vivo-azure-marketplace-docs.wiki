# Déployer VIVO depuis Azure Marketplace

> 🇬🇧 This page is also available in English: [[Deploying-from-Marketplace]]

Cette page décrit les étapes de l'assistant de déploiement Azure Marketplace.

> **Note — configuration VIVO :** L'assistant standard Azure Marketplace VM n'expose pas les paramètres ARM personnalisés. Les champs de configuration VIVO ne sont **pas présentés** dans les étapes de l'assistant. Utilisez l'approche **Avancé → Données personnalisées** décrite à l'Étape 3 ci-dessous, ou reconfigurez VIVO après le déploiement via SSH (voir [[fr_Configuring-VIVO]]).

---

## Prérequis

Vous devez disposer d'une clé publique SSH avant de commencer. Consultez [[fr_SSH-Connection]] pour en générer une.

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

> ⚠️ **Recommandation minimale Lyrasis :** `Standard_D4s_v3` (16 Go de RAM, 4 vCPU) est le minimum recommandé pour la production. `Standard_D2s_v3` (8 Go de RAM) convient uniquement au développement et aux tests. Consultez le [guide d'installation VIVO de Lyrasis](https://wiki.lyrasis.org/display/VIVODOC115x/Installing+VIVO) et le tableau de dimensionnement du tas à l'Étape 3.

---

## Ports réseau

Le NSG (Network Security Group) Azure est automatiquement configuré lors du déploiement avec les règles entrantes suivantes :

| Port | Protocole | Service | Règle NSG | Notes |
|------|-----------|---------|-----------|-------|
| 443 | TCP | Interface web VIVO (nginx) | **Autoriser** | Accès public |
| 80 | TCP | Redirection HTTP → HTTPS (nginx) | **Autoriser** | Redirigé automatiquement vers 443 |
| 22 | TCP | Administration SSH | **Autoriser** | Restreint à l'IP source définie à l'Étape 2 |
| 8983 | TCP | Interface admin Solr | **Refuser** | Bloqué au niveau NSG — interne uniquement |
| 8080 | TCP | Tomcat (interne) | **Refuser** | Bloqué au niveau NSG — reverse proxy nginx uniquement |

> ⚠️ Les ports 8080 (Tomcat) et 8983 (Solr) sont **explicitement bloqués** au niveau NSG *et* par le pare-feu de la VM (UFW). N'ajoutez pas de règles NSG pour ouvrir ces ports — ils ne sont pas conçus pour un accès externe direct.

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
      TOMCAT_HEAP_MIN=2g
      TOMCAT_HEAP_MAX=6g
```

> **Important :** `VIVO_NAMESPACE` **ne peut pas être modifié après le chargement des données**. Définissez-le correctement avant le premier démarrage.

### Exemple : plusieurs langues

Pour servir VIVO en plusieurs langues, listez les codes séparés par des virgules dans `VIVO_LANGUAGES` et activez `VIVO_LANGUAGE_FILTER=true` :

```yaml
#cloud-config
write_files:
  - path: /etc/vivo/install.conf
    content: |
      VIVO_NAMESPACE=http://vivo.monuniversite.edu/individual/
      VIVO_ADMIN_EMAIL=admin@monuniversite.edu
      VIVO_LANGUAGES=en_US,fr_CA,de_DE
      VIVO_LANGUAGE_FILTER=true
      TOMCAT_HEAP_MIN=2g
      TOMCAT_HEAP_MAX=6g
```

> Lorsque `VIVO_LANGUAGE_FILTER=true`, VIVO n'affiche que le contenu étiqueté avec l'un des codes de langue listés et masque le contenu non étiqueté. Mettez à `false` pour afficher tout le contenu indépendamment des étiquettes de langue.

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
| `TOMCAT_HEAP_MIN` | `2g` (calibré pour `Standard_D4s_v3`) |
| `TOMCAT_HEAP_MAX` | `6g` (calibré pour `Standard_D4s_v3`) |

> Consultez [[fr_Configuring-VIVO]] pour les instructions de reconfiguration post-déploiement.

### Dimensionnement du tas Tomcat selon la taille de VM

`TOMCAT_HEAP_MIN` et `TOMCAT_HEAP_MAX` doivent être dimensionnés selon la RAM de la VM. La formule utilisée est :
- `TOMCAT_HEAP_MIN = RAM / 8`
- `TOMCAT_HEAP_MAX = RAM × 3/8`

| Taille de VM | RAM | `TOMCAT_HEAP_MIN` | `TOMCAT_HEAP_MAX` | Note |
|---|---|---|---|---|
| `Standard_D2s_v3` | 8 Go | `1g` | `3g` | ⚠️ En dessous du minimum Lyrasis — tests uniquement |
| `Standard_D4s_v3` / `D4as_v4` | 16 Go | `2g` | `6g` | ✅ Minimum Lyrasis recommandé |
| `Standard_D8s_v3` / `D8as_v4` | 32 Go | `4g` | `12g` | ✅ Recommandé pour la production |
| `Standard_D16s_v3` | 64 Go | `8g` | `24g` | ✅ Grandes collections |

> Les valeurs par défaut (`2g`/`6g`) sont calibrées pour `Standard_D4s_v3`. Si vous sélectionnez une VM plus grande, spécifiez les valeurs appropriées dans le bloc Données personnalisées ci-dessus.

---

## Étape 4 — Vérifier + Créer

Vérifiez le résumé et cliquez sur **Créer**. Azure provisionne la VM et VIVO se configure automatiquement au premier démarrage. Attendez **5 à 10 minutes** avant de vous connecter.

> ⚠️ **Note :** Dans un déploiement via l'assistant Marketplace, `TOMCAT_HEAP_MIN` et `TOMCAT_HEAP_MAX` ne sont **pas** calculés automatiquement. Spécifiez-les dans le bloc Données personnalisées (Étape 3) selon la taille de votre VM — consultez le tableau de dimensionnement du tas à l'Étape 3. Si omis, les valeurs par défaut calibrées pour `Standard_D4s_v3` (`2g`/`6g`) sont utilisées.

---

## Après le déploiement

Connectez-vous via SSH et vérifiez :

```bash
sudo cat /etc/vivo/install.conf        # confirmer que la configuration a été appliquée
sudo cat /var/log/vivo-first-boot.log  # journal de provisionnement
curl -sk https://localhost/ | grep -i vivo
```

Ou lancez le **diagnostic automatisé** depuis votre poste de travail pour tout vérifier en une seule commande (services, pare-feu, TLS, Solr, SPARQL, journaux) :

```bash
git clone git@github.com:Cotechnoe/vivo-azure-marketplace-docs.git
cd vivo-azure-marketplace-docs
make diag IP=<ip-publique-vm>
```

> Consultez [[fr_Post-Deployment-Verification#diagnostic-automatisé|Diagnostic automatisé]] pour la liste complète des vérifications et les instructions de mise en place.

Si la VM n'a pas été déployée via Marketplace (ex. assistant du Portail ou script de test), assignez un nom DNS avec :

```bash
make set-dns IP=<ip-publique-vm>
```

> Consultez [[fr_Post-Deployment-Verification#assigner-un-nom-dns|Assigner un nom DNS]] pour les détails.

Une fois le nom DNS assigné, obtenez un certificat de confiance Let's Encrypt en une seule commande depuis votre poste de travail :

```bash
make certbot IP=<ip-publique-vm> FQDN=<fqdn-ci-dessus> EMAIL=<votre@courriel.com> SSH_KEY=~/.ssh/votre-clé.pem
```

> Consultez [[fr_HTTPS-TLS-Certificate]] pour plus de détails sur la gestion et le renouvellement du certificat.

---

## Références

- [[fr_SSH-Connection]] — Générer et utiliser votre clé SSH
- [[fr_Post-Deployment-Verification]] — Vérifications après le déploiement
- [[fr_Configuring-VIVO]] — Espace de noms, i18n et modifications post-déploiement
- [[fr_Troubleshooting]] — Problèmes courants et solutions
