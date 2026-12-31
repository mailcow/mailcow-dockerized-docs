## mailcow automatisch Updaten

Ein Update-Skript in Ihrem mailcow-dockerized Verzeichnis kümmert sich um Updates.

Führen sie das Update-Skript aus:
```
./update.sh
```

Wenn es nötig ist, wird es Sie fragen, wie Sie fortfahren möchten.
Merge-Fehler werden gemeldet.
Einige kleinere Konflikte werden automatisch korrigiert (zugunsten des mailcow-dockerized repository code).

### Major-Updates

Bei Major-Updates (z. B. `2026-11`) zeigt `update.sh` einen Link zu den Release Notes und fragt nach, bevor es weitermacht. Die Release Notes vorher lesen, sie nennen Breaking Changes und eventuell nötige Schritte. Mit `--force` entfällt die Rückfrage.

### Datenbank-Update nach einem Update

Beim ersten Start nach einem Update aktualisiert php-fpm die Datenbank. Auf großen Installationen kann das einige Minuten dauern. Dovecot, SOGo und der Watchdog warten darauf, ihre Logs zeigen `Waiting for schema update...`.

- Dovecot und der Watchdog starten nach 5 Minuten trotzdem. Zeigt das Dovecot-Log dann `DB schema is ..., expected ...`, das Log von php-fpm prüfen (`docker compose logs php-fpm-mailcow`).
- Die Datenbank-Version steht in der `docker-compose.yml` (`DB_VERSION`). Bei einer eigenen `docker-compose.yml` diesen Wert aus der aktuellen Version übernehmen.

### Optionen

```
# Optionen können kombiniert werden

# - Prüft auf Updates und zeigt Änderungen an
./update.sh --check

# - Starten Sie mailcow nicht, nachdem Sie ein Update durchgeführt haben
./update.sh --skip-start

# - Überspringt den ICMP Check auf die öffentlichen DNS Resolver (Bitte nur nutzen, wenn keinerlei ICMP Verbindungen von und zur mailcow erlaubt sind)
./update.sh --skip-ping-check

# - Wechselt die Update Quellen der mailcow auf nightly Inhalte.
./update.sh --nightly

# - Wechselt die Update Quellen der mailcow auf stable Inhalte (standard).
./update.sh --stable

# - Wechselt die Update Quellen der mailcow auf legacy Inhalte.
./update.sh --legacy

# - Erzwinge Update (unbeaufsichtigt, aber nicht unterstützt, Benutzung auf eigenes Risiko)
./update.sh --force

# - Garbage Collector ausführen, um alte Image-Tags zu bereinigen und beenden
./update.sh --gc

# - Update mit der Merge-Strategie-Option "ours" statt "theirs"
# Dies wird **Konflikte** beim Zusammenführen zugunsten Ihrer lokalen Änderungen lösen und sollte vermieden werden. Lokale Änderungen werden immer beibehalten, es sei denn, wir haben auch die Datei XY geändert.
./update.sh --ours

# - Nicht aktualisieren, nur holen von Docker Images
./update.sh --prefetch
```

### Ich habe vergessen, was ich vor dem Ausführen von update.sh geändert habe.

Siehe `git log --pretty=oneline | grep -i "before update"`, Sie werden eine Ausgabe ähnlich dieser haben:

```
22cd00b5e28893ef9ddef3c2b5436453cc5223ab Before update on 2020-09-28_19_25_45
dacd4fb9b51e9e1c8a37d84485b92ffaf6c59353 Before update on 2020-08-07_13_31_31
```

Führen Sie `git diff 22cd00b5e28893ef9ddef3c2b5436453cc5223ab` aus, um zu sehen, was sich geändert hat.

### Kann ich ein Rollback durchführen?

Nur zusammen mit einem Backup der Datenbank. Ein Update kann die Datenbank ändern (neue Tabellen und Spalten). Eine ältere Version kommt mit der neueren Datenbank nicht zurecht: Das Datenbank-Update der älteren Version scheitert oder entfernt, was es nicht kennt, z. B. die Daten neuer Funktionen.

Vor einem Major-Update mailcow sichern, mindestens die Datenbank (siehe [Backup](../backup_restore/b_n_r-backup.md)). Für ein Rollback den Commit von vor dem Update auschecken (siehe oben), das Datenbank-Backup zurückspielen und mailcow starten:
=== "docker compose (Plugin)"

    ``` bash
    docker compose down
    # Ersetzen Sie die Commit-ID 22cd00b5e28893ef9ddef3c2b5436453cc5223ab durch Ihre ID
    git checkout 22cd00b5e28893ef9ddef3c2b5436453cc5223ab
    docker compose pull
    docker compose up -d
    ```

=== "docker-compose (Standalone)"

    ``` bash
    docker-compose down
    # Ersetzen Sie die Commit-ID 22cd00b5e28893ef9ddef3c2b5436453cc5223ab durch Ihre ID
    git checkout 22cd00b5e28893ef9ddef3c2b5436453cc5223ab
    docker-compose pull
    docker-compose up -d
    ```

### Hooks

Sie können sich in den Update-Mechanismus einklinken, indem Sie Skripte namens `pre_commit_hook.sh` und `post_commit_hook.sh` zu Ihrem mailcows-Root-Verzeichnis hinzufügen. Siehe [hier](../manual-guides/u_e-update-hooks.md) für weitere Details.

## Update-Zyklus

- Wir planen in jedem Monat ein neues Hauptupdate zu veröffentlichen.
- Die Updates sind wie folgt nummeriert: `JJJJ-MM` (Beispiel: `2022-05`).
- Fehlerkorrekturen eines Hauptupdates werden bei uns als "Revisionen" wie a,b,c (Beispiele: `2022-05a`, `2022-05b` usw.) erscheinen.

## Update-Varianten

**stable**: Diese Updates sind für den Produktivbetrieb geeignet.

**legacy**: Diese Updates bleiben auf mailcow 2026-12c und enthalten nur Sicherheitskorrekturen, bis zum 31. Juli 2027. Siehe [Legacy Updates beziehen](#legacy-updates-beziehen).

**nightly**: Diese Updates sind **NICHT** für den Produktivbetrieb geeignet und dienen lediglich dem Testen. Die nightly Updates sind den stabilen Updates vorraus, da in diesen neue und auch umfangreichere Funktionen getestet werden bevor diese für alle User Live gehen.


## Legacy Updates beziehen
### Infos zu den Legacy Updates
Die Legacy-Version ist für bestehende Installationen gedacht, die noch nicht auf neuere Versionen aktualisiert werden sollen. Sie bleibt auf mailcow 2026-12c und erhält nur Sicherheitskorrekturen, keine neuen Funktionen und keine anderen Fehlerkorrekturen.

!!! danger "Achtung"
    - Sicherheitskorrekturen gibt es bis zum **31. Juli 2027**. Vor diesem Datum zurück auf die stabilen Updates wechseln.
    - Von einer neueren Version führt kein Weg zurück: Sobald mailcow neuer als 2026-12c ist, lehnt `update.sh` den Wechsel auf legacy ab.
    - `./update.sh --force` fragt vor einem großen Update nicht nach. Laufen Updates automatisch, vorher auf legacy wechseln.

### Wie bekomme ich Legacy Updates?
Um auf die Legacy Updates zu wechseln, muss das Update-Skript ausgeführt werden:
```
./update.sh --legacy
```

Eine ältere mailcow wird dabei auf 2026-12c aktualisiert. Eigene Änderungen an der Konfiguration bleiben wie bei jedem Update erhalten. Spätere Updates werden wie gewohnt mit `./update.sh` installiert.

Installationen, die schon die bisherige Legacy-Version (mailcow 2025-02) nutzen, erhalten mit dem nächsten Update mailcow 2026-12c. `update.sh` zeigt die großen Versionen dazwischen an und fragt nach, bevor es weitergeht. Vorher die Release Notes dieser Versionen lesen.

Zurück auf die stabilen Updates:
```
./update.sh --stable
```

Eigene Änderungen bleiben auch dabei erhalten, wie bei jedem Update. `update.sh` sichert sie zusätzlich im Ordner `update_diffs`.

### Legacy-Version auf einem neuen Server
Für den Umzug einer bestehenden Installation auf einen neuen Server den Legacy-Branch klonen und darin `./generate_config.sh` ausführen:
```
git clone -b legacy https://github.com/mailcow/mailcow-dockerized
```

## Nightly Updates beziehen
### Infos zu den Nightly Updates
Seit dem 2022-08 Update gibt es die Möglichkeit die Update quellen zu ändern. Bisher diente der master Branch auf GitHub als einzige (offizieller) Update Quelle. Mit dem August 2022 Update gibt es aber nun noch den Nightly Branch welcher instabile und größere Änderungen zum testen und Feedback geben enthält.

Dabei bekommt der Nightly Branch immer dann neue Updates, wenn irgendetwas am mailcow Projekt fertig gemacht wurde was in die neue Hauptversion reinkommt.

Neben den offensichtlichen neuerungen welche sowieso im nächsten Major Update enthalten sein werden enthält er ebenfalls erstmal exklusive Features welche eine längere Testzeit brauchen.

### Wie bekomme ich Nightly Updates?
Der Vorgang ist relativ simpel. Mit dem 2022-08 Update (ein Update auf die Version voraussgesetzt) ist es möglich die `update.sh` mit dem Parameter `--nightly` zu starten.

!!! danger "Achtung"
    Bitte machen Sie vorher ein Backup oder folgen Sie dem Abschnitt [Best Practice Nightly Update](#best-practice-nightly-update) bevor Sie auf die Nightly Builds von mailcow wechseln. Wir sind für keinerlei Datenverluste/korruptionen verantwortlich, also arbeiten Sie mit bedacht!

Das Skript wird nun den Branch wechseln mit `git checkout nightly` d.h. es wird auch wieder nach den IPv6 Einstellungen fragen. Das ist aber normal.

Sollte alles problemlos geklappt haben (wofür wir ja auch vorsichtshalber ein Backup vorher gemacht haben) sollte nun in der mailcow UI unten rechts die aktuelle Versionsnummer samt Datumsstempel abgebildet sein: <br>
![nightly footer](../assets/images/i_u_m/nightly_footer.png)

### Best Practice Nightly Update
!!! info
    Wir empfehlen die Benutzung des Nightly Updates nur dann, wenn Ihr eine weitere Maschine oder VM besitzt und diese **NICHT** Produktiv nutzt.

1. Das [Cold-Standby Skript](../backup_restore/b_n_r-coldstandby.de.md) nutzen um die Maschine **vor** dem Schwenk auf die Nightly Builds auf ein anderes System zu kopieren.
2. Das `update.sh` Skript auf der neuen Maschine mit dem Parameter `--nightly` ausführen und bestätigen.
3. Die Nightly Updates auf der sekundären Maschine erleben/testen.
