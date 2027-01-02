[Hmail](https://github.com/AprendendoLinux/hmail) is an open source (MIT) webmail made for mailcow. It brings mail, calendar, contacts, tasks, notes and filters together in one page, in English and Portuguese, on the computer and on the phone.

It runs next to SOGo and does not replace it: the calendars, contacts and tasks are the ones SOGo already stores, and the filters are written to the mailbox as a Sieve script. You can try it in the [public demo](https://hmail.henrique.tec.br/demo), without signing up.

!!! info
    Hmail is an independent project and is not maintained by the mailcow team. Please report problems in [its own issue tracker](https://github.com/AprendendoLinux/hmail/issues).

In this guide, mailcow runs at _mail.example.com_ and Hmail will run at _webmail.example.com_. Point the DNS of the second name to the same server before you start.

## Install

1\. In the mailcow directory, draw a password for the database and a secret that protects what Hmail stores. Note down both:

``` bash
openssl rand -hex 32
openssl rand -hex 32
```

2\. Create the database inside mailcow's MySQL container, with the first value as the password:

``` bash
source mailcow.conf
docker exec -it $(docker ps -f name=mysql-mailcow -q) mysql -uroot -p${DBROOT} -e "CREATE DATABASE hmail CHARACTER SET utf8mb4;"
docker exec -it $(docker ps -f name=mysql-mailcow -q) mysql -uroot -p${DBROOT} -e "CREATE USER 'hmail'@'%' IDENTIFIED BY 'DATABASE_PASSWORD';"
docker exec -it $(docker ps -f name=mysql-mailcow -q) mysql -uroot -p${DBROOT} -e "GRANT ALL PRIVILEGES ON hmail.* TO 'hmail'@'%';"
```

3\. Open `docker-compose.override.yml` and add Hmail, with both values:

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
    Keep a copy of the secret. Without it, the passwords Hmail stores cannot be read anymore, and two-step verification and passkeys stop working.

4\. Create `data/conf/nginx/hmail.conf`:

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

5\. Add the name to the certificate, in `mailcow.conf`. If there are other names already, separate them with commas:

```
ADDITIONAL_SAN=webmail.example.com
```

6\. Start Hmail and restart nginx:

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

## Configure

1\. Open `https://webmail.example.com/admin`. The page asks for a code that is only in the log of the container, after `codigo=`:

=== "docker compose (Plugin)"

    ``` bash
    docker compose logs hmail-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose logs hmail-mailcow
    ```

2\. Create the administrator of Hmail. This account is separate from the mailboxes and from the mailcow administrators.

3\. In **Mail server**, enter `https://mail.example.com`, click **Fill in everything**, test each line and save.

4\. In **Domains**, connect `webmail.example.com` to your email domain.

5\. In **Security**, click **Detect** and save, so that the login limit applies to each person and not to the proxy.

Your users can now sign in at `https://webmail.example.com` with their mailcow address and password. For the calendar, contacts and tasks, their mailboxes need the CalDAV/CardDAV protocol allowed.

!!! info
    Changing and recovering passwords is optional and needs a read-write API key of mailcow. See the [installation guide of Hmail](https://hmail.henrique.tec.br/en/install/).

## Update

Change the version in `docker-compose.override.yml` and run:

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

## Remove

The messages, calendars and contacts stay in mailcow. What only exists in Hmail is deleted with its database: notes, signatures, label colors, scheduled messages and preferences.

1\. Remove `hmail-mailcow` from `docker-compose.override.yml`, delete `data/conf/nginx/hmail.conf` and run:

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

2\. Delete the database:

``` bash
source mailcow.conf
docker exec -it $(docker ps -f name=mysql-mailcow -q) mysql -uroot -p${DBROOT} -e "DROP DATABASE hmail; DROP USER 'hmail'@'%';"
```
