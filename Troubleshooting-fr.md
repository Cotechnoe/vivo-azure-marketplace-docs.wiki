# Résolution de problèmes

> 🇬🇧 This page is also available in English: [[Troubleshooting]]

Problèmes courants rencontrés lors du déploiement et de l'exploitation de VIVO sur Azure Marketplace.

---

## Échec du déploiement — `VIVO_LANGUAGES : unbound variable`

**Symptôme :**

```
VIVO_LANGUAGES: unbound variable
cloud-final.service: Failed
```

**Cause :** La VM a été créée en dehors du modèle de déploiement Marketplace — les paramètres de configuration requis n'ont jamais été injectés.

**Correction :** Supprimez la VM et redéployez depuis la page de l'offre Azure Marketplace en utilisant le modèle de déploiement standard.

---

## SSH — UNPROTECTED PRIVATE KEY FILE

**Symptôme :**

```
Permissions 0777 for 'key.pem' are too open.
bad permissions: ignore key
```

**Cause :** Le fichier de clé se trouve sur un système de fichiers Windows/NTFS (ex. : `/mnt/c/...`). La commande `chmod` n'y a aucun effet.

**Correction :**

```bash
cp /mnt/c/Users/<VotreNom>/Downloads/your-key.pem ~/.ssh/
chmod 600 ~/.ssh/your-key.pem
ssh -i ~/.ssh/your-key.pem azureuser@<public-ip>
```

---

## Erreur de déploiement — `osDisk.diskSizeGB` trop petit

**Symptôme :**

```json
"code": "OperationNotAllowed",
"message": "The specified disk size 64 GB is less than the size of the corresponding disk in the VM image: 256 GB."
```

**Cause :** Le modèle de déploiement d'une version précédente de l'offre définissait une taille de disque inférieure à celle requise par l'image. Ce problème a été corrigé.

**Correction :** Redéployez en utilisant la version actuelle de l'offre depuis Azure Marketplace.

---

## Erreur de déploiement — `linuxConfiguration.ssh.publicKeys.path` invalide

**Symptôme :**

```json
"code": "InvalidParameter",
"target": "linuxConfiguration.ssh.publicKeys.path"
```

**Cause :** `adminUsername` a été laissé vide, produisant le chemin `/home//.ssh/authorized_keys`.

**Correction :** Assurez-vous que `adminUsername` est renseigné (valeur par défaut : `azureuser`).

---

## VIVO est accessible mais affiche le namespace example.org par défaut

**Cause :** Les paramètres de déploiement (`vivoNamespace`, `vivoAdminEmail`) ont été laissés à leurs valeurs par défaut.

**Correction :** Redéployez avec les valeurs de votre institution, ou mettez à jour manuellement `runtime.properties`. Voir [[Configuring VIVO fr]].

---

## Avertissement de sécurité du navigateur — certificat non approuvé

**Symptôme :** Firefox/Chrome affiche « Risque de sécurité potentiel » ou « Votre connexion n'est pas privée » pour le FQDN.

**Cause :** certbot n'a pas réussi à obtenir un certificat Let's Encrypt lors du premier démarrage.

**Diagnostic :**

```bash
sudo grep -i certbot /var/log/vivo-first-boot.log
sudo cat /var/log/letsencrypt/letsencrypt.log | tail -30
```

**Correction :** Exécutez certbot manuellement — voir [[HTTPS TLS Certificate fr]].

---

## Vérification de l'état des services

```bash
systemctl status tomcat solr nginx
sudo journalctl -u tomcat --no-pager -n 50
sudo tail -100 /opt/tomcat/logs/catalina.out
```

---

*Page originale (English) : [[Troubleshooting]]*
