# Post-Deployment Verification

> 🇫🇷 Cette page est également disponible en français : [[fr_Post-Deployment-Verification]]

After deployment, verify that all VIVO services are running correctly.

---

## Check cloud-init status

SSH into the VM and run:
```bash
sudo cloud-init status --long
```

Expected output when successful:
```
status: done
```

If status is `running`, first-boot is still in progress — wait a few minutes and retry.

---

## Check services

```bash
systemctl is-active tomcat solr nginx
```

All three should return `active`.

---

## Check VIVO responds

```bash
curl -sk -o /dev/null -w "%{http_code}" http://localhost:8080/
```

Expected: `200`

---

## Access VIVO in a browser

Navigate to `https://<public-ip>/`

> The VM automatically provisions a trusted **Let's Encrypt** certificate during first boot (~2–5 min).
> If you connect immediately after deployment, you may briefly see a browser security warning for the self-signed fallback cert.
> Wait a few minutes and reload, or see [[_HTTPS-TLS-Certificate]] for details.

---

## Default credentials

| Field | Default value |
|-------|---------------|
| Login (email) | value of `vivoAdminEmail` parameter |
| Password | value of `vivoAdminPassword` parameter |

Log in at `https://<public-ip>/` and change the admin password on first login.

---

## View the VM initialization log

For detailed information about what happened during deployment:
```bash
sudo tail -100 /var/log/vivo-first-boot.log
```
