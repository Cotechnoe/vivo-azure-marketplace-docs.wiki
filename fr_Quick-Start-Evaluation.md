# Évaluation rapide

> 🇬🇧 This page is also available in English: [[Quick-Start-Evaluation]]

Utilisez ce guide pour vérifier que l'offre VIVO Azure Marketplace se déploie et s'ouvre correctement. Il crée un environnement d'évaluation temporaire, et non un service de production.

> Utilisez le guide complet [[Déployer depuis le Marketplace|fr_Deploying-from-Marketplace]] si vous prévoyez de conserver l'instance ou de charger des données institutionnelles.

> **Durée estimée :** prévoyez 20 à 30 minutes avec un abonnement Azure actif. La création ou la vérification d'un nouveau compte Azure peut prendre plus de temps.

---

## Prérequis

### 1. Créer un compte Azure et un abonnement

1. Créez un [compte Microsoft](https://account.microsoft.com/account) si vous n'en possédez pas déjà un.
2. Accédez à [Azure gratuit](https://azure.microsoft.com/fr-fr/free/) et créez un compte Azure. L'inscription crée ou active un abonnement Azure ; elle peut demander une vérification d'identité et de paiement.
3. Connectez-vous au [portail Azure](https://portal.azure.com/) et vérifiez que vous pouvez sélectionner un abonnement actif.

La création de la VM, de l'adresse IP publique et du disque géré peut entraîner des frais Azure après l'épuisement d'un crédit gratuit ou d'une période d'essai. Consultez les tarifs et les conditions de l'abonnement affichés lors de l'inscription avant de continuer.

### 2. Diagnostiquer l'accès pour un compte existant

Si vous venez de créer un compte Azure personnel, passez à l'étape suivante. Pour un abonnement existant ou un compte d'organisation, vérifiez vous-même les points suivants dans le portail Azure :

1. Ouvrez **Abonnements** et vérifiez que l'abonnement à utiliser est actif.
2. Si l'abonnement n'apparaît pas, ouvrez le menu de votre compte, choisissez **Changer de répertoire**, puis vérifiez les abonnements disponibles dans le bon annuaire.
3. Ouvrez l'abonnement ou le groupe de ressources prévu, puis **Contrôle d'accès (IAM)** et **Afficher mon accès**. Vous devez disposer du rôle **Contributeur** ou **Propriétaire** sur ce périmètre.

Si l'abonnement est désactivé, absent du bon annuaire ou si aucun de ces rôles n'est attribué, demandez à son administrateur de vous accorder l'accès **Contributeur** au groupe de ressources ou à l'abonnement.

### 3. Préparer l'accès SSH

Dans l'assistant Marketplace, utilisez **Générer une nouvelle paire de clés** lorsque cette option est disponible. Téléchargez le fichier de clé privée lorsqu'il vous est proposé et conservez-le dans un emplacement sûr : Azure ne permet pas de le télécharger une seconde fois.

Si l'assistant demande uniquement de coller une clé publique SSH, créez-en une auparavant en suivant [[Connexion SSH|fr_SSH-Connection]].

### 4. Prévoir la suppression

Prévoyez de supprimer le groupe de ressources d'évaluation lorsque vous avez terminé. La suppression du groupe retire la VM, l'adresse IP publique, le disque géré et les frais associés.

Ne chargez pas de données institutionnelles réelles dans cet environnement. La VM `Standard_D2s_v3` et le disque de données de 64 Go ci-dessous sont destinés aux tests uniquement.

## Étape 1 — Ouvrir l'offre

Ouvrez **VIVO Knowledge Graph** dans le [Microsoft Azure Marketplace](https://marketplace.microsoft.com/en-us/product/cotechnoe.vivo-research-profiles?tab=Overview), puis sélectionnez **Créer**.

## Étape 2 — Renseigner les champs essentiels

Les valeurs suivantes correspondent au modèle de référence et sont proposées pour l'évaluation. L'assistant réel n'a pas été vérifié indépendamment par rapport à ce modèle; confirmez les champs et la version de l'image sélectionnée avant le déploiement. Si un champ nécessaire manque ou diffère, arrêtez et contactez l'éditeur.

| Section | Champ | Valeur d'évaluation |
|---------|-------|---------------------|
| Informations de base | Groupe de ressources | Créez un groupe de ressources d'évaluation clairement nommé, par exemple `rg-vivo-evaluation`. |
| Informations de base | Nom d'utilisateur admin et authentification SSH | Utilisez un nom de compte que vous contrôlez. Sélectionnez **Générer une nouvelle paire de clés** lorsque cette option est disponible, puis téléchargez et conservez le fichier de clé privée. Sinon, collez une clé publique OpenSSH existante. |
| Configuration de la VM | Taille de VM | `Standard_D2s_v3` |
| Configuration de la VM | Taille du disque de données | `64 Go` |
| Configuration de la VM | Adresse IP source SSH autorisée | Votre adresse IP publique actuelle avec `/32`, par exemple `203.0.113.42/32`. |
| Configuration VIVO | Espace de noms RDF VIVO | Une URI temporaire et unique, par exemple `https://vivo-evaluation.example.org/individual/`. |
| Configuration VIVO | Courriel administrateur VIVO | Une adresse courriel à laquelle vous avez accès. |
| Configuration VIVO | Langue(s) VIVO | Sélectionnez une langue, par exemple `en_US`. |
| Configuration VIVO | Activer le filtre de langue RDF | Laissez désactivé. |

Ne remplacez pas la configuration cloud-init générée par un modèle via **Avancé → Données personnalisées**. Le modèle ARM de référence génère sa propre configuration de premier démarrage; sa correspondance avec l'offre publiée reste à vérifier.

## Étape 3 — Créer et attendre

Vérifiez le déploiement, puis sélectionnez **Créer**. Attendez 5 à 10 minutes après qu'Azure a signalé la fin du déploiement : la VM doit encore initialiser VIVO, Solr, Tomcat et nginx.

## Étape 4 — Ouvrir VIVO

Relevez le FQDN Azure créé pour la VM, puis ouvrez :

```
https://<fqdn-azure>/
```

Utilisez le FQDN plutôt que l'adresse IP publique. Le premier démarrage tente de provisionner le certificat TLS pour ce nom. Si HTTPS n'est pas prêt, attendez quelques minutes, puis consultez [[Certificat HTTPS / TLS|fr_HTTPS-TLS-Certificate]].

L'affichage de la page d'accueil VIVO confirme que le parcours de déploiement de base fonctionne. Pour une vérification des services, consultez [[Vérification post-déploiement|fr_Post-Deployment-Verification]].

## Étape 5 — Supprimer l'environnement d'évaluation

Lorsque vous avez terminé, supprimez le groupe de ressources d'évaluation dans le portail Azure. Cette opération supprime la VM, l'adresse IP publique, le disque géré et les ressources associées, et arrête les frais ultérieurs.

## Étapes suivantes

- Utilisez [[Déployer depuis le Marketplace|fr_Deploying-from-Marketplace]] pour un déploiement orienté production, le dimensionnement et la configuration de sécurité.
- Utilisez [[Chargement des données d'exemple|fr_Loading-Sample-Data]] seulement si vous conservez un environnement hors production pour poursuivre l'exploration.