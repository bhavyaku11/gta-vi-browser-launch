# Grand Theft GTA

Local recreation of the Grand Theft GTA browser launch experience by @bakdotdev. The root route includes the loading sequence, animated title, setup and advanced settings, input controls, cinematic reveal and ending.

## Run locally

Use Node.js 24 or newer.

```sh
npm ci
npm run dev
```

Open [the local preview](http://127.0.0.1:5174/). The title can be opened when loading reaches 36%. Otherwise loading opens it automatically at 100%.

For a production build and local preview, run `npm run build` and then `npm run preview`. The production preview listens on [port 4176](http://127.0.0.1:4176/). Both commands serve the count endpoint. The artwork, media and menu cues need access to the original website and its media host.

## Source and local behavior

| Live | Local |
| --- | --- |
| [grandtheftgta.com](https://grandtheftgta.com/) | `/` with state transitions for each screen |

The site controls and settings use editable HTML, CSS and JavaScript. The reveal count is shared across browsers connecting to this installation and persists in `.data/reveals.sqlite`. A browser that keeps its storage counts once. The local Terms & Policies screen describes this behavior. Setup preferences are saved when confirming the setup.

The image, video and audio references point to the source site. Game names, artwork and footage retain the attribution on the Legal Notices screen. Share and Follow point to the original site's links.

## Verification

```sh
npm run lint
npm run build
npm test
```

The browser tests use Playwright, Chrome and axe-core on the built preview. Tests use a temporary count database and accelerate the loading and warning clocks. The flow plays media from the original CDN and seeks to the reveal and ending for repeatable checks.

See [the validation log](docs/VALIDATION.md) for coverage and the contrast findings.

## Files

| Area | Files |
| --- | --- |
| App shell and tooling | `index.html`, `package.json`, `package-lock.json`, `vite.config.js`, `eslint.config.js`, `.gitignore` |
| Launch and playback | `src/main.js`, `src/cinema.js`, `src/media.js`, `src/audio.js` |
| Setup and settings | `src/ui.js`, `src/setup.js`, `src/settings.js`, `src/settings-data.js`, `src/settings-previews.js`, `src/scroll-fade.js` |
| Input | `src/keyboard-bindings.js`, `src/controller-input.js`, `src/touch-controls.js` |
| Styles | `src/styles/launch.css`, `src/styles/touch-controls.css`, `src/styles/scenery.css`, `src/styles/settings.css`, `src/styles/settings-previews.css`, `src/styles/controller.css` |
| Public files | `public/launch.webmanifest`, `public/assets/barlow-condensed-500.woff2`, `public/assets/kumbh-sans.woff2` |
| Counter, checks and scope | `src/reveal-count.js`, `scripts/reveal-server.js`, `scripts/verify.mjs`, `docs/REQUIREMENTS.md`, `docs/VALIDATION.md`, `README.md` |
