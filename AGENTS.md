# AGENTS.md – Neulanderleben Homepage

Statisch exportierte Website (HTML/CSS/JS, kein Build-Schritt), gehostet über GitHub Pages.
Domain: `neuland-erleben.de` (siehe `CNAME`). Sprache der Seite: Deutsch.

## Anzufassende Dateien (Inhalte bearbeiten)
- `index.html` und `404.html`
- Unterseiten: `about/`, `aktuelles/`, `datenschutz/`, `impressum/`, `for-adults/`, `for-children/`, `the-farm/` (jeweils `index.html`)
- `fonts/fonts.css` (Schrift-Definitionen)
- Neue Bilder dürfen unter `wp-content/uploads/YYYY/MM/` abgelegt werden, wenn eine Seite sie referenziert

## Finger weg (nicht bearbeiten)
- `wp-content/themes/`, `wp-content/plugins/`, `wp-includes/` – WordPress-Theme/-Plugins/-Core (vendor)
- `wp-content/uploads/cmsms_styles/` – generiertes CSS
- `CNAME`, `robots.txt`, `sitemap.xml`, `.htaccess`, `.gitignore` – Server-/Deploy-Konfiguration
- Binärdateien (`.woff2`, Bilder, `.cur` etc.) – höchstens ersetzen/ergänzen, nie "editieren"

## Workflow / Befehle
0. **„Vorschau"** – lokaler Dev-Server auf `http://localhost:8000/` prüfen/starten (Skript: `.vibe/dev-server.ps1`, nur lokal, nicht committen). Der Server liest Dateien live von der Platte – jede Änderung ist nach Neuladen der Seite sofort sichtbar.
1. Änderungen an den oben genannten Dateien vornehmen
2. Lokal prüfen (Datei im Browser öffnen; es gibt keinen Build-Schritt und keine Tests)
3. **„hochladen"** – Commit auf `main` und Push, Änderungen gehen live:
   ```bash
   git add <dateien>
   git commit -m "Kurze Beschreibung auf Deutsch"
   git push
   ```
4. GitHub Pages veröffentlicht automatisch nach dem Push auf `main` (Deployment unter Repo → Actions bzw. Pages sichtbar)
5. **„gehe zurück zu <datum>"** (z. B. „gestern") – Rollback als eigener Commit, kein `reset --hard`, kein Force-Push:
   1. Letzten Commit vor dem Datum finden: `git log --before=<datum> -1 --format=%H main`
   2. Diesen Stand als neuen Commit wiederherstellen: `git revert --no-edit <commit>..main` (bei Konflikten: `git restore --source=<commit> --staged --worktree .` + Commit „Rollback auf Stand <datum>")
   3. Push – geht als normaler Commit auf `main` live. Die neueren Commits bleiben in der History erhalten und sind per `git revert` des Rollback-Commit wiederherstellbar.
5b. **„gehe zurück zur sicherung <name>"** – wie 5, aber mit Tag statt Datum: `git revert --no-edit sicherung-<name>..main`, dann Push (Rollback auf den Stand des Tags `sicherung-<name>`).
6. **„neue seite <name>"** – legt `<name>/index.html` mit dem Grundgerüst der bestehenden Unterseiten an (HTML lang="de", 4 Leerzeichen Einrückung, gleiche Kopf-Struktur wie `about/index.html`).
7. **„bild <dateiname>"** – kopiert die angegebene Bilddatei nach `wp-content/uploads/<jahr>/<monat>/` und nennt den Pfad zum Einbauen in HTML.
8. **„sicherung <name>"** – erstellt einen Git-Tag `sicherung-<name>` auf dem aktuellen Stand von `main` (Wiederherstellung: `git checkout -b wiederherstellung sicherung-<name>`).
9. **„verwerfen <datei>"** – verwirft uncommittete Änderungen an einer Datei mit `git restore <datei>`; nur nach expliziter Bestätigung der Datei ausführen.

## Stil & Konventionen
- HTML lang="de", Einrückung 4 Leerzeichen (wie in bestehenden Dateien)
- Commit-Messages kurz und auf Deutsch
- Keine neuen externen Abhängigkeiten ohne Rücksprache
- `.DS_Store`, `Thumbs.db` und `.claude/` sind ignoriert (siehe `.gitignore`)
