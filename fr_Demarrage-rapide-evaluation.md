# Guide d'evaluation rapide

> English version: [[Quick-Start-Evaluation]]

Utilisez ce guide pour verifier que l'offre VIVO Azure Marketplace se deploie et s'ouvre correctement. Il cree un environnement d'evaluation temporaire, et non un service de production.

## Avant de commencer

- Disposez d'un abonnement Azure autorise a creer un groupe de ressources, une VM, une adresse IP publique et un disque gere.
- Disposez d'une cle publique SSH. Consultez [[Connexion SSH|fr_SSH-Connection]] si vous devez en creer une.
- Prevoyez de supprimer le groupe de ressources a la fin de l'evaluation pour arreter les frais Azure.

Ne chargez pas de donnees institutionnelles reelles dans cet environnement. La VM `Standard_D2s_v3` et le disque de donnees de 64 Go ci-dessous sont destines aux tests uniquement.

## 1. Ouvrir l'offre

Ouvrez **VIVO Knowledge Graph** dans le [Microsoft Azure Marketplace](https://azuremarketplace.microsoft.com), puis selectionnez **Creer**.

## 2. Renseigner les champs essentiels

Utilisez les valeurs suivantes dans l'assistant Marketplace :

| Section | Champ | Valeur d'evaluation |
|---------|-------|---------------------|
| Informations de base | Groupe de ressources | Creez un groupe de ressources d'evaluation clairement nomme, par exemple `rg-vivo-evaluation`. |
| Informations de base | Nom d'utilisateur admin et cle publique SSH | Utilisez un compte et une cle SSH que vous controlez. |
| Configuration de la VM | Taille de VM | `Standard_D2s_v3` |
| Configuration de la VM | Taille du disque de donnees | `64 Go` |
| Configuration de la VM | Adresse IP source SSH autorisee | Votre adresse IP publique actuelle avec `/32`, par exemple `203.0.113.42/32`. |
| Configuration VIVO | Espace de noms RDF VIVO | Une URI temporaire et unique, par exemple `https://vivo-evaluation.example.org/individual/`. |
| Configuration VIVO | Courriel administrateur VIVO | Une adresse courriel a laquelle vous avez acces. |
| Configuration VIVO | Langue(s) VIVO | Selectionnez une langue, par exemple `en_US`. |
| Configuration VIVO | Activer le filtre de langue RDF | Laissez desactive. |

N'ajoutez pas de fichier cloud-init dans **Avance -> Donnees personnalisees**. Le modele Marketplace genere la configuration necessaire au premier demarrage a partir des champs de l'assistant.

## 3. Creer et attendre

Verifiez le deploiement, puis selectionnez **Creer**. Attendez 5 a 10 minutes apres qu'Azure a signale la fin du deploiement : la VM doit encore initialiser VIVO, Solr, Tomcat et nginx.

## 4. Ouvrir VIVO

Relevez le FQDN Azure cree pour la VM, puis ouvrez :

```
https://<fqdn-azure>/
```

Utilisez le FQDN plutot que l'adresse IP publique. Le premier demarrage tente de provisionner le certificat TLS pour ce nom. Si HTTPS n'est pas pret, attendez quelques minutes, puis consultez [[Certificat HTTPS / TLS|fr_HTTPS-TLS-Certificate]].

L'affichage de la page d'accueil VIVO confirme que le parcours de deploiement de base fonctionne. Pour une verification des services, consultez [[Verification post-deploiement|fr_Post-Deployment-Verification]].

## 5. Supprimer l'environnement d'evaluation

Lorsque vous avez termine, supprimez le groupe de ressources d'evaluation dans le portail Azure. Cette operation supprime la VM, l'adresse IP publique, le disque gere et les ressources associees, et arrete les frais ulterieurs.

## Etapes suivantes

- Utilisez [[Deployer depuis le Marketplace|fr_Deploying-from-Marketplace]] pour un deploiement oriente production, le dimensionnement et la configuration de securite.
- Utilisez [[Chargement des donnees d'exemple|fr_Loading-Sample-Data]] seulement si vous conservez un environnement hors production pour poursuivre l'exploration.