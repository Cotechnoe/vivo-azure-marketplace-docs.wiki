# Deploying VIVO from the Azure Marketplace

> 🇫🇷 Cette page est également disponible en français : [[fr_Deploying-from-Marketplace]]

This page describes the configuration steps of the Azure Marketplace deployment wizard.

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

---

## Step 3 — VIVO Configuration

| Field | Description | Example |
|-------|-------------|---------|
| **RDF Namespace** | Base URI for all VIVO entities. Must end with `/`. **Cannot be changed after data is loaded.** | `http://vivo.myuniversity.edu/individual/` |
| **Admin email** | Login for the VIVO administrator account | `vivo_root@myuniversity.edu` |
| **Language(s)** | One or more interface locales. First selected = default. | `en_US` |
| **Enable RDF Language Filter** | Filter RDF content by language tag | `No` (recommended) |

### Supported languages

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

### Language filter guidance

| Scenario | Language filter |
|----------|-----------------|
| Single-language deployment | `No` |
| Multilingual with untagged RDF | `No` |
| Multilingual with consistently tagged RDF | `Yes` |

> See [[Configuring-VIVO#internationalization-i18n]] for detailed i18n behavior.

---

## Step 4 — Review + Create

Review the summary and click **Create**. Azure will provision the VM and VIVO configures itself automatically on first boot. Allow **5–10 minutes** before connecting.

The ARM template automatically computes:
- Tomcat heap size (`TOMCAT_HEAP_MIN` / `TOMCAT_HEAP_MAX`) based on the selected VM size
- VIVO FQDN from project name + region (used for HTTPS / TLS)

---

## After deployment

Connect via SSH and verify:

```bash
sudo cat /etc/vivo/install.conf        # confirm configuration was applied
sudo cat /var/log/vivo-first-boot.log  # provisioning log
curl -sk https://localhost/ | grep -i vivo
```

> See [[Post-Deployment-Verification]] for a full checklist.

---

## References

- [[SSH-Connection]] — Generate and use your SSH key
- [[Post-Deployment-Verification]] — Health checks after deployment
- [[Configuring-VIVO]] — Namespace, i18n, and post-deployment changes
- [[Troubleshooting]] — Common issues and solutions
