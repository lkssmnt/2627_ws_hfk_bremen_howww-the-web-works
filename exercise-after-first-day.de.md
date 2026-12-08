# Übung: Elastizität

[English version](exercise-after-first-day.md)

Baut eine HTML-Seite für das folgende Haiku, deren Leseerlebnis sich verändert, wenn ihr das Browserfenster in der Größe verändert.
Die Lesenden sollen den Text *physisch* formen, indem sie das Fenster schmaler, breiter, höher oder niedriger ziehen.

### Text

stillness\
seeping into the rocks\
the cicada's voice

(Matsuo Bashō, 1689 · Original: *shizukasa ya / iwa ni shimiiru / semi no koe* · Übersetzung: wörtlich, für diesen Workshop angepasst)

### Anforderungen

* Eine `index.html` und eine `style.css`
* Verwendet Viewport-Einheiten (`vw`, `vh`) und/oder `%` mindestens für Schriftgrößen und Positionen
* Verwendet mindestens einmal `position`
* Der Text soll sich in einem schmalen Fenster anders verhalten als in einem breiten: Er kann sich zusammendrücken, dehnen, überlappen, auseinanderdriften oder in sich zusammenfallen

### Tipps

* `font-size: 10vw;` lässt Text mit der Fensterbreite wachsen und schrumpfen
* `left: 50%;` oder `top: 80vh;` platziert Elemente relativ zum Fenster
* Verändert die Fenstergröße langsam und beobachtet. Gibt es einen Moment, in dem der Text auf interessante Weise _bricht_?
* Weitere CSS-Eigenschaften, um den Text zu formen:
  * `line-height`: Abstand zwischen den Zeilen (probiert Werte unter `1`, damit sich Zeilen überlappen)
  * `letter-spacing`: Abstand zwischen den Buchstaben (probiert `vw`-Werte oder negative Werte)
  * `word-spacing`: Abstand zwischen den Wörtern
  * `text-align`: `left`, `right`, `center`, `justify`
  * `white-space: nowrap;`: verhindert den Zeilenumbruch, sodass der Text stattdessen aus dem Fenster herausläuft
  * `font-weight`: Strichstärke der Buchstaben (`100` bis `900`, wenn die Schrift das unterstützt)
  * `font-style`: `italic`
  * `text-transform`: `uppercase`, `lowercase`
  * `writing-mode: vertical-rl;`: stellt den Text vertikal
  * `color` und `opacity`: lassen Text in den Hintergrund oder in anderen Text übergehen
  * `mix-blend-mode: multiply;`: lässt überlappenden Text wie Tinte ineinanderlaufen
