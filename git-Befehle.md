# Git-Workflow für dieses Repo (Fork-Setup)

Dieses Dokument ist die **verbindliche Git-Arbeitsweise** für dieses Projekt. Jede Claude-Code-Session in diesem Repo arbeitet nach diesem Schema. Es wird aus [`CLAUDE.md`](CLAUDE.md) heraus referenziert.

## Grundprinzip

Das Repo ist ein **Fork** von `pollen-robotics/reachy_mini`. Eigene Anpassungen leben auf einem Personal-Branch in einem **privaten Fork** (`WAHNfred/daemon_personal`); der `develop`-Branch bleibt sauberer Spiegel des Upstream.

> **Wichtig:** Default-Branch im Upstream-Repo ist `develop`, nicht `main`. Alle Befehle unten beziehen sich auf `develop`.

```
pollen-robotics/reachy_mini                    ← upstream (read-only)
        │ git fetch
        ▼
local: develop                                 ← spiegelt upstream/develop 1:1
        │ git merge
        ▼
local: personal                                ← hier passiert alle eigene Arbeit
        │ git push
        ▼
WAHNfred/daemon_personal                       ← origin (eigener Fork)
```

## Remote-Konvention

| Remote     | URL                                                          | Verwendung                          |
| ---------- | ------------------------------------------------------------ | ----------------------------------- |
| `upstream` | `https://github.com/pollen-robotics/reachy_mini`             | nur `fetch` (lesend) — niemals push |
| `origin`   | `https://github.com/WAHNfred/daemon_personal`                | `push` der eigenen Arbeit            |

## Branch-Konvention

| Branch                | Tracking            | Inhalt                                                                                                                                  |
| --------------------- | ------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| `develop`             | `upstream/develop`  | **niemals selbst committen**; nur via `git merge upstream/develop` aktualisiert. Wird auch nach `origin/develop` gepusht, damit der Fork-Spiegel mitläuft. |
| `personal`            | `origin/personal`   | alle eigenen Commits leben hier                                                                                                          |
| `feat/...`, `fix/...` | `origin/<branch>`   | optional: Feature-Branches abgeleitet von `personal`                                                                                     |

## Einmalsetup

Ausgangslage in diesem Repo (Stand der Übernahme):

* `origin` zeigt noch direkt auf `pollen-robotics/reachy_mini` (das wird gleich `upstream`).
* Auf `develop` liegen bereits **6 eigene Commits**, die nicht im Upstream sind (Windows-Fixes, IK-Race-Fix, Audio-Cache, …). Diese sollen nach `personal` umziehen.
* Es gibt uncommitted Arbeit (`spec/`, `CLAUDE.md`, `.claude/settings.json`, `git-Befehle.md`, `patches/`, GStreamer-Camera-Fix). Vor allen Branch-Operationen committen — sonst kollidiert das mit `git reset --hard`.

```powershell
# 0. Git-Identität für diesen Fork (lokal, nicht global)
git config user.name  "WAHNfred"
# user.email bleibt schneider.manfred@gmx.net (für GitHub-Account-Verknüpfung)

# 1. Uncommitted Arbeit zuerst auf develop committen (sonst geht sie beim reset verloren)
git status --short        # prüfen, was reingehen soll
git add CLAUDE.md .gitignore .claude/settings.json spec/ git-Befehle.md patches/ src/reachy_mini/media/camera_gstreamer.py
git commit -m "personal: spec + claude config + windows/media fixes"

# 2. Bestehendes origin (zeigt auf upstream) umbenennen
git remote rename origin upstream

# 3. Eigenen Fork als neues origin eintragen
git remote add origin https://github.com/WAHNfred/daemon_personal.git

# 4. Upstream-Stand holen
git fetch upstream

# 5. Personal-Branch anlegen MIT allen aktuellen Commits (inkl. der 6 eigenen + neuem Setup-Commit)
git branch personal

# 6. Personal auf den Fork pushen und Tracking setzen
git push -u origin personal

# 7. develop zurück auf Upstream-Stand (verwirft die 6 eigenen Commits AUS develop — sie leben in personal weiter)
git checkout develop
git reset --hard upstream/develop
git branch --set-upstream-to=upstream/develop develop

# 8. develop auch in den Fork spiegeln
git push -u origin develop

# 9. Auf den Arbeits-Branch zurück
git checkout personal
```

Verifikation nach dem Setup:

```powershell
git remote -v                                       # upstream → pollen-robotics, origin → WAHNfred/daemon_personal
git log --oneline upstream/develop..personal -10    # zeigt deine eigenen Commits
git log --oneline develop..upstream/develop         # leer = develop ist auf Upstream-Stand
git branch -vv                                      # tracking-Branches kontrollieren
```

## Tagesgeschäft

### A. Eigene Arbeit committen

```powershell
git checkout personal
# ... Code/Doku ändern ...
git add .
git commit -m "feat: ..."
git push                # → origin/personal
```

### B. Upstream-Änderungen holen und in eigene Arbeit integrieren

```powershell
# 1. Aktuellen Upstream-Stand holen
git fetch upstream

# 2. Lokales develop auf Upstream nachziehen (fast-forward only — niemals committen auf develop)
git checkout develop
git merge --ff-only upstream/develop
git push origin develop    # Fork-Spiegel mitziehen

# 3. Upstream-Änderungen in personal mergen
git checkout personal
git merge develop
# Konflikte? — bearbeiten, dann:
#   git add <datei>
#   git commit
git push                   # → origin/personal
```

### C. Saubere Linie statt Merge (optional, fortgeschritten)

Wenn die Personal-Historie linear bleiben soll und niemand sonst den Branch klont:

```powershell
git checkout personal
git rebase develop
git push --force-with-lease    # NIE plain --force, immer --force-with-lease
```

Vorteile: keine Merge-Commits, deine Arbeit liegt immer "oben drauf" auf `upstream/develop`.
Nachteile: schreibt Historie um, kann den Branch für andere Klone unbrauchbar machen.

## Was Claude für dich machen soll

Bei eigenen Code-Änderungen in dieser Session:

* **Immer auf `personal` (oder Feature-Branch davon)**, niemals auf `develop` committen.
* Vor dem `push` auf `origin` immer das aktuelle `git status --short` und `git log --oneline -5` zeigen, damit du sehen kannst, was rausgeht.
* Wenn du sagst "hol mal Upstream rein", führt Claude Workflow **B** durch und meldet zurück, ob Konflikte aufgetreten sind.
* Bei Konflikten **nicht** automatisch lösen — Konflikte zuerst zeigen, gemeinsam entscheiden.
* `git push --force` ist tabu. `--force-with-lease` nur nach expliziter Bestätigung.
* Niemals nach `upstream` pushen.

## Konfliktauflösung — Cheatsheet

```powershell
# Konflikte anzeigen
git status

# Datei im Editor öffnen, Markierungen <<<<<<<, =======, >>>>>>> auflösen
# Dann:
git add <gelöste-datei>
git commit                 # nur wenn Merge-Konflikt
# oder:
git rebase --continue      # nur wenn Rebase-Konflikt

# Abbrechen, falls etwas schiefging:
git merge --abort
git rebase --abort
```

## Reines Lesen ohne lokale Auswirkung

```powershell
# Was hat sich auf upstream getan?
git fetch upstream
git log --oneline develop..upstream/develop          # Commits in upstream, die ich noch nicht habe

# Welche Dateien wären betroffen?
git diff --stat develop upstream/develop

# Was hab ich gegenüber upstream geändert?
git log --oneline upstream/develop..personal
git diff --stat upstream/develop personal
```

## Wichtig: niemals nach upstream pushen

`upstream` ist **read-only**. Selbst wenn du theoretisch Push-Rechte hättest, gehen eigene Anpassungen IMMER auf `origin` (= dein Fork). Pull Requests an upstream werden bewusst über die GitHub-Web-UI gestellt (vom Personal-Branch des Forks aus), nicht direkt gepusht.
