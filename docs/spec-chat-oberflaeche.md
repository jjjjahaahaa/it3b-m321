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

## 3. Bildschirme und Verhalten

### 3.1 Bildschirm

**Frage:** Was sieht man auf der Seite? Wo sind der Name, die Raumwahl, der Verlauf und das Eingabefeld? Woran erkennt man auf einen Blick, welche Nachrichten die eigenen sind (S3)?

**Antwort:**

Oben stehen der Name und die Raumwahl, in der Mitte der Verlauf, unten das Eingabefeld mit «Senden». Eigene Nachrichten erscheinen rechts und in einer anderen Farbe.

### 3.2 Verbindung weg (S5)

**Frage:** Was zeigt die Seite, wenn die Verbindung abbricht? Wie sorgt sie dafür, dass danach keine Nachricht fehlt und keine doppelt erscheint?

**Antwort:**

Bricht die Verbindung ab, zeigt die Seite «Verbindung unterbrochen». EventSource verbindet sich neu und holt verpasste Nachrichten mit Last-Event-ID nach. Nachrichten, die doppelt ankommen, erkennt die Seite an der id und zeigt sie nur einmal an.

### 3.3 Fremder Text und Fehler (S6, S7)

**Frage:** Warum darf der Text eines anderen nie als HTML in die Seite? Was passiert, wenn jemand eine leere Nachricht senden will? Und was passiert, wenn der `chat-service` beim Senden nicht erreichbar ist?

**Antwort:**

Fremden Text gibt die Seite nur als Text aus, nie als HTML, weil er sonst Skripte ausführen könnte. Bei einer leeren Nachricht ist «Senden» ausgeschaltet. Erreicht die Seite den Server nicht, zeigt sie einen Fehler an, und der Text bleibt im Feld stehen.
