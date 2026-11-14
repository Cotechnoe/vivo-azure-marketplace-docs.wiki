# Quick Start Evaluation

> 🇫🇷 Cette page est également disponible en français : [[fr_Quick-Start-Evaluation]]

Use this guide to confirm that the VIVO Azure Marketplace offer deploys and opens successfully. It creates a temporary evaluation environment, not a production service.

> Use the complete [[Deploying-from-Marketplace]] guide when you plan to keep the instance or load institutional data.

> **Estimated time:** Allow 20 to 30 minutes with an active Azure subscription. Creating or verifying a new Azure account can take longer.

---

## Before you start

### 1. Create an Azure account and subscription

1. Create a [Microsoft account](https://account.microsoft.com/account) if you do not already have one.
2. Go to [Azure Free](https://azure.microsoft.com/free/) and create an Azure account. The sign-up process creates or activates an Azure subscription; it may ask for identity and payment verification.
3. Sign in to the [Azure portal](https://portal.azure.com/) and confirm that you can select an active subscription.

Creating the VM, public IP address, and managed disk can incur Azure charges after any free credit or trial period. Review the pricing and subscription terms shown during sign-up before continuing.

### 2. Diagnose access for an existing account

If you have just created a personal Azure account, continue to the next step. For an existing subscription or organization account, check the following in the Azure portal:

1. Open **Subscriptions** and confirm that the subscription you intend to use is active.
2. If the subscription is not listed, open the account menu, select **Switch directory**, then check the subscriptions available in the correct directory.
3. Open the intended subscription or resource group, then **Access control (IAM)** and **View my access**. You need the **Contributor** or **Owner** role at that scope.

If the subscription is disabled, missing from the correct directory, or neither role is assigned, ask its administrator to grant you **Contributor** access to the resource group or subscription.

### 3. Prepare SSH access

In the Marketplace wizard, use **Generate new key pair** when that option is available. Download the private key file when prompted and keep it in a safe location: Azure cannot download it again later.

If the wizard only asks you to paste an SSH public key, create one first by following [[SSH-Connection]].

### 4. Plan cleanup

Plan to delete the evaluation resource group when you are finished. Deleting the group removes its VM, public IP address, managed disk, and related charges.

Do not load real institutional data into this environment. The `Standard_D2s_v3` VM and 64 GB data disk below are intended for testing only.

## Step 1 — Open the offer

Open **VIVO Knowledge Graph** in the [Microsoft Azure Marketplace](https://marketplace.microsoft.com/en-us/product/cotechnoe.vivo-research-profiles?tab=Overview) and select **Create**.

## Step 2 — Complete the essential fields

The following values correspond to the reference template and are suggestions for evaluation. The live wizard has not been independently checked against that template; confirm the fields and selected image version before deployment. If a necessary field is missing or differs, stop and contact the publisher.

| Section | Field | Evaluation value |
|---------|-------|------------------|
| Basics | Resource group | Create a new, clearly named evaluation resource group, for example `rg-vivo-evaluation`. |
| Basics | Admin username and SSH authentication | Use an account name you control. Select **Generate new key pair** when available, then download and keep the private key file. Otherwise, paste an existing OpenSSH public key. |
| VM Configuration | VM size | `Standard_D2s_v3` |
| VM Configuration | Data disk size | `64 GB` |
| VM Configuration | Allowed SSH source IP | Your current public IP with `/32`, for example `203.0.113.42/32`. |
| VIVO Configuration | VIVO RDF Namespace | A temporary, unique URI, for example `https://vivo-evaluation.example.org/individual/`. |
| VIVO Configuration | VIVO Administrator Email | An email address you can access. |
| VIVO Configuration | VIVO Language(s) | Select one language, such as `en_US`. |
| VIVO Configuration | Enable RDF Language Filter | Leave disabled. |

Do not replace a template-generated cloud-init configuration through **Advanced → Custom data**. The reference ARM template generates its own first-boot configuration; its correspondence with the published offer remains to be verified.

## Step 3 — Create and wait

Review the deployment and select **Create**. Allow 5 to 10 minutes after Azure reports that deployment is complete: the VM still needs to initialize VIVO, Solr, Tomcat, and nginx.

## Step 4 — Open VIVO

Find the Azure FQDN created for the VM, then open:

```
https://<azure-fqdn>/
```

Use the FQDN rather than the public IP address. Depending on the image release and deployment settings, first boot may attempt to provision a TLS certificate for that name, but issuance and its completion time are not guaranteed. Verify the certificate before entering credentials; if it is untrusted, do not bypass the warning and follow [[HTTPS-TLS-Certificate]].

Seeing the VIVO home page confirms the basic deployment path is working. For a service-level check, follow [[Post-Deployment-Verification]].

## Step 5 — Delete the evaluation environment

When you are finished, delete the evaluation resource group in the Azure portal. This removes the VM, public IP address, managed disk, and related resources, and stops further charges.

## Next steps

- Use [[Deploying-from-Marketplace]] for a production-oriented deployment, sizing, and security configuration.
- Use [[Loading-Sample-Data]] only after you decide to keep a non-production environment for further exploration.