# Chargement des données d'exemple

> 🇬🇧 This page is also available in English: [[Loading Sample Data]]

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

---

## Remettre l'instance à zéro

Pour supprimer toutes les données d'exemple et revenir à une instance VIVO vide :

1. Connectez-vous en SSH à la VM
2. Arrêtez tous les services :
   ```bash
   sudo systemctl stop tomcat solr
   ```
3. Videz le triplestore TDB2 et l'index Solr :
   ```bash
   sudo rm -rf /data/vivo/home/tdbContentModels
   sudo rm -rf /data/vivo/home/tdb
   sudo rm -rf /data/solr/data/vivocore/data
   ```
4. Redémarrez les services :
   ```bash
   sudo systemctl start solr
   sleep 15
   sudo systemctl start tomcat
   ```

VIVO rechargera ses données d'ontologie intégrées au premier démarrage (~2–3 minutes). Une fois terminé, la page d'accueil affichera une instance vide.

---

## Références

- [vivo-project/sample-data](https://github.com/vivo-project/sample-data) — dépôt GitHub
- [Sample Data — VIVO 1.15.x Documentation](https://wiki.lyrasis.org/display/VIVODOC115x/Sample+Data) — wiki LYRASIS
- [Restoring VIVO to First Time State](https://wiki.lyrasis.org/display/VIVODOC115x/Restoring+VIVO+to+First+Time+State) — wiki LYRASIS

---

*Page originale (English) : [[Loading Sample Data]]*
