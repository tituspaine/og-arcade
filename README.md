# Rope Isles

[Play in a browser](https://og-rope-isles.tituspainework.workers.dev/) · [OG Games](https://oggames.orendrix.com/#game/rope-isles)

Link a scattered island chain with bridges. Honor each harbor’s traffic limit and keep every island in the same network.

## How to play

Tap two islands in a straight line to cycle zero, one or two bridges. Match the harbor numbers. Bridges may not cross or pass through another island.

On iPhone, open the game in Safari, tap Share and choose Add to Home Screen. Other browsers may call this Install. Visit once online to cache the files. Single-player runs work offline after the install completes. The browser keeps local progress on this device. Clearing site data removes local records.

[Download the Git repository](https://og-rope-isles.tituspainework.workers.dev/source.bundle) or [get the ZIP](https://og-rope-isles.tituspainework.workers.dev/source.zip). Clone the downloaded bundle with `git clone source.bundle og-rope-isles`. 

## Branch and pull requests

This game lives on [game-rope-isles](https://github.com/tituspaine/og-arcade/tree/game-rope-isles). Select that base branch when submitting a pull request. Fork the project with all branches included. Clone this version with `git clone --single-branch --branch game-rope-isles https://github.com/tituspaine/og-arcade.git og-rope-isles`.

Run `node build.mjs` first. It restores the two install icons from lossless Base64 and builds the Worker. The Git bundle and ZIP already contain the PNG files. Include test results, your public contributor handle and a description of the gameplay change in your pull request.

## Run, test and contribute

Run `python3 -m http.server 8000 --bind 127.0.0.1` in this folder and open http://127.0.0.1:8000/. No account, external assets or runtime libraries are needed. Game logic, controls and drawing code are in [index.html](index.html). Install Git, then run `node --test test.mjs` with Node 22 or later to check the release. Build the Cloudflare Worker with `node build.mjs`. For a fork, set your own Worker name in wrangler.jsonc and use your own Cloudflare account.

Before a pull request, try a complete round with touch and keyboard, pause, restart, rotate the device and reload offline after the first visit. Change the cache version in sw.js whenever a cached file changes. Include a description, devices tested and credit names in the pull request. Keep the game free. Please include provenance and license terms for any new assets.

## Credits

An original OG Games release by Orendrix Group LLC. Creative direction by Titus Paine. Game programming and procedural artwork created with OpenAI Codex. See [the source release](https://og-rope-isles.tituspainework.workers.dev/source/) and its credits. No third-party game assets are bundled.

Released under the [Apache License 2.0](LICENSE).
