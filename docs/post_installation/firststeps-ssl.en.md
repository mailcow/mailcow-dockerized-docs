## Let's Encrypt (out-of-the-box)

The "acme-mailcow" container will try to obtain a LE certificate for `${MAILCOW_HOSTNAME}`, `autodiscover.ADDED_MAIL_DOMAIN` and `autoconfig.ADDED_MAIL_DOMAIN`.

!!! info "Need Wildcard Certificates or Firewall Restrictions?"
    If you need wildcard certificates (`*.example.com`) or your mailcow server cannot be reached on port 80, consider using **[DNS-01 challenge](firststeps-ssl-dns.md)** instead of the HTTP-01 method described on this page. DNS-01 works without requiring port 80 and supports true wildcard certificates.

!!! warning
    mailcow **must** be available on port 80 for the acme-client to work. Our reverse proxy example configurations do cover that. You can also use any external ACME client (certbot for example) to obtain certificates, but you will need to make sure, that they are copied to the correct location and a post-hook reloads affected containers. See more in the Reverse Proxy documentation.

By default, which means **0 domains** are added to mailcow, it will try to obtain a certificate for `${MAILCOW_HOSTNAME}`.

For each domain you add, it will try to resolve `autodiscover.ADDED_MAIL_DOMAIN` and `autoconfig.ADDED_MAIL_DOMAIN` to its IPv6 address or - if IPv6 is not configured in your domain - IPv4 address. If it succeeds, a name will be added as SAN to the certificate request.

Only names that can be validated, will be added as SAN.

For every domain you remove, the certificate will be moved and a new certificate will be requested. It is not possible to keep domains in a certificate, when we are not able validate the challenge for those.

If you want to re-run the ACME client, click `Check now` in the [mailcow UI](#settings-in-the-mailcow-ui) or use the following command:

=== "docker compose (Plugin)"

    ``` bash
    docker compose restart acme-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart acme-mailcow
    ```

Monitor its logs with:

=== "docker compose (Plugin)"

    ``` bash
    docker compose logs --tail=200 -f acme-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose logs --tail=200 -f acme-mailcow
    ```

### Settings in the mailcow UI

The certificates and the settings of the ACME client are also available in the mailcow UI under `System > Configuration > Services > ACME`:

- the certificates with their names, key type, issuer and expiry date, and `Check now` to run the ACME client right away
- the certificate authority: Let's Encrypt or an [own ACME service](#own-acme-service)
- the validation: HTTP or [DNS](firststeps-ssl-dns.md) with the DNS provider and its access data
- the names in the certificate and the [key type](#key-type)

The sections on this page name the variables in `mailcow.conf`. A value saved in the UI overrides the one in `mailcow.conf` and applies right away, without `docker compose up -d`. As long as a value is set in the UI, changing it in `mailcow.conf` has no effect. `Reset to mailcow.conf` at the bottom of the page removes all values set in the UI.

`SKIP_LETS_ENCRYPT` can only be set in `mailcow.conf`.

### Additional domain names

Edit "mailcow.conf" and add a parameter `ADDITIONAL_SAN` like this:

Do not use quotes (`"`) and do not use spaces between the names!

```
ADDITIONAL_SAN=smtp.*,cert1.example.com,cert2.example.org,whatever.*
```

Each name will be validated against its IPv6 address or - if IPv6 is not configured in your domain - IPv4 address.

A wildcard name like `smtp.*` will try to obtain a smtp.DOMAIN_NAME SAN for each domain added to mailcow.

!!! note "Wildcard Behavior Differs by Challenge Type"
    Wildcard names in `ADDITIONAL_SAN` work differently depending on the challenge method:

    - **HTTP-01 (this page):** `smtp.*` creates `smtp.DOMAIN` for each domain added to mailcow (e.g., `smtp.example.com`, `smtp.another.org`)
    - **DNS-01:** Supports true wildcards like `*.example.com` covering all subdomains

    For true wildcard certificates, see [SSL with DNS-01 Challenge](firststeps-ssl-dns.md).

Run the following command  to recreate affected containers automatically:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    ```

!!! info
    Using names other name `MAILCOW_HOSTNAME` to access the mailcow UI may need further configuration.

If you plan to use a server name that is not `MAILCOW_HOSTNAME` to access the mailcow UI (for example by adding `mail.*` to `ADDITIONAL_SAN` make sure to populate that name in mailcow.conf via `ADDITIONAL_SERVER_NAMES`. Names must be separated by commas and **must not** contain spaces. If you skip this step, mailcow may respond with an incorrect site.

```
ADDITIONAL_SERVER_NAMES=webmail.domain.tld,other.example.tld
```

Run the command below to apply:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    ```

### Force renewal

To force a renewal, you need to create a file named `force_renew` and restart the `acme-mailcow` container:

=== "docker compose (Plugin)"

    ``` bash
    cd /opt/mailcow-dockerized
    touch data/assets/ssl/force_renew
    docker compose restart acme-mailcow
    # Now check the logs for a renewal
    docker compose logs --tail=200 -f acme-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    cd /opt/mailcow-dockerized
    touch data/assets/ssl/force_renew
    docker-compose restart acme-mailcow
    # Now check the logs for a renewal
    docker-compose logs --tail=200 -f acme-mailcow
    ```

The file will be deleted automatically. Instead of restarting the container, you can also click `Check now` in the UI after creating the file.

### Validation errors and how to skip validation

You can skip the **IP verification** by setting `SKIP_IP_CHECK=y` in mailcow.conf (no quotes). Be warned that a misconfiguration will get you ratelimited by Let's Encrypt! This is primarily useful for multi-IP setups where the IP check would return the incorrect source IP address. Due to using dynamic IPs for acme-mailcow, source NAT is not consistent over restarts.

If you encounter problems with "HTTP validation", but your IP address confirmation succeeds, you are most likely using firewalld, ufw or any other firewall, that disallows connections from `br-mailcow` to your external interface. Both firewalld and ufw disallow this by default. It is often not enough to just stop these firewall services. You'd need to stop mailcow, stop the firewall service, flush the chains and restart Docker.

You can also skip this validation method by setting `SKIP_HTTP_VERIFICATION=y` in "mailcow.conf". Be warned that this is discouraged. In most cases, the HTTP verification is skipped to workaround unknown NAT reflection issues, which are not resolved by ignoring this specific network misconfiguration. If you encounter problems generating TLSA records in the DNS overview within mailcow, you are most likely having issues with NAT reflection you should fix.

If you changed a SKIP_* parameter, run the command below to apply your changes:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    ```

### Disable Let's Encrypt
#### Disable Let's Encrypt completely

Set `SKIP_LETS_ENCRYPT=y` in "mailcow.conf" and recreate "acme-mailcow" with:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    ```

#### Skip all names but ${MAILCOW_HOSTNAME}

Add `ONLY_MAILCOW_HOSTNAME=y` to "mailcow.conf" and recreate "acme-mailcow" with:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    ```

### The Let's Encrypt subjectAltName limit of 100 domains

Let's Encrypt currently has [a limit of 100 Domain Names per Certificate](https://letsencrypt.org/docs/rate-limits/).

By default, "acme-mailcow" will create a single SAN certificate for all validated domains
(see the [first section](#lets-encrypt-out-of-the-box) and [Additional domain names](#additional-domain-names)).
This provides best compatibility but means the Let's Encrypt limit exceeds if you add too many domains to a single mailcow installation.

To solve this, you can configure `ENABLE_SSL_SNI` to generate:

- A main server certificate with `MAILCOW_HOSTNAME` and all fully qualified domain names in the `ADDITIONAL_SAN` config
- One additional certificate for each domain found in the database with autodiscover.*, autoconfig.* and any other `ADDITIONAL_SAN` configured in this format (subdomain.*).
- Limitations: A certificate name `ADDITIONAL_SAN=test.example.com` will be added as SAN to the main certificate. A separate certificate/key pair will **not** be generated for this format.

Postfix, Dovecot and Nginx will then serve these certificates with SNI.

Set `ENABLE_SSL_SNI=y` in "mailcow.conf" and recreate "acme-mailcow" with:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    ```

!!! warning
    Not all clients support SNI, [see Dovecot documentation](https://doc.dovecot.org/latest/howto/ssl/sni_support.html) or [Wikipedia](https://en.wikipedia.org/wiki/Server_Name_Indication#Support).
    You should make sure these clients use the `MAILCOW_HOSTNAME` for secure connections if you enable this feature.

Here is an example:

- `MAILCOW_HOSTNAME=server.email.tld`
- `ADDITIONAL_SAN=webmail.email.tld,mail.*`
- mailcow email domains: "domain1.tld" and "domain2.tld"

The following certificates will be generated:

- `server.email.tld, webmail.email.tld` -> this is the default certificate, all clients can connect with these domains
- `mail.domain1.tld, autoconfig.domain1.tld, autodiscover.domain1.tld` -> individual certificate for domain1.tld, cannot be used by clients without SNI support
- `mail.domain2.tld, autoconfig.domain2.tld, autodiscover.domain2.tld` -> individual certificate for domain2.tld, cannot be used by clients without SNI support

### Key type

mailcow requests its certificates either with an ECDSA key (P-384) or with an RSA key (4096 bit). `ACME_KEY_TYPE` in `mailcow.conf` sets the type, the UI under `System > Configuration > Services > ACME` can override it:

| Installation | `ACME_KEY_TYPE` |
| --- | --- |
| New installation | `ecdsa` |
| Update | type of the current certificate: `rsa` with HTTP-01, `ecdsa` with [DNS-01](firststeps-ssl-dns.md) |

An update does not change the certificates.

ECDSA gives smaller and faster handshakes. Some older devices, for example scanners that send mail, only support RSA. If such a device cannot connect anymore, switch to `rsa`.

mailcow keeps one key of each type and never replaces them, this includes existing ECDSA keys on P-256. Switching the key type requests the certificates again for the key of the other type, switching back uses the previous key again.

!!! warning "DANE"
    With DANE, a TLSA record for `_25._tcp.MAILCOW_HOSTNAME` must match the key the server presents. The DNS check of a domain in the mailcow UI shows the TLSA records of both keys, the one of the other key as optional. With both records published, the key type can be switched at any time.

    To switch the key type with DANE:

    1. Publish the TLSA record of the other key in addition to the existing record.
    2. Wait until the TTL of the TLSA record has expired.
    3. Switch the key type.

    The UI warns when TLSA records exist for the hostname but none of them matches the other key.

A change in the UI applies right away. After changing `mailcow.conf`, apply it:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    ```

### Key exchange

Postfix (SMTP), Dovecot (IMAP, POP3, ManageSieve) and nginx (HTTPS) prefer the hybrid post-quantum key exchange `X25519MLKEM768` with TLS 1.3. It combines X25519 with ML-KEM-768, so a recorded connection stays protected as long as one of the two methods is not broken. Clients without support use a classic key exchange such as `X25519`, `P-256` or `P-384`, nothing has to be configured for them.

For outgoing mail, Postfix uses `X25519MLKEM768` when the receiving server asks for it.

To check it, use OpenSSL 3.5 or newer:

```
# SMTP STARTTLS (587), the same for port 25
openssl s_client -starttls smtp -groups X25519MLKEM768 -brief -connect MAILCOW_HOSTNAME:587 </dev/null
# IMAP (993)
openssl s_client -groups X25519MLKEM768 -brief -connect MAILCOW_HOSTNAME:993 </dev/null
```

The output then contains `Negotiated TLS1.3 group: X25519MLKEM768`. If the connection fails, the service does not offer `X25519MLKEM768`.

An own list of key exchange groups should keep `X25519MLKEM768` in first place:

- Postfix: `tls_eecdh_auto_curves` in [extra.cf](../manual-guides/Postfix/u_e-postfix-extra_cf.md). mailcow sets `?X25519MLKEM768:DEFAULT`, the default of Postfix 3.11.
- Dovecot: `ssl_curve_list` in [extra.conf](../manual-guides/Dovecot/u_e-dovecot-extra_conf.md). Without a value, Dovecot uses the OpenSSL defaults, which prefer `X25519MLKEM768`.

### How to use your own certificate

Make sure you disable mailcows internal LE client (see above).

To use your own certificates, just save the combined certificate (containing the certificate and intermediate CA/CA if any) to `data/assets/ssl/cert.pem` and the corresponding key to `data/assets/ssl/key.pem`.

**IMPORTANT:** Do not use symbolic links! Make sure you copy the certificates and do not link them to `data/assets/ssl`.

Restart affected services afterwards:

```
docker restart $(docker ps -qaf name=postfix-mailcow)
docker restart $(docker ps -qaf name=nginx-mailcow)
docker restart $(docker ps -qaf name=dovecot-mailcow)
```

See [Post-hook script for non-mailcow ACME clients](./reverse-proxy/r_p.en.md#optional-post-hook-script-for-non-mailcow-acme-clients) for a full example script.

### Test against staging ACME directory

Edit `mailcow.conf` and add `LE_STAGING=y`. In the UI, choose `Own ACME service` with the directory URL `https://acme-staging-v02.api.letsencrypt.org/directory`. Clients do not trust these test certificates.

Run the command below to activate your changes:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    ```

### Own ACME service

Instead of Let's Encrypt, mailcow can request its certificates from another ACME service, for example the certificate authority of a company. HTTP and DNS validation work with it as well.

In the UI, choose `Own ACME service` as provider under `System > Configuration > Services > ACME` and enter:

- `Directory URL`: https URL of the ACME directory
- `EAB key ID` and `EAB HMAC key`: only if the ACME service requires external account binding
- `CA certificate`: only if the ACME service uses a certificate of its own CA, its root certificate in PEM format

Many ACME services also need the contact email (`ACME_ACCOUNT_EMAIL`).

In `mailcow.conf`, the same settings are:

```
DIRECTORY_URL=https://acme.example.org/directory
ACME_EAB_KID=
ACME_EAB_HMAC_KEY=
```

Save the root certificate of an own CA to `data/conf/acme/ca.pem`. The acme container trusts it in addition to the public CAs, and only for an own ACME service.

You cannot use `LE_STAGING` with `DIRECTORY_URL`. If both are set, only `LE_STAGING` is used.

mailcow renews a certificate when a third of its lifetime is left, at most 30 days before it expires. Short-lived certificates of an own ACME service are renewed in time as well.

After changing `mailcow.conf`, run the command below to activate your changes:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    ```

### Use CAA records with the `accounturi` parameter

Let's Encrypt allows restricting certificate issuance to specific account IDs via the `accounturi` parameter in CAA records. You can use the
`generate_caa_record.py` helper script to generate a CAA record with `accounturi`, which you can then enter with your DNS provider:

```bash
./helper-scripts/generate_caa_record.py --account-key data/assets/ssl/acme/account.pem --contact mailto:your_acme_email@example.com
```

### Check your configuration

Run the command below to find out why a validation fails:

=== "docker compose (Plugin)"

    ``` bash
    docker compose logs --tail=200 acme-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose logs --tail=200 acme-mailcow
    ```

The log in the mailcow UI under `System > Information > Logs > ACME` only shows short messages. The answers of ACME services and DNS APIs are only in the container log.

To check if nginx serves the correct certificate, simply use a browser of your choice and check the displayed certificate.

To check the certificate served by Postfix, Dovecot and Nginx we will use `openssl`:

```
# Connect via SMTP STARTTLS (587)
openssl s_client -starttls smtp -connect MAILCOW_HOSTNAME:587 | openssl x509 -noout -text
# Connect via SMTP (465)
openssl s_client -connect MAILCOW_HOSTNAME:465 | openssl x509 -noout -text

# Connect via IMAP STARTTLS (143)
openssl s_client -starttls imap -connect MAILCOW_HOSTNAME:143 | openssl x509 -noout -text
# Connect via IMAP (993)
openssl s_client -connect MAILCOW_HOSTNAME:993 | openssl x509 -noout -text

# Connect via HTTPS (443)
openssl s_client -connect MAILCOW_HOSTNAME:443 | openssl x509 -noout -text
```

To validate the expiry dates as returned by openssl against MAILCOW_HOSTNAME, you are able to use our helper script:

```bash
cd /opt/mailcow-dockerized
bash helper-scripts/expiry-dates.sh
```
