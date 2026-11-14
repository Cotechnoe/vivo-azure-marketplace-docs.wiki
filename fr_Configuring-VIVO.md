# Configuration de VIVO

> 🇬🇧 This page is also available in English: [[Configuring-VIVO]]

Dans le modèle ARM de référence, cloud-init écrit `/etc/vivo/install.conf` et le script de premier démarrage applique ses paramètres à `runtime.properties`. L'assistant et l'image actuellement publiés n'ont pas été vérifiés indépendamment par rapport à ce modèle.

Pour Marketplace, utilisez les champs proposés par l'assistant; ne remplacez pas un bloc **Données personnalisées** généré par le modèle par un second bloc. Pour un déploiement direct du modèle ARM de référence, fournissez ses paramètres au modèle; il génère son propre `customData`. D'autres modèles ARM ou images peuvent se comporter différemment. Consultez [[fr_Deploying-from-Marketplace]].

---

## Fichier de configuration principal

```
/etc/vivo/install.conf
```

Exemple de valeurs du modèle de référence; le contenu réel dépend de la version déployée :

```ini
VIVO_NAMESPACE=http://vivo.myuniversity.edu/individual/
VIVO_ADMIN_EMAIL=vivo_root@myuniversity.edu
VIVO_LANGUAGES=en_US
VIVO_LANGUAGE_FILTER=false
TOMCAT_HEAP_MIN=2g
TOMCAT_HEAP_MAX=6g
DATA_DISK_SIZE_GB=128
ADMIN_USERNAME=azureuser
```

---

## Emplacement de runtime.properties

Le fichier de configuration principal de VIVO se trouve dans le répertoire home de VIVO :

```
/data/vivo/home/config/runtime.properties
```

> Il s'agit du chemin `vivo_home_dir/config/runtime.properties` référencé dans la [documentation officielle VIVO](https://wiki.lyrasis.org/display/VIVODOC115x/Internationalization).

---

## Modifier le namespace VIVO

Le namespace est un identifiant permanent pour les entités RDF de votre institution.
**Il doit être défini correctement avant d'ajouter des données.**

Pour le mettre à jour :

```bash
sudo sed -i 's|^Vitro.defaultNamespace.*|Vitro.defaultNamespace = http://vivo.myuniversity.edu/individual/|' \
  /data/vivo/home/config/runtime.properties
sudo systemctl restart tomcat
```

---

## Mot de passe administrateur VIVO

Consultez [[fr_Post-Deployment-Verification#première-connexion-de-ladministrateur-vivo]] pour la procédure de première connexion, qui dépend de la version. Confirmez les instructions de votre image déployée et changez immédiatement tout mot de passe initial ou par défaut. Ne considérez pas la page d'administration SPARQL comme une procédure de réinitialisation du mot de passe.

---

## Certificat TLS (Let's Encrypt)

Le comportement de Let's Encrypt dépend de la version de l'image et du parcours de déploiement. Lorsque le provisionnement automatique est configuré pour l'image, le premier démarrage tente de demander un certificat pour le FQDN du déploiement; l'émission et le délai ne sont pas garantis. Consultez [[fr_Deploying-from-Marketplace]] pour connaître la méthode prise en charge afin de configurer le FQDN de votre déploiement.

**Prérequis :**
- Le FQDN doit résoudre vers l'adresse IP publique de la VM avant le défi ACME HTTP-01.
- Le port 80 doit être accessible depuis Internet (le modèle ARM ajoute cette règle NSG automatiquement).
- Si la demande échoue, le certificat de secours de l'image peut rester actif. Vérifiez le certificat servi pour le FQDN avant d'entrer des identifiants.

> Vérifiez le mécanisme de renouvellement et son état actif pour la version d'image utilisée. Consultez [[fr_HTTPS-TLS-Certificate]] pour les étapes de vérification et de récupération.

---

## Internationalisation (i18n)

VIVO supporte deux modes de langue, contrôlés par `VIVO_LANGUAGES` et `VIVO_LANGUAGE_FILTER` dans `/etc/vivo/install.conf`.

### Paramètres de configuration

| Variable | Défaut | Description |
|----------|--------|-------------|
| `VIVO_LANGUAGES` | `en_US` | Liste de codes de locale séparés par des virgules (ex. : `en_US,fr_CA`) |
| `VIVO_LANGUAGE_FILTER` | `false` | Filtrer les données RDF selon la langue active (`true` / `false`) |

### Mode 1 — Locale unique (une valeur dans `VIVO_LANGUAGES`)

L'interface est verrouillée sur la locale spécifiée — aucun sélecteur de langue n'est affiché.

```properties
# /data/vivo/home/config/runtime.properties (défini automatiquement au premier démarrage)
languages.forceLocale = en_US
RDFService.languageFilter = false
```

Utilisez ce mode lorsque votre instance sert un public unilingue.

### Mode 2 — Multi-locale (deux valeurs ou plus dans `VIVO_LANGUAGES`)

Un sélecteur de langue apparaît dans l'interface VIVO. La première locale de la liste est celle par défaut.

```properties
# /data/vivo/home/config/runtime.properties (défini automatiquement au premier démarrage)
languages.selectableLocales = en_US, fr_CA
RDFService.languageFilter = true
```

Utilisez ce mode lorsque vos données RDF contiennent des valeurs `rdfs:label` dans plusieurs langues et que vous souhaitez permettre aux utilisateurs de basculer entre elles.

### Filtre de langue RDF (`RDFService.languageFilter`)

Lorsqu'il est activé (`true`), VIVO filtre les triplets RDF pour n'afficher que les valeurs correspondant à la langue active de l'utilisateur. Si aucune correspondance exacte n'est trouvée, VIVO utilise la balise de langue la plus proche.

Définissez-le à `false` si vos données ne sont pas systématiquement étiquetées avec des littéraux de langue — les chaînes non étiquetées seront toujours affichées quelle que soit la locale.

> **Note :** Les codes de locale utilisent un **tiret bas** dans `runtime.properties` (`fr_CA`) mais un **tiret** dans les fichiers de données RDF (`@fr-CA`). Il s'agit du comportement standard de l'i18n Java.

### Locales supportées

Cette image Marketplace est livrée avec des packs de langue pour :

| Code de locale | Langue |
|----------------|--------|
| `en_US` | Anglais (États-Unis) |
| `en_CA` | Anglais (Canada) |
| `fr_CA` | Français (Canada) |
| `de_DE` | Allemand |
| `es` | Espagnol |
| `pt_BR` | Portugais (Brésil) |
| `ru_RU` | Russe |
| `sr_Latn_RS` | Serbe (latin, Serbie) |

> Source : [vivo-project/VIVO-languages](https://github.com/vivo-project/VIVO-languages) et [vivo-project/Vitro i18n](https://github.com/vivo-project/Vitro/tree/main/webapp/src/main/webapp/i18n).

Pour d'autres locales, consultez la page [Créer de nouveaux fichiers de langue](https://wiki.lyrasis.org/display/VIVODOC115x/Internationalization) dans la documentation officielle VIVO.

### Modifier les paramètres de langue après le déploiement

Modifiez directement `runtime.properties` sur la VM :

**Basculer vers une locale unique :**

```bash
sudo sed -i \
  -e 's|^languages\.selectableLocales|#languages.selectableLocales|' \
  -e 's|^#\?languages\.forceLocale.*|languages.forceLocale = en_US|' \
  -e 's|^RDFService\.languageFilter.*|RDFService.languageFilter = false|' \
  /data/vivo/home/config/runtime.properties
sudo systemctl restart tomcat
```

**Basculer vers le mode multi-locale :**

```bash
sudo sed -i \
  -e 's|^languages\.forceLocale|#languages.forceLocale|' \
  -e 's|^#\?languages\.selectableLocales.*|languages.selectableLocales = en_US, fr_CA|' \
  -e 's|^RDFService\.languageFilter.*|RDFService.languageFilter = true|' \
  /data/vivo/home/config/runtime.properties
sudo systemctl restart tomcat
```

**Vérifier les paramètres i18n actuels :**

```bash
grep -E "languageFilter|forceLocale|selectableLocales" \
  /data/vivo/home/config/runtime.properties
```

---

## Références

- [VIVO 1.15.x — Internationalisation](https://wiki.lyrasis.org/display/VIVODOC115x/Internationalization) (wiki LYRASIS)
- [Activer les langues d'interface dans VIVO en tant qu'administrateur](https://wiki.lyrasis.org/display/VIVODOC115x/Enabling+Interface+Languages+in+VIVO+as+an+Administrator)
- [Utiliser les fonctionnalités i18n de VIVO](https://wiki.lyrasis.org/display/VIVODOC115x/Using+VIVO%27s+Internationalization+%28i18n%29+Features)

---

*Page originale (English) : [[Configuring-VIVO]]*
