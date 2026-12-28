# Star Skipper

[Play](https://oggames.orendrix.com/star-skipper/) · [Customize in Studio](https://oggames.orendrix.com/studio/#remix/star-skipper) · [OG Games](https://oggames.orendrix.com/)

Drag or use the arrow keys to fly. Choose endless flight or eight missions with gates, fuel, rescues and a final boss. Use P to pause and M to mute.

## Develop

Clone this branch and run `python3 -m http.server 8000 --bind 127.0.0.1` from the repository root. Visit http://127.0.0.1:8000/star-skipper/. The game and its artwork are contained in [index.html](star-skipper/index.html). No external dependencies are required.

Send changes to **game-star-skipper** and include touch and keyboard test results. Confirm that both endless flight and mission progression work. Check the Studio starter with an edited title and TUNE values. The platform maintainer syncs this branch to the bundled starter, regenerates the CSP hash and runs the platform tests.

Apache 2.0. Original game by OG Games for Orendrix Group LLC. Creative direction by Titus Paine. Code and procedural artwork made with OpenAI Codex.
