# Howww the web works

[English version](README.md)

Wer fürs Web gestaltet, sollte verstehen, wie es funktioniert. Diese Einführung soll euch grundlegende Konzepte der Webentwicklung vermitteln und zeigen, wie Code, Browser und Server zusammenhängen, damit ihr technisch informierte gestalterische Entscheidungen treffen könnt.

## Tag 1

## 10:15 – 10:45 Uhr · Intro: Wie das Web funktioniert

- Web-Infrastruktur: Browser, Server, Code
  - „Die Cloud“ und die physische Infrastruktur des www
  - Was ist ein Server und was passiert dort
  - Was passiert im Browser
- Überblick über HTML, CSS und JavaScript
- DevTools & Debugging
  - `* { all: revert !important; }`
  - `* { outline: 1px solid red !important; }`
  - `html { filter: invert(1) hue-rotate(180deg); }`
- Code-Editor und Live-Preview-Erweiterung

## 10:45 – 11:15 Uhr · HTML

- HTML-Semantik
  - Grundstruktur einer Website
    - `<head>`, `<body>`
  - Hierarchien, Absätze, Listen
  - Links
  - Bilder
  - Verschachtelung

---

**11:15 – 11:25 Uhr · Kurze Pause**

---

## 11:25 – 12:00 Uhr · Übung: Anchor Loop

Baut eine Website, die

- aus mindestens vier separaten HTML-Seiten besteht,
- diese über einen Link auf jeder Seite verbindet (`<a href="…">`),
- und eine Schleife bildet: Wer immer weiter den Links folgt, kommt durch alle Seiten und landet wieder auf der ersten.

### Anforderungen

- Jede Seite ist eine eigene `.html`-Datei. Die erste heißt `index.html`.
- Verbindet die Seiten mit relativen Links, z. B. `<a href="page-02.html">`.
- Die letzte Seite verlinkt zurück auf `index.html`.
- Legt alle Dateien in einen Ordner.

### Beispielinhalt

I open the door\
and find a hallway

In the hallway, a window.\
Through the window, a garden.

In the garden, a house.\
In the house, a room.

In the room, a wall,\
and in the wall a door

(Text generiert von Claude Opus 5.5 mit mittlerem Aufwand)

## 12:00 – 13:00 Uhr · CSS-Grundlagen

- Eine `.css`-Datei einbinden
- Syntax
  - `selector { attribute: value; }`
- Selektoren (nach Element, nach Klasse, kombiniert)
- Schriften
- Einheiten (`px`, `rem`, `%`, `vw`, `vh`)
- Box-Modell
  - sichtbar machen mit `* { outline: 1px solid red; }`

---

**13:00 – 14:00 Uhr · Mittagspause**

---

## 14:00 – 14:45 Uhr · CSS: Dokumentfluss und Positionierung

- Das `display`-Attribut
  - Dokumentfluss
  - `inline` vs. `block`
- Das `position`-Attribut
  - `static`, `relative`, `absolute`
  - `fixed`, `sticky`
  - `z-index`

---

## 14:45 – 15:15 Uhr · Übung: Räume

Geht zurück zu eurer Anchor-Loop-Website und stellt euch jede Seite als Raum vor. Nutzt euer (neues) CSS-Wissen, um

- für jede Seite ein räumliches Layout zu gestalten
- einzelnen Zeilen oder Wörtern Klassen zu geben, um sie in CSS auszuwählen
- mit Farbe, Kontrast, Größe und/oder Positionierung ein interessantes Leseerlebnis zu gestalten
- mindestens einmal `position` einzusetzen
