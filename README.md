# Unraid Templates

> [Deutsch](#deutsch) | [English](#english)

<a id="deutsch"></a>

## Deutsch

Unraid Docker-Templates für meine Self-Hosted Apps.

### Verfügbare Apps

| App | Beschreibung | Docker Hub |
|---|---|---|
| [TaskFlow](apps/taskflow.xml) | Projekt- & Aufgabenverwaltung (Kanban, Drag & Drop, LDAP) | [floppy001/taskflow](https://hub.docker.com/r/floppy001/taskflow) |
| [WebDash](apps/webdash.xml) | Schlankes Server-Dashboard mit Docker-Erkennung | [floppy001/webdash](https://hub.docker.com/r/floppy001/webdash) |

### Ports, Pfade und Variablen

Werte aus den Templates. Die Spalte „Standard“ zeigt den Wert auf dem Host. Alle Werte lassen sich bei der Installation ändern.

**TaskFlow**

| Typ | Container | Standard | Beschreibung |
|---|---|---|---|
| Port (tcp) | `80` | `8080` | Weboberfläche |
| Pfad (rw) | `/var/www/html/data` | `/mnt/user/appdata/taskflow` | Konfiguration und Daten |
| Variable | `TASKFLOW_ADMIN_USER` | `admin` | Admin-Benutzername (wird beim ersten Start angelegt) |
| Variable | `TASKFLOW_ADMIN_PASS` | `admin` | Admin-Passwort, **unbedingt ändern**. Leer bedeutet ebenfalls `admin`. Wird bei jedem Containerstart gesetzt und überschreibt ein in der Oberfläche geändertes Passwort |
| Variable | `TASKFLOW_ADMIN_NAME` | `Administrator` | Anzeigename des Admins (bei jedem Start gesetzt) |
| Variable | `TZ` | `Europe/Berlin` | Zeitzone |

**WebDash**

| Typ | Container | Standard | Beschreibung |
|---|---|---|---|
| Port (tcp) | `80` | `8080` | Weboberfläche |
| Pfad (rw) | `/var/www/html/.dashboard` | `/mnt/user/appdata/webdash` | Konfiguration und Daten |
| Pfad | `/var/run/docker.sock` | `/var/run/docker.sock` | Docker-Socket für die Container-Erkennung |
| Variable | `WEBDASH_DOCKER_MODE` | `true` | Docker-Container-Erkennung an/aus |
| Variable | `WEBDASH_HOST_IP` | leer (automatisch) | Host-IP für Container-Links |
| Variable | `WEBDASH_HOSTNAME` | leer (System-Hostname) | Anzeigename im Dashboard |
| Variable | `WEBDASH_SCAN_DIR` | leer | Zusätzliches Verzeichnis, in dem nach Web-Apps gesucht wird |

Beide Apps nutzen dieselbe Standard-Portzuordnung `8080`. Wer beide installiert, muss bei einer den Host-Port ändern.

### Installation

#### Variante 1: Template-Repository hinzufügen

1. Unraid WebUI → **Docker** → **Template Repositories**
2. URL einfügen:
   ```
   https://github.com/floppy007/unraid-templates
   ```
3. **Save** klicken
4. Unter **Add Container** die gewünschte App auswählen

#### Variante 2: Einzelnes Template manuell installieren

```bash
# TaskFlow
curl -Lo /boot/config/plugins/dockerMan/templates-user/my-taskflow.xml https://raw.githubusercontent.com/floppy007/unraid-templates/master/apps/taskflow.xml

# WebDash
curl -Lo /boot/config/plugins/dockerMan/templates-user/my-webdash.xml https://raw.githubusercontent.com/floppy007/unraid-templates/master/apps/webdash.xml
```

Danach unter **Docker** → **Add Container** die App auswählen.

### Lizenz

MIT, © Florian Hesse / [Comnic-IT](https://comnic-it.de). Siehe [LICENSE](LICENSE).

<a id="english"></a>

## English

Unraid Docker templates for my self-hosted apps.

### Available apps

| App | Description | Docker Hub |
|---|---|---|
| [TaskFlow](apps/taskflow.xml) | Project & task management (Kanban, drag & drop, LDAP) | [floppy001/taskflow](https://hub.docker.com/r/floppy001/taskflow) |
| [WebDash](apps/webdash.xml) | Lightweight server dashboard with Docker discovery | [floppy001/webdash](https://hub.docker.com/r/floppy001/webdash) |

### Ports, paths and variables

Values taken from the templates. The "Default" column shows the host value. All values can be changed during installation.

**TaskFlow**

| Type | Container | Default | Description |
|---|---|---|---|
| Port (tcp) | `80` | `8080` | Web interface |
| Path (rw) | `/var/www/html/data` | `/mnt/user/appdata/taskflow` | Config and data |
| Variable | `TASKFLOW_ADMIN_USER` | `admin` | Admin username (created on first start) |
| Variable | `TASKFLOW_ADMIN_PASS` | `admin` | Admin password, **change it**. An empty value also means `admin`. Applied on every container start and overrides a password changed in the web UI |
| Variable | `TASKFLOW_ADMIN_NAME` | `Administrator` | Admin display name (applied on every start) |
| Variable | `TZ` | `Europe/Berlin` | Timezone |

**WebDash**

| Type | Container | Default | Description |
|---|---|---|---|
| Port (tcp) | `80` | `8080` | Web interface |
| Path (rw) | `/var/www/html/.dashboard` | `/mnt/user/appdata/webdash` | Config and data |
| Path | `/var/run/docker.sock` | `/var/run/docker.sock` | Docker socket for container discovery |
| Variable | `WEBDASH_DOCKER_MODE` | `true` | Turns Docker container discovery on or off |
| Variable | `WEBDASH_HOST_IP` | empty (auto-detect) | Host IP used in container links |
| Variable | `WEBDASH_HOSTNAME` | empty (system hostname) | Display name in the dashboard |
| Variable | `WEBDASH_SCAN_DIR` | empty | Extra directory to scan for web apps |

Both apps default to host port `8080`. If you install both, change the host port of one of them.

### Installation

#### Option 1: Add the template repository

1. Unraid WebUI → **Docker** → **Template Repositories**
2. Add URL:
   ```
   https://github.com/floppy007/unraid-templates
   ```
3. Click **Save**
4. Go to **Add Container** and select the app you want

#### Option 2: Install a single template manually

```bash
# TaskFlow
curl -Lo /boot/config/plugins/dockerMan/templates-user/my-taskflow.xml https://raw.githubusercontent.com/floppy007/unraid-templates/master/apps/taskflow.xml

# WebDash
curl -Lo /boot/config/plugins/dockerMan/templates-user/my-webdash.xml https://raw.githubusercontent.com/floppy007/unraid-templates/master/apps/webdash.xml
```

Then go to **Docker** → **Add Container** and select the app.

### License

MIT, © Florian Hesse / [Comnic-IT](https://comnic-it.de). See [LICENSE](LICENSE).
