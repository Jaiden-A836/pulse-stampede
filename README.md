# Pulse Stampede

Pulse Stampede is a dodging game with Free Slide movement, Falling Rocks as hazards and Crossing Goal rules. It gets harder as you play, keeps your best score and has sound synthesized in code. Python, native desktop window (tkinter); covered by tests, no extra dependencies.

**Works on:** Windows, macOS and Linux. **Edition:** Python, native desktop window (tkinter).

## How it plays

| Part | Choice | What it does |
| --- | --- | --- |
| Movement | Free Slide | Slide sideways with momentum |
| Rules | Crossing Goal | Cross to the top again and again |
| Hazards | Falling Rocks | Rocks that rain down faster over time |
| Look | Blueprint | Thin technical line drawing |
| Theme | Cyber Mint | Accent colour #00F59B |

Cross the field to the top, again and again. Every crossing is busier. The field is 17 by 17 cells. The game gets faster with every
level, your best score is saved, and a game ends when you lose or after at most 447 ticks.
Games are deterministic: the same `--seed` always plays out the same way.
All sounds and the music are synthesized by the program; no audio files are shipped.

## Play

You need [Python](https://www.python.org/downloads/) 3.9 or newer with tkinter, which is included in the
standard installers for Windows and macOS. On Linux install it with `sudo apt install python3-tk`.
Nothing else is needed. In this folder:

```bash
python3 main.py
```

A window opens. Arrow keys or W A S D to move. Hold a key to keep moving. Press `Space` to pause and `M` to mute.
Options: `--seed N` replays a game, `--no-sound` plays silently, `--smoke` runs a quick self check.

## Development

```bash
python3 -m unittest discover -s tests
python3 main.py --smoke
```

## License

MIT, see [LICENSE](LICENSE).
