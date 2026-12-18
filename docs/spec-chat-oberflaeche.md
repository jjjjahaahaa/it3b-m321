# Spezifikation — Chat-Oberfläche

Modul M321 · Klasse IT3b · Bewertung 3 · Jaro · Stand 18.12.2026

## 1. Technologie

**Frage:** Welche Technologie nimmst du? Warum diese und nicht schlichtes HTML? Wie läuft die Seite bei Herrn Pritz, obwohl er kein npm hat?

**Antwort:**

React mit Vite. Raumwahl, Verlauf und Stream lassen sich als Komponenten übersichtlicher bauen als mit HTML. Gebaut wird im Dockerfile des gateway, deshalb braucht Herr Pritz nur Docker und kein npm.

## 2. Vertrag

### 2.1 Weg zum Server

**Frage:** Der `chat-service` hat keinen offenen Port. Wie kommt der Browser trotzdem an ihn heran? Und warum braucht man dann kein CORS?

**Antwort:**

Der Browser spricht nur mit localhost:8080 (nginx). nginx leitet /api und /stream an den chat-service weiter. Da alles von derselben Adresse kommt, ist kein CORS nötig.

### 2.2 Aufrufe der Seite

**Frage:** Das liefert das Backend aus Bewertung 2:

| Aufruf am gateway | Antwort |
|---|---|
| `GET /api/messages?roomId=…` | `200`, JSON-Liste mit `id`, `roomId`, `sender`, `text`, `sentAt`, neueste zuerst, höchstens 50 |
| `POST /api/messages` mit `{"roomId": …, "sender": …, "text": …}` | `202` und die Nachricht mit `id` und `sentAt`; `400` bei leerem Text |
| `GET /stream?roomId=…` | `text/event-stream`, pro Nachricht `id:` und `data:`; bei unbekannter `Last-Event-ID` zuerst `event: reload` |

Wann macht die Seite jeden dieser Aufrufe, und was macht sie mit der Antwort? S2 verlangt «älteste oben», der Server liefert die neuesten zuerst.

**Antwort:**

* `GET /api/messages`: beim Öffnen eines Raums und nach einem `reload`. Die Seite dreht die Liste um, damit die älteste Nachricht oben steht, und lässt Nachrichten weg, deren `id` sie schon hat.
* `POST /api/messages`: beim Klick auf «Senden». Bei `202` leert die Seite das Feld und zeigt die Nachricht sofort an. Kommt dieselbe Nachricht später über den Stream, erkennt die Seite sie an der `id` und zeigt sie nicht noch einmal. Bei `400` oder einem anderen Fehler zeigt sie eine Meldung, und der Text bleibt im Feld.
* `GET /stream`: Die Seite öffnet den Stream, sobald ein Raum offen ist, und hängt jedes Ereignis mit neuer `id` unten an. Bei `event: reload` lädt sie den Verlauf neu.

### 2.3 Räume

**Frage:** Woher kommt Raum B, woher kennt die Seite die beiden Räume, und warum so? Was gilt bei einem alten Datenbank-Volume, auf dem `02-demo-data.sql` schon gelaufen ist?

**Antwort:**

Raum B kommt mit fester UUID in db/02-demo-data.sql, und die Seite kennt beide Räume fest im Code. Variante a, weil sich so am Java-Code nichts ändert und das heute Zeit spart. Wer ein altes Volume hat, startet einmal mit `docker compose down -v` und verliert dabei die alten Nachrichten. Das steht im README.

### 2.4 Stream hinter nginx

**Frage:** Warum kann der Live-Stream hinter nginx hängen bleiben oder nach einer Minute abbrechen, und was stellst du ein?

**Antwort:**

nginx sammelt die Antwort zuerst im Puffer und schliesst eine Verbindung, auf der 60 s lang nichts kommt. Darum gilt für `/stream`: `proxy_buffering off`, `proxy_read_timeout 1h`, `proxy_http_version 1.1` und `proxy_set_header Connection ""`.

## 3. Bildschirme und Verhalten

### 3.1 Bildschirm

**Frage:** Was sieht man auf der Seite? Wo sind der Name, die Raumwahl, der Verlauf und das Eingabefeld? Woran erkennt man auf einen Blick, welche Nachrichten die eigenen sind (S3)?

**Antwort:**

Oben stehen der Name und die Raumwahl, in der Mitte der Verlauf, unten das Eingabefeld mit «Senden». Eigene Nachrichten erscheinen rechts und in einer anderen Farbe.

**Skizze** (gezeichnet aus dieser Antwort und aus 3.6, 3.7 und 3.9). Es gibt nur diesen einen Bildschirm. Die eigene Nachricht von `lernende1` steht rechts und hat eine andere Farbe. Die Zeile «Verbindung unterbrochen» ist nur sichtbar, solange der Stream weg ist.

```
+----------------------------------------------------+
| Name: [lernende1     ]     Gruppe: [Allgemein  v]  |
+----------------------------------------------------+
| Verbindung unterbrochen                            |
+----------------------------------------------------+
| lehrperson 14:03                                   |
| +-------------------------------+                  |
| | Willkommen im Raum Allgemein. |                  |
| +-------------------------------+                  |
|                                                    |
|                                    lernende1 14:05 |
|                               +------------------+ |
|                               | Hallo zusammen   | |
|                               +------------------+ |
+----------------------------------------------------+
| [Nachricht eingeben ...                ]  [Senden] |
+----------------------------------------------------+
```

### 3.2 Verbindung weg (S5)

**Frage:** Was zeigt die Seite, wenn die Verbindung abbricht? Wie sorgt sie dafür, dass danach keine Nachricht fehlt und keine doppelt erscheint?

**Antwort:**

Bricht die Verbindung ab, zeigt die Seite «Verbindung unterbrochen». EventSource verbindet sich neu und holt verpasste Nachrichten mit Last-Event-ID nach. Nachrichten, die doppelt ankommen, erkennt die Seite an der id und zeigt sie nur einmal an.

### 3.3 Fremder Text und Fehler (S6, S7)

**Frage:** Warum darf der Text eines anderen nie als HTML in die Seite? Was passiert, wenn jemand eine leere Nachricht senden will? Und was passiert, wenn der `chat-service` beim Senden nicht erreichbar ist?

**Antwort:**

Fremden Text gibt die Seite nur als Text aus, nie als HTML, weil er sonst Skripte ausführen könnte. Bei einer leeren Nachricht ist «Senden» ausgeschaltet. Erreicht die Seite den Server nicht, zeigt sie einen Fehler an, und der Text bleibt im Feld stehen.

### 3.4 Neustart des chat-service (S5)

**Frage:** `EventSource` gibt bei einem Fehlerstatus auf (Spezifikation Live-Zustellung, Abschnitt 2.6). Während `docker compose restart chat-service` antwortet nginx mit `502`. Was muss die Seite dann selbst tun, damit sie wieder live ist und keine Nachricht fehlt?

**Antwort:**

Bei `502` gibt `EventSource` auf. Die Seite merkt das am `readyState` CLOSED, zeigt «getrennt» und versucht alle paar Sekunden, einen neuen Stream zu öffnen. Sobald das klappt, lädt sie den Verlauf neu und lässt Nachrichten mit bekannter `id` weg.

### 3.5 Raumwechsel und lange Nachricht (S4, S6)

**Frage:** Was passiert beim Raumwechsel mit dem alten Stream? Und wie verhinderst du, dass eine Nachricht mit 2000 Zeichen ohne Leerzeichen das Layout sprengt?

**Antwort:**

Beim Wechsel schliesst die Seite den alten Stream mit `close()`, leert die Liste und öffnet den neuen Raum. Lange Wörter bricht CSS mit `overflow-wrap: anywhere` um, und die Nachricht hat eine feste Breite.

### 3.6 Absender und Uhrzeit (S2)

**Frage:** Wie zeigt die Seite Absender und Uhrzeit bei jeder Nachricht?

**Antwort:**

Über jedem Text stehen der Name und die Uhrzeit, nur Stunde und Minute (14:05), in der Zeitzone des Browsers.

### 3.7 Meldung bei Verbindungsabbruch (S5)

**Frage:** In 3.2 steht «Verbindung unterbrochen», in 3.4 «getrennt». Welcher Text gilt, und wann erscheint er?

**Antwort:**

Es gilt nur «Verbindung unterbrochen». Er erscheint schon beim ersten Fehler und verschwindet, sobald der Stream wieder offen ist.

### 3.8 Was nicht ins Repo kommt (S8)

**Frage:** Wie sorgst du dafür, dass `node_modules` und `.env` weder ins Repo noch ins Docker-Image kommen?

**Antwort:**

`node_modules`, `dist` und `.env` stehen in der `.gitignore` und in der `.dockerignore` im Build-Kontext des `gateway`.

### 3.9 Raumwahl in der Skizze

**Frage:** In der Skizze ist die Raumwahl eine Auswahlliste, und die Meldung steht unter der oberen Leiste. Stimmt das?

**Antwort:**

Beide Annahmen stimmen. Die Raumwahl ist eine Auswahlliste, und die Meldung steht unter der oberen Leiste. Eine Änderung: Auf der Seite heisst es «Gruppe» statt «Raum», also Gruppe: [Allgemein v]. Das betrifft nur den sichtbaren Text, im Code bleibt es roomId. Weil die Seite die Namen fest kennt, kann in der Liste auch «Gruppe B» stehen.

## 4. Extras

**Frage:** Baust du Extras, oder ausdrücklich keine?

**Antwort:**

Ausdrücklich keine Extras.

## 5. Tests und Abnahmekriterien

### 5.1 Tests

**Frage:** Vorschlag: Vitest mit React Testing Library, gestartet über Docker, damit auch für die Tests niemand npm braucht. Einverstanden?

**Antwort:**

Mit Vitest und React Testing Library, gestartet über Docker, bin ich einverstanden.

### 5.2 Abnahmekriterien

**Frage:** Nimmst du die Szenarien S1 bis S8 aus dem Auftrag als Abnahmekriterien, jeweils mit dem Handgriff, der sie prüft?

**Antwort:**

Und ja, S1 bis S8 aus dem PDF sind die Abnahmekriterien, jeweils mit dem Handgriff, der sie prüft.

Die Szenarien, unverändert aus dem Auftrag «Bewertung 3: Chat-Oberfläche», Abschnitt 02:

| Nr | Handgriff | Erwartet |
|---|---|---|
| S1 | Frischer Klon, `.env` aus `.env.example`, `docker compose up -d --build`, dann `http://localhost:8080` | die Oberfläche erscheint; nur der `gateway` veröffentlicht einen Port, nämlich 8080 |
| S2 | Namen eingeben, Raum wählen | der Verlauf des Raums erscheint, älteste oben, mit Absender und Uhrzeit |
| S3 | Zwei Fenster, zwei Namen, derselbe Raum. In jedem Fenster drei Nachrichten senden | jede erscheint im anderen Fenster nach spätestens 2 s, ohne Neuladen, genau einmal; eigene und fremde Nachrichten sind auf einen Blick zu unterscheiden |
| S4 | Ein drittes Fenster in Raum B, dann Raumwechsel nach A ohne Neuladen | in Raum B erscheint nichts aus A; nach dem Wechsel zeigt es den Verlauf von A und ist dort live |
| S5 | `docker compose restart chat-service`, währenddessen zwei Nachrichten aus dem anderen Fenster, sobald es wieder senden kann | die Seite zeigt, dass die Verbindung weg ist, verbindet sich selbst neu und zeigt danach alle Nachrichten, keine doppelt |
| S6 | Nachricht `<img src=x onerror=alert(1)>`, eine Nachricht mit 2000 Zeichen ohne Leerzeichen, eine leere Nachricht | die erste steht als Text da, kein Alarm; die zweite bricht um, ohne das Layout zu sprengen; die leere lässt sich nicht senden |
| S7 | `docker compose stop chat-service`, dann eine Nachricht senden | eine verständliche Fehlermeldung, der Text bleibt im Eingabefeld; nach dem Start lässt er sich senden |
| S8 | Quelltext der Oberfläche und README | Regeln aus CLAUDE.md sinngemäss: Kommentar über jeder Komponente und Funktion, sprechende Namen; README sagt, wie man startet; `.env` und `node_modules` nicht im Repo |
