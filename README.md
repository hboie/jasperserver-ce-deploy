# jasperserver-ce-deploy

Docker-Compose-Deployment für **TIBCO JasperReports Server Community Edition 7.8.0**
mit PostgreSQL.

Dieses Repository enthält ausschließlich das **Deployment** (Compose-Datei und
Konfigurationsvorlage). Die verwendeten Docker-Images werden im separaten Projekt
[**docker-jasperserver-ce**](https://github.com/hboie/docker-jasperserver-ce) gebaut –
dort ist auch beschrieben, wie die JasperReports-Server-Distribution vorbereitet und
die Font-Extensions (Microsoft Core Fonts, Open Sans) erzeugt werden.

## Services

| Service | Image | Zweck |
|---|---|---|
| `postgres` | `postgres:13` | Repository-Datenbank |
| `jasperserver-init` | `jasperserver-ce-init:7.8.0` | Einmaliger Init: legt Repository-DB, Schema und Keystore an (buildomatic); wartet auf Postgres und beendet sich danach |
| `jasperserver` | `jasperserver-ce:7.8.0` | Tomcat mit der JasperReports-Server-Webapp (Ports 8080/8443) |

Init- und Webapp-Container teilen sich das Keystore-Volume (`jasper_keystore`,
`.jrsks`/`.jrsksp`) – das ist für die Anmeldung zwingend erforderlich.

## Voraussetzungen

* Docker Engine mit Compose-Plugin (`docker compose`)
* Die beiden Images `jasperserver-ce:7.8.0` und `jasperserver-ce-init:7.8.0`
  müssen lokal vorhanden sein → siehe
  [docker-jasperserver-ce](https://github.com/hboie/docker-jasperserver-ce)
  (Schnellstart-Anleitung dort, Schritte 1–3)

## Erste Inbetriebnahme

```bash
# 1. Konfigurationsvorlage kopieren und sichere Passwörter eintragen
cp .env.example .env
vi .env

# 2. Stack starten
docker compose up -d

# 3. Datenbank-Initialisierung beobachten
docker compose logs -f jasperserver-init
```

Im Init-Log sollte u. a. erscheinen:

```
Initializing jasperserver repository database
... create-js-db ... init-js-db-ce ... import-minimal-ce ... BUILD SUCCESSFUL
```

Danach startet die Webapp (erster Start dauert 1–3 Minuten, Fortschritt mit
`docker compose logs -f jasperserver` verfolgen):

* URL: `http://<server>:8080/jasperserver`
* Login: `jasperadmin` / `jasperadmin` → **Passwort nach dem ersten Login ändern!**

## Konfiguration (`.env`)

Alle Einstellungen werden über die lokale `.env` vorgenommen; die
[`.env.example`](.env.example) dokumentiert jede Variable. Die `.env` enthält
Zugangsdaten und ist per `.gitignore` vom Repository ausgeschlossen –
**niemals committen**.

Wichtige Punkte (Details in den Kommentaren der `.env.example`):

* `POSTGRES_DB` muss `postgres` bleiben – die Repository-DB legt der
  Init-Container selbst an.
* `DB_PASSWORD` und `POSTGRES_PASSWORD` müssen übereinstimmen.
* `POSTGRES_PASSWORD` wirkt nur bei der **Erst-Initialisierung** des
  `pgdata`-Volumes. Spätere Änderungen erfordern `ALTER USER` in der laufenden
  Datenbank oder einen Neuaufbau der Volumes.

## Betrieb

### Logs

```bash
docker compose logs -f jasperserver        # Webapp
docker compose logs jasperserver-init      # Init (einmaliger Lauf)
docker compose logs -f postgres            # Datenbank
```

### Stack aktualisieren (neue Images)

```bash
# Images im Build-Repo neu bauen, dann:
docker compose up -d --force-recreate jasperserver
```

Die Webapp liegt bewusst in **keinem** Volume – sie kommt bei jedem
Container-Neustart frisch aus dem Image. Reports, Benutzer und Konfiguration
liegen in der Datenbank (`pgdata`-Volume) und bleiben erhalten.

### Kompletter Neuaufbau („from scratch“)

```bash
docker compose down -v    # entfernt auch ALLE Volumes (inkl. Datenbank!)
docker compose up -d
```

**Achtung:** Dabei gehen alle Reports, Benutzer und Einstellungen verloren.
Keystore und Datenbank gehören zusammen – wird eines zurückgesetzt, muss auch
das andere neu aufgebaut werden; `down -v` erledigt beides konsistent.

### Beispieldaten laden (optional, z. B. für Tests)

Der Init-Container kann die mitgelieferten Beispieldaten installieren
(Beispiel-Reports im Repository sowie die Demo-Datenbanken `foodmart` und
`sugarcrm`). Dazu im Service `jasperserver-init` der `docker-compose.yml` die
Umgebungsvariable setzen (bzw. die auskommentierte Zeile aktivieren):

```yaml
      JRS_LOAD_SAMPLES: "true"
```

Zu beachten:

* Die Beispieldaten werden **nur bei der Erst-Initialisierung** geladen –
  existiert die Repository-DB bereits, überspringt der Init-Container das
  Laden komplett. Für eine bestehende Instanz ist also ein kompletter
  Neuaufbau nötig (`docker compose down -v`, siehe oben).
* Das Laden der Demo-Datenbanken dauert mehrere Minuten (Fortschritt mit
  `docker compose logs -f jasperserver-init` verfolgen).
* Für den Produktivbetrieb sollten die Beispieldaten **nicht** installiert
  werden; die Option ist vor allem für Test-/Entwicklungsinstanzen gedacht,
  z. B. für die Integrationstests des PHP-REST-Clients
  [hboie/JasperRestClient](https://github.com/hboie/JasperRestClient).

### Backup

Das Wesentliche ist die Datenbank:

```bash
docker exec jrs-postgres pg_dump -U postgres jasperserver > jasperserver-$(date +%F).sql
```

Zusätzlich das Keystore-Volume sichern (ohne den Keystore sind die in der DB
verschlüsselten Werte nicht nutzbar):

```bash
docker run --rm -v jasperserver-ce-deploy_jasper_keystore:/ks -v "$PWD":/backup \
  alpine tar czf /backup/jasper-keystore-$(date +%F).tgz -C /ks .
```

## Support

Keine Gewährleistung, keine Support-Zusagen. Fragen zu JasperReports Server:
[Jaspersoft Community](https://community.jaspersoft.com).
