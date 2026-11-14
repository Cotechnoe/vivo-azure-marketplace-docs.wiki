# Deploying VIVO from the Azure Marketplace

> 🇫🇷 Cette page est également disponible en français : [[fr_Deploying-from-Marketplace]]

This page describes the deployment fields in the reference template. The live Marketplace wizard and its correspondence to that template have **not** been independently verified for the currently published image. Field availability, labels and defaults may differ; confirm them in the wizard for your selected offer and version before deployment.

The offer exposes a Marketplace VM image, while [Microsoft documents `createUiDefinition.json` for managed-application portal interfaces](https://learn.microsoft.com/en-us/azure/azure-resource-manager/managed-applications/create-uidefinition-overview). The existence of a reference UI definition does not establish that the published VM offer uses it or the accompanying ARM template. Treat the field tables below as a reference, not a confirmed description of the live wizard.

> **Note — VIVO configuration:** The reference template generates its own `customData`; do not replace it with a second cloud-init file through **Advanced → Custom data**. If the live wizard lacks the fields you need or behaves differently, stop and contact the publisher rather than assuming these instructions apply.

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

## Step 3 — VIVO Configuration

In the reference definition, the **VIVO Configuration** section passes these values to the ARM template. In that template, cloud-init writes `/etc/vivo/install.conf` and starts the first-boot script. The mapping for the published offer remains to be verified.

| Field | Recommendation |
|-------|----------------|
| **VIVO RDF Namespace** | Define the permanent RDF base URI, for example `https://vivo.myuniversity.edu/individual/`. It must begin with `http://` or `https://` and end with `/`. |
| **VIVO Administrator Email** | Use a controlled institutional email address. |
| **VIVO Language(s)** | Select the interface languages, for example `en_CA` and `fr_CA`. |
| **Enable RDF Language Filter** | Leave disabled initially unless RDF content is consistently language-tagged. |

> **Important:** The RDF namespace cannot be changed after real data has been loaded. Define it correctly before the first deployment.

> When the RDF language filter is enabled, VIVO displays only content tagged with one of the selected languages and hides untagged content.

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

### Template defaults

The following defaults apply only when an ARM deployment omits the corresponding parameter. Marketplace users should set the VIVO fields in the wizard:

| Parameter | Default |
|-----------|---------|
| `VIVO_NAMESPACE` | `http://vivo.example.org/individual/` |
| `VIVO_ADMIN_EMAIL` | `vivo_root@example.org` |
| `VIVO_LANGUAGES` | `en_US` |
| `VIVO_LANGUAGE_FILTER` | `false` |
| `TOMCAT_HEAP_MIN` | Computed from the selected VM size |
| `TOMCAT_HEAP_MAX` | Computed from the selected VM size |

> See [[Configuring-VIVO]] for post-deployment reconfiguration instructions.

### Tomcat heap sizing by VM size

The template calculates `TOMCAT_HEAP_MIN` and `TOMCAT_HEAP_MAX` from the selected VM's RAM. The formula used is:
- `TOMCAT_HEAP_MIN = RAM / 8`
- `TOMCAT_HEAP_MAX = RAM × 3/8`

| VM Size | RAM | `TOMCAT_HEAP_MIN` | `TOMCAT_HEAP_MAX` | Note |
|---------|-----|-------------------|-------------------|------|
| `Standard_D2s_v3` | 8 GB | `1g` | `3g` | ⚠️ Below Lyrasis minimum — testing only |
| `Standard_D4s_v3` / `D4as_v4` | 16 GB | `2g` | `6g` | ✅ Lyrasis recommended minimum |
| `Standard_D8s_v3` / `D8as_v4` | 32 GB | `4g` | `12g` | ✅ Recommended for production |
| `Standard_D16s_v3` | 64 GB | `8g` | `24g` | ✅ Large collections |

> The computed values are written to `/etc/vivo/install.conf`; do not add heap settings through Custom data.

---

## Step 4 — Review + Create

Review the resource group, region, VM size, disk, SSH restriction, namespace, administrator email, and language choices, then click **Create**. Azure will provision the VM and VIVO configures itself automatically on first boot. Allow 5–10 minutes before connecting.

The deployment creates a public IP with an Azure FQDN. Use the FQDN, not the IP address, to access VIVO because the TLS certificate is issued for that name.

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
git clone https://github.com/Cotechnoe/vivo-azure-marketplace-docs.git
cd vivo-azure-marketplace-docs
make diag IP=<vm-public-ip>
```

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `IP` | Yes | — | VM public IP address |
| `SSH_USER` | No | `azureuser` | SSH username |
| `SSH_KEY` | No | — | Path to SSH private key (uses ssh-agent if omitted) |

> See [[Post-Deployment-Verification#automated-diagnostic|Automated Diagnostic]] for the full list of checks and setup instructions.

The Marketplace deployment already assigns an Azure FQDN. If a VM was deployed outside the Marketplace template (for example by a test script), assign a DNS name with:

```bash
make set-dns IP=<vm-public-ip>
```

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `IP` | Yes | — | VM public IP address |
| `DNS` | No | auto-generated | DNS label prefix (e.g. `vivo-prod` → `vivo-prod.canadacentral.cloudapp.azure.com`) |

> See [[Post-Deployment-Verification#assign-a-dns-name|Assign a DNS Name]] for details.

Depending on the image release and deployment settings, first boot may attempt to obtain a Let's Encrypt certificate for the Azure FQDN. Issuance and its completion time are not guaranteed. Verify the certificate served before entering credentials. Use the following command to retry a failed initial request or to provision a certificate after assigning a DNS name outside the Marketplace template:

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
