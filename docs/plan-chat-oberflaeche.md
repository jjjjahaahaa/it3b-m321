# Plan — Chat-Oberfläche

Modul M321 · Klasse IT3b · Bewertung 3 · Jaro · Stand 18.12.2026

Ich arbeite nach `docs/spec-chat-oberflaeche.md`. Jeder Schritt hört mit einem grünen Test und einem eigenen Commit auf.

## Schritt 1 — Gerüst mit gateway

**Ziel:** `web-ui/` mit React und Vite und `gateway/` mit nginx. Das Dockerfile des gateway baut die Seite und liefert sie aus. In `docker-compose.yml` hat der gateway als einziger Dienst einen Port, nämlich 8080.

**Warum an dieser Stelle:** Ohne gateway ist nichts im Browser zu sehen, alles Weitere baut darauf auf.

**Auftrag an die KI (Wortlaut):**

> «(folgt)»

**Test:** S1 von Hand und ein erster Vitest-Lauf über Docker.

**Geprüft und korrigiert:**

## Schritt 2 — Raum B, Name, Raumwahl und Verlauf

**Ziel:** Raum B in `db/02-demo-data.sql`. Die Seite hat ein Feld für den Namen und eine Raumwahl und lädt den Verlauf des Raums, umgedreht und mit Absender und Uhrzeit.

**Warum an dieser Stelle:** Lesen ist der einfachste Aufruf, und Senden und Live brauchen einen offenen Raum.

**Auftrag an die KI (Wortlaut):**

> «(folgt)»

**Test:** Vitest: `<img src=x onerror=alert(1)>` erscheint als Text (S6). S2 von Hand.

**Geprüft und korrigiert:**

## Schritt 3 — Senden

**Ziel:** Eingabefeld und «Senden». Bei leerem Feld ist der Knopf aus. Bei einem Fehler zeigt die Seite eine Meldung, und der Text bleibt im Feld.

**Warum an dieser Stelle:** Ab hier kann man selbst Nachrichten erzeugen.

**Auftrag an die KI (Wortlaut):**

> «(folgt)»

**Test:** Vitest: Bei einem Fehler bleibt der Text im Feld. S7 von Hand.

**Geprüft und korrigiert:**

## Schritt 4 — Live über den Stream

**Ziel:** Die Seite öffnet `/stream` für den Raum und zeigt jede Nachricht nur einmal, erkannt an der `id`. Beim Raumwechsel schliesst sie den alten Stream mit `close()`. nginx bekommt die Einstellungen für `/stream` aus Spec 2.4. Ab Schritt 4 öffnet die Seite zuerst den Stream und lädt erst danach den Verlauf (Spec 3.4). Damit dreht sich die Reihenfolge aus Schritt 2 um.

**Warum an dieser Stelle:** Erst wenn Verlauf und Senden laufen, lässt sich live prüfen.

**Auftrag an die KI (Wortlaut):**

> «(folgt)»

**Test:** S3 und S4 von Hand.

**Geprüft und korrigiert:**

## Schritt 5 — Neu verbinden

**Ziel:** Bricht der Stream ab, zeigt die Seite «Verbindung unterbrochen». Gibt `EventSource` auf, versucht die Seite alle paar Sekunden einen neuen Stream, lädt danach den Verlauf nach und zeigt keine Nachricht doppelt.

**Warum an dieser Stelle:** Baut auf dem Stream aus Schritt 4 auf.

**Auftrag an die KI (Wortlaut):**

> «(folgt)»

**Test:** Vitest: Nach dem Neuverbinden erscheint keine Nachricht doppelt (S5). S5 von Hand.

**Geprüft und korrigiert:**

## Schritt 6 — Aussehen, README und Abschluss

**Ziel:** Eigene Nachrichten rechts und in anderer Farbe, lange Wörter brechen um. README mit Start, `docker compose down -v` und dem Testbefehl, Tabelle «Stand» nachgeführt.

**Warum an dieser Stelle:** Zuletzt, wenn alles funktioniert.

**Auftrag an die KI (Wortlaut):**

> «(folgt)»

**Test:** S6 und S8, alle Tests grün in einem Lauf, S1 bis S8 von Hand.

**Geprüft und korrigiert:**
