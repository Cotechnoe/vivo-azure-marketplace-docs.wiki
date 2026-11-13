# Chargement des données d'exemple

> 🇬🇧 This page is also available in English: [[Loading-Sample-Data]]

Les [données d'exemple VIVO](https://github.com/vivo-project/sample-data) fournissent une université fictive (personnes, départements, publications, bourses, adhésions) pour explorer les fonctionnalités de VIVO sur une instance fraîchement déployée.

Deux scénarios de chargement sont couverts ci-dessous :

- **Sans i18n** — langue unique (anglais), un seul fichier à charger
- **Avec i18n** — multilingue (anglais + français canadien), trois fichiers à charger en séquence

> Chargez les données d'exemple uniquement sur une **instance vierge ou dédiée**. Ne les mélangez pas avec des données institutionnelles réelles.

---

## Prérequis

- VIVO est en cours d'exécution et accessible à `https://<public-ip>/`
- Vous êtes connecté en tant qu'**administrateur du site** (le courriel et le mot de passe définis au déploiement)
- Naviguez vers : **Site Admin → Add/Remove RDF Data**

---

## Scénario 1 — Sans i18n (anglais uniquement)

Chargez un seul fichier N3. Les étiquettes sont incorporées en anglais sans marqueurs de langue.

### Étape 1 — Charger les données d'exemple

Dans **Add/Remove RDF Data** :

| Champ | Valeur |
|-------|--------|
| URL | `https://raw.githubusercontent.com/vivo-project/sample-data/master/sample-data.n3` |
| Action | **Add instance data** |
| File type | **N3** |

Cliquez sur **Submit**.

### Étape 2 — Vérifier

Naviguez vers la page d'accueil VIVO. Vous devriez voir les domaines de recherche, les personnes et les organisations renseignés. Essayez de rechercher `Chemistry`, `Roberts` ou `Pringle`.

> **Carte des compétences :** Si la carte des compétences à `/vis/capabilitymap` n'affiche aucun nœud malgré la présence des données, consultez [[fr_Troubleshooting#carte-des-compétences-vide--jsonp-bloqué-par-le-type-mime]].

---

## Scénario 2 — Avec i18n (anglais + français canadien)

Le répertoire `i18n/` du dépôt de données d'exemple distribue les étiquettes par locale :

| Fichier | Contenu |
|---------|---------|
| [`sample-data.ttl`](https://raw.githubusercontent.com/vivo-project/sample-data/master/i18n/sample-data.ttl) | Données de base — structure et relations, **sans étiquettes de langue** |
| [`sample-data-en_US.ttl`](https://raw.githubusercontent.com/vivo-project/sample-data/master/i18n/sample-data-en_US.ttl) | Étiquettes en anglais (`en_US`) pour toutes les ressources |
| [`sample-data-fr_CA.ttl`](https://raw.githubusercontent.com/vivo-project/sample-data/master/i18n/sample-data-fr_CA.ttl) | Étiquettes en français canadien (`fr_CA`) pour toutes les ressources |

### Étape 1 — Activer le mode multi-locale

Connectez-vous en SSH à la VM et configurez `runtime.properties` pour le mode multi-locale :

```bash
sudo sed -i \
  -e 's|^languages\.forceLocale|#languages.forceLocale|' \
  -e 's|^#\?languages\.selectableLocales.*|languages.selectableLocales = en_US, fr_CA|' \
  -e 's|^RDFService\.languageFilter.*|RDFService.languageFilter = true|' \
  /data/vivo/home/config/runtime.properties
sudo systemctl restart tomcat
```

Attendez le redémarrage de Tomcat (~30 secondes), puis vérifiez :

```bash
grep -E "languageFilter|forceLocale|selectableLocales" /data/vivo/home/config/runtime.properties
```

### Étape 2 — Charger les données de base

Dans **Site Admin → Add/Remove RDF Data** :

| Champ | Valeur |
|-------|--------|
| URL | `https://raw.githubusercontent.com/vivo-project/sample-data/master/i18n/sample-data.ttl` |
| Action | **Add instance data** |
| File type | **Turtle** |

Cliquez sur **Submit**.

### Étape 3 — Charger les étiquettes en anglais

| Champ | Valeur |
|-------|--------|
| URL | `https://raw.githubusercontent.com/vivo-project/sample-data/master/i18n/sample-data-en_US.ttl` |
| Action | **Add instance data** |
| File type | **Turtle** |

Cliquez sur **Submit**.

### Étape 4 — Charger les étiquettes en français canadien

| Champ | Valeur |
|-------|--------|
| URL | `https://raw.githubusercontent.com/vivo-project/sample-data/master/i18n/sample-data-fr_CA.ttl` |
| Action | **Add instance data** |
| File type | **Turtle** |

Cliquez sur **Submit**.

### Étape 5 — Vérifier

Naviguez vers la page d'accueil VIVO. Un **sélecteur de langue** devrait apparaître dans l'en-tête. Basculez entre **English** et **Français** — les étiquettes des organisations, des personnes et des domaines de recherche devraient changer en conséquence.

> **Carte des compétences :** Si la carte des compétences à `/vis/capabilitymap` n'affiche aucun nœud malgré la présence des données, consultez [[fr_Troubleshooting#carte-des-compétences-vide--jsonp-bloqué-par-le-type-mime]].

---

## Vérification post-chargement

Après le chargement, quel que soit le scénario, confirmez que les données sont entièrement indexées et que la carte des compétences est fonctionnelle.

### Vérifier l'index Solr

Le nombre affiché ci-dessous est le nombre total de documents actuellement présents dans l'index Solr, et non le nombre de documents des données d'exemple. Il varie selon la version de VIVO, les données déjà présentes, la révision des données d'exemple et l'état de l'indexation. N'utilisez pas un nombre fixe pour prouver que les données d'exemple ont été chargées correctement.

```bash
curl -s "http://localhost:8983/solr/vivocore/select?q=*:*&rows=0" | python3 -c \
  "import sys, json; d=json.load(sys.stdin); print('Docs indexés :', d['response']['numFound'])"
```

Utilisez cette commande uniquement comme diagnostic. Au besoin, comparez le nombre avant et après le chargement sur la même instance de test dédiée, puis vérifiez dans VIVO la présence des personnes, organisations et domaines de recherche attendus. Une variation peut indiquer que l'indexation est en cours; le nombre seul ne permet pas de distinguer les données d'exemple des autres données de l'instance.

### Vérifier l'API de données de la carte des compétences

Confirmez que l'API retourne des résultats avant de tester l'interface navigateur :

```bash
# Lister tous les domaines de recherche indexés
curl -sk "https://<fqdn>/visualizationAjax?vis=capabilitymap&query=all&data=concepts" | head -c 500

# Récupérer les chercheurs liés à un concept spécifique
curl -sk "https://<fqdn>/visualizationAjax?vis=capabilitymap&query=Rhetoric&callback=ipretResults&noCacheIE=1" | head -c 500
```

Résultat attendu : une fonction de rappel JSONP contenant des données JSON (`ipretResults({...})`).

Si la réponse est du HTML (page d'erreur VIVO), les données sont manquantes. Si le navigateur bloque la requête, consultez [[fr_Troubleshooting#carte-des-compétences-vide--jsonp-bloqué-par-le-type-mime]].

### Vérifier l'en-tête Content-Type

Les navigateurs appliquent une vérification stricte du type MIME. Confirmez que nginx retourne le bon type :

```bash
curl -sk -I "https://<fqdn>/visualizationAjax?vis=capabilitymap&query=Rhetoric&callback=ipretResults&noCacheIE=1" \
  | grep -i content-type
```

Résultat attendu :
```
content-type: application/javascript; charset=UTF-8
```

Si la réponse retourne `text/html`, appliquez la correction nginx décrite dans [[fr_Troubleshooting#carte-des-compétences-vide--jsonp-bloqué-par-le-type-mime]].

---

## Note sur les espaces de nommage (namespace)

Les données d'exemple VIVO de [vivo-project/sample-data](https://github.com/vivo-project/sample-data) utilisent le namespace par défaut `http://vivo.mydomain.edu/individual/`. Lorsque votre instance VIVO est configurée avec un namespace personnalisé (ex. : `http://vivo.moninstitution.edu/individual/`), la carte des compétences et les fonctions de recherche fonctionneront correctement, mais la navigation directe vers les pages de profil individuel par URI risque de ne pas aboutir.

Ceci est attendu lorsque les données d'exemple Lyrasis sont utilisées telles quelles sur un déploiement personnalisé. Ces données permettent d'explorer les fonctionnalités de VIVO ; elles ne sont pas destinées à un usage en production.

---

## Revenir à un état de test vierge

Ce guide ne fournit pas de procédure sûre pour retirer uniquement les données d'exemple après leur chargement. Elles sont ajoutées à l'instance; la suppression des répertoires du triplestore VIVO ou de l'index Solr peut aussi effacer d'autres données. Les chemins de stockage et le comportement d'initialisation peuvent également varier selon la version de l'image. **N'exécutez pas de commande de suppression de répertoires pour réinitialiser les données d'exemple.**

Pour tester les données d'exemple, utilisez un nouveau déploiement Marketplace jetable, réservé à ce test. Pour retrouver un état vierge, recréez le déploiement de test plutôt que de supprimer manuellement les données VIVO ou Solr. Avant de supprimer des ressources Azure, vérifiez qu'elles appartiennent uniquement à l'environnement de test jetable, que toute donnée à conserver possède une sauvegarde restaurable et que vous êtes autorisé à les supprimer.

Si les données d'exemple ont été chargées dans une instance contenant des données à conserver, ne tentez pas de la réinitialiser sur place. Suivez la procédure de sauvegarde et de récupération de votre organisation, vérifiez que la sauvegarde peut être restaurée dans une instance isolée et consultez l'administrateur VIVO/de l'instance avant de modifier ou remplacer le déploiement.

Le guide de restauration VIVO 1.15.x cité ci-dessous est une documentation amont pour cette version de VIVO; sa procédure n'a pas été validée pour toutes les images Marketplace. Ne l'appliquez pas à une VM Marketplace sans confirmer au préalable les chemins et le comportement de récupération propres à la version utilisée.

---

## Références

- [vivo-project/sample-data](https://github.com/vivo-project/sample-data) — dépôt GitHub
- [Sample Data — VIVO 1.15.x Documentation](https://wiki.lyrasis.org/display/VIVODOC115x/Sample+Data) — wiki LYRASIS
- [Restoring VIVO to First Time State](https://wiki.lyrasis.org/display/VIVODOC115x/Restoring+VIVO+to+First+Time+State) — wiki LYRASIS
- [Language Filter — VIVO 1.15.x Documentation](https://wiki.lyrasis.org/display/VIVODOC115x/Language+Filter) — wiki LYRASIS
- [[fr_Troubleshooting]] — Carte des compétences vide, problème de type MIME

---

*Page originale (English) : [[Loading-Sample-Data]]*
