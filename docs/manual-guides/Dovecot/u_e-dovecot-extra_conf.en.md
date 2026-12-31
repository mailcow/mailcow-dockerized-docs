Create a file `data/conf/dovecot/extra.conf` - if missing - and add your additional content here.

Restart `dovecot-mailcow` to apply your changes:

=== "docker compose (Plugin)"

    ``` bash
    docker compose restart dovecot-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart dovecot-mailcow
    ```

## Custom authentication backends

Dovecot reads `data/conf/dovecot/auth-extra.conf` before mailcow's default `passdb` blocks. Use this optional file when a backend needs to run first. If the file is absent, authentication stays unchanged.

### XOAUTH2 and OAUTHBEARER for IMAP and SMTP

This example requires `!include_try /etc/dovecot/auth-extra.conf` before the first active `passdb` in `data/conf/dovecot/dovecot.conf`. The Lua backend handles only bearer tokens. PLAIN and LOGIN continue to use mailcow's default backends.

!!! warning "Use dedicated OAuth2 clients"
    The consent screen describes profile access only. This example also grants mail access to valid `profile` tokens from the listed clients, including tokens issued earlier. Inform users before enabling a client and require TLS for all connections.

1. Register a dedicated OAuth2 client in mailcow with the redirect URI provided by your mail application. Request only the `profile` scope and use the `email` field as the login name.
2. Make sure Dovecot can reach `https://<MAILCOW_HOSTNAME>/oauth/profile` and verify its TLS certificate.
3. Back up any existing files. Review the [example Lua script](https://github.com/mfuryto/mailcow-dockerized/blob/75abfb533f37eff215dd0b3fb223048d7d4bc2ea/examples/dovecot-oauth2/oauth-verify.lua) and save it as `data/conf/dovecot/auth/oauth-verify.lua`. It checks the token, client ID, mailbox, domain and protocol permissions in mailcow's database, then verifies the email address against `/oauth/profile`.
4. Add the following to `data/conf/dovecot/auth-extra.conf`. Replace `REPLACE_WITH_CLIENT_IDS` with one or more public client IDs separated by commas without spaces. Never put client secrets in this file.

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

From the mailcow directory, check that the Lua `passdb` comes first and `auth_mechanisms` includes `plain login xoauth2 oauthbearer`.

=== "docker compose (Plugin)"

    ``` bash
    docker compose exec -T dovecot-mailcow doveconf -n
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose exec -T dovecot-mailcow doveconf -n
    ```

If the configuration is correct, restart Dovecot. This disconnects active sessions.

=== "docker compose (Plugin)"

    ``` bash
    docker compose restart dovecot-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart dovecot-mailcow
    ```

Test IMAP login and SMTP submission with a dedicated account. Confirm that an unlisted client is rejected and password login still works.

To disable the example, restore the previous `auth-extra.conf` or rename the newly created file to `auth-extra.conf.disabled`, then restart Dovecot.
