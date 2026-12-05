[Español](README.md) · **English**

<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo/logo-oscuro.svg">
    <img alt="Corne ZMK Visualizer" src="docs/logo/logo-claro.svg" width="420">
  </picture>
</h1>

<p align="center">Your Corne keyboard, layer by layer</p>

<p align="center">
  <a href="https://corne-rey.web.app/"><strong>Try the demo →</strong></a>
</p>

An installable web app that draws your **Corne** keyboard from your **ZMK** firmware, explains what every key does on every layer and helps you learn it by practising. I built it to avoid getting lost while learning my own layout, whose configuration lives in [CorneRey-zmk](https://github.com/hrking31/CorneRey-zmk). The app's interface is in Spanish.

[![Check and deploy](https://github.com/hrking31/CorneZMKVisualizer/actions/workflows/ci.yml/badge.svg)](https://github.com/hrking31/CorneZMKVisualizer/actions/workflows/ci.yml)

## Screenshots

<p align="center">
  <img src="docs/capturas/pc.jpg" alt="The full keyboard on a computer, showing the Base layer" width="68%">
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/capturas/movil.png" alt="The keyboard on a phone, with one half above the other" width="22%">
</p>

<details>
<summary><b>More screenshots: key description, editing and practice</b></summary>

![Panel explaining what a key on the number layer does](docs/capturas/panel.jpg)

![Editing a key's legend and description](docs/capturas/editor.jpg)

![Practice mode with a sentence and the score on the keyboard screens](docs/capturas/practica.jpg)

</details>

## Features

| | |
|---|---|
| ⌨️ **Your keyboard** | Load your ZMK `.keymap` and your layers appear (up to 10) |
| ✏️ **Your descriptions** | Write what each key does; it's saved in the cloud |
| 🫳 **Animated layers** | They show which keys to hold, and in what order, to reach each layer |
| 🌈 **Lights** | ZMK's rainbow effect under the keys, like on the real keyboard; can be turned off |
| 🎯 **Practice** | Timed rounds by key group, words or sentences, with records |
| 💾 **Backup** | Your keyboard in a file, to restore whenever you want |
| 📱 **Any screen** | Fits without scrolling, installable and works offline |
| ♿ **Accessible** | Mouse, keyboard or touch, and screen reader friendly |

Coming soon: other ZMK keyboards and Google Play.

## Technologies

React · TypeScript · Vite · CSS · Tailwind CSS · Firebase (Authentication, Firestore and Hosting) · Vitest · GitHub Actions

## How it works

1. Sign in with Google, or tap **Ver demo** (*View demo*) to see ZMK's example Corne with no account.
2. Pick your computer's language and system and load your `.keymap` (it's in your `zmk-config` repository, inside the `config` folder).
3. The app draws your layers.
4. Write what each key does and practise.

## Run it locally

You need [Node.js](https://nodejs.org) 22.13 or later and Git.

```bash
git clone https://github.com/hrking31/CorneZMKVisualizer.git
cd CorneZMKVisualizer
npm install
npm run dev
```

| Command | What it does |
|---|---|
| `npm run dev` | Development server |
| `npm run build` | Type-checks and builds into `dist/` |
| `npm run preview` | Serves the build with the production security headers |
| `npm run typecheck` | Type check |
| `npm run lint` | Lints with ESLint |

## Environment variables

None. The Firebase configuration is in `src/firebase/config.ts` and is public by design: data is protected by the rules in `firestore.rules`. To use your own project, change that file, `.firebaserc` and the Firebase domain in `firebase.json`, and publish the rules.

## Usage

On your phone, «Add to Home screen» installs it as an app.

- **View a layer:** tap its button; the keys you must hold animate.
- **Lights:** ⚙ → **Apagar luces** (*Turn lights off*) or **Encender luces** (*Turn lights on*). Remembered on that device.
- **Edit:** ⚙ → **Editar** (*Edit*). The name is typed into the title, ✎ renames the layer, 🌐 sets language and system, and tapping a key lets you write what it does. **✓** finishes.
- **Changed your firmware:** ⚙ → **Actualizar .keymap** (*Update .keymap*). You see a summary before applying, and your descriptions are kept.
- **Backup:** ⚙ → **Copia de respaldo** (*Backup*) and **Restaurar copia** (*Restore backup*). Records aren't included.
- **Delete your data:** ⚙ → **Borrar mi cuenta** (*Delete my account*).

<details>
<summary><b>How to practise</b></summary>

1. Connect your keyboard (cable or Bluetooth) and go to ⚙ → **Practicar** (*Practise*).
2. In ⚙ → **Qué practicar** (*What to practise*) pick letters, capitals, numbers, symbols, other keys, everything, words or sentences.
3. The first keypress checks the keyboard; the next one starts the countdown.
4. Each round is 30 keys, 6 words or one sentence. If you miss, the correct key stays lit, and the ones you struggle with come up more often.
5. At the end you see your time or words per minute. ⚙ → **Récords** shows your 10 best in each group.

</details>

<details>
<summary><b>My Corne's layers, as an example</b></summary>

| Layer | Contents |
|---|---|
| **BASE** | Letters and thumb keys |
| **NUM** | Numbers and VS Code shortcuts |
| **SYM** | Programming symbols and Spanish typing |
| **NAV** | Navigation and window management |
| **LED** | RGB control |
| **FUN** | F1–F12, media and Bluetooth profiles |

</details>

## Tests

| Command | What it checks |
|---|---|
| `npm test` | Data, logic and design |
| `npm run test:unit` | Data and logic only |
| `npm run test:visual` | That the design doesn't change by accident |
| `npm run test:reglas` | Firestore security rules (needs Java 21) |

Before the first visual test: `npx playwright install --only-shell chromium`.

## License

The code is released under the [MIT](LICENSE) license. © 2026 Hernando Rey.

The example keyboard (`src/assets/zmk-corne.keymap`) comes from the [ZMK](https://github.com/zmkfirmware/zmk) project and keeps its own license.

---

<p align="center">
  <a href="https://hernandorey-31.web.app/en">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/firma-en-oscuro.svg">
      <img alt="Hernando Rey, Full Stack Developer and Electronics Engineer" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/firma-en-claro.svg" width="100%">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://hernandorey-31.web.app/en"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-portfolio-oscuro.svg"><img alt="Portfolio" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-portfolio-claro.svg" height="41"></picture></a>
  <a href="https://www.linkedin.com/in/hernandorey/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-linkedin-oscuro.svg"><img alt="LinkedIn" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-linkedin-claro.svg" height="41"></picture></a>
  <a href="https://github.com/hrking31"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-github-oscuro.svg"><img alt="GitHub" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-github-claro.svg" height="41"></picture></a>
  <a href="https://mail.google.com/mail/?view=cm&amp;fs=1&amp;to=hrking31@gmail.com"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-correo-oscuro.svg"><img alt="hrking31@gmail.com" src="https://raw.githubusercontent.com/hrking31/hrking31/main/firma/boton-correo-claro.svg" height="41"></picture></a>
</p>
