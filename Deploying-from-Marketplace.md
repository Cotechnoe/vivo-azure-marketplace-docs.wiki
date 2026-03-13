# Deploying VIVO from the Azure Marketplace

> 🇫🇷 Cette page est également disponible en français : [[fr_Deploying-from-Marketplace]]

This page describes the steps of the Azure Marketplace deployment wizard.

> **Note — VIVO configuration:** The standard Azure Marketplace VM wizard does not expose custom ARM template parameters. VIVO configuration fields are **not presented** directly in the wizard. Use the **Advanced → Custom data** approach described in Step 3 below, or reconfigure VIVO after deployment via SSH (see [[Configuring-VIVO]]).

---

## Prerequisites

You need an SSH public key before starting. See [[SSH-Connection]] to generate one.

---

## Step 1 — Basics

| Field | Description | Example |
|-------|-------------|---------|
| **Admin username** | SSH login for the VM | `azureuser` |
| **SSH public key** | Paste your OpenSSH public key | `ssh-ed25519 AAAA...` |

---

## Step 2 — VM Configuration

| Field | Description | Recommended |
|-------|-------------|-------------|
| **VM size** | Compute capacity | `Standard_D4s_v3` (production) |
| **Data disk size** | Storage for VIVO data (TDB1, Solr, logs) | `128 GB` minimum / `512 GB` for production |
| **Allowed SSH source IP** | CIDR range for SSH access | Your IP, e.g. `203.0.113.42/32` |

> Setting SSH source IP to `*` allows access from any IP — acceptable for testing only.

> ⚠️ **Lyrasis minimum recommendation:** `Standard_D4s_v3` (16 GB RAM, 4 vCPU) is the minimum for production use. `Standard_D2s_v3` (8 GB RAM) is suitable for development and testing only. See the [Lyrasis VIVO installation guide](https://wiki.lyrasis.org/display/VIVODOC115x/Installing+VIVO) and the heap sizing table in Step 3.

---

## Network Ports

The Azure NSG (Network Security Group) is automatically configured during deployment with the following inbound rules:

| Port | Protocol | Service | NSG Rule | Notes |
|------|----------|---------|----------|-------|
| 443 | TCP | VIVO web interface (nginx) | **Allow** | Public access |
| 80 | TCP | HTTP → HTTPS redirect (nginx) | **Allow** | Auto-redirected to 443 |
| 22 | TCP | SSH remote administration | **Allow** | Restricted to source IP set in Step 2 |
| 8983 | TCP | Solr admin UI | **Deny** | Blocked at NSG level — internal only |
| 8080 | TCP | Tomcat (internal) | **Deny** | Blocked at NSG level — nginx reverse proxy only |

> ⚠️ Ports 8080 (Tomcat) and 8983 (Solr) are **explicitly blocked** at the NSG level *and* by the VM firewall (UFW). Do not add NSG rules to open these ports — they are not designed for direct external access.

---

## Step 3 — Advanced: Pre-configure VIVO (optional)

The standard Azure Marketplace VM wizard does **not** expose VIVO configuration fields. To pre-configure VIVO before first boot, open the **Advanced** tab in the wizard and paste a `cloud-config` block into the **Custom data** field. This injects `/etc/vivo/install.conf` via `cloud-init` before the first boot — the same mechanism used by ARM direct deployments.

### Custom data block to paste

Replace the values with your institution's settings:

```yaml
#cloud-config
write_files:
  - path: /etc/vivo/install.conf
    content: |
      VIVO_NAMESPACE=http://vivo.myuniversity.edu/individual/
      VIVO_ADMIN_EMAIL=admin@myuniversity.edu
      VIVO_LANGUAGES=en_US
      VIVO_LANGUAGE_FILTER=false
      TOMCAT_HEAP_MIN=2g
      TOMCAT_HEAP_MAX=6g
```

> **Important:** `VIVO_NAMESPACE` **cannot be changed after data is loaded**. Define it correctly before first boot.

### Example: multiple languages

To serve VIVO in more than one language, list the codes as a comma-separated value in `VIVO_LANGUAGES` and set `VIVO_LANGUAGE_FILTER=true`:

```yaml
#cloud-config
write_files:
  - path: /etc/vivo/install.conf
    content: |
      VIVO_NAMESPACE=http://vivo.myuniversity.edu/individual/
      VIVO_ADMIN_EMAIL=admin@myuniversity.edu
      VIVO_LANGUAGES=en_US,fr_CA,de_DE
      VIVO_LANGUAGE_FILTER=true
      TOMCAT_HEAP_MIN=2g
      TOMCAT_HEAP_MAX=6g
```

> When `VIVO_LANGUAGE_FILTER=true`, VIVO displays only content tagged with one of the listed language codes and hides untagged content. Set it to `false` to display all content regardless of language tags.

### Supported language codes

| Code | Language |
|------|----------|
| `en_US` | English — United States |
| `en_CA` | English — Canada |
| `fr_CA` | French — Canada |
| `de_DE` | German |
| `es` | Spanish |
| `pt_BR` | Portuguese — Brazil |
| `ru_RU` | Russian |
| `sr_Latn_RS` | Serbian — Latin |

### Default values (if Custom data is omitted)

If you skip this step, VIVO starts with functional defaults. You can reconfigure after deployment via SSH:

| Parameter | Default |
|-----------|---------|
| `VIVO_NAMESPACE` | `http://vivo.example.org/individual/` |
| `VIVO_ADMIN_EMAIL` | `vivo_root@example.org` |
| `VIVO_LANGUAGES` | `en_US` |
| `VIVO_LANGUAGE_FILTER` | `false` |
| `TOMCAT_HEAP_MIN` | `2g` (calibrated for `Standard_D4s_v3`) |
| `TOMCAT_HEAP_MAX` | `6g` (calibrated for `Standard_D4s_v3`) |

> See [[Configuring-VIVO]] for post-deployment reconfiguration instructions.

### Tomcat heap sizing by VM size

`TOMCAT_HEAP_MIN` and `TOMCAT_HEAP_MAX` must be sized according to the VM's RAM. The formula used is:
- `TOMCAT_HEAP_MIN = RAM / 8`
- `TOMCAT_HEAP_MAX = RAM × 3/8`

| VM Size | RAM | `TOMCAT_HEAP_MIN` | `TOMCAT_HEAP_MAX` | Note |
|---------|-----|-------------------|-------------------|------|
| `Standard_D2s_v3` | 8 GB | `1g` | `3g` | ⚠️ Below Lyrasis minimum — testing only |
| `Standard_D4s_v3` / `D4as_v4` | 16 GB | `2g` | `6g` | ✅ Lyrasis recommended minimum |
| `Standard_D8s_v3` / `D8as_v4` | 32 GB | `4g` | `12g` | ✅ Recommended for production |
| `Standard_D16s_v3` | 64 GB | `8g` | `24g` | ✅ Large collections |

> Defaults (`2g`/`6g`) are calibrated for `Standard_D4s_v3`. If you select a larger VM, specify the appropriate values in the Custom data block above.

---

## Step 4 — Review + Create

Review the summary and click **Create**. Azure will provision the VM and VIVO configures itself automatically on first boot. Allow **5–10 minutes** before connecting.

> ⚠️ **Note:** In a Marketplace wizard deployment, `TOMCAT_HEAP_MIN` and `TOMCAT_HEAP_MAX` are **not** computed automatically. Specify them in the Custom data block (Step 3) based on your VM size — see the heap sizing table in Step 3. If omitted, defaults calibrated for `Standard_D4s_v3` (`2g`/`6g`) are used.

---

## After deployment

Connect via SSH and verify:

```bash
sudo cat /etc/vivo/install.conf        # confirm configuration was applied
sudo cat /var/log/vivo-first-boot.log  # provisioning log
curl -sk https://localhost/ | grep -i vivo
```

Or run the **automated diagnostic** from your workstation to verify everything in one command (services, firewall, TLS, Solr, SPARQL, logs):

```bash
git clone git@github.com:Cotechnoe/vivo-azure-marketplace-docs.git
cd vivo-azure-marketplace-docs
make diag IP=<vm-public-ip>
```

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `IP` | Yes | — | VM public IP address |
| `SSH_USER` | No | `azureuser` | SSH username |
| `SSH_KEY` | No | — | Path to SSH private key (uses ssh-agent if omitted) |

> See [[Post-Deployment-Verification#automated-diagnostic|Automated Diagnostic]] for the full list of checks and setup instructions.

If the VM was not deployed through the Marketplace (e.g. Portal wizard or test script), assign a DNS name with:

```bash
make set-dns IP=<vm-public-ip>
```

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `IP` | Yes | — | VM public IP address |
| `DNS` | No | auto-generated | DNS label prefix (e.g. `vivo-prod` → `vivo-prod.canadacentral.cloudapp.azure.com`) |

> See [[Post-Deployment-Verification#assign-a-dns-name|Assign a DNS Name]] for details.

Once the DNS name is assigned, obtain a trusted Let's Encrypt certificate in one command from your workstation:

```bash
make certbot IP=<vm-public-ip> FQDN=<fqdn> EMAIL=<your@email.com> SSH_KEY=~/.ssh/your-key.pem
```

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `IP` | Yes | — | VM public IP address |
| `FQDN` | Yes | — | Fully qualified domain name (e.g. `vivo-prod.canadacentral.cloudapp.azure.com`) |
| `EMAIL` | Yes | — | Email for Let's Encrypt certificate notifications |
| `SSH_KEY` | Yes | — | Path to SSH private key |
| `SSH_USER` | No | `azureuser` | SSH username |

> See [[HTTPS-TLS-Certificate]] for details on certificate management and renewal.

---

## References

- [[SSH-Connection]] — Generate and use your SSH key
- [[Post-Deployment-Verification]] — Health checks after deployment
- [[Configuring-VIVO]] — Namespace, i18n, and post-deployment changes
- [[Troubleshooting]] — Common issues and solutions
