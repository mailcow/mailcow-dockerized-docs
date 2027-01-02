[Hmail](https://github.com/AprendendoLinux/hmail) ist ein quelloffener (MIT) Webmailer, der für mailcow entwickelt wurde. Er vereint E-Mail, Kalender, Kontakte, Aufgaben, Notizen und Filter auf einer Seite, auf dem Computer und auf dem Smartphone. Die Oberfläche gibt es auf Englisch und Portugiesisch.

Hmail läuft neben SOGo und ersetzt es nicht: Kalender, Kontakte und Aufgaben sind dieselben, die SOGo bereits speichert, und die Filter werden als Sieve-Skript in der Mailbox abgelegt. In der [öffentlichen Demo](https://hmail.henrique.tec.br/demo) können Sie Hmail ohne Anmeldung ausprobieren.

!!! info
    Hmail ist ein unabhängiges Projekt und wird nicht vom mailcow-Team betreut. Bitte melden Sie Probleme im [Issue-Tracker von Hmail](https://github.com/AprendendoLinux/hmail/issues).

In dieser Anleitung läuft mailcow unter _mail.example.com_ und Hmail wird unter _webmail.example.com_ laufen. Richten Sie den DNS-Eintrag des zweiten Namens vorab auf denselben Server.

## Installation

1\. Erzeugen Sie im mailcow-Verzeichnis ein Passwort für die Datenbank und ein Geheimnis, das die von Hmail gespeicherten Daten schützt. Notieren Sie beide Werte:

``` bash
openssl rand -hex 32
openssl rand -hex 32
```

2\. Erstellen Sie die Datenbank im MySQL-Container von mailcow, mit dem ersten Wert als Passwort:

``` bash
source mailcow.conf
docker exec -it $(docker ps -f name=mysql-mailcow -q) mysql -uroot -p${DBROOT} -e "CREATE DATABASE hmail CHARACTER SET utf8mb4;"
docker exec -it $(docker ps -f name=mysql-mailcow -q) mysql -uroot -p${DBROOT} -e "CREATE USER 'hmail'@'%' IDENTIFIED BY 'DATABASE_PASSWORD';"
docker exec -it $(docker ps -f name=mysql-mailcow -q) mysql -uroot -p${DBROOT} -e "GRANT ALL PRIVILEGES ON hmail.* TO 'hmail'@'%';"
```

3\. Öffnen Sie `docker-compose.override.yml` und fügen Sie Hmail mit beiden Werten hinzu:

``` yaml
services:

  hmail-mailcow:
    image: ghcr.io/aprendendolinux/hmail:0.26.0
    restart: always
    stop_grace_period: 50s
    read_only: true
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    depends_on:
      - mysql-mailcow
    environment:
      - TZ=${TZ}
      - DBSERVER=mysql
      - DBNAME=hmail
      - DBUSER=hmail
      - DBPASSWD=DATABASE_PASSWORD
      - HMAIL_SEGREDO=SECRET
    networks:
      mailcow-network:
        aliases:
          - hmail
```

!!! warning
    Bewahren Sie eine Kopie des Geheimnisses auf. Ohne es können die von Hmail gespeicherten Passwörter nicht mehr gelesen werden, und die Zwei-Faktor-Authentifizierung sowie Passkeys funktionieren nicht mehr.

4\. Erstellen Sie `data/conf/nginx/hmail.conf`:

``` nginx
server {
  listen 443 ssl;
  listen [::]:443 ssl;
  http2 on;
  server_name webmail.example.com;

  ssl_certificate /etc/ssl/mail/cert.pem;
  ssl_certificate_key /etc/ssl/mail/key.pem;

  client_max_body_size 40m;

  location / {
    resolver 127.0.0.11 valid=30s;
    set $hmail http://hmail:8080;
    proxy_pass $hmail;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto https;
    proxy_buffering off;
    proxy_read_timeout 1h;
  }
}
```

5\. Fügen Sie den Namen in `mailcow.conf` dem Zertifikat hinzu. Falls dort bereits andere Namen stehen, trennen Sie diese mit Kommas:

```
ADDITIONAL_SAN=webmail.example.com
```

6\. Starten Sie Hmail und starten Sie nginx neu:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d
    docker compose restart nginx-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d
    docker-compose restart nginx-mailcow
    ```

## Konfiguration

1\. Öffnen Sie `https://webmail.example.com/admin`. Die Seite fragt nach einem Code, der nur im Log des Containers steht, hinter `codigo=`:

=== "docker compose (Plugin)"

    ``` bash
    docker compose logs hmail-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose logs hmail-mailcow
    ```

2\. Legen Sie den Administrator von Hmail an. Dieses Konto ist unabhängig von den Mailboxen und den mailcow-Administratoren.

3\. Geben Sie unter **Mail server** die Adresse `https://mail.example.com` ein, klicken Sie auf **Fill in everything**, testen Sie jede Zeile und speichern Sie.

4\. Verknüpfen Sie unter **Domains** den Namen `webmail.example.com` mit Ihrer E-Mail-Domain.

5\. Klicken Sie unter **Security** auf **Detect** und speichern Sie, damit das Login-Limit pro Person gilt und nicht für den Proxy.

Ihre Benutzer können sich nun unter `https://webmail.example.com` mit ihrer mailcow-Adresse und ihrem Passwort anmelden. Für Kalender, Kontakte und Aufgaben muss in den Mailboxen das Protokoll CalDAV/CardDAV erlaubt sein.

!!! info
    Das Ändern und Zurücksetzen von Passwörtern ist optional und benötigt einen API-Schlüssel von mailcow mit Lese- und Schreibzugriff. Siehe die [Installationsanleitung von Hmail](https://hmail.henrique.tec.br/en/install/) (Englisch).

## Update

Ändern Sie die Version in `docker-compose.override.yml` und führen Sie aus:

=== "docker compose (Plugin)"

    ``` bash
    docker compose pull hmail-mailcow
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose pull hmail-mailcow
    docker-compose up -d
    ```

## Deinstallation

E-Mails, Kalender und Kontakte bleiben in mailcow erhalten. Was nur in Hmail existiert, wird mit dessen Datenbank gelöscht: Notizen, Signaturen, Farben der Labels, geplante Nachrichten und Einstellungen.

1\. Entfernen Sie `hmail-mailcow` aus `docker-compose.override.yml`, löschen Sie `data/conf/nginx/hmail.conf` und führen Sie aus:

=== "docker compose (Plugin)"

    ``` bash
    docker compose up -d --remove-orphans
    docker compose restart nginx-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose up -d --remove-orphans
    docker-compose restart nginx-mailcow
    ```

2\. Löschen Sie die Datenbank:

``` bash
source mailcow.conf
docker exec -it $(docker ps -f name=mysql-mailcow -q) mysql -uroot -p${DBROOT} -e "DROP DATABASE hmail; DROP USER 'hmail'@'%';"
```
