Erstellen Sie eine Datei `data/conf/dovecot/extra.conf` - falls nicht vorhanden - und fügen Sie Ihren zusätzlichen Inhalt hier ein.

Starten Sie `dovecot-mailcow` neu, um Ihre Änderungen zu übernehmen:


=== "docker compose (Plugin)"

    ``` bash
    docker compose restart dovecot-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart dovecot-mailcow
    ```

## Eigene Authentifizierungsbackends

Dovecot liest `data/conf/dovecot/auth-extra.conf` vor den standardmäßigen `passdb`-Blöcken von mailcow ein. Verwenden Sie diese optionale Datei, wenn ein Backend zuerst aufgerufen werden soll. Fehlt die Datei, bleibt die Authentifizierung unverändert.

### XOAUTH2 und OAUTHBEARER für IMAP und SMTP

Dieses Beispiel setzt voraus, dass in `data/conf/dovecot/dovecot.conf` die Zeile `!include_try /etc/dovecot/auth-extra.conf` vor dem ersten aktiven `passdb`-Block steht. Das Lua-Backend verarbeitet nur Bearer-Token. PLAIN und LOGIN verwenden weiterhin die Standard-Backends von mailcow.

!!! warning "Verwenden Sie separate OAuth2-Clients für den Mailzugriff"
    Der Einwilligungsdialog beschreibt nur den Profilzugriff. In diesem Beispiel gewähren gültige `profile`-Token der aufgeführten Clients auch Zugriff auf E-Mails. Das gilt auch für bereits ausgestellte Token. Informieren Sie die Benutzer vor der Freischaltung und verlangen Sie TLS für alle Verbindungen.

1. Registrieren Sie in mailcow einen eigenen OAuth2-Client mit der Weiterleitungs-URI Ihres Mailprogramms. Fordern Sie nur den Scope `profile` an und verwenden Sie das Feld `email` als Anmeldenamen.
2. Stellen Sie sicher, dass Dovecot `https://<MAILCOW_HOSTNAME>/oauth/profile` erreichen und das TLS-Zertifikat überprüfen kann.
3. Sichern Sie vorhandene Dateien. Prüfen Sie das [Lua-Beispielskript](https://github.com/mfuryto/mailcow-dockerized/blob/75abfb533f37eff215dd0b3fb223048d7d4bc2ea/examples/dovecot-oauth2/oauth-verify.lua) und speichern Sie es als `data/conf/dovecot/auth/oauth-verify.lua`. Es prüft Token, Client-ID, Postfach, Domain und Protokollberechtigungen in der mailcow-Datenbank und gleicht anschließend die E-Mail-Adresse mit `/oauth/profile` ab.
4. Ergänzen Sie `data/conf/dovecot/auth-extra.conf` um die folgende Konfiguration. Ersetzen Sie `REPLACE_WITH_CLIENT_IDS` durch eine oder mehrere öffentliche Client-IDs, getrennt durch Kommas ohne Leerzeichen. Tragen Sie hier niemals Client-Geheimnisse ein.

``` conf
auth_mechanisms = $auth_mechanisms xoauth2 oauthbearer
ssl_client_ca_file = /etc/ssl/certs/ca-certificates.crt
import_environment = $import_environment MARIADB_TLS_DISABLE_PEER_VERIFICATION MAILCOW_HOSTNAME OAUTH_CLIENT_IDS=REPLACE_WITH_CLIENT_IDS

passdb {
  driver = lua
  mechanisms = xoauth2 oauthbearer
  args = file=/etc/dovecot/auth/oauth-verify.lua blocking=yes cache_key=%s:%u:%w:%{session}
  result_success = return-ok
  result_failure = return-fail
  result_internalfail = return-fail
}
```

Prüfen Sie im mailcow-Verzeichnis, ob die Lua-`passdb` an erster Stelle steht und `auth_mechanisms` die Mechanismen `plain login xoauth2 oauthbearer` enthält.

=== "docker compose (Plugin)"

    ``` bash
    docker compose exec -T dovecot-mailcow doveconf -n
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose exec -T dovecot-mailcow doveconf -n
    ```

Wenn die Konfiguration stimmt, starten Sie Dovecot neu. Dabei werden aktive Verbindungen getrennt.

=== "docker compose (Plugin)"

    ``` bash
    docker compose restart dovecot-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart dovecot-mailcow
    ```

Testen Sie die IMAP-Anmeldung und den SMTP-Versand mit einem Testkonto. Prüfen Sie, ob ein nicht aufgeführter Client abgewiesen wird und die Passwortanmeldung weiterhin funktioniert.

Um das Beispiel zu deaktivieren, stellen Sie die vorherige `auth-extra.conf` wieder her oder benennen Sie die neu angelegte Datei in `auth-extra.conf.disabled` um. Starten Sie anschließend Dovecot neu.
