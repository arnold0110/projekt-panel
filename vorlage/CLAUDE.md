# Projektkontext für Claude

> **Zweck dieses Projekts:** _(hier in 1–3 Sätzen eintragen: Was macht die App, für wen, bis wann?)_

Name, Port, Subdomain, Container und Volume stehen **oben in `deploy.py`** –
dort nachsehen statt raten. Das Projekt wurde aus der Vorlage des Projekt-Panels erzeugt.

## Umgebung

- Arne hostet selbst: Docker Desktop auf Windows, Hauptrechner **PC**, Ausweichrechner **Laptop**.
- Öffentlich über einen eigenen **Cloudflare Named Tunnel** pro Projekt → `https://<subdomain>.arnold0110.com`.
  `deploy.py` baut das Image, startet den Container und den Tunnel.
- Verwaltet über das **Projekt-Panel** (Repo `arnold0110/projekt-panel`): Starten/Stoppen, ⟳ Neu deployen,
  Autostart, Umzug PC↔Laptop. Ein Projekt läuft immer nur auf einem Rechner gleichzeitig.
- Eigenes Repo: `arnold0110/<name>` (privat).

## Regeln für den Code

- Flask + gunicorn (`-w 1 --threads 8`), `python:3.12-slim`. Versionen in `requirements.txt` pinnen.
- **Daten nur unter `DATA_DIR` (`/data`)** – das Docker-Volume überlebt Redeploys und wird beim Umzug mitgenommen.
  SQLite im WAL-Modus.
- **Geheimnisse nur in `config.py`** (gitignored). Neue Einstellungen auch in `config.example.py` ergänzen (ohne echte Werte).
- Content-Security-Policy in `app.py` bleibt strikt: kein Inline-JS, keine `style=`-Attribute, keine `onclick=`.
  Externe Quellen nur gezielt freigeben.
- Statische Dateien immer über `url_for('static', …)` einbinden – das hängt `?v=<Zeitstempel>` an.
  Cloudflare cached sonst JS/CSS 4 Stunden und Handys sehen nach Updates die alte Version.
- Sessions: `Secure`/`HttpOnly`/`SameSite=Lax`; CSRF-Schutz für alle ändernden Requests; Logins mit Brute-Force-Sperre.
- Eingaben längenbegrenzen und nur als Text rendern. Externe APIs serverseitig aufrufen, Secrets nie an den Browser.
- Zeitzone: `zoneinfo` + Paket `tzdata` (Europe/Berlin).

## Arbeitsweise

- Lokal testen: in `deploy.py` `HOSTING_MODE = "local"` → `http://localhost:<HOST_PORT>`; ohne Docker:
  `INSECURE_COOKIES=1 python app.py`.
- **Git macht Arne selbst.** Befehle einzeln als eigene Codeblöcke geben (PowerShell), nicht mehrzeilig.
- Nach einer Änderung: commit + push, dann im Panel **im Tab des Rechners, auf dem das Projekt läuft**, ⟳ Neu deployen.
- Keine Skripte in einer Admin-PowerShell ausführen.
- Am Ende knapp und nummeriert sagen, was Arne noch tun muss (Config-Werte, Cloudflare-Klicks, Deploy).
