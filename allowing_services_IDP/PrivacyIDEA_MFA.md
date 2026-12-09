# MFA for Shibboleth IdP v5 with privacyIDEA (Ubuntu 24.04)

Step-by-step guide to add a second factor (TOTP, push, passkey and others) to a Shibboleth IdP v5 using a **privacyIDEA** authentication server and the official **privacyIDEA Shibboleth plugin**.

This guide follows on from [version_v5_shobboleth_step_by_step.md](../shibboleth_IDP/version_v5_shobboleth_step_by_step.md) (Jetty 12 behind Apache 2). Run all commands as **root** (`sudo -i`). Replace `idp.YOUR-DOMAIN.ac.lk` and `pi.YOUR-DOMAIN.ac.lk` with your own host names.

**Tested with:** Ubuntu 24.04, Shibboleth IdP 5.x, Jetty 12.1 (`ee11`) behind Apache 2.4, privacyIDEA 3.14.1, privacyIDEA Shibboleth plugin v1.3.0, TOTP token, LDAP users.

## 0. How it works

The IdP still checks the username and password against LDAP. The plugin then sends the username and the one-time code to privacyIDEA, which validates the token.

```
User -> SP -> Shibboleth IdP --(1) password--> LDAP
                  |
                  +--(2) OTP / push / passkey--> privacyIDEA --(user lookup)--> LDAP
```

Login order (Shibboleth MFA flow): `authn/Password` (LDAP) first, then `authn/privacyIDEA`.

### Versions

- **Plugin v1.3.0** is the stable release for IdP 5 (download the IdP 5 `.zip`; since v1.1.0 there are separate files for IdP 4 and IdP 5).
- **v1.4.0dev0** is a pre-release; it adds token selection and "remember device" but needs privacyIDEA 3.14 or newer.
- Releases: https://github.com/privacyidea/shibboleth-plugin/releases
- Plugin documentation and examples: https://github.com/privacyidea/shibboleth-plugin

### Deployment options

| Layout | Notes |
| ------ | ----- |
| **privacyIDEA on its own server (recommended)** | No port or certificate conflicts, independent upgrades. Use section 2 only for the server itself. |
| **privacyIDEA on the same server as the IdP** | Works, but read section 3 carefully: the `privacyidea-apache2` package takes over Apache and breaks the IdP site unless you fix it. This guide uses port **9443** for privacyIDEA and keeps the IdP on 443. |

## 1. Prerequisites

- A working IdP v5 that already logs users in with LDAP (test with `https://sp-test.liaf.ac.lk` before adding MFA).
- Ubuntu 24.04 for the privacyIDEA server: 2 vCPU, 2 GB RAM, 20 GB disk.
- Two DNS names pointing to the server(s): `idp.YOUR-DOMAIN.ac.lk` and `pi.YOUR-DOMAIN.ac.lk`.
- Accurate time (chrony): TOTP depends on it.
- A read-only LDAP bind account for privacyIDEA.
- Ports: 443 (IdP), 9443 (privacyIDEA when on the same server) or 443 (separate server), 80 for certificate issuing.

### 1.1 Check the base IdP guide for these two known problems

**a) Persistent ID data source name.** Section 6.3 of the base guide defines the data source as `MyDataSource` in `global.xml`, but the persistent ID bean in `saml-nameid.xml` refers to `idp.JDBC.PersistentDataSource`. The IdP then fails to load `NameIdentifierGenerationService` (`No bean named 'idp.JDBC.PersistentDataSource' available`). Fix:

```bash
cd /opt/shibboleth-idp
grep -n "dataSource-ref" conf/saml-nameid.xml
sed -i 's/idp\.JDBC\.PersistentDataSource/MyDataSource/' conf/saml-nameid.xml
grep -n 'id="MyDataSource"' conf/global.xml
```

**b) LDAP certificate file name.** The guide uses `credentials/ldap_server.crt` (underscore). If the log shows `could not decode CertificateFile ... ldap-server.crt` (hyphen), make the file name in the configuration and on disk match:

```bash
grep -rn "ldap[-_]server.crt" /opt/shibboleth-idp/conf/
ls -l /opt/shibboleth-idp/credentials/ | grep -i ldap
```

After either fix: `systemctl restart jetty-idp` and check `logs/idp-process.log` for `ERROR` lines.

## 2. Install privacyIDEA on Ubuntu 24.04

### 2.1 System preparation

```bash
apt update && apt upgrade -y
apt install -y wget gnupg2 ca-certificates software-properties-common chrony ufw
hostnamectl set-hostname pi.YOUR-DOMAIN.ac.lk
systemctl enable --now chrony
timedatectl          # System clock synchronized: yes
```

### 2.2 Add the NetKnights repository (verify the key)

```bash
cd /root
wget https://lancelot.netknights.it/NetKnights-Release.asc
gpg --import --import-options show-only --with-fingerprint NetKnights-Release.asc
```

The fingerprint must be `0940 4ABB EDB3 586D EDE4 AD22 00F7 0D62 AE25 0082`. Only then:

```bash
mv NetKnights-Release.asc /etc/apt/trusted.gpg.d/
add-apt-repository http://lancelot.netknights.it/community/noble/stable
apt update
```

### 2.3 Install and create the admin

```bash
apt install -y privacyidea-apache2
pi-manage admin add admin -e admin@YOUR-DOMAIN.ac.lk
```

(`privacyidea-nginx` is available if you prefer nginx.) The package may ask database questions: choose automatic configuration and store the passwords safely.

Check the version: `apt policy privacyidea | head -5`.

## 3. Apache when privacyIDEA and the IdP share one server

Skip this section if privacyIDEA runs on its own server (then just follow section 4 on that server).

The `privacyidea-apache2` package **disables the other Apache sites** and installs its own site on port 443. Symptoms: the IdP name shows the privacyIDEA login, or after moving privacyIDEA, `curl` to the IdP gives `wrong version number` (Apache answers plain HTTP on 443 because no SSL site is enabled).

### 3.1 Move privacyIDEA to port 9443

```bash
systemctl stop apache2
vi /etc/apache2/ports.conf
```

`ports.conf` must contain **both** 443 (IdP) and 9443 (privacyIDEA), and 80 if the IdP site uses it:

```apache
Listen 80

<IfModule ssl_module>
    Listen 443
    Listen 9443
</IfModule>

<IfModule mod_gnutls.c>
    Listen 443
    Listen 9443
</IfModule>
```

Do **not** replace 443 by 9443; the IdP proxy needs 443.

### 3.2 Give the privacyIDEA site its own name and port

In `/etc/apache2/sites-available/privacyidea.conf`:

```apache
<VirtualHost *:9443>
    ServerName pi.YOUR-DOMAIN.ac.lk
    ...
```

Comment out the stock port-80 redirect block in that file (`<VirtualHost _default_:80> ... </VirtualHost>`). It would redirect every unmatched host to port 443 (the IdP) and break Let's Encrypt challenges.

### 3.3 Re-enable the IdP site(s)

```bash
ls -l /etc/apache2/sites-available/ /etc/apache2/sites-enabled/
a2ensite idp idp-ssl            # use your real file names from the base guide
apache2ctl configtest && systemctl restart apache2
apache2ctl -S
ss -tlnp | grep -E ':(80|443|9443)\s'
```

Expected: a `*:443` entry for `idp.YOUR-DOMAIN.ac.lk` and a `*:9443` entry for `pi.YOUR-DOMAIN.ac.lk`.

```bash
curl -skI --resolve idp.YOUR-DOMAIN.ac.lk:443:127.0.0.1 https://idp.YOUR-DOMAIN.ac.lk/idp/shibboleth | head -3
curl -skI https://pi.YOUR-DOMAIN.ac.lk:9443/ | head -3      # 302 to /app/v2/ is normal
ufw allow 9443/tcp
```

> `/opt/shibboleth-idp/bin/status.sh` may print a "302 Found" page when Apache redirects port 80 to HTTPS. This is not an error. `/idp/status` is restricted to localhost by `access-control.xml`, so requests that arrive through Apache from the server's public IP are denied by design (`AccessByIPAddress ... Denied`).

## 4. Valid TLS certificate for privacyIDEA (required)

The plugin runs with `privacyidea.verify_ssl = true`. A **self-signed** certificate makes Java refuse the connection, so the OTP is never checked. The page just does nothing after you submit the code, while `curl -k` to privacyIDEA works. Check:

```bash
curl -sv https://pi.YOUR-DOMAIN.ac.lk:9443/ 2>&1 | grep -Ei "SSL certificate|issuer|subject|verify|unable"
```

`SSL certificate problem: self-signed certificate` means you need this step.

```bash
apt install -y certbot
certbot certonly --webroot -w /var/www/html -d pi.YOUR-DOMAIN.ac.lk -m admin@YOUR-DOMAIN.ac.lk --agree-tos --no-eff-email
```

If the webroot method fails (no port-80 site for this name), use:

```bash
certbot certonly --standalone -d pi.YOUR-DOMAIN.ac.lk --pre-hook "systemctl stop apache2" --post-hook "systemctl start apache2"
```

Then in `/etc/apache2/sites-available/privacyidea.conf` change only the certificate lines (and comment out any `SSLCertificateChainFile`):

```apache
SSLCertificateFile    /etc/letsencrypt/live/pi.YOUR-DOMAIN.ac.lk/fullchain.pem
SSLCertificateKeyFile /etc/letsencrypt/live/pi.YOUR-DOMAIN.ac.lk/privkey.pem
```

```bash
apache2ctl configtest && systemctl reload apache2
curl -sI https://pi.YOUR-DOMAIN.ac.lk:9443/ | head -3        # no -k: must work

cat > /etc/letsencrypt/renewal-hooks/deploy/reload-apache.sh << 'EOF'
#!/bin/sh
systemctl reload apache2
EOF
chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-apache.sh
certbot renew --dry-run
```

For an internal CA instead, import the CA into the Java trust store used by the IdP (then restart `jetty-idp`):

```bash
keytool -importcert -alias pi -file pi-ca.crt -cacerts -storepass changeit -noprompt \
  -keystore /usr/lib/jvm/java-17-amazon-corretto/lib/security/cacerts
```

## 5. Connect LDAP and enroll a token in privacyIDEA

In the web UI (`https://pi.YOUR-DOMAIN.ac.lk[:9443]`), log in as the admin you created.

### 5.1 LDAP resolver

If you use LDAPS or STARTTLS, first copy your LDAP CA certificate and restart Apache:

```bash
cp ldap-ca.crt /etc/privacyidea/ldap-ca.crt
systemctl restart apache2
```

**Users > Resolvers > New Resolver > LDAP** (OpenLDAP example):

- Resolver name: `learn_ldap`
- Server URI: `ldaps://ldap.YOUR-DOMAIN.ac.lk:636`, verify TLS: on
- Bind DN / password: the read-only service account
- Base DN: `ou=people,dc=YOUR-DOMAIN,dc=ac,dc=lk`
- Loginname attribute: `uid` (must match the login name used on the IdP)
- Search filter: `(&(uid=*)(objectClass=inetOrgPerson))`
- UID type: `entryUUID` (`objectGUID` for Active Directory)
- Attribute mapping: `{ "phone": "telephoneNumber", "mobile": "mobile", "email": "mail", "surname": "sn", "givenname": "givenName" }`

Use **Test Connection**, then **Save**.

### 5.2 Realm

**Users > Realms**: create realm `learn` with resolver `learn_ldap` (priority 1). **Users > Overview** must list your LDAP users.

### 5.3 Enroll a test token

**Tokens > Enroll Token**: type TOTP, assign it to a test user in realm `learn`, scan the QR code with an authenticator app.

### 5.4 Test the API directly

```bash
curl -s -d "user=TESTUSER" -d "realm=learn" -d "pass=123456" https://pi.YOUR-DOMAIN.ac.lk:9443/validate/check
```

Replace `123456` with the current code. `"authentication": "ACCEPT"` and `"value": true` mean the token works. A code can be used only once. If the token has a PIN, type PIN followed by the code.

## 6. Configure the Shibboleth IdP

### 6.1 Back up

```bash
cp -a /opt/shibboleth-idp/conf /root/idp-conf-backup-$(date +%F)
```

### 6.2 Enable the MFA module

```bash
/opt/shibboleth-idp/bin/module.sh -l | grep -i authn.MFA
/opt/shibboleth-idp/bin/module.sh -e idp.authn.MFA        # only if it is not enabled
```

### 6.3 Install the privacyIDEA plugin

`privacyidea.properties` alone does nothing: the `authn/privacyIDEA` flow, its libraries and its pages come from the plugin package. `plugin.sh -l` must list the plugin after this step.

Download from https://github.com/privacyidea/shibboleth-plugin/releases (v1.3.0): the IdP 5 `.zip` and its `.asc` signature. Verify the signature (release key fingerprint `7F46 FEBB BCDB DDC6 B403 B55E A180 2B18 C41F F379`):

```bash
gpg --keyserver keys.openpgp.org --recv-keys 7F46FEBBBCDBDDC6B403B55EA1802B18C41FF379
gpg --verify idp-plugin-privacyIDEA-1.3.0.zip.asc idp-plugin-privacyIDEA-1.3.0.zip
```

Move any `privacyidea.properties` you wrote by hand out of the way (the installer writes its own), then install. The option is **`--noCheck`** (capital C, no hyphen):

```bash
mv /opt/shibboleth-idp/conf/authn/privacyidea.properties /root/privacyidea.properties.mine 2>/dev/null
export JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
/opt/shibboleth-idp/bin/plugin.sh -i /root/idp-plugin-privacyIDEA-1.3.0.zip --noCheck
/opt/shibboleth-idp/bin/plugin.sh -l
/opt/shibboleth-idp/bin/module.sh -l | grep -i privacy
/opt/shibboleth-idp/bin/module.sh -e idp.authn.privacyIDEA      # only if it is shown as disabled
```

Without `--noCheck`, `plugin.sh` looks for `<file>.zip.asc` next to the zip and fails with `Could not find signature for distribution` when it is absent. A typo such as `--no-check` is treated as a file name and gives the same error.

### 6.4 `conf/authn/privacyidea.properties`

```properties
privacyidea.server_url = https://pi.YOUR-DOMAIN.ac.lk:9443
privacyidea.realm = learn
privacyidea.verify_ssl = true
privacyidea.authentication_flow = default
```

- Use `https://pi.YOUR-DOMAIN.ac.lk` (no port) if privacyIDEA runs on its own server on 443.
- `realm` must be the privacyIDEA realm name.
- Add `privacyidea.service_name` and `privacyidea.service_pass` only for the `triggerChallenge` or `tokenSelection` flows.
- Keep `verify_ssl = true` in production. Add `privacyidea.debug = true` only while troubleshooting.
- The installer may leave `privacyidea.properties.idpnew-*` and a `privacyidea2.properties` template. Delete the `.idpnew-*` file when you are done. If the IdP log reports `Duplicate properties were detected: privacyidea.*`, the same keys are active in more than one loaded file: keep one active definition (comment out the other) and check `idp.additionalProperties` in `conf/idp.properties` for repeated entries.

### 6.5 `conf/authn/mfa-authn-config.xml`

Replace the file with this minimal version (Password first, then privacyIDEA). Keep a copy of the original first (`cp mfa-authn-config.xml /root/mfa-authn-config.xml.orig`; the defaults are also under `/opt/shibboleth-idp/dist/conf/authn/`).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:context="http://www.springframework.org/schema/context"
       xmlns:util="http://www.springframework.org/schema/util"
       xmlns:p="http://www.springframework.org/schema/p"
       xmlns:c="http://www.springframework.org/schema/c"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
                           http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd
                           http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd"
       default-init-method="initialize"
       default-destroy-method="destroy">

    <!-- LDAP password first, then privacyIDEA. -->
    <util:map id="shibboleth.authn.MFA.TransitionMap">

        <entry key="">
            <bean parent="shibboleth.authn.MFA.Transition" p:nextFlow="authn/Password" />
        </entry>

        <entry key="authn/Password">
            <bean parent="shibboleth.authn.MFA.Transition" p:nextFlow="authn/privacyIDEA" />
        </entry>

    </util:map>

</beans>
```

Validate the XML before restarting:

```bash
apt install -y libxml2-utils
xmllint --noout /opt/shibboleth-idp/conf/authn/mfa-authn-config.xml && echo XML OK
```

> **Do not keep the `checkSecondFactor` example bean** from the default file. Spring creates every bean at startup, and its JavaScript snippet fails with `No scripting engine associated with scripting language JavaScript` (IdP 5 has no JavaScript engine unless you install the Nashorn plugin). Commenting it out by hand is easy to get wrong: a stray `<!--` before `</beans>` gives `XML document structures must start and end within the same entity`. Using the minimal file above avoids both problems.

### 6.6 `conf/authn/authn.properties`

```properties
idp.authn.flows = MFA
idp.authn.MFA.reuseCondition = shibboleth.Conditions.TRUE
idp.authn.Password.reuseCondition = shibboleth.Conditions.TRUE
idp.authn.privacyIDEA.reuseCondition = shibboleth.Conditions.TRUE
```

Make sure `idp.authn.flows` is `MFA` only (the old `Password` line commented out). `grep -rn "idp.authn.flows" /opt/shibboleth-idp/conf/` must show one active line.

Optional: advertise REFEDS MFA for federation SPs that request it:

```properties
idp.authn.privacyIDEA.supportedPrincipals = https://refeds.org/profile/mfa,https://refeds.org/profile/sfa
```

### 6.7 Ownership and permissions

Jetty runs as the `jetty` user, but the plugin install ran as root:

```bash
chown -R jetty:jetty /opt/shibboleth-idp
chown root:jetty /opt/shibboleth-idp/conf/authn/privacyidea.properties
chmod 640 /opt/shibboleth-idp/conf/authn/privacyidea.properties
```

### 6.8 Rebuild and restart

The service name in the base guide is **`jetty-idp`**.

```bash
JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto /opt/shibboleth-idp/bin/build.sh
chown -R jetty:jetty /opt/shibboleth-idp/war
systemctl restart jetty-idp
sleep 60
grep -E "ERROR|Initial load failed" /opt/shibboleth-idp/logs/idp-process.log | tail -20
```

Check timestamps: older errors stay in the log file.

## 7. Test

1. Open a **new private browser window** (an old SSO session can hide the change) and go to `https://sp-test.liaf.ac.lk` (or the LIAF attribute release checker) and choose your IdP.
2. You should get the **LDAP username and password page first**, then the **privacyIDEA page** asking for the one-time password (it may also show a "Sign in with Passkey" button).
3. After a valid code you reach the consent page and the released attributes.
4. In privacyIDEA, **Audit** shows the validation request.

More tests: wrong code, wrong password, user without a token, disabled token, SSO to a second SP (should not ask for the code again), logout and login again.

## 8. Files added or changed

| Where | File | Change |
| ----- | ---- | ------ |
| IdP | `conf/saml-nameid.xml` | Persistent ID store uses `MyDataSource` (base guide fix) |
| IdP | `credentials/ldap_server.crt` (or the name your config uses) | LDAP trust certificate present and name matches the config |
| IdP | `/opt/shibboleth-idp` (plugin) | Plugin installed with `plugin.sh -i ... --noCheck` |
| IdP | `conf/authn/privacyidea.properties` | `server_url`, `realm`, `verify_ssl`, `authentication_flow` |
| IdP | `conf/authn/mfa-authn-config.xml` | Minimal transition map: Password -> privacyIDEA |
| IdP | `conf/authn/authn.properties` | `idp.authn.flows = MFA` and reuse conditions |
| IdP | ownership of `/opt/shibboleth-idp` | `jetty:jetty`; properties file `root:jetty`, mode 640 |
| Apache (shared server) | `/etc/apache2/ports.conf` | `Listen 443` and `Listen 9443` (and 80) |
| Apache (shared server) | `/etc/apache2/sites-available/privacyidea.conf` | `*:9443`, `ServerName`, Let's Encrypt certificate lines, port-80 redirect block commented out |
| Apache (shared server) | IdP sites (`idp`, `idp-ssl`) | Re-enabled with `a2ensite` |
| privacyIDEA | Realm, LDAP resolver, test token | Created in the web UI |
| privacyIDEA | `/etc/letsencrypt/renewal-hooks/deploy/reload-apache.sh` | Reloads Apache after renewal |

## 9. Troubleshooting (problems seen in practice)

| Symptom | Cause and fix |
| ------- | ------------- |
| `plugin.sh -l` does not list privacyIDEA | Only the properties file was created. Install the plugin zip (section 6.3). |
| `Could not find signature for distribution` / `Skipping non-existent resource: [--no-check]` | The option is `--noCheck`. Or provide the `.asc` file next to the zip. |
| IdP name shows the privacyIDEA login page | The package made its site the default on 443 and disabled the IdP site. Sections 3.1 to 3.3. |
| IdP not loading, `curl` gives `wrong version number` | No SSL virtual host is active on 443. `a2ensite` the IdP site, check `ports.conf`. |
| `status.sh` prints "302 Found" | Apache redirects port 80 to HTTPS. Not an error. |
| Log: `Denied request ... Resource: status` | Normal. `/idp/status` is limited to localhost. |
| Browser: `BeanCreationException ... checkSecondFactor ... No scripting engine ... JavaScript` | Remove the example bean (section 6.5). |
| Log: `SAXParseException ... must start and end within the same entity` or `constructor-arg` invalid | Unbalanced XML comment in `mfa-authn-config.xml`. Use the minimal file and run `xmllint`. |
| Log: `No bean named 'idp.JDBC.PersistentDataSource'` | Section 1.1 a). |
| Log: `could not decode CertificateFile ... ldap-server.crt` | Section 1.1 b). |
| OTP page appears but the code is never accepted; `curl -k` to privacyIDEA works | Self-signed certificate with `verify_ssl = true` (log shows `PKIX path building failed`). Section 4. |
| OTP page appears first, no password page | Stale SSO session (use a private window), `idp.authn.flows` not exactly `MFA`, or the transition map starts with `authn/privacyIDEA`. |
| `wrong otp value` | Time drift (phone or server), code already used, PIN missing, or wrong token. |
| `The user has no tokens assigned` / user not found | Token not enrolled for that user, wrong `realm`, or the login name does not match the resolver's login attribute (`uid`). |
| Log: `Duplicate properties were detected: privacyidea.*` | Same keys active in two loaded files. Keep one (section 6.4). |
| privacyIDEA log: `PI_BASE_URL is not configured` | Harmless. Optionally set `PI_BASE_URL = 'https://pi.YOUR-DOMAIN.ac.lk:9443'` in `/etc/privacyidea/pi.cfg`. |

Useful commands:

```bash
tail -f /opt/shibboleth-idp/logs/idp-process.log
journalctl -u jetty-idp -n 50 --no-pager
tail -n 50 /var/log/privacyidea/privacyidea.log
apache2ctl -S
```

For detailed flow decisions add `<logger name="net.shibboleth.idp.authn" level="DEBUG"/>` to `conf/logback.xml` and set it back to INFO afterwards.

## 10. Rollback

Quick disable of MFA (login with the LDAP password only):

```bash
sed -i 's/^idp.authn.flows *= *MFA/idp.authn.flows = Password/' /opt/shibboleth-idp/conf/authn/authn.properties
systemctl restart jetty-idp
```

Full restore of the configuration:

```bash
rm -rf /opt/shibboleth-idp/conf && cp -a /root/idp-conf-backup-<date> /opt/shibboleth-idp/conf
chown -R jetty:jetty /opt/shibboleth-idp && systemctl restart jetty-idp
```

## 11. Before going live

- `privacyidea.verify_ssl = true`, valid certificate, `privacyidea.debug` removed, authn DEBUG logging set back to INFO.
- Port 9443 / 443 of the privacyIDEA site limited to the IdP and admin networks; database port not exposed.
- Back up the privacyIDEA database and `/etc/privacyidea/` (including the encryption key: without it token secrets cannot be decrypted) and `/opt/shibboleth-idp/conf`.
- Pilot with a small group; enroll users before enforcing MFA for everyone; define the lost-phone and token-reset process for the helpdesk.
- Before creating admin policies in privacyIDEA, give your own admin a full admin policy first: once any admin policy exists, admins not covered by a policy can lose their rights.
- Keep privacyIDEA and Ubuntu patched. Read the release notes before upgrading privacyIDEA.

## References

- privacyIDEA installation (Ubuntu): https://privacyidea.readthedocs.io/en/latest/installation/ubuntu.html
- privacyIDEA first steps: https://privacyidea.readthedocs.io/en/latest/firststeps/index.html
- privacyIDEA Shibboleth plugin: https://github.com/privacyidea/shibboleth-plugin
- Shibboleth MFA configuration: https://shibboleth.atlassian.net/wiki/spaces/IDP5/pages/3199500965/MultiFactorAuthnConfiguration
