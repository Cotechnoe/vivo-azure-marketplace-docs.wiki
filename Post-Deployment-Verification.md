# Post-Deployment Verification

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

> A browser security warning about the self-signed TLS certificate is expected.
> Click **Advanced → Proceed** to access VIVO.

---

## Default credentials

| Field | Default value |
|-------|---------------|
| Login (email) | value of `vivoAdminEmail` parameter |
| Password | value of `vivoAdminPassword` parameter |

Log in at `https://<public-ip>/` and change the admin password on first login.

---

## View first-boot log

For detailed information about what happened during VM initialization:
```bash
sudo tail -100 /var/log/cloud-init-output.log
```
