# How to Drive 🎃

A voice-driving experiment with decision models running in the browser. You give directions in English and a driver follows them around a circuit built in Blender. Halloween-themed, because of the time of year it was made.

![Halloween circuit](docs/media/halloween-circuit.png)

## Video: how it works

[![Watch the explainer video (no audio)](docs/media/demo-panel.png)](docs/media/howtodrive-explained.mp4)

The recording uses synthetic test audio and real model outputs. [Download MP4](docs/media/howtodrive-explained.mp4) · [Remotion composition](video/)

## Why it exists

Curiosity about TypeSafe's Jev and Kev, together with a news story about the AI costs of a voice-driving game, led to this prototype. Interaction here is limited to driving: there is no generated dialogue and no simulated personality.

## Run

Requires Node.js 22.12. The project was tested in Chrome on an M4 Mac with WebGPU.

```sh
cd web
npm ci
npm run dev
```

Open the Vite URL and click **Enable voice**. The first load downloads the models (about 750 MB for Kev small and 155 MB for Whisper on WebGPU). A connection is needed to download weights and assets; all later processing happens in the browser.

Once voice is enabled, hold the space bar to talk: `start`, `stop`, `turn left`, `turn right`, `reverse`. You can also use G/S/A/D/B. The right-hand panel shows the transcript, the chosen action and its probabilities.

## How it works

1. **Whisper tiny** transcribes the English audio.
2. A rule filters out negations and deferred commands.
3. **Kev small** decides whether there is an immediate command and picks one of five actions.
4. If the score clears the configured threshold, the game applies the action; otherwise it keeps the current state.
5. **Three.js** renders the scene and **Rapier** handles the physics.

The models are integrated through [RunOnWeb](https://runonweb.ai/), the library by [midudev](https://github.com/midudev/runonweb.ai), using `runonweb/stt` and `runonweb/classify`. RunOnWeb downloads the weights from Hugging Face; they are not included in this repository and no inference API of your own is needed.

## Validation and limits

```sh
cd web
npm test
npm run build
```

`/bench.html` holds the classification benchmark and `/voice.html` the voice diagnostics. The synthetic audio in `web/public/tts/` makes tests repeatable. Held-out phrases must not be turned into classifier examples.

Earlier measurements recorded 66/68 correct phrases and around 330 ms average for Kev in Chrome on an M4. They include development and held-out phrases, and do not represent general accuracy or full voice latency.

The build outputs `web/dist/`. Some WASM files exceed 25 MiB.

## Structure

- `web/src/`: game, voice, decisions and diagnostics.
- `web/public/`: GLB, track, decoders and test audio.
- `blender/escena.py`: procedural source of the scene; regenerating it overwrites manual changes.
- `blender/export_glb.py`: exports the `.blend` file to GLB.
- `docs/media/`: project image and demo.

To export on macOS:

```sh
/Applications/Blender.app/Contents/MacOS/Blender -b blender/circuito.blend --python blender/export_glb.py
```

Keep the node names the game relies on, and sync `blender/track.json` with `web/public/track.json` whenever the layout changes.

## License

[MIT](LICENSE)
