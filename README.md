# Reel editing skill for Claude Code

Turn a raw talking-head video into a finished Instagram reel with one prompt: **"edit my reel"**.

You record yourself on your phone. Claude Code cuts the retakes, transcribes every word, builds
word-by-word kinetic captions, adds type scenes, icon tiles and sound effects, and renders a
1080x1920 video ready to post.

⭐ **If this skill helps you, please star the repo.** It helps other creators find it.

![Before and after: a raw phone recording and the edited reel](images/before-after.jpg)

---

## Demo

Left: the raw recording. Right: the same video after the skill edited it (first 8 seconds).

![Raw video next to the edited reel](images/demo.gif)

More frames from the same edited reel:

![Frames from an edited reel](images/edited-frames.jpg)

---

## What it does

- **Cuts** silences, false starts and repeated takes, and keeps your best take.
- **Transcribes** with word-level timings (faster-whisper large-v3). Hindi is written in
  romanized Hinglish ("Claude ne ab traders ko bhi nahi chhoda"), and English stays English.
- **Kinetic captions:** each phrase becomes a small stack of words, built word by word as you
  say them, with one or two big words in italic serif. Captions sit on the chest and never
  cover your face.
- **Scenes and graphics:** white and black type scenes, icon tiles, progress cards, photo cards
  and a comment box, each tied to the words that name it.
- **Cuts and motion:** a cut every 2.5 to 3.5 s with a white flash or zoom blur, and a slow push
  on every shot. The frame can follow your head.
- **Sound:** your voice is levelled to -14 LUFS with light noise cleanup, plus a few deep
  whooshes, risers and bells on the key moments.
- **Checks its own work:** makes a contact sheet of the result and checks caption sync, safe
  areas and colours before it says it's done.

It never makes up facts, numbers, links or handles. It only uses what you said, and asks you
when something is missing.

---

## How it works

![The six steps: raw video, transcribe, cut, plan, render, mix and check](images/pipeline.png)

| Step             | What happens                                                                                                                                                   |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Raw video     | Claude picks the newest video in `input/` that has no edit in `output/` yet.                                                                                   |
| 2. Transcribe    | `tools/transcribe.py` writes every word with its start and end time.                                                                                           |
| 3. Cut           | `tools/cut.py` removes silences and retakes, and the word timings are moved to match the cut.                                                                  |
| 4. Plan          | Claude writes `plan.json`: caption blocks, big words, shots, scenes and sound cues. It shows you a short beat table and asks about anything it can't work out. |
| 5. Render        | The Remotion `Kinetic` composition renders the reel at 1080x1920, 30 fps.                                                                                      |
| 6. Mix and check | Voice to -14 LUFS, export to H.264, then a contact sheet check. The result is `output/<name>_edited.mp4`.                                                      |

---

## Quick start

### 1. Install

- [Claude Code](https://claude.com/claude-code)
- Node 18+ and Python 3.10+
- `ffmpeg` and `ffprobe` on your PATH
- `pip install faster-whisper numpy opencv-python`

An NVIDIA GPU makes transcription fast (about 2 s per 1 s of audio). Without one it runs on
the CPU, more slowly.

### 2. Set up the project folder

```
my-reels/
├── edit.md          # this skill
├── input/           # put raw videos here
├── work/            # scratch files for each reel
├── output/          # finished reels
├── engine/          # Remotion project (run npm install inside it)
├── tools/           # cut.py, transcribe.py, deep_sfx.py, headtrack.py, music.py
├── sfx/             # whoosh, boom, riser, bell, pop, tick, type, ding (.wav)
└── reference-v2/    # style reference reels and STYLE.md
```

> **Note:** this repo has `edit.md` only for now. The `engine/`, `tools/`, `sfx/` and
> `reference-v2/` folders that `edit.md` uses are not published here yet.

### 3. Edit a reel

1. Record a talking-head video on your phone and copy it into `input/`.
2. Open a terminal in the project folder and start Claude Code:
   ```
   claude
   ```
3. Type:
   ```
   Read edit.md and edit my reel
   ```
4. Claude shows you a beat table (time, words, scene, graphic). Answer its questions about
   product names, numbers, links or photos.
5. When it's done, your reel is at `output/<name>_edited.mp4`.

To make the skill permanent for that folder, copy `edit.md` into `CLAUDE.md`. Then Claude
follows it every time, and you only need to type `edit my reel`.

---

## Make it yours

- **Accent colour:** black and white plus one accent per reel. The default is blue `#2563EB`.
- **Transcriber sample:** give `transcribe.py` one sample sentence in your own Hinglish or
  English. This helps it spell the way you speak.
- **End card:** off by default. The reel stops right after your last word. Ask for an end card
  and give your handle if you want one.
- **Your own sounds:** put your own `.wav` files with the same names in `sfx/`, and they will be
  used in place of the generated ones.

The full style guide (caption sizes, fonts, scene types, transitions, sound levels and the
colour rule) is in [`edit.md`](edit.md).

---

## Support

If you like this skill, please ⭐ **star the repo** on GitHub. Issues and pull requests are
welcome.
