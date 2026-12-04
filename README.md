# sci-narrated-talk

A [Claude Code](https://claude.com/claude-code) skill for scientific talks that tell
themselves. A synthetic voice, or your own recording, narrates a Quarto + reveal.js deck
sentence by sentence while each slide builds. The result is an HTML page that opens
offline: the viewer lets it run like a video, steers it like a deck, or presents it by
hand with no voice.

![The starter talk playing, with the outline open](docs/player.png)

## Install

1. **Tools**: Git, [uv](https://docs.astral.sh/uv/) and
   [Quarto](https://quarto.org/docs/get-started/) 1.4 or newer; Chrome, Chromium or
   Edge for the build's check. On Windows, in PowerShell, then in a new terminal:

   ```powershell
   winget install Git.Git astral-sh.uv Posit.Quarto
   ```

2. **The skill**, typed inside Claude Code:

   ```
   /plugin marketplace add ehsanirani/sci-narrated-talk
   /plugin install sci-narrated-talk@sci-narrated-talk
   ```

3. **Start Claude Code again.**

To update: `/plugin marketplace update sci-narrated-talk`, then in a terminal
`claude plugin update sci-narrated-talk@sci-narrated-talk`.

## Try it

Start Claude Code in an empty folder and say:

> Use the sci-narrated-talk skill: copy its starter talk into this folder and build it.

The first build downloads the voice model (340 MB). It should end with a line that
starts `check: 12 steps on 4 slides reached in order`. Open `talk.html` in a browser
and press space: a voice tells four slides about a random walk, in 1.3 minutes.

After that, ask for your own: "make a narrated talk from this paper".

## What a talk can do

- **Play by itself.** Space plays and pauses; arrows, Enter and a presentation clicker
  step by sentence or slide. `?` lists the keys.
- **Be steered.** A timeline and an outline jump anywhere; Alt+click on a figure part
  replays the sentence that introduced it; captions, zoom, a link to any sentence.
- **Stay real slides.** Selectable text, KaTeX equations, clips, and drawn figures whose
  parts appear and are pointed at as the voice mentions them.
- **Change its look.** Nine themes travel in every talk; the viewer switches with Y.
- **Change its voice.** Several synthetic voices, your own reading, or none, added or
  removed without rebuilding the slides.
- **Travel.** One HTML file with the voice and clips inside, or an `.mp4` recording.

![One build of the starter, switched through the nine themes](docs/themes.png)

## How a talk is written

Slides and narration live in one `talk.qmd`. A `::: say` block is one spoken sentence;
what follows it appears when the sentence starts.

```markdown
## The walkers spread in proportion to time

::: say
Here is the mean squared displacement of our walkers, against time.
:::

- Points: the average over all walkers

::: {.say point="#msd-fit"}
A straight line fits it. Its slope gives the diffusion constant.
:::

- Line: a least-squares fit through the origin
```

Numbers and figures come from `figures.py`, so the slide, the figure and the voice
quote the same computed values. Claude writes both files; the full syntax is in
[`references/authoring.md`](references/authoring.md).

## Commands

Run in the talk's folder (on Windows from Git Bash). Claude runs them for you.

| command | does |
|---|---|
| `sh build.sh` | builds `talk.html` and its voice, then checks the page |
| `sh build.sh --no-voice` | the slides only, to present by hand |
| `sh build.sh --script` | prints the narration with timings |
| `sh build.sh --shots` | also a screenshot of every slide |
| `sh build.sh --voice=bm_george` | adds another synthetic voice |
| `sh build.sh --import-voice=me` | binds your own recordings to their sentences |
| `sh build.sh --bundle=voice` | one file with the voice inside (`clips`, `both`) |
| `uv run ... python record.py talk.html` | records the talk to `talk.mp4` (needs ffmpeg) |

Only sentences whose wording changed are spoken again, so a second build takes seconds.

## Platforms

Built and tested on Linux. macOS should run all of it, and Windows everything except
`--shots` and `record.py`; neither has been tried yet, so reports are welcome.

## More

- [`references/authoring.md`](references/authoring.md): everything an author can write
  and set.
- [`docs/internals.md`](docs/internals.md): the player and voices in full, how the
  build works, what was tested and what was not, installing without the plugin system.
- [`TODO.md`](TODO.md): status and next steps.

## Licence

Copyright (C) 2026 Ehsan Irani.

| part | licence | in short |
|---|---|---|
| the tool: `scripts/`, `SKILL.md`, the documentation | [AGPL-3.0-or-later](LICENSE) | versions you distribute, or run as a service, are published under the same licence |
| the player and theme inside every talk: `narrate.js`, `narrate.css`, `narrated-talk.scss` | [MPL-2.0](LICENSES/MPL-2.0.txt) | changes to these files are published; the talk around them is not affected |
| the starter talk: `talk.qmd`, `figures.py`, `build.sh` and their README | [MIT](LICENSES/MIT.txt) | do what you like |

**Your talks are yours.** As an additional permission under section 7 of the AGPL, a
talk built with this tool, and the `talk.qmd` and `figures.py` it is built from, are
not covered by the AGPL because they were built with, or call into, `narrate.py`.
License them as you wish; keep the notice at the top of the player.
