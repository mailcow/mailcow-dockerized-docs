
## Spam filter thresholds (global)

Each user is able to change [their spam rating individually](../mailcow-UI/u_e-mailcow_ui-spamfilter.en.md). To define a new **server-wide** limit, edit `data/conf/rspamd/local.d/actions.conf`:

```cpp
reject = 15;
add_header = 8;
greylist = 7;
```

Save the file and restart "rspamd-mailcow":
=== "docker compose (Plugin)"

    ``` bash
    docker compose restart rspamd-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart rspamd-mailcow
    ```

!!! warning
    Existing settings of users will not be overwritten!

To reset custom defined thresholds, run:
=== "docker compose (Plugin)"

    ``` bash
    source mailcow.conf
    docker compose exec mysql-mailcow mysql -umailcow -p$DBPASS mailcow -e "delete from filterconf where option = 'highspamlevel' or option = 'lowspamlevel';"
    # or:
    docker compose exec mysql-mailcow mysql -umailcow -p$DBPASS mailcow -e "delete from filterconf where option = 'highspamlevel' or option = 'lowspamlevel' and object = 'only-this-mailbox@example.org';"
    ```

=== "docker-compose (Standalone)"

    ``` bash
    source mailcow.conf
    docker-compose exec mysql-mailcow mysql -umailcow -p$DBPASS mailcow -e "delete from filterconf where option = 'highspamlevel' or option = 'lowspamlevel';"
    # or:
    docker-compose exec mysql-mailcow mysql -umailcow -p$DBPASS mailcow -e "delete from filterconf where option = 'highspamlevel' or option = 'lowspamlevel' and object = 'only-this-mailbox@example.org';"
    ```

---

## Custom reject messages

The default spam reject message can be changed by adding a new file `data/conf/rspamd/override.d/worker-proxy.custom.inc` with the following content:

```
reject_message = "My custom reject message";
```

Save the file and restart Rspamd:
=== "docker compose (Plugin)"

    ``` bash
    docker compose restart rspamd-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart rspamd-mailcow
    ```

While the above works for rejected mails with a high spam score, prefilter reject actions will ignore this setting. For these maps, the multimap module in Rspamd needs to be adjusted:

1. Find prefilet reject symbol for which you want change message, to do it run: `grep -R "SYMBOL_YOU_WANT_TO_ADJUST" /opt/mailcow-dockerized/data/conf/rspamd/`

2. Add your custom message as new line:

    ```
    GLOBAL_RCPT_BL {
    type = "rcpt";
    map = "${LOCAL_CONFDIR}/custom/global_rcpt_blacklist.map";
    regexp = true;
    prefilter = true;
    action = "reject";
    message = "Sending mail to this recipient is prohibited by postmaster@your.domain";
    }
    ```

3. Save the file and restart Rspamd:

=== "docker compose (Plugin)"

    ``` bash
    docker compose restart rspamd-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart rspamd-mailcow
    ```

---

## Discard instead of reject

If you want to silently drop a message, create or edit the file `data/conf/rspamd/override.d/worker-proxy.custom.inc` and add the following content:

```
discard_on_reject = true;
```

Restart Rspamd:
=== "docker compose (Plugin)"

    ``` bash
    docker compose restart rspamd-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart rspamd-mailcow
    ```

---

## Enable the Bannwerk domain reputation

Rspamd 4.3.2 and later includes the rule `BSNREP`, which is disabled by default. It looks up the domain of the From header in the reputation zone of [Bannwerk](https://bannwerk.de/), a third-party service run by BSNSoft Solutions GmbH in Germany.

To enable it, add the following block inside `rbls { }` in `data/conf/rspamd/local.d/rbl.conf`:

```
  BSNREP {
    enabled = true;
    rbl = "dnsbl.bannwerk.de";
    exclude_users = true;
    exclude_local = true;
  }
```

The last two lines skip mail from authenticated users and local networks.

Restart Rspamd:
=== "docker compose (Plugin)"

    ``` bash
    docker compose restart rspamd-mailcow
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose restart rspamd-mailcow
    ```

**Scoring:** `BSNREP_MEDIUM`, `BSNREP_LOW` and `BSNREP_BAD` add 1, 4 and 6 points. If the mail passes SPF, DKIM or DMARC, mailcow adds another 2 points (`BAD_REP_POLICIES`). `BSNREP_BAD` can therefore reach the default `add_header` threshold of 8 on its own and move a message to the Junk folder. To lower its weight, change the score of the symbol in the Rspamd UI.

**Query limit:** Without an account, 100 queries per hour and IP address are free. Queries above the limit are answered with NXDOMAIN, so Rspamd treats these domains as not listed and you will not see an error. A free [registration](https://bannwerk.de/signup) raises the limit to 1,000 queries per hour and 5,000 per day.

!!! warning
    The sender domains of incoming mail are sent to a third party. Bannwerk stores each query together with the IP address of your DNS resolver for 30 days. See the [privacy policy](https://bannwerk.de/privacy/en).
