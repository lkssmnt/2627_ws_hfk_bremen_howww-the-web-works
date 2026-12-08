# Exercise: Elasticity

[Deutsche Version](exercise-after-first-day.de.md)

Build an HTML page for the following haiku whose reading experience changes when you resize the browser window.
The reader should *physically* shape the text by dragging the window narrower, wider, taller or shorter.

### Text

stillness\
seeping into the rocks\
the cicada's voice

(Matsuo Bashō, 1689 · original: *shizukasa ya / iwa ni shimiiru / semi no koe* · translation: literal, adapted for this workshop)

### Requirements

* One `index.html` and one `style.css`
* Use viewport units (`vw`, `vh`) and/or `%` for at least font sizes and positions
* Use `position` at least once
* The text should behave differently in a narrow window than in a wide one: it can squeeze, stretch, overlap, drift apart or collapse

### Tips

* `font-size: 10vw;` makes text grow and shrink with the window width
* `left: 50%;` or `top: 80vh;` places elements relative to the window
* Resize slowly and watch. Is there a moment where the text "breaks" in an interesting way?
* More css properties to shape the text:
  * `line-height`: space between lines (try values below `1` to make lines overlap)
  * `letter-spacing`: space between letters (try `vw` values, or negative ones)
  * `word-spacing`: space between words
  * `text-align`: `left`, `right`, `center`, `justify`
  * `white-space: nowrap;`: stops the text from wrapping, so it runs out of the window instead
  * `font-weight`: thickness of the letters (`100` to `900`, if the font supports it)
  * `font-style`: `italic`
  * `text-transform`: `uppercase`, `lowercase`
  * `writing-mode: vertical-rl;`: turns the text vertical
  * `color` and `opacity`: let text fade into the background or into other text
  * `mix-blend-mode: multiply;`: makes overlapping text blend like ink