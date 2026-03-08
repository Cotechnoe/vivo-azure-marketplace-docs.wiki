# Connexion SSH

> 🇬🇧 This page is also available in English: [[_SSH-Connection]]

Comment se connecter à votre VM VIVO à l'aide d'une clé privée SSH.

---

## Utiliser votre clé PEM

```bash
ssh -i /path/to/your-key.pem azureuser@<public-ip>
```

Si SSH rejette la clé en raison des permissions (fréquent sur Windows/WSL) :

```bash
# Copiez d'abord la clé dans le système de fichiers Linux (utilisateurs WSL)
cp /mnt/c/Users/<VotreNom>/Downloads/your-key.pem ~/.ssh/
chmod 600 ~/.ssh/your-key.pem
ssh -i ~/.ssh/your-key.pem azureuser@<public-ip>
```

---

## Obtenir l'adresse IP publique

Après le déploiement, trouvez l'adresse IP publique dans le portail Azure sous votre groupe de ressources, ou dans l'onglet **Outputs** du déploiement (`publicIPAddress`).

---

## Première connexion

Lors de la première connexion, SSH vous demandera de confirmer l'empreinte de l'hôte :

```
Are you sure you want to continue connecting (yes/no)?
```

Tapez `yes`.

---

## Format de la clé SSH

Le paramètre `adminPublicKey` requiert le format **OpenSSH** :

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... your-comment
```

Les clés RSA (`ssh-rsa AAAA...`) sont également supportées.

---

*Page originale (English) : [[_SSH-Connection]]*
