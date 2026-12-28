# Interactive Circle of Fifths

**[▶ Try it live: https://sandymusiclab.com/tools/circle-of-fifths/](https://sandymusiclab.com/tools/circle-of-fifths/)**

[![License](https://img.shields.io/github/license/davidsandyofficial/circle-of-fifths)](LICENSE) [![Live demo](https://img.shields.io/badge/demo-try%20live-brightgreen)](https://sandymusiclab.com/tools/circle-of-fifths/)

Part of [Sandy Music Lab](https://sandymusiclab.com/).

A free, open-source interactive circle of fifths with key signatures, diatonic chords, guitar chord shapes, a capo helper and a key signature quiz. One HTML file, no build step.

**Live version: [https://sandymusiclab.com/tools/circle-of-fifths/](https://sandymusiclab.com/tools/circle-of-fifths/)**
**Try it on GitHub Pages: [davidsandyofficial.github.io/circle-of-fifths](https://davidsandyofficial.github.io/circle-of-fifths/)**

![Interactive Circle of Fifths screenshot](screenshot.png)

## Features

- Click any key to see its key signature, scale, relative minor, parallel minor and neighbouring keys
- Diatonic chords for the key, with roman numerals shown on the circle
- Optional diminished chord ring
- Hear the key chord or the scale with a choice of sounds
- Guitar chord shapes for the chords of the key
- Progression ideas, a capo helper and a key signature quiz
- Save and share links, keyboard control, light and dark theme

## How to use

1. Open `index.html` in a browser, or use the live version.
2. Click a key on the circle, or pick one from the **Key** menu.
3. Use the arrow keys on the circle: left and right turn it, up and down switch between major and minor, Enter plays the chord.
4. Use the tabs under the circle for guitar chords, progressions, the capo helper and the quiz.

## Run it yourself

It is one static file with no dependencies, no build step and no server code.

```bash
git clone https://github.com/davidsandyofficial/circle-of-fifths.git
cd circle-of-fifths
python3 -m http.server 8000   # then open http://localhost:8000
```

Or just open `index.html`. Copy the file onto any static host, such as GitHub Pages, Netlify or your own server.

## How it works

Everything is drawn as SVG by plain JavaScript, and sound comes from the Web Audio API.

## Embed it on your site

You can embed the live version in an iframe. It is free, with no sign-up:

```html
<iframe src="https://sandymusiclab.com/tools/circle-of-fifths/?embed=1" width="100%" height="640" style="border:0" loading="lazy" title="Interactive Circle of Fifths"></iframe>
<p><a href="https://sandymusiclab.com/tools/circle-of-fifths/">Interactive Circle of Fifths</a> by Sandy Music Lab</p>
```

## Contributing

Bug reports and pull requests are welcome. Please open an issue first for bigger changes.

## Attribution & Embedding

If you host, fork, or embed this tool, please keep the visible attribution link to the original live page on my site. When you embed it in an iframe, add this credit below the iframe:

```html
<p><a href="https://sandymusiclab.com/tools/circle-of-fifths/">Interactive Circle of Fifths</a> by David Sandy, originally published on <a href="https://sandymusiclab.com/">sandymusiclab.com</a>.</p>
```

## License

MIT. See [LICENSE](LICENSE). If you use it on a public page, a credit link is appreciated.

---

Made by [Sandy Music Lab](https://sandymusiclab.com). More free tools for guitarists and musicians: [sandymusiclab.com/tools](https://sandymusiclab.com/tools/).

## More from David Sandy

- [Sandy Music Lab](https://sandymusiclab.com/): guitar lessons, music resources and free tools
- [David Sandy Official](https://davidsandyofficial.com/): free browser games and business tools
