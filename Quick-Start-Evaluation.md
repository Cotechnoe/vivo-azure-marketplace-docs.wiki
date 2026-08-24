# Quick Start Evaluation

> 🇫🇷 Cette page est également disponible en français : [[fr_Quick-Start-Evaluation]]

Use this guide to confirm that the VIVO Azure Marketplace offer deploys and opens successfully. It creates a temporary evaluation environment, not a production service.

> Use the complete [[Deploying-from-Marketplace]] guide when you plan to keep the instance or load institutional data.

---

## Before you start

- Have an Azure subscription that can create a resource group, VM, public IP address, and managed disk.
- Have an SSH public key. See [[SSH-Connection]] if you need to create one.
- Plan to delete the resource group when the evaluation is complete to stop Azure charges.

Do not load real institutional data into this environment. The `Standard_D2s_v3` VM and 64 GB data disk below are intended for testing only.

## Step 1 — Open the offer

Open **VIVO Knowledge Graph** in the [Microsoft Azure Marketplace](https://azuremarketplace.microsoft.com) and select **Create**.

## Step 2 — Complete the essential fields

Use these values in the Marketplace wizard:

| Section | Field | Evaluation value |
|---------|-------|------------------|
| Basics | Resource group | Create a new, clearly named evaluation resource group, for example `rg-vivo-evaluation`. |
| Basics | Admin username and SSH public key | Use an account and SSH key you control. |
| VM Configuration | VM size | `Standard_D2s_v3` |
| VM Configuration | Data disk size | `64 GB` |
| VM Configuration | Allowed SSH source IP | Your current public IP with `/32`, for example `203.0.113.42/32`. |
| VIVO Configuration | VIVO RDF Namespace | A temporary, unique URI, for example `https://vivo-evaluation.example.org/individual/`. |
| VIVO Configuration | VIVO Administrator Email | An email address you can access. |
| VIVO Configuration | VIVO Language(s) | Select one language, such as `en_US`. |
| VIVO Configuration | Enable RDF Language Filter | Leave disabled. |

Do not add a cloud-init file through **Advanced → Custom data**. The Marketplace template generates the required first-boot configuration from the wizard fields.

## Step 3 — Create and wait

Review the deployment and select **Create**. Allow 5 to 10 minutes after Azure reports that deployment is complete: the VM still needs to initialize VIVO, Solr, Tomcat, and nginx.

## Step 4 — Open VIVO

Find the Azure FQDN created for the VM, then open:

```
https://<azure-fqdn>/
```

Use the FQDN rather than the public IP address. The initial boot process attempts to provision the TLS certificate for that name. If HTTPS is not ready, wait a few minutes and then follow [[HTTPS-TLS-Certificate]].

Seeing the VIVO home page confirms the basic deployment path is working. For a service-level check, follow [[Post-Deployment-Verification]].

## Step 5 — Delete the evaluation environment

When you are finished, delete the evaluation resource group in the Azure portal. This removes the VM, public IP address, managed disk, and related resources, and stops further charges.

## Next steps

- Use [[Deploying-from-Marketplace]] for a production-oriented deployment, sizing, and security configuration.
- Use [[Loading-Sample-Data]] only after you decide to keep a non-production environment for further exploration.