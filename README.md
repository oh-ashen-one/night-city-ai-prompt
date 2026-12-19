# night city ai prompt

the exact prompt we gave 4 ai coding models to build night city from cyberpunk 2077: the corpo plaza skyline and arasaka tower, the neon streets of watson and japantown, brutalist megabuildings, giant holograms and flying cars, as a stylized voxel scene that builds itself.

![one frame from the four-model night city compare](assets/preview.jpg)

this is not ai video. each strip is real `game.html` that model wrote with three.js, recorded frame by frame.

## quick start

1. make an empty folder and put `PROMPT.md` and `shot.py` in it.
2. paste the contents of `PROMPT.md` into claude code, openai codex, gemini cli, devin, or agy. don't add extra instructions. let it write `game.html`.
3. open `game.html` in a browser, or run the checker the prompt tells the model to use:

```bash
pip install playwright
playwright install chrome
python shot.py 0 4 8 11.5 15 17.5 19.9
```

that drops stills into `shots/` at those seconds.

to record your own 20s strip the same way we did (needs ffmpeg):

```bash
python tools/record_strip.py . strip.mp4 600
```

## how the compare was made

every model got the same `PROMPT.md`, byte for byte, in its own empty folder. nobody edited the scene's code after.

each model had to expose `window.setTime(t)` so the same time always gives the same picture. we recorded each unedited `game.html` in headless chrome (swiftshader) at 1080×360, 30 fps, 20 seconds (600 frames), by calling `setTime(i/30)` for every frame.

the vertical cut stacks four strips in a 1080×1920 frame with 240px black bars top and bottom. price is that run's real tokens times the lab's published api list rates (including cache reads). time is wall clock from start to finish of the run. if a run has no token log, we leave the price off. we never invent a number.

layout and the idea of publishing the prompt + `shot.py` come from [tinkerwise's city builds guide](https://tinkerwiseai.com/guide-city-builds). this is our run of that format, not their builds.

## this cut

four models, run on dec 19, 2026 (all started 7:43 am america/new_york except claude sonnet 5.5, started 8:29 am). top to bottom:

| strip | model | lab | cli | time | price |
|---|---|---|---|---|---|
| 1 | gemini-4-hydrogen-high | google | agy | 9m 05s | $1.56 |
| 2 | claude-sonnet-5-5 | anthropic | claude code | 22m 00s | $2.89 |
| 3 | gpt-6-sol | openai | codex | 7m 11s | $0.63 |
| 4 | kimi-k3-1-pro-high | moonshot | devin | 18m 54s | $3.76 |

prices are api-equivalent from each run's token log × each lab's published list rates, per 1M tokens (input / cache read / output):

- gemini 4 hydrogen: $1.50 / $0.08 / $7.50 (thinking counted as output).
- claude sonnet 5.5: $2 / $0.10 / $10, 1h cache writes $4.
- gpt-6 sol: $2 / $0.20 / $10.
- kimi k3.1 pro: $2 / $0.20 / $10.

they are not a share of a monthly plan. almost every token in every run is a cache read from the model re-reading its own file between screenshot checks.

honest notes: the four original runs went in parallel. the claude slot was first given to claude fable 5.2, which ran twice and never wrote a game.html before its 22-minute limit, so claude sonnet 5.5 took the claude strip. sonnet 5.5 wrote and revised its game.html, then was stopped by the same 22-minute limit while still polishing, so its strip is its last saved game.html, recorded unedited. sonnet's time is the full 22m 00s it ran, and its price comes from its own session token log.
