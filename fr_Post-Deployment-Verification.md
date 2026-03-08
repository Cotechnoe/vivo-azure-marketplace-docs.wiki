# Vérification post-déploiement

> 🇬🇧 This page is also available in English: [[_Post-Deployment-Verification]]

Après le déploiement, vérifiez que tous les services VIVO fonctionnent correctement.

---

## Vérifier l'état de cloud-init

Connectez-vous à la VM en SSH et exécutez :

```bash
sudo cloud-init status --long
```

Résultat attendu en cas de succès :

```
status: done
```

Si l'état est `running`, l'initialisation est toujours en cours — attendez quelques minutes et réessayez.

---

## Vérifier les services

```bash
systemctl is-active tomcat solr nginx
```

Les trois doivent retourner `active`.

---

## Vérifier que VIVO répond

```bash
curl -sk -o /dev/null -w "%{http_code}" http://localhost:8080/
```

Résultat attendu : `200`

---

## Accéder à VIVO dans un navigateur

Naviguez vers `https://<public-ip>/`

> La VM provisionne automatiquement un certificat **Let's Encrypt** de confiance lors du premier démarrage (~2–5 min).
> Si vous vous connectez immédiatement après le déploiement, vous pourriez brièvement voir un avertissement de sécurité du navigateur pour le certificat auto-signé de secours.
> Attendez quelques minutes et rechargez la page, ou consultez [[fr_HTTPS-TLS-Certificate]] pour plus de détails.

---

## Identifiants par défaut

| Champ | Valeur par défaut |
|-------|-------------------|
| Identifiant (courriel) | valeur du paramètre `vivoAdminEmail` |
| Mot de passe | valeur du paramètre `vivoAdminPassword` |

Connectez-vous à `https://<public-ip>/` et changez le mot de passe administrateur à la première connexion.

---

## Consulter le journal d'initialisation de la VM

Pour obtenir des informations détaillées sur ce qui s'est passé pendant le déploiement :

```bash
sudo tail -100 /var/log/vivo-first-boot.log
```

---

*Page originale (English) : [[_Post-Deployment-Verification]]*
