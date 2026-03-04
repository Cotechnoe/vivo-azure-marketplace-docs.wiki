# Deploying from the Azure Portal

This guide walks you through deploying a VIVO Knowledge Graph VM using the ARM template via the Azure Portal.

> **Important:** Do NOT use the standard "Create a virtual machine" button in the Azure Portal.
> That flow does not pass `customData` to the VM — VIVO will not be configured and the first-boot script will fail.
> Always use the **Custom deployment** method described below.

---

## Prerequisites

| Requirement | Details |
|-------------|---------|
| Azure subscription | `Contributor` role on the target resource group |
| VM image | Published in Azure Compute Gallery |
| SSH key pair | Generated locally (OpenSSH format) |

Generate an SSH key pair if you don't have one:
```bash
ssh-keygen -t ed25519 -C "vivo-deploy" -f ~/.ssh/vivo-key
cat ~/.ssh/vivo-key.pub   # copy this value into adminPublicKey
```

---

## Step 1 — Open Custom Deployment

1. In the Azure Portal, search for **"Deploy a custom template"**
2. Click **Deploy a custom template**
3. Click **Build your own template in the editor**

## Step 2 — Load the Template

1. Click **Load file**
2. Select `arm/mainTemplate.json` from the `vivo-marketplace` repository
3. Click **Save**

## Step 3 — Fill in the Parameters

### Infrastructure

| Parameter | Description | Default |
|-----------|-------------|---------|
| **Resource Group** | Target resource group (new or existing) | — |
| **Region** | Azure region | Resource group location |
| **Admin Username** | VM SSH username | `azureuser` |
| **Admin Public Key** | SSH public key (OpenSSH) | — |
| **Vm Size** | Azure VM size | `Standard_D2s_v3` |
| **Data Disk Size GB** | Storage for VIVO data | `64` |
| **Ssh Source IP** | CIDR allowed for SSH | `*` |
| **Image Id** | Full image resource ID from Compute Gallery | — |

### VIVO Configuration

| Parameter | Description | Example |
|-----------|-------------|---------|
| **Vivo Namespace** | RDF base URI *(must end with `/`)* | `http://vivo.myuniversity.edu/individual/` |
| **Vivo Admin Email** | VIVO admin login | `vivo_root@myuniversity.edu` |
| **Vivo Admin Password** | VIVO admin password *(min. 12 chars)* | — |
| **Vivo Languages** | Locale(s) | `en_US` or `en_US,fr_ca` |
| **Vivo Language Filter** | Enable language filter | `false` |
| **Project Name** | Resource name prefix *(max 12 chars)* | `vivo` |

## Step 4 — Review and Deploy

1. Click **Review + create**
2. Verify the summary — ensure no validation errors
3. Click **Create**
4. Deployment takes approximately **5–10 minutes**

---

## After Deployment

The deployment outputs include:
- **publicIPAddress** — public IP of your VIVO instance
- **fqdn** — fully qualified domain name
- **vivoURL** — direct link: `https://<fqdn>`
- **sshCommand** — ready-to-use SSH command

See [[Post-Deployment Verification]] to confirm everything is running.
