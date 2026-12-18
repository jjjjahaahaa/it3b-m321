# Plan — Chat-Oberfläche

Modul M321 · Klasse IT3b · Bewertung 3 · Jaro · Stand 18.12.2026

Ich arbeite nach `docs/spec-chat-oberflaeche.md`. Jeder Schritt hört mit einem grünen Test und einem eigenen Commit auf.

**Gilt für alle Schritte (gehört zu jedem Auftrag dazu):**

> «Die CLAUDE.md verlangt einen Kommentar über jeder Komponente und Funktion, sprechende Namen und kurze Funktionen. Wo der Schritt einen Test hat, ist er zuerst rot. Jeder Auftrag umfasst nur seinen Schritt und nimmt nichts vom nächsten vorweg. Tests laufen über Docker (5.1). Am Ende kommt ein Commit.»

## Schritt 1 — Gerüst mit gateway

**Ziel:** `web-ui/` mit React und Vite und `gateway/` mit nginx. Das Dockerfile des gateway baut die Seite und liefert sie aus. In `docker-compose.yml` hat der gateway als einziger Dienst einen Port, nämlich 8080.

**Warum an dieser Stelle:** Ohne gateway ist nichts im Browser zu sehen, alles Weitere baut darauf auf.

**Auftrag an die KI (Wortlaut):**

> «web-ui/ mit React und Vite, gateway/ mit Dockerfile (zuerst Node, dann nginx), in der Compose-Datei nur Port 8080 offen. Dazu .gitignore und .dockerignore (1, 2.1, 3.8). Noch keine Funktion. Test: Seite unter localhost:8080, erster Vitest-Lauf über Docker»

**Test:** S1 von Hand und ein erster Vitest-Lauf über Docker.

**Geprüft und korrigiert:**

## Schritt 2 — Gruppe B, Name, Gruppenwahl und Verlauf

**Ziel:** Gruppe B in `db/02-demo-data.sql`. Die Seite hat ein Feld für den Namen und eine Gruppenwahl als Auswahlliste und lädt den Verlauf der Gruppe, umgedreht und mit Absender und Uhrzeit.

**Warum an dieser Stelle:** Lesen ist der einfachste Aufruf, und Senden und Live brauchen eine offene Gruppe.

**Auftrag an die KI (Wortlaut):**

> «Gruppe B in 02-demo-data.sql (2.3). Name und Gruppenwahl als Auswahlliste. Verlauf umgedreht, mit Absender und Uhrzeit wie 14:05 (2.2, 3.1, 3.6). Text nie als HTML (3.3). Zuerst roter Test: <img …> erscheint als Text. Noch kein Senden und kein Stream»

**Test:** Vitest: `<img src=x onerror=alert(1)>` erscheint als Text (S6). S2 von Hand.

**Geprüft und korrigiert:**

## Schritt 3 — Senden

**Ziel:** Eingabefeld und «Senden». Bei leerem Feld ist der Knopf aus. Bei einem Fehler zeigt die Seite eine Meldung, und der Text bleibt im Feld.

**Warum an dieser Stelle:** Ab hier kann man selbst Nachrichten erzeugen.

**Auftrag an die KI (Wortlaut):**

> «POST nach 2.2 und 3.3. Knopf aus bei leerem Feld. Nach 202 sofort anzeigen. Bei einem Fehler eine Meldung, und der Text bleibt. Zuerst roter Test: Fehler, der Text bleibt. Noch kein Stream»

**Test:** Vitest: Bei einem Fehler bleibt der Text im Feld. S7 von Hand.

**Geprüft und korrigiert:**

## Schritt 4 — Live über den Stream

**Ziel:** Die Seite öffnet `/stream` für die Gruppe und zeigt jede Nachricht nur einmal, erkannt an der `id`. Beim Gruppenwechsel schliesst sie den alten Stream mit `close()`. nginx bekommt die Einstellungen für `/stream` aus Spec 2.4. Ab Schritt 4 öffnet die Seite zuerst den Stream und lädt erst danach den Verlauf (Spec 3.4). Damit dreht sich die Reihenfolge aus Schritt 2 um.

**Warum an dieser Stelle:** Erst wenn Verlauf und Senden laufen, lässt sich live prüfen.

**Auftrag an die KI (Wortlaut):**

> «Stream nach 2.2 und 2.4 mit den nginx-Einstellungen. Zuerst Stream öffnen, dann Verlauf laden. Doppelte über die id weglassen. Gruppenwechsel mit close() (3.5). Test: S3 und S4 von Hand»

**Test:** S3 und S4 von Hand.

**Geprüft und korrigiert:**

## Schritt 5 — Neu verbinden

**Ziel:** Bricht der Stream ab, zeigt die Seite «Verbindung unterbrochen». Gibt `EventSource` auf, versucht die Seite alle paar Sekunden einen neuen Stream, lädt danach den Verlauf nach und zeigt keine Nachricht doppelt.

**Warum an dieser Stelle:** Baut auf dem Stream aus Schritt 4 auf.

**Auftrag an die KI (Wortlaut):**

> «3.2, 3.4 und 3.7: «Verbindung unterbrochen» schon beim ersten Fehler. Bei CLOSED selbst neu öffnen und den Verlauf neu laden. reload behandeln. Zuerst roter Test: nach dem Neuverbinden nichts doppelt (S5)»

**Test:** Vitest: Nach dem Neuverbinden erscheint keine Nachricht doppelt (S5). S5 von Hand.

**Geprüft und korrigiert:**

## Schritt 6 — Aussehen, README und Abschluss

**Ziel:** Eigene Nachrichten rechts und in anderer Farbe, lange Wörter brechen um. README mit Start, `docker compose down -v` und dem Testbefehl, Tabelle «Stand» nachgeführt.

**Warum an dieser Stelle:** Zuletzt, wenn alles funktioniert.

**Auftrag an die KI (Wortlaut):**

> «Eigene Nachrichten rechts und in anderer Farbe, overflow-wrap: anywhere (3.1, 3.5). Im README down -v für das alte Volume (2.3) und der Stand. Test: alles grün, S1 bis S8 von Hand»

**Test:** S6 und S8, alle Tests grün in einem Lauf, S1 bis S8 von Hand.

**Geprüft und korrigiert:**
