# Mailman 3 hinter mailcows nginx

Diese Anleitung betreibt [Mailman 3](https://docs.mailman3.org/) (Images von [docker-mailman](https://github.com/maxking/docker-mailman)) neben mailcow auf demselben Host. Sie ist eine Alternative zur [Apache-basierten Anleitung](third_party-mailman3.de.md):

- mailcows nginx liefert die Mailman-Weboberfläche aus und mailcow holt das Zertifikat. Kein zweiter Webserver, kein certbot, kein Job zum Kopieren von Zertifikaten.
- Mailman läuft in einem eigenen Compose-Projekt, beide Stacks lassen sich also unabhängig aktualisieren.
- Mailman versendet über mailcow mit SMTP-Authentifizierung, Listenmails werden daher wie jede andere Mail mit DKIM signiert.

Diese Anleitung basiert auf dem Setup, das bei der [FOSDEM](https://fosdem.org/)-Konferenz produktiv läuft und dort zuverlässig Mailinglisten in großem Umfang bedient.

!!! warning "Warnung"
    Diese Anleitung wird von der Community gepflegt und überschreibt Teile von mailcows Postfix-Konfiguration. Erstelle vorher ein Backup und lies die [Fallstricke](#fallstricke).

## Übersicht

```
Internet ──25──▶ postfix-mailcow ──LMTP 8024──▶ mailman-core
Internet ◀─25─── postfix-mailcow ◀─SMTP 587──── mailman-core
Browser ──443──▶ nginx-mailcow ───uwsgi 8080──▶ mailman-web
```

`postfix-mailcow` und `nginx-mailcow` treten einem Docker-Netzwerk namens `mailman` bei. Mailman schreibt Postfix-Lookup-Tabellen mit allen Listenadressen, die `postfix-mailcow` über ein schreibgeschütztes Volume liest.

## Voraussetzungen

- Eine laufende mailcow-Installation, deren nginx direkt auf den Ports 80 und 443 erreichbar ist. Mit einem zusätzlichen Reverse-Proxy vor mailcow musst du den Web-Teil selbst anpassen.
- Eine **eigene Domain für die Listen**, zum Beispiel `lists.example.org`. Eine gemeinsame Domain für Postfächer und Listen wird hier nicht behandelt.
- Ein freies Subnetz für das Docker-Netzwerk. Diese Anleitung nutzt `172.19.199.0/24`. Du legst es in Schritt 3 in der `.env` fest.

Die Beispiele verwenden folgende Werte. Ersetze sie durch deine.

| Wert | Bedeutung |
| --- | --- |
| `mail.example.org` | dein `MAILCOW_HOSTNAME` |
| `example.org` | eine Mail-Domain in mailcow |
| `lists.example.org` | die Listen-Domain |
| `/opt/mailcow-dockerized` | mailcow-Verzeichnis |
| `/opt/docker-mailman` | Compose-Projekt von Mailman |
| `/opt/mailman` | Daten von Mailman |

## 1. DNS

```
# Name                       Typ     Wert
lists.example.org.           A       192.0.2.10
lists.example.org.           AAAA    2001:db8::10
lists.example.org.           MX      10 mail.example.org.
lists.example.org.           TXT     "v=spf1 a:mail.example.org ~all"
_dmarc.lists.example.org.    TXT     "v=DMARC1; p=none"
```

Der DKIM-Eintrag folgt in Schritt 2, sobald mailcow den Schlüssel erzeugt hat.

## 2. mailcow vorbereiten

In der mailcow-Oberfläche:

1. **Domain** `lists.example.org` **hinzufügen**. **Diese Domain relayen** (*Relay this domain*) aktivieren und **Alle Empfänger-Adressen relayen** (*Relay all recipients*) deaktiviert lassen. Postfix nimmt dann nur Adressen an, die Mailman kennt.
2. Den **DKIM-Schlüssel** von `lists.example.org` im DNS **veröffentlichen**.
3. Ein **Postfach** für Mailman **anlegen**, zum Beispiel `mailman@example.org`, mit einem langen zufälligen Passwort.
4. Dieses **Postfach bearbeiten** und bei **Darf Nachrichten versenden als** (*Allow to send as*) `@lists.example.org` hinzufügen. Ohne diese Berechtigung lehnt mailcow jede Nachricht ab, die Mailman versenden will.

Lege zuerst die Domain an: Die Sendeberechtigung kann nur für Domains vergeben werden, die mailcow kennt.

## 3. Mailman installieren

Verzeichnisse anlegen:

```bash
mkdir -p /opt/docker-mailman /opt/mailman/core /opt/mailman/web /opt/mailman/database
```

`/opt/docker-mailman/.env` anlegen. Erzeuge jedes Secret mit `openssl rand -hex 32`. Das Datenbankpasswort wird Teil einer URL, verzichte daher auf Sonderzeichen.

```
# Docker-Netzwerk für Mailman. Die Adresse des Core muss im Subnetz liegen.
MAILMAN_SUBNET=172.19.199.0/24
MAILMAN_CORE_IP=172.19.199.250

DB_PASS=<zufällig>
HYPERKITTY_KEY=<zufällig>
DJANGO_KEY=<zufällig>
SMTP_PASS=<Passwort von mailman@example.org>
```

```bash
chmod 600 /opt/docker-mailman/.env
```

`/opt/docker-mailman/docker-compose.yml` anlegen:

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
      # LMTP- und REST-Adresse, steht in den Postfix-Tabellen. Wie ipv4_address unten.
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

`/opt/mailman/core/mailman-extra.cfg` anlegen. Die Adresse des Site Owners muss Mails empfangen können.

```
[mailman]
site_owner: listmaster@example.org
```

Mailman starten, warten bis es läuft, und die Postfix-Tabellen schreiben lassen:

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

Der erste Start dauert ein paar Minuten. Schlägt `mailman aliases` fehl, warte und führe den Befehl erneut aus.

!!! warning "Nicht weitermachen, bevor diese Dateien existieren"
    `ls /opt/mailman/core/var/data/` muss `postfix_lmtp` und `postfix_domains` anzeigen. Postfix wird im nächsten Schritt so konfiguriert, dass es sie liest, und kann Mails nicht korrekt zustellen, wenn sie fehlen.

## 4. mailcow anbinden

### Compose-Override

`/opt/mailcow-dockerized/docker-compose.override.yml` anlegen oder in die vorhandene Datei einfügen:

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

Diese Zeilen an `/opt/mailcow-dockerized/data/conf/postfix/extra.cf` **anhängen**:

```
# Mailman 3
owner_request_special = no
transport_maps = pcre:/opt/postfix/conf/custom_transport.pcre, pcre:/opt/postfix/conf/local_transport, regexp:/opt/mailman/core/var/data/postfix_lmtp, proxy:mysql:/opt/postfix/conf/sql/mysql_relay_ne.cf, proxy:mysql:/opt/postfix/conf/sql/mysql_transport_maps.cf
relay_domains = proxy:mysql:/opt/postfix/conf/sql/mysql_virtual_relay_domain_maps.cf, regexp:/opt/mailman/core/var/data/postfix_domains
relay_recipient_maps = proxy:mysql:/opt/postfix/conf/sql/mysql_relay_recipient_maps.cf, regexp:/opt/mailman/core/var/data/postfix_lmtp
```

Das sind mailcows Standardwerte, ergänzt um die Tabellen von Mailman.

!!! warning "Die Reihenfolge in `transport_maps` ist wichtig"
    `postfix_lmtp` muss **vor** `mysql_relay_ne.cf` stehen. Sonst schickt Postfix Listenmails an den MX der Listen-Domain, also an sich selbst, und die Mail läuft in einer Schleife.

### nginx

`/opt/mailcow-dockerized/data/conf/nginx/mailman.conf` anlegen:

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

Wenn du IPv6 in mailcow deaktiviert hast, entferne die Zeile `listen [::]:443 ssl;`.

### Zertifikat

Die Listen-Domain in `mailcow.conf` zu `ADDITIONAL_SAN` hinzufügen. Mehrere Namen werden durch Kommas getrennt.

```
ADDITIONAL_SAN=lists.example.org
```

### Anwenden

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

## 5. Erste Anmeldung und erste Liste

1. `https://lists.example.org` öffnen und **Sign in** wählen.
2. Über **Forgot password** mit der Adresse aus `MAILMAN_ADMIN_EMAIL` das Passwort des Admin-Benutzers setzen. Die Adresse muss Mails empfangen können.
3. Eine Liste in Postorius anlegen. Für neue Listen ist in mailcow keine Änderung nötig. Lege **kein** Postfach und keinen Alias mit dem Namen einer Liste an.
4. In den Listeneinstellungen **DMARC Mitigations** öffnen und als Aktion **Replace From: with list address** wählen.
5. Ein paar Minuten warten (siehe [unten](#neue-listen-sind-postfix-nicht-sofort-bekannt)), dann eine Testnachricht von einem externen Konto senden.

Prüfe Folgendes:

- Die Nachricht kommt bei den Listenmitgliedern an.
- Die zugestellte Nachricht hat eine DKIM-Signatur von `lists.example.org`.
- Mail an eine nicht existierende Adresse wie `nothing@lists.example.org` wird abgelehnt.
- Die Nachricht erscheint im Archiv.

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

## Fallstricke

### Neue Listen sind Postfix nicht sofort bekannt

Mailman schreibt `postfix_lmtp` neu, sobald du eine Liste anlegst. Laufende Postfix-Prozesse behalten aber die alte Tabelle im Speicher, bis sie neu gestartet werden. Das kann einige Minuten dauern. In dieser Zeit werden Mails an die neue Liste mit `User unknown in relay recipient table` abgelehnt. Die Ablehnung ist endgültig: Der Absender erhält eine Unzustellbarkeitsmeldung und die Nachricht wird nicht erneut zugestellt.

Warte, bevor du eine neue Liste ankündigst, oder lade Postfix neu:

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

Dieselbe Verzögerung gilt beim Löschen einer Liste.

### Postfix kann das Mailman-Netzwerk verlieren

Schlägt der Start eines Containers fehl, zum Beispiel weil Port 25 von einem anderen Mailserver auf dem Host belegt ist, startet Docker ihn später möglicherweise **ohne** das zweite Netzwerk. Listenmails bleiben dann in der Warteschlange.

Die feste IP von `mailman-core` sorgt dafür, dass das harmlos bleibt: Eine nicht erreichbare IP stellt die Mail zurück, ein nicht auflösbarer Hostname würde sie dagegen abweisen. Prüfe nach Problemen die Netzwerke:

```bash
docker inspect -f '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}' $(docker ps -qf name=postfix-mailcow)
```

Die Ausgabe muss `mailman` enthalten. Falls nicht, verbinde den Container neu. Dasselbe gilt für `nginx-mailcow`.

```bash
docker network connect mailman $(docker ps -qf name=postfix-mailcow)
```

### Mailman muss vor mailcow existieren

Das Netzwerk `mailman` gehört zum Mailman-Projekt und ist für mailcow extern. Existiert es nicht, können mailcows Postfix und nginx nicht starten. Starte auf einem neuen Host zuerst Mailman. Entferne das Mailman-Projekt nicht, ohne auch das Override, die Zeilen in `extra.cf` und die nginx-Datei aus mailcow zu entfernen.

### Ein falsches SMTP-Passwort kann Mailman sperren

mailcows netfilter behandelt fehlgeschlagene Anmeldungen von Mailman wie alle anderen. Kann Mailman nicht versenden, prüfe das Passwort in `.env` und die Sperrliste in der mailcow-Oberfläche.

### mailcow-Updates können die Postfix-Standardwerte ändern

`extra.cf` ersetzt `transport_maps`, `relay_domains` und `relay_recipient_maps` vollständig. Vergleiche sie nach jedem mailcow-Update mit [mailcows `main.cf`](https://github.com/mailcow/mailcow-dockerized/blob/master/data/conf/postfix/main.cf) und ergänze neue Standardeinträge in deinen Zeilen.

### Mailman ist nicht Teil von mailcows Backup und Update

mailcows Backup-Skript und `update.sh` kennen Mailman nicht. Siehe unten.

## Update

Die Images sind auf die Serie `0.5` festgelegt. Lies die [Release Notes](https://github.com/maxking/docker-mailman), bevor du auf eine neuere wechselst.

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

Erstelle einen Dump der Datenbank und sichere ihn zusammen mit `/opt/mailman/core`, `/opt/mailman/web` und `/opt/docker-mailman`. Letzteres enthält deine Secrets, schütze das Backup entsprechend.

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

## Optional: Anmeldung mit OpenID Connect

Die Mailman-Weboberfläche kann deinen Identity Provider verwenden. Registriere einen Client mit der Redirect-URI `https://lists.example.org/accounts/oidc/myidp/login/callback/`, ergänze `OIDC_CLIENT_ID` und `OIDC_CLIENT_SECRET` in `.env` und im Environment von `mailman-web`, und lege dann `/opt/mailman/web/settings_local.py` an:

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

Erstelle `mailman-web` anschließend mit `up -d` neu.

## Optional: Migration von Mailman 2.1

Kopiere je Liste `config.pck` nach `/opt/mailman/core/import/` und das Archiv `<liste>.mbox` nach `/opt/mailman/web/import/`, mache beide lesbar (`chmod 644`) und führe aus:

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

`import21` übernimmt nicht alles. Prüfe danach:

- Die DMARC-Behandlung jeder Liste.
- Annahme- und Ablehnungsregeln für Nichtmitglieder, Reply-To-Einstellungen und Header-Filter.
- Fußzeilen und andere Vorlagen, die noch Mailman-2-Platzhalter wie `%(web_page_url)s` enthalten.
