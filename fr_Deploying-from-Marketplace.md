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

Lorsque vous déployez VIVO depuis le [Microsoft Azure Marketplace](https://azuremarketplace.microsoft.com), le portail présente un assistant personnalisé avec des étapes dédiées. Tous les paramètres spécifiques à VIVO sont regroupés dans une étape **Configuration VIVO** — vous n'avez **pas** besoin de toucher à l'onglet « Avancé ».

### Étape 1 — Paramètres de base

| Champ | Description | Exemple |
|-------|-------------|---------|
| **Nom d'utilisateur administrateur** | Identifiant SSH pour la VM | `azureuser` |
| **Clé publique SSH** | Collez votre clé publique OpenSSH | `ssh-ed25519 AAAA...` |
| **Région** | Région Azure pour le déploiement | `Canada East` |

> Pour générer ou récupérer votre clé publique SSH, consultez [[SSH-Connection]].

---

### Étape 2 — Configuration de la VM

| Champ | Description | Recommandé |
|-------|-------------|------------|
| **Taille de la VM** | Capacité de calcul | `Standard_D4s_v3` pour la production |
| **Taille du disque de données (Go)** | Stockage pour TDB1, Solr et les journaux | `128 Go` (minimum LYRASIS pour la production) |
| **Adresse IP SSH autorisée** | Plage CIDR pour l'accès SSH | Votre IP (ex. `203.0.113.42/32`) |

> Définir l'adresse IP SSH à `*` autorise l'accès depuis n'importe quelle IP — acceptable pour les tests, mais **déconseillé en production**.

---

### Étape 3 — Configuration VIVO

Il s'agit de l'étape clé. Tous les champs renseignés ici sont écrits dans `/etc/vivo/install.conf` et appliqués automatiquement au premier démarrage.

| Champ | Description | Exemple |
|-------|-------------|---------|
| **Espace de noms RDF** | URI de base pour toutes les entités VIVO. Doit se terminer par `/`. Ne peut pas être modifié après le chargement des données. | `http://vivo.monuniversite.edu/individual/` |
| **Courriel administrateur** | Identifiant pour le compte administrateur VIVO | `vivo_root@monuniversite.edu` |
| **Langue(s)** | Un ou plusieurs codes de langue d'interface. Le premier sélectionné devient la langue par défaut. Codes supportés : `en_US`, `en_CA`, `fr_CA`, `de_DE`, `es`, `pt_BR`, `ru_RU`, `sr_Latn_RS`. **Ajoutez une espace après chaque virgule** pour plusieurs langues. | `fr_CA` ou `fr_CA, en_US` |
| **Activer le filtre de langue RDF** | Filtre le contenu RDF selon les balises de langue | `Non` (recommandé sauf pour les données RDF multilingues) |

#### Choisir le bon mode de langue

| Scénario | Sélection des langues | Filtre de langue |
|----------|-----------------------|------------------|
| Institution unilingue | Un seul code (ex. `fr_CA`) | `Non` |
| Institution bilingue avec données RDF balisées | Deux codes (ex. `fr_CA, en_US`) | `Oui` |
| Institution multilingue, données RDF non balisées | Plusieurs codes | `Non` |

> Consultez [[Configuring-VIVO#internationalization-i18n]] pour le comportement détaillé de l'internationalisation.

---

### Étape 4 — Vérifier + Créer

Vérifiez le résumé et cliquez sur **Créer**. Azure va :

1. Provisionner la VM avec la taille et le disque sélectionnés.
2. Injecter la configuration VIVO en tant que données personnalisées `cloud-init`.
3. Exécuter `/usr/local/bin/vivo-first-boot.sh` au premier démarrage.
4. Configurer automatiquement nginx, Tomcat, Solr et VIVO.

Attendez **5 à 10 minutes** après la création avant de vous connecter — le script de premier démarrage doit se terminer.

---

## Chemin 2 — Portail Azure en mode aperçu

Lorsque vous accédez à l'offre via le lien **aperçu** dans le portail Azure, l'assistant personnalisé n'est pas affiché. Le portail présente les onglets standard de création de VM : **Paramètres de base**, **Disques**, **Mise en réseau**, **Gestion**, **Surveillance**, **Avancé**, **Balises**.

Dans ce mode, vous devez fournir la configuration VIVO manuellement via le champ **Données personnalisées** de l'onglet **Avancé**.

### Fonctionnement des données personnalisées (selon la documentation Microsoft)

Selon la [documentation Microsoft sur les données personnalisées et cloud-init](https://learn.microsoft.com/fr-fr/azure/virtual-machines/custom-data) :

> *Les données personnalisées sont mises à la disposition de la VM lors du premier démarrage ou de la configuration, appelée provisionnement.*

Sur les VM Linux utilisant cloud-init (ce qui est le cas de cette image VIVO), les données personnalisées sont transmises à la VM via `ovf-env.xml` et traitées par cloud-init au premier démarrage.

> **Encodage Base64 :** Lorsque vous saisissez les données personnalisées via l'interface du portail Azure, le portail encode automatiquement le contenu en base64. Collez le bloc YAML ci-dessous en **texte brut** — n'effectuez pas l'encodage manuellement.

### Que coller dans le champ « Données personnalisées »

Naviguez vers l'onglet **Avancé** → champ **Données personnalisées**. Copiez le bloc ci-dessous, remplacez les valeurs indicatives, et collez en texte brut.

```yaml
#cloud-config
write_files:
  - path: /etc/vivo/install.conf
    permissions: '0600'
    owner: root:root
    content: |
      VIVO_NAMESPACE=http://vivo.monuniversite.edu/individual/
      VIVO_ADMIN_EMAIL=vivo_root@monuniversite.edu
      ADMIN_USERNAME=azureuser
      DATA_DISK_SIZE_GB=128
      VIVO_LANGUAGES=fr_CA
      VIVO_LANGUAGE_FILTER=false
runcmd:
  - /usr/local/bin/vivo-first-boot.sh
```

> **Valeurs calculées automatiquement :** `TOMCAT_HEAP_MIN`, `TOMCAT_HEAP_MAX` (déduits de la taille de VM sélectionnée) et `VIVO_FQDN` (déduit du nom de VM + région) sont injectés automatiquement par le modèle ARM en chemin 1. En chemin 2, `vivo-first-boot.sh` utilise `1g` / `3g` par défaut si ces variables sont absentes. `VIVO_FQDN` est optionnel — à définir pour activer TLS automatique via Let's Encrypt.

> **Limite de taille :** Les données personnalisées ne peuvent pas dépasser **64 Ko** (selon la documentation Microsoft). Le bloc ci-dessus est bien en deçà de cette limite.

#### Adapter les valeurs

| Variable | Comment la définir |
|----------|--------------------|
| `VIVO_NAMESPACE` | URI de base RDF de votre institution — doit se terminer par `/` |
| `VIVO_ADMIN_EMAIL` | Courriel utilisé pour se connecter à l'interface d'administration VIVO |
| `ADMIN_USERNAME` | Doit correspondre au nom d'utilisateur défini dans l'onglet **Paramètres de base** |
| `DATA_DISK_SIZE_GB` | Doit correspondre à la taille du disque de données sélectionnée dans l'onglet **Disques** |
| `VIVO_LANGUAGES` | Liste de codes de langue séparés par des virgules (voir tableau ci-dessous). Le premier code = langue d'affichage par défaut. **Ajoutez une espace après chaque virgule** (ex. `fr_CA, en_US`). |
| `VIVO_LANGUAGE_FILTER` | `true` ou `false` |

#### Codes de langue supportés

| Code | Langue |
|------|--------|
| `en_US` | Anglais (États-Unis) |
| `en_CA` | Anglais (Canada) |
| `fr_CA` | Français (Canada) |
| `de_DE` | Allemand |
| `es` | Espagnol |
| `pt_BR` | Portugais (Brésil) |
| `ru_RU` | Russe |
| `sr_Latn_RS` | Serbe (latin, Serbie) |

> Source : [vivo-project/VIVO-languages](https://github.com/vivo-project/VIVO-languages) et [vivo-project/Vitro](https://github.com/vivo-project/Vitro/tree/main/webapp/src/main/webapp/i18n).

> **Important :** Pour plusieurs langues, ajoutez toujours une espace après chaque virgule : `fr_CA, en_US` — et non `fr_CA,en_US`. Cela est requis par l'analyseur `runtime.properties` de VIVO.

### Erreurs fréquentes en mode aperçu

#### Erreur 1 — Saisir les paramètres VIVO dans l'onglet Balises

L'assistant de création de VM du portail Azure possède un onglet **Balises**. Il accepte des paires clé-valeur et ressemble à un formulaire de configuration, ce qui peut prêter à confusion.

**Les balises Azure n'ont rien à voir avec la configuration de la VM.** Il s'agit de métadonnées de facturation et d'organisation — visibles dans les rapports de coûts et les groupes de ressources de votre abonnement Azure, mais jamais transmises à la VM au démarrage. Le script de provisionnement VIVO (`vivo-first-boot.sh`) ne lit jamais les balises Azure.

- ✅ Utilisez l'onglet **Avancé** → champ **Données personnalisées** pour configurer VIVO.
- ❌ L'onglet **Balises** est destiné aux étiquettes de facturation telles que `environment: production` ou `team: research`.

#### Erreur 2 — Encoder manuellement le bloc cloud-init en base64

La documentation du portail Azure mentionne que les données personnalisées doivent être encodées en base64. Cela est vrai pour les appels directs à l'API (ex. modèles ARM, Azure CLI), mais **l'interface du portail encode le contenu automatiquement**.

Si vous encodez le bloc YAML manuellement avant de le coller dans le champ Données personnalisées, le portail l'encodera une deuxième fois → la VM reçoit des données doublement encodées → cloud-init ne peut pas les analyser → le provisionnement de VIVO échoue silencieusement.

- ✅ Collez le bloc YAML en **texte brut** directement dans le champ Données personnalisées.
- ❌ N'utilisez pas `base64` ou tout autre encodeur sur le contenu avant de le coller.

#### Erreur 3 — Coller un contenu trop volumineux

Azure impose une limite stricte de **64 Ko** sur les données personnalisées. Le bloc cloud-init présenté sur cette page fait bien moins de 1 Ko — cette limite n'est pertinente que si vous étendez considérablement le bloc (ex. en intégrant des certificats volumineux ou des scripts en ligne).

Si les données personnalisées dépassent 64 Ko, Azure les tronque ou les rejette silencieusement, et le provisionnement échoue sans message d'erreur clair.

---

## Vérifier la configuration après le déploiement

Une fois la VM démarrée, connectez-vous via SSH et vérifiez que la configuration a bien été appliquée :

```bash
# Vérifier que install.conf a été écrit
sudo cat /etc/vivo/install.conf

# Consulter le journal du premier démarrage (résumé cloud-init)
sudo journalctl -u cloud-final --no-pager | tail -30

# Consulter le journal détaillé de provisionnement au premier démarrage
sudo cat /var/log/vivo-first-boot.log

# Confirmer que VIVO est accessible
curl -sk https://localhost/ | grep -i vivo
```

> Consultez [[Post-Deployment-Verification]] pour une liste de vérification complète.

---

## Références

- [Microsoft — Données personnalisées et cloud-init sur les VM Azure](https://learn.microsoft.com/fr-fr/azure/virtual-machines/custom-data)
- [Microsoft — Prise en charge de cloud-init pour les VM dans Azure](https://learn.microsoft.com/fr-fr/azure/virtual-machines/linux/using-cloud-init)
- [[Configuring-VIVO]] — Internationalisation, espace de noms et modifications post-déploiement
- [[Post-Deployment-Verification]] — Vérifications de santé après le déploiement
- [[Troubleshooting]] — Problèmes courants et solutions
