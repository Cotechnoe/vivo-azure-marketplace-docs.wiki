# Post-Deployment Verification

> 🇫🇷 Cette page est également disponible en français : [[fr_Post-Deployment-Verification]]

After deployment, verify that all VIVO services are running correctly.

---

## Automated Diagnostic

A companion tool runs all post-deployment checks in a single command **from your workstation** — no manual SSH sessions required.

**Prerequisites:** Git, `make`, SSH access to the VM, and your SSH private key. The public repository can be cloned over HTTPS without GitHub SSH authentication.

```bash
git clone https://github.com/Cotechnoe/vivo-azure-marketplace-docs.git
cd vivo-azure-marketplace-docs
make diag IP=<vm-public-ip>
```

If your SSH user or key path differ from the defaults:

```bash
make diag IP=<vm-public-ip> SSH_USER=azureuser SSH_KEY=~/.ssh/your-key.pem
```

The script runs **12 checks** and prints a colour-coded summary:

| # | Check | What it verifies |
|---|-------|------------------|
| 1 | cloud-init | Provisioning completed successfully |
| 2 | First-boot | `/etc/vivo/.first-boot-done` present (or log confirms completion) |
| 3 | Install config | `/etc/vivo/install.conf` loaded with correct values |
| 4 | Systemd services | nginx / tomcat / solr are `active` and `enabled` |
| 5 | Disk usage | `/data` (or root) usage below warning threshold |
| 6 | HTTP/HTTPS | Port 80 redirects (301) and port 443 returns 200 |
| 7 | TLS certificate | Certificate expiry from the running nginx |
| 8 | UFW firewall | Ports 8983 (Solr) and 8080 (Tomcat) are explicitly `DENY` |
| 9 | Solr ping | `vivocore` core responds OK (tested from inside the VM) |
| 10 | SPARQL endpoint | `/api/sparqlQuery` responds (200 or 403 — both acceptable) |
| 11 | Tomcat heap | JVM `-Xms`/`-Xmx` settings are configured |
| 12 | Error scan | No ERROR/Exception lines in first-boot and Tomcat logs |

**Exit codes:** `0` = all passed · `1` = one or more FAIL · `2` = SSH connection error

**Typical healthy output:**
```
════════════════════════════════════════════════════════
  OK  : 16   FAIL: 0   WARN: 2
════════════════════════════════════════════════════════
```

> **Expected WARNs:**
> - *First-boot marker absent* — downgraded to WARN when the log confirms the boot completed. The marker file is created by the first-boot script; if absent it is not critical.
> - *`/data` not found* — normal on VMs without a separate data disk. The root filesystem usage is reported as a fallback.

---

## Assign a DNS Name

VMs deployed through the Azure Marketplace receive a DNS name automatically. If you created the VM via the Portal wizard or a test script, the DNS name may be absent.

Assign a DNS label in one command (requires `az` CLI logged in with the appropriate subscription):

```bash
make set-dns IP=<vm-public-ip>
```

To specify a custom label instead of the default `vivo-<ip-dashes>` pattern:

```bash
make set-dns IP=<vm-public-ip> DNS=my-vivo-instance
```

The command prints the resulting FQDN, e.g. `my-vivo-instance.canadacentral.cloudapp.azure.com`.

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

Navigate to `https://<fqdn>/` using the FQDN assigned to the VM.

> Depending on the image release and deployment settings, first boot may attempt to provision a **Let's Encrypt** certificate. This can fail and has no guaranteed completion time.
> If the browser reports a certificate warning, do not bypass it or enter credentials. Verify the certificate served for the FQDN and see [[HTTPS-TLS-Certificate]] for recovery steps.

---

## First VIVO administrator login

The VIVO administrator login is separate from the VM's SSH account. Verify the TLS certificate for `https://<fqdn>/` before entering credentials; see [[HTTPS-TLS-Certificate]].

The reference deployment template maps its administrator email input to `rootUser.emailAddress`. Its inputs do **not** include a `vivoAdminPassword` parameter. The published offer's current wizard and image have not been independently checked against that template; use the email and first-login instructions supplied with your actual deployment, or contact the publisher if they are unclear. Do not assume the SSH key or SSH username is the VIVO password.

For comparison, the [Vitro root-user implementation at the reference revision](https://github.com/vivo-project/Vitro/blob/c6fdb5091b9026f57901c97cfec88223a63cff47/api/src/main/java/edu/cornell/mannlib/vitro/webapp/auth/RootUserSetup.java#L106) creates a root account only when the configured root email has no existing account. For that new account it uses a public default initial password when `rootUser.password` is not configured and, by default, requires a password change. Both settings can be overridden. **This source does not establish which settings the published image uses.** Do not assume an existing account has been reset when the VM restarts.

Use the password explicitly specified for your deployed version, restrict access until the account is secured, and change any initial or default password immediately to a unique strong password. If the expected credentials or change-password flow do not work, stop and consult the publisher or instance administrator; do not post credentials or configuration secrets in a public issue.

---

## View the VM initialization log

For detailed information about what happened during deployment:
```bash
sudo tail -100 /var/log/vivo-first-boot.log
```
