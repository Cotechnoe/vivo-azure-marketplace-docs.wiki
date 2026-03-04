# Configuring VIVO

VIVO configuration is injected at deployment time via ARM template parameters.
The values are written to `/etc/vivo/install.conf` and applied to `runtime.properties` on first boot.

---

## Key configuration file

```
/etc/vivo/install.conf
```

Contains:
```ini
VIVO_NAMESPACE=http://vivo.myuniversity.edu/individual/
VIVO_ADMIN_EMAIL=vivo_root@myuniversity.edu
VIVO_ADMIN_PASSWORD=<your-password>
VIVO_LANGUAGES=en_US
VIVO_LANGUAGE_FILTER=false
DATA_DISK_SIZE_GB=64
ADMIN_USERNAME=azureuser
```

---

## runtime.properties location

VIVO's main configuration file is located at:
```
/opt/tomcat/webapps/ROOT/WEB-INF/resources/runtime.properties
```

---

## Changing the VIVO namespace

The namespace is a permanent identifier for your institution's RDF entities.
**It should be set correctly before adding any data.**

To update it:
```bash
sudo sed -i 's|^Vitro.defaultNamespace.*|Vitro.defaultNamespace = http://vivo.myuniversity.edu/individual/|' \
  /opt/tomcat/webapps/ROOT/WEB-INF/resources/runtime.properties
sudo systemctl restart tomcat
```

---

## Changing the admin password

1. Log in to VIVO at `https://<public-ip>/`
2. Click on your name (top right) → **Edit profile**
3. Update the password field

Or reset it via the VIVO admin interface at `https://<public-ip>/admin/sparql`.

---

## Language configuration

Single language (force locale):
```properties
languages.forceLocale = en_US
```

Multi-language (language selector enabled):
```properties
languages.selectableLocales = en_US, fr_CA
```

After editing `runtime.properties`, restart Tomcat:
```bash
sudo systemctl restart tomcat
```
