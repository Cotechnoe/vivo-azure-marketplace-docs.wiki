# Deploying VIVO from the Azure Marketplace

> 🇫🇷 Cette page est également disponible en français : [[Deploying from Marketplace fr]]

This page walks you through the configuration steps required to deploy VIVO from the Microsoft Azure Marketplace.

> **Two deployment paths exist.** The experience differs depending on whether you reach the creation wizard via the **Marketplace listing** (recommended) or directly via the **Azure portal** (preview mode). Both are described below.

---

## Path 1 — Marketplace wizard (recommended)

When you deploy VIVO from the [Microsoft Azure Marketplace](https://azuremarketplace.microsoft.com), the portal presents a customized wizard with dedicated steps. All VIVO-specific parameters are collected in a dedicated **VIVO Configuration** step — you do **not** need to touch the "Advanced" tab.

### Step 1 — Basics

| Field | Description | Example |
|-------|-------------|---------|
| **Admin username** | SSH login for the VM | `azureuser` |
| **SSH public key** | Paste your OpenSSH public key | `ssh-ed25519 AAAA...` |
| **Region** | Azure region for deployment | `Canada East` |

> To generate or retrieve your SSH public key, see [[SSH Connection]].

---

### Step 2 — VM Configuration

| Field | Description | Recommended |
|-------|-------------|-------------|
| **VM size** | Compute capacity | `Standard_D4s_v3` for production |
| **Data disk size (GB)** | Storage for TDB2, Solr, and logs | `64 GB` (production light) |
| **Allowed SSH source IP** | CIDR range for SSH access | Your IP (e.g. `203.0.113.42/32`) |

> Setting SSH source IP to `*` allows access from any IP — acceptable for testing but **not recommended for production**.

---

### Step 3 — VIVO Configuration

This is the key step. All fields here are written to `/etc/vivo/install.conf` and applied automatically on first boot.

| Field | Description | Example |
|-------|-------------|---------|
| **RDF Namespace** | Base URI for all VIVO entities. Must end with `/`. Cannot be changed after data is loaded. | `http://vivo.myuniversity.edu/individual/` |
| **Admin email** | Login for the VIVO administrator account | `vivo_root@myuniversity.edu` |
| **Language(s)** | One or more interface locales. First selected = default. Supported: `en_US`, `en_CA`, `fr_CA`, `de_DE`, `es`, `pt_BR`, `ru_RU`, `sr_Latn_RS`. **Use a space after each comma** when specifying multiple locales. | `en_US` or `en_US, fr_CA` |
| **Enable RDF Language Filter** | Filter RDF content by language tag | `No` (recommended unless multilingual RDF) |

#### Choosing the right language mode

| Scenario | Languages selection | Language filter |
|----------|--------------------|-----------------|
| Single-language institution | One locale (e.g. `en_US`) | `No` |
| Bilingual institution with tagged RDF data | Two locales (e.g. `en_US, fr_CA`) | `Yes` |
| Multilingual institution, untagged RDF | Multiple locales | `No` |

> See [[Configuring VIVO#internationalization-i18n]] for detailed i18n behavior.

---

### Step 4 — Review + Create

Review the summary and click **Create**. Azure will:

1. Provision the VM with the selected size and disk.
2. Inject the VIVO configuration as `cloud-init` custom data.
3. Run `/usr/local/bin/vivo-first-boot.sh` on the first boot.
4. Configure nginx, Tomcat, Solr, and VIVO automatically.

Allow **5–10 minutes** for the first-boot setup to complete before connecting.

---

## Path 2 — Azure portal in preview mode

When accessing the offer via the **preview** link in the Azure portal, the customized wizard is not shown. The portal displays the standard VM creation tabs: **Basics**, **Disks**, **Networking**, **Management**, **Monitoring**, **Advanced**, **Tags**.

In this mode, you must provide the VIVO configuration manually using the **Custom data** field under the **Advanced** tab.

### How Custom data works (per Microsoft documentation)

According to [Microsoft's documentation on custom data and cloud-init](https://learn.microsoft.com/en-us/azure/virtual-machines/custom-data):

> *Custom data is made available to the VM during first startup or setup, which is called provisioning.*

On Linux VMs using cloud-init (which is the case for this VIVO image), custom data is passed to the VM via `ovf-env.xml` and processed by cloud-init at first boot.

> **Base64 encoding:** When passing custom data through the Azure portal UI, the portal base64-encodes the content automatically. Paste the YAML block below as **plain text** — do not encode it manually.

### What to paste in the "Custom data" field

Navigate to **Advanced** tab → **Custom data** field. Copy the block below, replace the placeholder values, and paste as plain text.

```yaml
#cloud-config
write_files:
  - path: /etc/vivo/install.conf
    permissions: '0600'
    owner: root:root
    content: |
      VIVO_NAMESPACE=http://vivo.myuniversity.edu/individual/
      VIVO_ADMIN_EMAIL=vivo_root@myuniversity.edu
      ADMIN_USERNAME=azureuser
      DATA_DISK_SIZE_GB=64
      VIVO_LANGUAGES=en_US
      VIVO_LANGUAGE_FILTER=false
      TOMCAT_HEAP_MIN=2g
      TOMCAT_HEAP_MAX=6g
      VIVO_FQDN=vivo-<uniqueString>.<region>.cloudapp.azure.com
runcmd:
  - /usr/local/bin/vivo-first-boot.sh
```

> **Size limit:** Custom data cannot exceed **64 KB** (per Microsoft documentation). The above block is well within this limit.

#### Adapting the values

| Variable | How to set it |
|----------|--------------|
| `VIVO_NAMESPACE` | Your institution's RDF base URI — must end with `/` |
| `VIVO_ADMIN_EMAIL` | Email used to log into the VIVO admin interface |
| `ADMIN_USERNAME` | Must match the admin username set in the **Basics** tab |
| `DATA_DISK_SIZE_GB` | Must match the data disk size selected in the **Disks** tab |
| `VIVO_LANGUAGES` | Comma-separated list of supported locale codes (see table below). First code = default display language. **Use a space after each comma** (e.g. `en_US, fr_CA`). | `en_US` or `en_US, fr_CA` |
| `VIVO_LANGUAGE_FILTER` | `true` or `false` |
| `TOMCAT_HEAP_MIN` / `TOMCAT_HEAP_MAX` | See table below |

#### Supported locale codes

| Code | Language |
|------|----------|
| `en_US` | English (United States) |
| `en_CA` | English (Canada) |
| `fr_CA` | French (Canada) |
| `de_DE` | German |
| `es` | Spanish |
| `pt_BR` | Portuguese (Brazil) |
| `ru_RU` | Russian |
| `sr_Latn_RS` | Serbian (Latin, Serbia) |

> Source: [vivo-project/VIVO-languages](https://github.com/vivo-project/VIVO-languages) and [vivo-project/Vitro](https://github.com/vivo-project/Vitro/tree/main/webapp/src/main/webapp/i18n).

> **Important:** When specifying multiple locales, always include a space after each comma: `en_US, fr_CA` — not `en_US,fr_CA`. This is required by VIVO's `runtime.properties` parser.
| `VIVO_FQDN` | Leave as a placeholder for now — the actual FQDN is assigned by Azure after provisioning |

#### Heap values by VM size

Azure VM names encode the vCPU count directly: `Standard_**[Family]N**[a]s_vX` where **[Family]** is the series letter (`D`, `E`, `F`, etc.) and **N** is the number of vCPUs. The formula is the same regardless of family:

$$\text{TOMCAT\_HEAP\_MIN} = \frac{N}{2} \text{ GB} \qquad \text{TOMCAT\_HEAP\_MAX} = N \times 1.5 \text{ GB}$$

For example, `Standard_D4s_v3` has **N = 4** vCPUs → MIN = `2g`, MAX = `6g`.

| Series | VM size | vCPUs (N) | `TOMCAT_HEAP_MIN` (N ÷ 2) | `TOMCAT_HEAP_MAX` (N × 1.5) |
|--------|---------|:---------:|---------------------------|------------------------------|
| D — General Purpose | `Standard_D2s_v3` | 2 | `1g` | `3g` |
| D — General Purpose | `Standard_D4s_v3` / `Standard_D4as_v4` | 4 | `2g` | `6g` |
| D — General Purpose | `Standard_D8s_v3` / `Standard_D8as_v4` | 8 | `4g` | `12g` |
| D — General Purpose | `Standard_D16s_v3` | 16 | `8g` | `24g` |
| E — Memory Optimized | `Standard_E4s_v3` / `Standard_E4as_v4` | 4 | `2g` | `6g` |
| E — Memory Optimized | `Standard_E8s_v3` / `Standard_E8as_v4` | 8 | `4g` | `12g` |
| E — Memory Optimized | `Standard_E16s_v3` | 16 | `8g` | `24g` |
| F — Compute Optimized | `Standard_F4s_v2` | 4 | `2g` | `6g` |
| F — Compute Optimized | `Standard_F8s_v2` | 8 | `4g` | `12g` |
| F — Compute Optimized | `Standard_F16s_v2` | 16 | `8g` | `24g` |

> To find **N** for any VM name, locate the number immediately following the family letter (e.g., `D`, `E`, `F`). The optional `a` suffix (AMD CPU), `s` suffix (Premium Storage), and `_v3`/`_v4`/`_v5` version segment do not affect vCPU count. The formula applies equally to D, E, and F series.

### Common mistakes in preview mode

#### Mistake 1 — Entering VIVO parameters in the Tags tab

The Azure portal VM creation wizard has a **Tags** tab. It accepts key-value pairs and looks like a configuration form, which can lead to confusion.

**Azure Tags have nothing to do with VM configuration.** They are billing and organizational metadata — visible in your Azure subscription's cost reports and resource groups, but never passed to the VM at boot time. The VIVO provisioning script (`vivo-first-boot.sh`) never reads Azure tags.

- ✅ Use the **Advanced** tab → **Custom data** field to configure VIVO.
- ❌ The **Tags** tab is for billing labels such as `environment: production` or `team: research`.

#### Mistake 2 — Manually base64-encoding the cloud-init block

The Azure portal documentation mentions that custom data must be base64-encoded. This is true for direct API calls (e.g., ARM templates, Azure CLI), but **the portal UI encodes the content automatically**.

If you encode the YAML block manually before pasting it into the Custom data field, the portal will encode it a second time → the VM receives double-encoded data → cloud-init cannot parse it → VIVO provisioning silently fails.

- ✅ Paste the YAML block as **plain text** directly into the Custom data field.
- ❌ Do not run `base64` or any encoder on the content before pasting.

#### Mistake 3 — Pasting too much content

Azure enforces a hard **64 KB** limit on custom data. The cloud-init block shown on this page is well under 1 KB, so in practice this is only relevant if you significantly expand the block (e.g., embedding large certificates or scripts inline).

If the custom data exceeds 64 KB, Azure silently truncates or rejects it, and provisioning will fail without a clear error message.

---

## Verifying the configuration after deployment

Once the VM is running, connect via SSH and check that the configuration was applied:

```bash
# Verify install.conf was written
sudo cat /etc/vivo/install.conf

# Check first-boot log (cloud-init summary)
sudo journalctl -u cloud-final --no-pager | tail -30

# Check detailed first-boot provisioning log
sudo cat /var/log/vivo-first-boot.log

# Confirm VIVO is accessible
curl -sk https://localhost/ | grep -i vivo
```

> See [[Post-Deployment Verification]] for a full checklist.

---

## References

- [Microsoft — Custom data and cloud-init on Azure VMs](https://learn.microsoft.com/azure/virtual-machines/custom-data)
- [Microsoft — cloud-init support for VMs in Azure](https://learn.microsoft.com/azure/virtual-machines/linux/using-cloud-init)
- [[Configuring VIVO]] — Internationalization, namespace, and post-deployment changes
- [[Post-Deployment Verification]] — Health checks after deployment
- [[Troubleshooting]] — Common issues and solutions
