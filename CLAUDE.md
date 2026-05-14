# Claude Code Instructions

Read `AGENTS.md` in this directory for full instructions on developing Reachy Mini applications.

## Git-Workflow

Dieses Repo ist ein **Fork** von `pollen-robotics/reachy_mini`. Verbindliche Git-Arbeitsweise: [`git-Befehle.md`](git-Befehle.md).

Kurzfassung:
* `upstream` = `pollen-robotics/reachy_mini` (read-only)
* `origin` = `WAHNfred/daemon_personal` (privater Fork)
* `develop` = Spiegel von `upstream/develop` (niemals direkt committen)
* `personal` = Arbeits-Branch für alle eigenen Commits

Vor `push`: immer `git status --short` und `git log --oneline -5` zeigen. `git push --force` ist tabu, `--force-with-lease` nur nach expliziter Bestätigung. Niemals nach `upstream` pushen.

## Knowledge Graph First

Bei jeder Struktur-Recherche (Architektur, Komponenten, Abhängigkeiten, "wo lebt X?", "wer ruft Y?") **zuerst** den Knowledge Graph konsultieren, bevor Code gegrept oder durchsucht wird:

- `graphify-out/graph.json` — vollständiger Knowledge Graph (2702 nodes, 3500 edges, 311 communities)
- `graphify-out/GRAPH_REPORT.md` — God Nodes, Hyperedges, Communities, Audit-Trail
- `graphify-out/graph.html` — interaktive Visualisierung

Empfohlene Vorgehensweise:

1. `/graphify query "<Frage>"` — BFS-Traversal für breiten Kontext, oder `--dfs` für Pfad-Tracing
2. `/graphify path "<A>" "<B>"` — kürzester Pfad zwischen zwei Konzepten
3. `/graphify explain "<Knoten>"` — Plain-Language-Erklärung mit allen Connections
4. Nur wenn der Graph keine Antwort liefert oder veraltet wirkt: auf Grep/Glob/Read zurückfallen.

Der Graph fasst AST-Extraktion (deterministisch) und LLM-Extraktion (mit EXTRACTED/INFERRED/AMBIGUOUS-Audit) zusammen. Edges mit `confidence: INFERRED` sind Vermutungen — bei kritischen Entscheidungen am Quellcode verifizieren.

Nach größeren Code-Änderungen: `/graphify . --update` aktualisiert nur die geänderten Files inkrementell.

## Requirements gegen die Spec prüfen

Die Daemon-Spezifikation unter `spec/` ist die Single Source of Truth für funktionale Anforderungen, NFRs, Datenmodelle und Schnittstellen. **Jede neue Anforderung — egal ob aus User-Wunsch, Feature-Brief, Bugreport, Code-Review oder PR — MUSS gegen diese Spec geprüft werden, bevor sie in Implementierung oder weitere Specs übernommen wird.**

### Pflicht-Checks (in dieser Reihenfolge)

1. **Lücken-Check** — Adressiert die Spec den Anforderungsbereich überhaupt? Wenn ja: in welcher Capability (`C01`..`C15`) oder welchem Querschnitts-Dokument (`02-data-model.md`, `03-interfaces.md`, `99-non-functional.md`)?
   - Wenn nein: ist eine neue Capability/ein neuer Abschnitt erforderlich? Vorschlagen, nicht heimlich anlegen.
2. **Überlappungs-Check** — Existieren bereits Requirements, die dieselbe Funktionalität beschreiben? Wenn ja: das neue Requirement als Verfeinerung/Erweiterung formulieren oder mit dem bestehenden zusammenführen. Niemals zwei REQs für dieselbe Aussage anlegen.
3. **Widerspruchs-Check** — Steht das neue Requirement im Konflikt mit einem bestehenden REQ-ID oder NFR? Wenn ja: explizit benennen, eskalieren, nicht silent überschreiben.
4. **Konsistenz-Check** — Folgt das Wording der Spec-Terminologie? Insbesondere:
   - **Modalverben** nach Spec-Konvention: MUSS/MUSS NICHT (verbindlich), SOLL/SOLL NICHT (stark empfohlen), KANN (optional). Englische Quelle MUST/MUST NOT/SHOULD/SHOULD NOT/MAY ist erlaubt, aber innerhalb eines Dokuments konsistent.
   - **Domänenbegriffe** ausschließlich aus [`spec/04-glossary.md`](spec/04-glossary.md) verwenden. Falsche oder synonyme Begriffe sind zu ersetzen (z. B. "Bewegung" → `Move`, "Audio-Kanal" → `Audio Backend`, "WiFi-Modus" → `WifiMode`-Wert).
   - **Komponentennamen** identisch zur Spec schreiben: `Backend`, `MediaManager`, `AppManager`, `ZenohClient`, `MotorControlMode`, `FullBodyTarget`, `FullState` usw. — nicht paraphrasieren.
   - **REQ-IDs** im Format `REQ-C<NN>-<NN>`, NFRs als `NFR-<NN>`. Neue Anforderungen bekommen die nächste freie Nummer in ihrer Capability; bestehende IDs werden nie recycelt.
   - **Quellenangabe** wie in der Spec: Verweis auf Code-Pfad unter `src/reachy_mini/` und/oder Knowledge-Graph-Knoten.

### Vorgehen bei Verstößen

* **Lücke** → mit Vorschlag für neuen REQ/NFR im passenden Kapitel anbieten, **nicht** Implementierung beginnen, bevor Spec ergänzt ist.
* **Überlappung** → bestehende REQ-ID nennen und vorschlagen, zu erweitern statt zu duplizieren.
* **Widerspruch** → klar benennen ("REQ-C04-12 fordert `MINIMUM_JERK` als Default — neuer Wunsch widerspricht das"), Klärung anfordern, beide nicht parallel umsetzen.
* **Inkonsistenz im Wording** → das neue Requirement aktiv umformulieren, sodass es Glossar und Modalverben der Spec respektiert. Korrigiertes Wording kommentieren ("an Spec-Terminologie angepasst: `Bewegungsobjekt` → `Move`").

### Output-Format für überprüfte Requirements

Bei jeder neuen Anforderung in Antworten / Specs / Commits / PRs MUSS folgendes ausgewiesen werden:

```
Spec-Check:
  - Capability:        C04 (Motion System)
  - Verwandte REQs:    REQ-C04-12, REQ-C04-14  (Überlappung geklärt)
  - Lücke:             keine / Vorschlag: neuer REQ-C04-17
  - Widerspruch:       keiner / NFR-13 berührt (Sicherheits-Default LIMP)
  - Wording-Korrekturen: "Joystick-Eingabe" → "set_target via REST"
Neuer Wortlaut:
  REQ-C04-17: Der Daemon MUSS …
```

Diese Konvention gilt auch für mündlich beschriebene Wünsche: das Wording wird sofort auf Spec-Terminologie übersetzt, bevor weitergeplant oder implementiert wird.
