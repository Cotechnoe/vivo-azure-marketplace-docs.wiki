# Troubleshooting

> 🇫🇷 Cette page est également disponible en français : [[Troubleshooting fr]]

Common issues encountered when deploying and running VIVO on Azure Marketplace.

---

## Deployment fails — `VIVO_LANGUAGES: unbound variable`

**Symptom:**
```
VIVO_LANGUAGES: unbound variable
cloud-final.service: Failed
```

**Cause:** The VM was created outside of the Marketplace deployment template — the required configuration parameters were never injected.

**Fix:** Delete the VM and redeploy from the Azure Marketplace offer page using the standard deployment template.

---

## SSH — UNPROTECTED PRIVATE KEY FILE

**Symptom:**
```
Permissions 0777 for 'key.pem' are too open.
bad permissions: ignore key
```

**Cause:** The key file is on a Windows/NTFS filesystem (e.g. `/mnt/c/...`). `chmod` has no effect there.

**Fix:**
```bash
cp /mnt/c/Users/<YourName>/Downloads/your-key.pem ~/.ssh/
chmod 600 ~/.ssh/your-key.pem
ssh -i ~/.ssh/your-key.pem azureuser@<public-ip>
```

---

## Deployment error — `osDisk.diskSizeGB` too small

**Symptom:**
```json
"code": "OperationNotAllowed",
"message": "The specified disk size 64 GB is less than the size of the corresponding disk in the VM image: 256 GB."
```

**Cause:** The deployment template from a previous offer version set a disk size smaller than the image requires. This has been fixed.

**Fix:** Redeploy using the current offer version from the Azure Marketplace.

---

## Deployment error — `linuxConfiguration.ssh.publicKeys.path` invalid

**Symptom:**
```json
"code": "InvalidParameter",
"target": "linuxConfiguration.ssh.publicKeys.path"
```

**Cause:** `adminUsername` was left empty, producing path `/home//.ssh/authorized_keys`.

**Fix:** Ensure `adminUsername` is filled in (default: `azureuser`).

---

## VIVO is accessible but shows default example.org namespace

**Cause:** Deployment parameters (`vivoNamespace`, `vivoAdminEmail`) were left at their default values.

**Fix:** Redeploy with your institution's values, or manually update `runtime.properties`. See [[Configuring VIVO]].

---

## Browser security warning — certificate not trusted

**Symptom:** Firefox/Chrome shows "Potential Security Risk" or "Your connection is not private" for the FQDN.

**Cause:** certbot failed to obtain a Let's Encrypt certificate during first boot.

**Diagnose:**
```bash
sudo grep -i certbot /var/log/vivo-first-boot.log
sudo cat /var/log/letsencrypt/letsencrypt.log | tail -30
```

**Fix:** Run certbot manually — see [[HTTPS TLS Certificate]].

---

## Services status check

```bash
systemctl status tomcat solr nginx
sudo journalctl -u tomcat --no-pager -n 50
sudo tail -100 /opt/tomcat/logs/catalina.out
```
