# VIVO Knowledge Graph — Azure Marketplace Documentation

Welcome to the official documentation for **VIVO Knowledge Graph** deployed via the Microsoft Azure Marketplace.

> 🇫🇷 Cette page est également disponible en français : [[fr_Home]]

VIVO is an open-source research networking platform used by universities and research institutions to represent, manage, and share scholarly data as a semantic knowledge graph.

---

## Quick Start

VIVO is available directly from the [Microsoft Azure Marketplace](https://azuremarketplace.microsoft.com). Once deployed, follow these steps:

| Step | Description | Page |
|------|-------------|------|
| 1 | Deploy VIVO and fill in configuration parameters | [[_Deploying-from-Marketplace]] |
| 2 | Connect to the VM via SSH | [[_SSH-Connection]] |
| 3 | Verify services are running | [[_Post-Deployment-Verification]] |
| 3 | Confirm HTTPS certificate is active | [[_HTTPS-TLS-Certificate]] |
| 4 | Configure VIVO settings | [[_Configuring-VIVO]] |
| 5 | Load sample data to explore features | [[_Loading-Sample-Data]] |
| 6 | Explore the VIVO interface | [[_Exploring-VIVO]] |
| 7 | Troubleshoot common issues | [[_Troubleshooting]] |

---

## Architecture Overview

```
Internet (HTTPS 443 / HTTP 80)
        │
     nginx  ──  reverse proxy + Let's Encrypt TLS certificate (auto-provisioned)
        │
     Tomcat 9  (port 8080 — internal only)
        │
     VIVO application  (ROOT.war)
        │
     Apache Solr  (port 8983 — internal only)
        │
     /data  ──  Azure managed data disk  (TDB2 triplestore, Solr index, logs)
```

> **Security:** Ports **8080** (Tomcat) and **8983** (Solr) are blocked at the NSG level.
> Only ports **80** (HTTP → HTTPS redirect) and **443** (HTTPS) are publicly accessible.

---

## Deployment Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `adminUsername` | VM SSH administrator username | `azureuser` |
| `adminPublicKey` | SSH public key (OpenSSH format) | `ssh-ed25519 AAAA...` |
| `vmSize` | Azure VM size | `Standard_D2s_v3` |
| `dataDiskSizeGB` | Data disk size for VIVO storage | `64` |
| `sshSourceIP` | Allowed CIDR for SSH access | `203.0.113.0/32` or `*` |
| `vivoNamespace` | RDF base URI for VIVO entities | `http://vivo.myuniversity.edu/individual/` |
| `vivoAdminEmail` | VIVO administrator login email | `vivo_root@myuniversity.edu` |
| `vivoAdminPassword` | VIVO administrator password *(min. 12 chars)* | — |
| `vivoLanguages` | Supported locale(s) | `en_US` or `en_US,fr_CA` |
| `vivoLanguageFilter` | Enable RDF language filter | `false` |

---

## Wiki Pages

- [[_SSH-Connection]] — How to connect to the VM using a PEM key
- [[_Post-Deployment-Verification]] — Validate that all services are running correctly
- [[_HTTPS-TLS-Certificate]] — TLS certificate provisioning, Let's Encrypt, renewal, and custom certs
- [[_Configuring-VIVO]] — Update namespace, admin email, languages, and other settings
- [[_Loading-Sample-Data]] — Load the VIVO sample dataset (with and without i18n)
- [[_Exploring-VIVO]] — Navigate the interface, search, browse profiles, and use Site Admin
- [[_Troubleshooting]] — Common errors and their solutions
- [[_Support]] — Publisher and community support channels, contact information

---

## Available languages

The following pages are also available in French / Les pages suivantes sont également disponibles en français :

| Page | Français |
|------|----------|
| [[Home]] | [[fr_Home]] |
| [[_Deploying-from-Marketplace]] | [[fr_Deploying-from-Marketplace]] |
| [[_SSH-Connection]] | [[fr_SSH-Connection]] |
| [[_Post-Deployment-Verification]] | [[fr_Post-Deployment-Verification]] |
| [[_HTTPS-TLS-Certificate]] | [[fr_HTTPS-TLS-Certificate]] |
| [[_Configuring-VIVO]] | [[fr_Configuring-VIVO]] |
| [[_Loading-Sample-Data]] | [[fr_Loading-Sample-Data]] |
| [[_Exploring-VIVO]] | [[fr_Exploring-VIVO]] |
| [[_Troubleshooting]] | [[fr_Troubleshooting]] |
| [[_Support]] | [[fr_Support]] |

---

## Resources

- [VIVO Project](https://vivoweb.org/)
- [VIVO Documentation](https://wiki.lyrasis.org/display/VIVODOC)
- [Azure Marketplace](https://azuremarketplace.microsoft.com)
- [Support](https://github.com/Cotechnoe/vivo-azure-marketplace-docs/wiki/Support) — Contact publisher or VIVO community
