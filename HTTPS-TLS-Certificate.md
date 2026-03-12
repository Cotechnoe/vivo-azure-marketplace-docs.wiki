# HTTPS / TLS Certificate

> 🇫🇷 Cette page est également disponible en français : [[fr_HTTPS-TLS-Certificate]]

VIVO is served exclusively over HTTPS (port 443). This page explains how the TLS certificate is provisioned and what to expect.

---

## Automatic Let's Encrypt certificate

Starting with image version **1.0.11**, the VM automatically obtains a trusted TLS certificate via [Let's Encrypt](https://letsencrypt.org/) during the first boot.

**How it works:**

1. At first boot, nginx starts with a temporary self-signed certificate.
2. The VM automatically runs `certbot --nginx` against the Azure-assigned FQDN:
   ```
   {projectName}-{uniqueHash}.{region}.cloudapp.azure.com
   ```
3. Certbot completes the ACME HTTP-01 challenge on port 80 (open by default).
4. Nginx is automatically reconfigured and reloaded with the trusted certificate.
5. Automatic renewal is enabled (every 90 days).

> **No manual action required.** The certificate is provisioned automatically in the background during first boot (~2–5 minutes).

---

## Verify the certificate

Once VIVO is accessible, check that the certificate is valid:

```bash
# From the VM
sudo certbot certificates

# Expected output:
# Found the following certs:
#   Certificate Name: vivo-xxxx.canadacentral.cloudapp.azure.com
#   Domains: vivo-xxxx.canadacentral.cloudapp.azure.com
#   Expiry Date: 2026-06-05 (VALID: 89 days)
#   Certificate Path: /etc/letsencrypt/live/.../fullchain.pem
```

Or from your browser: click the padlock icon → **Certificate** → verify the issuer is **Let's Encrypt**.

---

## Browser security warning (self-signed fallback)

If certbot fails during first boot (e.g. DNS propagation delay, Let's Encrypt rate limit), nginx falls back to the self-signed certificate generated at image build time.

**Symptom:** Firefox/Chrome displays a security warning for the IP address or FQDN.

**Workaround (testing only):** Click **Advanced → Accept the risk and continue** to access VIVO.

**Fix:** SSH into the VM and run certbot manually (see below).

---

## Manual certificate provisioning

If auto-provisioning failed, the recommended way to re-provision from your workstation is:

```bash
make certbot IP=<vm-public-ip> FQDN=<fqdn> EMAIL=<your@email.com> SSH_KEY=~/.ssh/your-key.pem
```

This command SSHes into the VM, runs `certbot --nginx`, and enables `certbot.timer` for automatic renewal.

Alternatively, SSH directly into the VM and run certbot manually after verifying that port 80 is reachable:

```bash
# Replace with your actual FQDN (see Azure Portal → VM → DNS name)
FQDN="vivo-xxxx.canadacentral.cloudapp.azure.com"

sudo certbot --nginx \
  -d "${FQDN}" \
  --non-interactive \
  --agree-tos \
  --email "your@email.com" \
  --redirect
```

Verify nginx reloaded:
```bash
sudo nginx -t && sudo systemctl reload nginx
sudo certbot certificates
```

---

## Certificate renewal

Certificates issued by Let's Encrypt expire every **90 days** and are renewed automatically.

Check the renewal timer:
```bash
systemctl status certbot.timer
# or
sudo certbot renew --dry-run
```

If `certbot.timer` is not present (older Ubuntu versions), a cron job at `/etc/cron.d/certbot` handles renewal.

---

## Logs

```bash
# VM initialization log (includes certbot output)
sudo grep -i certbot /var/log/vivo-first-boot.log

# Certbot full log
sudo tail -50 /var/log/letsencrypt/letsencrypt.log
```

---

## Using a custom certificate

If your institution provides its own TLS certificate, replace the nginx certificate files:

```bash
# Copy your cert and key to the VM
scp your-cert.pem azureuser@<public-ip>:/tmp/
scp your-key.pem  azureuser@<public-ip>:/tmp/

# On the VM
sudo cp /tmp/your-cert.pem /etc/nginx/ssl/vivo.crt
sudo cp /tmp/your-key.pem  /etc/nginx/ssl/vivo.key
sudo chmod 644 /etc/nginx/ssl/vivo.crt
sudo chmod 600 /etc/nginx/ssl/vivo.key
sudo nginx -t && sudo systemctl reload nginx
```

> To prevent certbot from overwriting your certificate, disable the renewal timer:
> ```bash
> sudo systemctl disable --now certbot.timer
> ```
