# Mailman 3 behind mailcow's nginx

This guide runs [Mailman 3](https://docs.mailman3.org/) ([docker-mailman](https://github.com/maxking/docker-mailman) images) next to mailcow on the same host. It is an alternative to the [Apache based guide](third_party-mailman3.en.md):

- mailcow's nginx serves the Mailman web interface and mailcow requests the certificate. No second web server, no certbot, no certificate copy job.
- Mailman lives in its own compose project, so both stacks are updated independently.
- Mailman sends mail through mailcow with SMTP authentication, so list mail is DKIM signed like any other mail.

This guide is based on the setup in production at the [FOSDEM](https://fosdem.org/) conference, happily serving mailing lists at scale.

!!! warning
    This is a community managed guide and it overrides parts of mailcow's Postfix configuration. Make a backup before you start and read the [caveats](#caveats).

## Overview

```
Internet ──25──▶ postfix-mailcow ──LMTP 8024──▶ mailman-core
Internet ◀─25─── postfix-mailcow ◀─SMTP 587──── mailman-core
Browser ──443──▶ nginx-mailcow ───uwsgi 8080──▶ mailman-web
```

`postfix-mailcow` and `nginx-mailcow` join a Docker network named `mailman`. Mailman writes Postfix lookup tables with all list addresses, which `postfix-mailcow` reads from a read-only volume.

## Requirements

- A running mailcow installation whose nginx is reachable directly on ports 80 and 443. With an additional reverse proxy in front of mailcow, you have to adapt the web part yourself.
- A **separate domain for the lists**, for example `lists.example.org`. Using one domain for both mailboxes and lists is not covered here.
- A free subnet for the Docker network. This guide uses `172.19.199.0/24`. You set it in `.env` in step 3.

The examples use these values. Replace them with yours.

| Value | Meaning |
| --- | --- |
| `mail.example.org` | your `MAILCOW_HOSTNAME` |
| `example.org` | a mail domain in mailcow |
| `lists.example.org` | the list domain |
| `/opt/mailcow-dockerized` | mailcow directory |
| `/opt/docker-mailman` | Mailman compose project |
| `/opt/mailman` | Mailman data |

## 1. DNS

```
# Name                       Type    Value
lists.example.org.           A       192.0.2.10
lists.example.org.           AAAA    2001:db8::10
lists.example.org.           MX      10 mail.example.org.
lists.example.org.           TXT     "v=spf1 a:mail.example.org ~all"
_dmarc.lists.example.org.    TXT     "v=DMARC1; p=none"
```

The DKIM record follows in step 2, after mailcow has created the key.

## 2. Prepare mailcow

In the mailcow UI:

1. **Add the domain** `lists.example.org`. Enable **Relay this domain** and leave **Relay all recipients** disabled. Postfix then only accepts addresses which Mailman knows.
2. **Publish the DKIM key** of `lists.example.org` in DNS.
3. **Create a mailbox** for Mailman, for example `mailman@example.org`, with a long random password.
4. **Edit that mailbox** and add `@lists.example.org` to **Allow to send as**. Without it, mailcow rejects every message Mailman tries to send.

Create the domain first: the sender permission can only be granted for a domain that mailcow knows.

## 3. Install Mailman

Create the directories:

```bash
mkdir -p /opt/docker-mailman /opt/mailman/core /opt/mailman/web /opt/mailman/database
```

Create `/opt/docker-mailman/.env`. Generate each secret with `openssl rand -hex 32`. The database password becomes part of a URL, so avoid special characters.

```
# Docker network for Mailman. The core address must be inside the subnet.
MAILMAN_SUBNET=172.19.199.0/24
MAILMAN_CORE_IP=172.19.199.250

DB_PASS=<random>
HYPERKITTY_KEY=<random>
DJANGO_KEY=<random>
SMTP_PASS=<password of mailman@example.org>
```

```bash
chmod 600 /opt/docker-mailman/.env
```

Create `/opt/docker-mailman/docker-compose.yml`:

```yaml
name: mailman

services:
  mailman-core:
    image: maxking/mailman-core:0.5
    container_name: mailman-core
    hostname: mailman-core
    restart: unless-stopped
    stop_grace_period: 30s
    volumes:
      - /opt/mailman/core:/opt/mailman/
    depends_on:
      database:
        condition: service_healthy
    environment:
      - DATABASE_URL=postgresql://mailman:${DB_PASS}@database/mailmandb
      - DATABASE_TYPE=postgres
      - DATABASE_CLASS=mailman.database.postgresql.PostgreSQLDatabase
      - HYPERKITTY_API_KEY=${HYPERKITTY_KEY}
      - MTA=postfix
      # LMTP and REST address, written into the Postfix tables. Same as ipv4_address below.
      - MM_HOSTNAME=${MAILMAN_CORE_IP}
      - SMTP_HOST=mail.example.org
      - SMTP_PORT=587
      - SMTP_SECURE_MODE=starttls
      - SMTP_HOST_USER=mailman@example.org
      - SMTP_HOST_PASSWORD=${SMTP_PASS}
      - TZ=Europe/Berlin
    networks:
      mailman:
        ipv4_address: ${MAILMAN_CORE_IP}

  mailman-web:
    image: maxking/mailman-web:0.5
    container_name: mailman-web
    hostname: mailman-web
    restart: unless-stopped
    volumes:
      - /opt/mailman/web:/opt/mailman-web-data
    depends_on:
      database:
        condition: service_healthy
      mailman-core:
        condition: service_started
    environment:
      - DATABASE_URL=postgresql://mailman:${DB_PASS}@database/mailmandb
      - DATABASE_TYPE=postgres
      - HYPERKITTY_API_KEY=${HYPERKITTY_KEY}
      - SECRET_KEY=${DJANGO_KEY}
      - SERVE_FROM_DOMAIN=lists.example.org
      - MAILMAN_ADMIN_USER=admin
      - MAILMAN_ADMIN_EMAIL=admin@example.org
      - SMTP_HOST=mail.example.org
      - SMTP_PORT=587
      - SMTP_USE_TLS=true
      - SMTP_HOST_USER=mailman@example.org
      - SMTP_HOST_PASSWORD=${SMTP_PASS}
      - UWSGI_STATIC_MAP=/static=/opt/mailman-web-data/static
      - TZ=Europe/Berlin
    networks:
      - mailman

  database:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      - POSTGRES_DB=mailmandb
      - POSTGRES_USER=mailman
      - POSTGRES_PASSWORD=${DB_PASS}
    volumes:
      - /opt/mailman/database:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready --dbname mailmandb --username mailman"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - mailman

networks:
  mailman:
    name: mailman
    ipam:
      config:
        - subnet: ${MAILMAN_SUBNET}
```

Create `/opt/mailman/core/mailman-extra.cfg`. The site owner address must be able to receive mail.

```
[mailman]
site_owner: listmaster@example.org
```

Start Mailman, wait until it is up, and let it write the Postfix tables:

=== "docker compose (Plugin)"

    ``` bash
    cd /opt/docker-mailman
    docker compose up -d
    docker compose exec -u mailman mailman-core mailman aliases
    ```

=== "docker-compose (Standalone)"

    ``` bash
    cd /opt/docker-mailman
    docker-compose up -d
    docker-compose exec -u mailman mailman-core mailman aliases
    ```

The first start takes a few minutes. If `mailman aliases` fails, wait and run it again.

!!! warning "Do not continue before these files exist"
    `ls /opt/mailman/core/var/data/` must show `postfix_lmtp` and `postfix_domains`. Postfix is configured to read them in the next step and cannot deliver mail properly if they are missing.

## 4. Connect mailcow

### Compose override

Create `/opt/mailcow-dockerized/docker-compose.override.yml`, or merge this into your existing file:

```yaml
services:
  postfix-mailcow:
    volumes:
      - /opt/mailman/core/var/data:/opt/mailman/core/var/data:ro
    networks:
      mailman:

  nginx-mailcow:
    networks:
      mailman:

networks:
  mailman:
    external: true
```

### Postfix

**Append** these lines to `/opt/mailcow-dockerized/data/conf/postfix/extra.cf`:

```
# Mailman 3
owner_request_special = no
transport_maps = pcre:/opt/postfix/conf/custom_transport.pcre, pcre:/opt/postfix/conf/local_transport, regexp:/opt/mailman/core/var/data/postfix_lmtp, proxy:mysql:/opt/postfix/conf/sql/mysql_relay_ne.cf, proxy:mysql:/opt/postfix/conf/sql/mysql_transport_maps.cf
relay_domains = proxy:mysql:/opt/postfix/conf/sql/mysql_virtual_relay_domain_maps.cf, regexp:/opt/mailman/core/var/data/postfix_domains
relay_recipient_maps = proxy:mysql:/opt/postfix/conf/sql/mysql_relay_recipient_maps.cf, regexp:/opt/mailman/core/var/data/postfix_lmtp
```

These are mailcow's default values with Mailman's tables added.

!!! warning "The order in `transport_maps` matters"
    `postfix_lmtp` must come **before** `mysql_relay_ne.cf`. Otherwise Postfix sends list mail to the MX of the list domain, which is the server itself, and the mail loops.

### nginx

Create `/opt/mailcow-dockerized/data/conf/nginx/mailman.conf`:

```
server {
  listen 443 ssl;
  listen [::]:443 ssl;
  http2 on;
  server_name lists.example.org;

  ssl_certificate /etc/ssl/mail/cert.pem;
  ssl_certificate_key /etc/ssl/mail/key.pem;

  # Resolve at request time (Docker DNS), so nginx still starts when mailman-web is down
  resolver 127.0.0.11 valid=30s;
  set $mailman_web mailman-web:8080;

  client_max_body_size 20m;

  location / {
    uwsgi_pass $mailman_web;
    include uwsgi_params;
    uwsgi_read_timeout 300;
  }
}
```

If you disabled IPv6 in mailcow, remove the `listen [::]:443 ssl;` line.

### Certificate

Add the list domain to `ADDITIONAL_SAN` in `mailcow.conf`. Separate several names with commas.

```
ADDITIONAL_SAN=lists.example.org
```

### Apply

=== "docker compose (Plugin)"

    ``` bash
    cd /opt/mailcow-dockerized
    docker compose up -d
    docker compose restart postfix-mailcow nginx-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    cd /opt/mailcow-dockerized
    docker-compose up -d
    docker-compose restart postfix-mailcow nginx-mailcow
    ```

## 5. First login and first list

1. Open `https://lists.example.org` and choose **Sign in**.
2. Use **Forgot password** with the address from `MAILMAN_ADMIN_EMAIL` to set the password of the admin user. The address must be able to receive mail.
3. Create a list in Postorius. No change in mailcow is needed for new lists. Do **not** create a mailbox or alias with the name of a list.
4. In the list settings, open **DMARC Mitigations** and set the action to **Replace From: with list address**.
5. Wait a few minutes (see [below](#new-lists-are-not-known-to-postfix-immediately)), then send a test message from an external account.

Check the following:

- The message arrives at the list members.
- The delivered message has a DKIM signature of `lists.example.org`.
- Mail to a non-existing address such as `nothing@lists.example.org` is rejected.
- The message shows up in the archive.

Logs:

=== "docker compose (Plugin)"

    ``` bash
    cd /opt/mailcow-dockerized && docker compose logs --tail 100 postfix-mailcow
    cd /opt/docker-mailman && docker compose logs --tail 100 mailman-core
    ```

=== "docker-compose (Standalone)"

    ``` bash
    cd /opt/mailcow-dockerized && docker-compose logs --tail 100 postfix-mailcow
    cd /opt/docker-mailman && docker-compose logs --tail 100 mailman-core
    ```

## Caveats

### New lists are not known to Postfix immediately

Mailman rewrites `postfix_lmtp` as soon as you create a list, but running Postfix processes keep the old table in memory until they are recycled. This can take a few minutes. During that time mail to the new list is rejected with `User unknown in relay recipient table`. The rejection is permanent: the sender gets a bounce and the message is not retried.

Wait before you announce a new list, or reload Postfix:

=== "docker compose (Plugin)"

    ``` bash
    cd /opt/mailcow-dockerized
    docker compose exec postfix-mailcow postfix reload
    ```

=== "docker-compose (Standalone)"

    ``` bash
    cd /opt/mailcow-dockerized
    docker-compose exec postfix-mailcow postfix reload
    ```

The same delay applies when a list is removed.

### Postfix can lose the Mailman network

If a container fails to start, for example because port 25 is taken by another mail server on the host, Docker may later start it **without** the second network. List mail then stays in the queue.

The fixed IP of `mailman-core` is what keeps this harmless: an unreachable IP defers the mail, while an unresolvable host name would bounce it. Check the networks after problems:

```bash
docker inspect -f '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}' $(docker ps -qf name=postfix-mailcow)
```

The output must contain `mailman`. If not, reconnect it. The same applies to `nginx-mailcow`.

```bash
docker network connect mailman $(docker ps -qf name=postfix-mailcow)
```

### Mailman must exist before mailcow starts

The `mailman` network belongs to the Mailman project and is external for mailcow. If it does not exist, mailcow's Postfix and nginx cannot start. On a new host, start Mailman first. Do not remove the Mailman project without removing the override, `extra.cf` lines and nginx file from mailcow.

### A wrong SMTP password can get Mailman banned

mailcow's netfilter treats failed logins from Mailman like any other. If Mailman cannot send, check the password in `.env` and the ban list in the mailcow UI.

### mailcow updates can change the Postfix defaults

`extra.cf` replaces `transport_maps`, `relay_domains` and `relay_recipient_maps` completely. After every mailcow update, compare them with [mailcow's `main.cf`](https://github.com/mailcow/mailcow-dockerized/blob/master/data/conf/postfix/main.cf) and add new default entries to your lines.

### Mailman is not part of mailcow's backup and update

mailcow's backup script and `update.sh` do not know about Mailman. See below.

## Update

The images are pinned to the `0.5` series. Read the [release notes](https://github.com/maxking/docker-mailman) before you move to a newer one.

=== "docker compose (Plugin)"

    ``` bash
    cd /opt/docker-mailman
    docker compose pull
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    cd /opt/docker-mailman
    docker-compose pull
    docker-compose up -d
    ```

## Backup

Dump the database and save the dump together with `/opt/mailman/core`, `/opt/mailman/web` and `/opt/docker-mailman`. The latter contains your secrets, so protect the backup accordingly.

=== "docker compose (Plugin)"

    ``` bash
    cd /opt/docker-mailman
    docker compose exec -T database pg_dump -U mailman mailmandb | gzip > mailmandb.sql.gz
    ```

=== "docker-compose (Standalone)"

    ``` bash
    cd /opt/docker-mailman
    docker-compose exec -T database pg_dump -U mailman mailmandb | gzip > mailmandb.sql.gz
    ```

## Optional: login with OpenID Connect

Mailman's web interface can use your identity provider. Register a client with the redirect URI `https://lists.example.org/accounts/oidc/myidp/login/callback/`, add `OIDC_CLIENT_ID` and `OIDC_CLIENT_SECRET` to `.env` and to the environment of `mailman-web`, then create `/opt/mailman/web/settings_local.py`:

```python
import os

MAILMAN_WEB_SOCIAL_AUTH = ["allauth.socialaccount.providers.openid_connect"]

SOCIALACCOUNT_PROVIDERS = {
    "openid_connect": {
        "OAUTH_PKCE_ENABLED": True,
        "APPS": [
            {
                "provider_id": "myidp",
                "name": "My SSO",
                "client_id": os.environ["OIDC_CLIENT_ID"],
                "secret": os.environ["OIDC_CLIENT_SECRET"],
                "settings": {"server_url": "https://id.example.org"},
            }
        ],
    },
}
```

Recreate `mailman-web` with `up -d` afterwards.

## Optional: migrate from Mailman 2.1

For each list, copy `config.pck` to `/opt/mailman/core/import/` and the archive `<list>.mbox` to `/opt/mailman/web/import/`, make both readable (`chmod 644`) and run:

=== "docker compose (Plugin)"

    ``` bash
    cd /opt/docker-mailman
    docker compose exec -u mailman mailman-core mailman create mylist@lists.example.org
    docker compose exec -u mailman mailman-core mailman import21 mylist@lists.example.org /opt/mailman/import/config.pck
    docker compose exec -u mailman -w /opt/mailman-web mailman-web python3 manage.py hyperkitty_import -l mylist@lists.example.org /opt/mailman-web-data/import/mylist.mbox
    docker compose exec -u mailman -w /opt/mailman-web mailman-web python3 manage.py update_index_one_list mylist@lists.example.org
    ```

=== "docker-compose (Standalone)"

    ``` bash
    cd /opt/docker-mailman
    docker-compose exec -u mailman mailman-core mailman create mylist@lists.example.org
    docker-compose exec -u mailman mailman-core mailman import21 mylist@lists.example.org /opt/mailman/import/config.pck
    docker-compose exec -u mailman -w /opt/mailman-web mailman-web python3 manage.py hyperkitty_import -l mylist@lists.example.org /opt/mailman-web-data/import/mylist.mbox
    docker-compose exec -u mailman -w /opt/mailman-web mailman-web python3 manage.py update_index_one_list mylist@lists.example.org
    ```

`import21` does not carry over everything. Check afterwards:

- DMARC mitigation of every list.
- Accept and reject rules for non-members, reply-to settings and header filters.
- Footers and other templates which still contain Mailman 2 placeholders such as `%(web_page_url)s`.
