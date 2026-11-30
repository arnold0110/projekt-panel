# Projektkontext für Claude – Projekt-Panel (`docker-autostart`)

Desktop-/Web-Panel, mit dem Arne seine selbst gehosteten Docker-Projekte auf **zwei Rechnern** verwaltet.
Repo: `arnold0110/projekt-panel` (privat). Bedienungsanleitung für Menschen: `ANLEITUNG.md`.

## Rechner & Adressen

| Rechner | Benutzerordner | Panel lokal | Panel online (Cloudflare Access) | Tunnel |
|---|---|---|---|---|
| PC (Haupthost) | `C:\Users\arnew` | `http://127.0.0.1:8765/#<token>` | https://panel.arnold0110.com | `panel-pc` |
| Laptop | `C:\Users\HP` | `http://127.0.0.1:8765/#<token>` | https://panel-laptop.arnold0110.com | `panel-laptop` |

- Domain `arnold0110.com`, DNS bei Cloudflare; jedes Projekt hat eigenen Named Tunnel + Subdomain.
- Cloudflare Zero Trust: Team `arnold0110.cloudflareaccess.com`, Self-hosted-App „panel“ mit **beiden** Hostnamen.
  Policies: „Nur Arne“ (Allow, E-Mail, One-Time-PIN, Session 1 Monat) und „Panel-Sync“ (Service Auth, Token `panel-sync`).
  Bei mehreren Hostnamen in einer App braucht jeder Hostname einen DNS-Eintrag, sonst „site can't be reached“ nach Login.
- Zugangsdaten (Service Token, Spotify …) liegen im passwortgeschützten PDF in OneDrive `Dokumente\Zugangsdaten\`.

## Aufbau

| Datei | Zweck |
|---|---|
| `panel/panel.pyw` | HTTP-Server (stdlib), Routing, Auth, Panel-Tunnel überwachen, Neustart nach Update (`restart_self`), App-Fenster öffnen (Chrome `--app`, Fallback Edge) |
| `panel/core.py` | Konfiguration (`projects.json`), Git-/Docker-Status, Aktionen, Jobs mit Log-Dateien in `logs/`, PATH aus Registry (`refresh_path`), Panel-Update, Ausblenden/Archiv, `create_project` aus `vorlage/` |
| `panel/remote.py` | `machine.json`, RS256-JWT-Prüfung von Cloudflare Access (stdlib), Peer-Requests mit Service Token, `find_elsewhere` |
| `panel/migrate.py` | Umzug: Paket bauen (Ordner + Volumes + Tunnel-Credentials), in Chunks hochladen, importieren, Rollback |
| `panel/guard.py` | Exit-Code 3, wenn das Projekt auf dem anderen Rechner läuft (Doppelbetrieb-Sperre, von `start_all.ps1` genutzt) |
| `panel/ui.html` | komplette Oberfläche (ein File, Vanilla JS, `h()`-DOM-Helper, Modal via `openModal`) – wird bei jedem Aufruf frisch gelesen |
| `start_all.ps1` | Autostart beim Login: liest `projects.json`, fragt `guard.py`, ruft `deploy.py` |
| `register_autostart.ps1`, `install_panel.ps1`, `setup_machine.ps1`, `restart_panel.ps1` | Einrichtung (Windows-Aufgaben „Docker-Projekte Autostart“ und „Projekt-Panel Server“, Desktop-Verknüpfung, Tunnel/DNS) |
| `vorlage/` | Projektvorlage (Flask + Docker + Tunnel) für „Neues Projekt aus Vorlage“ |

Gitignored und **rechnerspezifisch/geheim**: `machine.json`, `projects.json`, `panel/.token`, `panel/.running.json`,
`logs/`, `incoming/`, `outgoing/`, `backups/`, `*.log`.

## Sicherheitsmodell (nicht aufweichen)

- Server bindet nur `127.0.0.1`. Lokal: persistenter Token (`panel/.token`) im URL-Hash → `sessionStorage`.
- Host-Header-Prüfung; alle ändernden Requests brauchen den Header `X-Panel` (CSRF).
- Kommt `Cf-Ray` → nie als lokal behandeln. Online nur mit gültigem `Cf-Access-Jwt-Assertion`
  (JWKS von `https://<team>/cdn-cgi/access/certs`, `iss` geprüft, `aud` optional) und erlaubter E-Mail bzw. Service-Token.
- `LOCAL_ONLY_ACTIONS` (Ordner/VS Code/Terminal öffnen …) nur lokal. Test-Identität nur mit `PANEL_TEST_MODE=1`.
- Secrets nie ins Repo, nie ins Log, nie an den Browser.

## Bekannte Stolperfallen

- Windows-Aufgaben haben einen anderen PATH → `refresh_path()` liest ihn aus der Registry (sonst fehlt `cloudflared`).
- Aufgaben/Skripte **nicht als Admin** anlegen – sonst später ohne Admin nicht änderbar.
- PowerShell 5: Ausgaben mit `Out-File -Encoding utf8`, nicht `*>>` (UTF-16); stderr von `cloudflared` über `ForEach-Object` leiten.
- Kindprozesse, die die Pipe erben, lassen Jobs hängen → `stream_cmd` wartet auf Prozessende, nicht auf EOF.
- Nach Update startet das Panel sich selbst neu (`STARTUP_VERSION`-Vergleich, Bind-Retry).
- Proxy zum Peer reicht 4xx durch (`PeerError` mit Status/Body), statt 502 zu machen.
- Cloudflare cached statische Dateien 4 h → in Projekten Cache-Busting `?v=<mtime>` (siehe Vorlage).

## Arbeitsweise

- **Git macht Arne selbst** (PowerShell, Befehle einzeln als eigene Codeblöcke). Claude ändert nur Dateien.
- Änderungen verteilen: commit + push auf einem Rechner → im Panel **⬆ Update** (holt auf allen Rechnern, startet neu).
  `ui.html` wirkt lokal schon nach Neuladen; Python-Änderungen erst nach Neustart/Update.
- Neue UI-Elemente mit `h()` bauen, kein `innerHTML` mit Fremddaten. Header ist knapp – lieber Icon-Buttons mit `title`.
- Vor Abschluss: Python per `py_compile` prüfen, JS per `node --check`, UI möglichst per Playwright-Screenshot ansehen.
- Am Ende knapp und nummeriert sagen, was Arne tun muss.
