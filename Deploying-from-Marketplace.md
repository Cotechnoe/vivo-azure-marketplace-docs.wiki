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
```

> **Important:** `VIVO_NAMESPACE` **cannot be changed after data is loaded**. Define it correctly before first boot.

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

> See [[Configuring-VIVO]] for post-deployment reconfiguration instructions.

---

## Step 4 — Review + Create

Review the summary and click **Create**. Azure will provision the VM and VIVO configures itself automatically on first boot. Allow **5–10 minutes** before connecting.

The ARM template automatically computes:
- Tomcat heap size (`TOMCAT_HEAP_MIN` / `TOMCAT_HEAP_MAX`) based on the selected VM size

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
