# Driftwing

[Play in a browser](https://og-driftwing.tituspainework.workers.dev/) · [OG Games](https://oggames.orendrix.com/#game/driftwing)

Fly a paper glider over a coastal sunset. Ride thermals, carry stars and land softly on eight moving ferries before you run out of planes.

## How to play

Hold the screen, mouse, Space, W or ↑ to climb. Release to glide. Ease the landing with a brief hold. P or Esc pauses. Three planes per run.

On iPhone, open the game in Safari, tap Share and choose Add to Home Screen. Other browsers may call this Install. Visit once online to cache the files. Single-player runs work offline after the install completes. The browser keeps local progress on this device. Clearing site data removes local records.

## Run, test and contribute

Run `python3 -m http.server 8000 --bind 127.0.0.1` in this folder and open http://127.0.0.1:8000/. No account, external assets or runtime libraries are needed. Game logic, controls and drawing code are in [index.html](index.html). Run `node --test test.mjs` with Node 22 or later to check the release. Build the Cloudflare Worker with `node build.mjs`. For a fork, set your own Worker name in wrangler.jsonc and use your own Cloudflare account.

Before a pull request, try a complete round with touch and keyboard, pause, restart, rotate the device and reload offline after the first visit. Change the cache version in sw.js whenever a cached file changes. Include a description, devices tested and credit names in the pull request. Keep the game free. Please include provenance and license terms for any new assets.

## Credits

An original OG Games release by Orendrix Group LLC. Creative direction by Titus Paine. Game programming and procedural artwork created with OpenAI Codex. See [all contributors](https://github.com/tituspaine/og-driftwing/graphs/contributors) and the commit history. No third-party game assets are bundled.

Released under the [Apache License 2.0](LICENSE).
