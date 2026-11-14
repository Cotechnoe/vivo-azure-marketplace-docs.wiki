# Configuring VIVO

> 🇫🇷 Cette page est également disponible en français : [[fr_Configuring-VIVO]]

In the reference ARM template, cloud-init writes `/etc/vivo/install.conf` and the first-boot script applies its settings to `runtime.properties`. The published offer's current wizard and image have not been independently checked against this template.

For Marketplace deployments, use the fields offered by the wizard; do not replace a template-generated **Custom data** payload with a second one. For a direct deployment of the reference ARM template, supply its parameters to that template; it generates its own `customData`. Other ARM templates or images can behave differently. See [[Deploying-from-Marketplace]].

---

## Key configuration file

```
/etc/vivo/install.conf
```

Example values from the reference template; actual contents depend on the deployed version:
```ini
VIVO_NAMESPACE=http://vivo.myuniversity.edu/individual/
VIVO_ADMIN_EMAIL=vivo_root@myuniversity.edu
VIVO_LANGUAGES=en_US
VIVO_LANGUAGE_FILTER=false
TOMCAT_HEAP_MIN=2g
TOMCAT_HEAP_MAX=6g
DATA_DISK_SIZE_GB=128
ADMIN_USERNAME=azureuser
```

---

## runtime.properties location

VIVO's main configuration file is located in the VIVO home directory:
```
/data/vivo/home/config/runtime.properties
```

> This is the `vivo_home_dir/config/runtime.properties` path referenced in the [official VIVO documentation](https://wiki.lyrasis.org/display/VIVODOC115x/Internationalization).

---

## Changing the VIVO namespace

The namespace is a permanent identifier for your institution's RDF entities.
**It should be set correctly before adding any data.**

To update it:
```bash
sudo sed -i 's|^Vitro.defaultNamespace.*|Vitro.defaultNamespace = http://vivo.myuniversity.edu/individual/|' \
  /data/vivo/home/config/runtime.properties
sudo systemctl restart tomcat
```

---

## VIVO administrator password

See [[Post-Deployment-Verification#first-vivo-administrator-login]] for the version-dependent first-login procedure. Confirm the instructions for your deployed image and change any initial or default password immediately. Do not rely on the SPARQL administration page as a password-reset procedure.

---

## TLS Certificate (Let's Encrypt)

Let's Encrypt behavior depends on the image release and deployment path. When automatic provisioning is configured for the image, first boot attempts a certificate request for the deployment FQDN; issuance and completion time are not guaranteed. Follow [[Deploying-from-Marketplace]] for the supported way to configure the FQDN for your deployment.

**Prerequisites:**
- The FQDN must resolve to the VM's public IP before the ACME HTTP-01 challenge.
- Port 80 must be reachable from the internet (the ARM template adds this NSG rule automatically).
- If the request fails, the image's fallback certificate may remain active. Verify the certificate served for the FQDN before entering credentials.

> Check the renewal mechanism and its active state for the image version in use. See [[HTTPS-TLS-Certificate]] for verification and recovery steps.

---

## Internationalization (i18n)

VIVO supports two language modes, controlled by `VIVO_LANGUAGES` and `VIVO_LANGUAGE_FILTER` in `/etc/vivo/install.conf`.

### Configuration parameters

| Variable | Default | Description |
|----------|---------|-------------|
| `VIVO_LANGUAGES` | `en_US` | Comma-separated list of locale codes (e.g. `en_US,fr_CA`) |
| `VIVO_LANGUAGE_FILTER` | `false` | Filter RDF data to active locale only (`true` / `false`) |

### Mode 1 — Single locale (one value in `VIVO_LANGUAGES`)

The UI is locked to the specified locale — no language selector is shown.

```properties
# /data/vivo/home/config/runtime.properties (set automatically on first boot)
languages.forceLocale = en_US
RDFService.languageFilter = false
```

Use this mode when your instance serves a single-language audience.

### Mode 2 — Multi-locale (two or more values in `VIVO_LANGUAGES`)

A language selector appears in the VIVO interface. The first locale in the list is the default.

```properties
# /data/vivo/home/config/runtime.properties (set automatically on first boot)
languages.selectableLocales = en_US, fr_CA
RDFService.languageFilter = true
```

Use this mode when your RDF data contains `rdfs:label` values in multiple languages and you want users to switch between them.

### RDF language filter (`RDFService.languageFilter`)

When enabled (`true`), VIVO filters RDF triples to display only values matching the user's active locale. If no exact match is found, VIVO falls back to the closest matching language tag.

Set it to `false` if your data is not consistently tagged with language literals — untagged strings will always be shown regardless of locale.

> **Note:** Locale codes use an **underscore** in `runtime.properties` (`fr_CA`) but a **hyphen** in RDF data files (`@fr-CA`). This is standard Java i18n behaviour.

### Supported locales

This Marketplace image ships with language packs for:

| Locale code | Language |
|-------------|----------|
| `en_US` | English (United States) |
| `en_CA` | English (Canada) |
| `fr_CA` | French (Canada) |
| `de_DE` | German |
| `es` | Spanish |
| `pt_BR` | Portuguese (Brazil) |
| `ru_RU` | Russian |
| `sr_Latn_RS` | Serbian (Latin, Serbia) |

> Source: [vivo-project/VIVO-languages](https://github.com/vivo-project/VIVO-languages) and [vivo-project/Vitro i18n](https://github.com/vivo-project/Vitro/tree/main/webapp/src/main/webapp/i18n).

For other locales, see [Creating new language files](https://wiki.lyrasis.org/display/VIVODOC115x/Internationalization) in the official VIVO documentation.

### Changing language settings after deployment

Edit `runtime.properties` directly on the VM:

**Switch to single locale:**
```bash
sudo sed -i \
  -e 's|^languages\.selectableLocales|#languages.selectableLocales|' \
  -e 's|^#\?languages\.forceLocale.*|languages.forceLocale = en_US|' \
  -e 's|^RDFService\.languageFilter.*|RDFService.languageFilter = false|' \
  /data/vivo/home/config/runtime.properties
sudo systemctl restart tomcat
```

**Switch to multi-locale:**
```bash
sudo sed -i \
  -e 's|^languages\.forceLocale|#languages.forceLocale|' \
  -e 's|^#\?languages\.selectableLocales.*|languages.selectableLocales = en_US, fr_CA|' \
  -e 's|^RDFService\.languageFilter.*|RDFService.languageFilter = true|' \
  /data/vivo/home/config/runtime.properties
sudo systemctl restart tomcat
```

**Verify current i18n settings:**
```bash
grep -E "languageFilter|forceLocale|selectableLocales" \
  /data/vivo/home/config/runtime.properties
```

---

## References

- [VIVO 1.15.x — Internationalization](https://wiki.lyrasis.org/display/VIVODOC115x/Internationalization) (LYRASIS wiki)
- [Enabling Interface Languages in VIVO as an Administrator](https://wiki.lyrasis.org/display/VIVODOC115x/Enabling+Interface+Languages+in+VIVO+as+an+Administrator)
- [Using VIVO's i18n Features](https://wiki.lyrasis.org/display/VIVODOC115x/Using+VIVO%27s+Internationalization+%28i18n%29+Features)
