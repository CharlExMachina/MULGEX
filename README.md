# MULGEX

**Liquid Glass for the web** · Mega Ultra Liquid Glass EX

| [Music](demo/web/music.html) | [Photos](demo/web/photos.html) |
| :---: | :---: |
| [![Music player with glass controls](docs/previews/music.jpg)](demo/web/music.html) | [![Photo gallery with glass controls](docs/previews/photos.jpg)](demo/web/photos.html) |

<p align="center">
  <a href="demo/demos/ios.js"><img src="https://raw.githubusercontent.com/CharlExMachina/MULGEX/media/ios.gif" width="760" alt="Slider and switch knobs turn to glass while held, a lens slides between tabs, and a button opens into a glass menu"></a>
</p>

## Try the demos

From a clone of this repo, run

```sh
pnpm install
pnpm demo:web
```

Open [Music](http://127.0.0.1:4173/demo/web/music.html), [Photos](http://127.0.0.1:4173/demo/web/photos.html), [the draggable lens](http://127.0.0.1:4173/demo/web/) or [the full gallery](http://127.0.0.1:4173/demo/).

## Add glass to your page

```sh
pnpm add github:CharlExMachina/MULGEX
```

```js
import { glass } from 'mulgex';

glass(document.querySelector('.toolbar'), { variant: 'regular', shape: 'capsule' });
```

In Chromium and Electron, the glass bends the pixels behind your element as you scroll, animate or play video. Safari and Firefox use [a live copy of the page](docs/REFERENCE.md#safari-and-firefox). No runtime dependencies.

[Minimal example](demo/web/minimal.html) · [API and recipes](docs/AGENTS.md) · [Options](docs/REFERENCE.md#options) · [Benchmarks](docs/REFERENCE.md#performance) · [Electron](docs/ELECTRON.md)

[MIT](LICENSE) · Optics by [ybouane](https://github.com/ybouane/liquidglass) · [Credits](docs/REFERENCE.md#credits)
