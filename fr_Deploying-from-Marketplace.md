# Déployer VIVO depuis Azure Marketplace

> 🇬🇧 This page is also available in English: [[Deploying-from-Marketplace]]

Cette page décrit les champs de déploiement du modèle de référence. L'assistant Marketplace réel et sa correspondance avec ce modèle n'ont **pas** été vérifiés indépendamment pour l'image actuellement publiée. Les champs, libellés et valeurs par défaut peuvent varier; confirmez-les dans l'assistant de l'offre et de la version sélectionnées avant le déploiement.

L'offre expose une image de VM Marketplace, tandis que [Microsoft documente `createUiDefinition.json` pour les interfaces portail des applications managées](https://learn.microsoft.com/fr-fr/azure/azure-resource-manager/managed-applications/create-uidefinition-overview). L'existence d'une définition d'interface de référence ne démontre pas que l'offre VM publiée l'utilise ou qu'elle utilise le modèle ARM associé. Considérez les tableaux de champs ci-dessous comme une référence, non comme une description confirmée de l'assistant réel.

> **Note — configuration VIVO :** Le modèle de référence génère son propre `customData`; ne le remplacez pas par un second fichier cloud-init via **Avancé → Données personnalisées**. Si l'assistant réel ne propose pas les champs nécessaires ou se comporte différemment, arrêtez et contactez l'éditeur plutôt que de supposer que ces instructions s'appliquent.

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

## Étape 3 — Configuration VIVO

Dans la définition de référence, la section **VIVO Configuration** transmet ces valeurs au modèle ARM. Pour ce modèle, cloud-init écrit `/etc/vivo/install.conf` et lance le script de premier démarrage. La correspondance avec l'offre publiée reste à vérifier.

| Champ | Recommandation |
|-------|----------------|
| **VIVO RDF Namespace** | Définissez l'URI RDF définitive, par exemple `https://vivo.monuniversite.edu/individual/`. Elle doit commencer par `http://` ou `https://` et se terminer par `/`. |
| **VIVO Administrator Email** | Utilisez une adresse institutionnelle contrôlée. |
| **VIVO Language(s)** | Sélectionnez les langues de l'interface, par exemple `en_CA` et `fr_CA`. |
| **Enable RDF Language Filter** | Laissez désactivé initialement, sauf si les données RDF sont correctement étiquetées par langue. |

> **Important :** l'espace de noms RDF ne peut pas être modifié après le chargement de données réelles. Définissez-le correctement avant le premier déploiement.

> Lorsque le filtre de langue RDF est activé, VIVO n'affiche que le contenu étiqueté avec l'une des langues sélectionnées et masque le contenu non étiqueté.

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

### Valeurs par défaut du modèle

Les valeurs suivantes ne s'appliquent que lorsqu'un déploiement ARM omet le paramètre correspondant. Les utilisateurs Marketplace doivent renseigner les champs VIVO dans l'assistant :

| Paramètre | Valeur par défaut |
|-----------|------------------|
| `VIVO_NAMESPACE` | `http://vivo.example.org/individual/` |
| `VIVO_ADMIN_EMAIL` | `vivo_root@example.org` |
| `VIVO_LANGUAGES` | `en_US` |
| `VIVO_LANGUAGE_FILTER` | `false` |
| `TOMCAT_HEAP_MIN` | Calculé selon la taille de VM sélectionnée |
| `TOMCAT_HEAP_MAX` | Calculé selon la taille de VM sélectionnée |

> Consultez [[fr_Configuring-VIVO]] pour les instructions de reconfiguration post-déploiement.

### Dimensionnement du tas Tomcat selon la taille de VM

Le modèle calcule `TOMCAT_HEAP_MIN` et `TOMCAT_HEAP_MAX` selon la RAM de la VM sélectionnée. La formule utilisée est :
- `TOMCAT_HEAP_MIN = RAM / 8`
- `TOMCAT_HEAP_MAX = RAM × 3/8`

| Taille de VM | RAM | `TOMCAT_HEAP_MIN` | `TOMCAT_HEAP_MAX` | Note |
|---|---|---|---|---|
| `Standard_D2s_v3` | 8 Go | `1g` | `3g` | ⚠️ En dessous du minimum Lyrasis — tests uniquement |
| `Standard_D4s_v3` / `D4as_v4` | 16 Go | `2g` | `6g` | ✅ Minimum Lyrasis recommandé |
| `Standard_D8s_v3` / `D8as_v4` | 32 Go | `4g` | `12g` | ✅ Recommandé pour la production |
| `Standard_D16s_v3` | 64 Go | `8g` | `24g` | ✅ Grandes collections |

> Les valeurs calculées sont écrites dans `/etc/vivo/install.conf` ; n'ajoutez pas de réglages de heap par Données personnalisées.

---

## Étape 4 — Vérifier + Créer

Vérifiez le groupe de ressources, la région, la taille de VM, le disque, la restriction SSH, l'espace de noms, le courriel administrateur et les langues, puis cliquez sur **Créer**. Azure provisionne la VM et VIVO se configure automatiquement au premier démarrage. Attendez 5 à 10 minutes avant de vous connecter.

Le déploiement crée une adresse IP publique avec un FQDN Azure. Utilisez le FQDN, et non l'adresse IP, pour accéder à VIVO, car le certificat TLS est émis pour ce nom.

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
git clone https://github.com/Cotechnoe/vivo-azure-marketplace-docs.git
cd vivo-azure-marketplace-docs
make diag IP=<ip-publique-vm>
```

> Consultez [[fr_Post-Deployment-Verification#diagnostic-automatisé|Diagnostic automatisé]] pour la liste complète des vérifications et les instructions de mise en place.

Le déploiement Marketplace assigne déjà un FQDN Azure. Si une VM a été déployée hors du modèle Marketplace (par exemple par un script de test), assignez un nom DNS avec :

```bash
make set-dns IP=<ip-publique-vm>
```

> Consultez [[fr_Post-Deployment-Verification#assigner-un-nom-dns|Assigner un nom DNS]] pour les détails.

Selon la version de l'image et les paramètres de déploiement, le premier démarrage peut tenter d'obtenir un certificat Let's Encrypt pour le FQDN Azure. L'émission et son délai ne sont pas garantis. Vérifiez le certificat servi avant d'entrer des identifiants. Utilisez la commande suivante pour reprendre une demande initiale échouée ou pour provisionner un certificat après l'assignation d'un nom DNS hors du modèle Marketplace :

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
