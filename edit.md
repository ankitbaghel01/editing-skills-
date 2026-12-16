# Reel editing skill: kinetic captions (for Claude Code)

Give this file to Claude Code in a project folder and say **"edit my reel"**. Claude turns a
raw talking-head video (one person speaking to a phone camera, Hinglish or English) into a
finished 1080x1920 Instagram reel in our house style: big stacked captions built word by
word, white and black type scenes, icon tiles and cards over the speaker, a cut every
2.5 to 3.5 s, and a few deep sound effects.

Claude: treat everything below as your instructions for this folder. Where two sections
disagree, the one marked **wins** takes priority.

---

## 0. What the teammate must have

**Copy these folders from the original project** (the style can't be rebuilt from text alone):

| Folder / file                                          | Why                                                                                                                                                                                                                                             |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `engine/`                                              | Remotion 4 + React + TypeScript project. The `Kinetic` composition renders the reel. Code: `engine/src/reel/Kinetic.tsx`, `kineticGraphics.tsx`, registered in `engine/src/Root.tsx`. Skip `engine/node_modules` and run `npm install` instead. |
| `tools/`                                               | `cut.py`, `transcribe.py`, `deep_sfx.py`, `headtrack.py`, `music.py`                                                                                                                                                                            |
| `sfx/`                                                 | `whoosh`, `boom`, `riser`, `bell`, `pop`, `tick`, `type`, `ding` (.wav)                                                                                                                                                                         |
| `reference-v2/`                                        | The two style reels, `STYLE.md`, `key-frames.jpg`, `sheet-*.jpg`, `analysis/`                                                                                                                                                                   |
| `work/vn1132/make_plan.py` and `work/vn1132/cuts.json` | Worked example of a plan and a cut list (copy them as templates)                                                                                                                                                                                |

**Install on the PC:** Node 18+, Python 3.10+, `ffmpeg`/`ffprobe` on PATH,
`pip install faster-whisper numpy opencv-python`. An NVIDIA GPU makes transcription fast
(about 2 s per 1 s of audio); it falls back to CPU.

**Create empty folders:** `input/` (raw videos), `work/` (scratch per reel), `output/` (final videos).

**Change for yourself:** your Instagram handle (only used if you ask for an end card), the
sample sentence you give to the transcriber, and the accent colour if you want another.

---

## 1. Folders and ground rules

| Folder          | What goes there                                                       |
| --------------- | --------------------------------------------------------------------- |
| `input/`        | Raw reels. **Never modify or delete these.**                          |
| `work/<name>/`  | Per-reel scratch: transcript, cut list, plan, audio, previews, stills |
| `output/`       | Final renders: `<name>_edited.mp4`                                    |
| `sfx/`          | Sound effects (your own files with the same names win)                |
| `engine/`       | The Remotion project                                                  |
| `reference-v2/` | Style references. Read-only.                                          |

- Never invent facts, numbers, repo names, handles or links. Use only what the speaker said,
  or ask.
- Never cover the speaker's face with captions, cards or graphics.
- Keep text inside the Instagram safe area: 8% top, 20% bottom, 4% sides.
- Use only real material: icons, screenshots and photos the user gives. Never make up photos
  of the user; ask for pictures when a photo card or collage needs them.
- The raw video may land in the project root instead of `input/` (phone recorder names like
  `VN*.mp4`). If a video has a watermark or burned-in captions, it is someone else's
  reference reel, not the raw: don't edit it.

---

## 2. Workflow (every reel)

1. **Find the reel.** Take the newest video in `input/` (or root) with no matching file in
   `output/`. Probe it with `ffprobe` (duration, size, fps). Make `work/<name>/`.
2. **Look at the style first.** Before the first edit of a session, open
   `reference-v2/STYLE.md`, `reference-v2/key-frames.jpg` and the `sheet-*.jpg` files.
3. **Transcribe with word timings:**
   `python tools/transcribe.py input/<file> work/<name>/raw_words.json "<a sample sentence in the speaker's Hinglish>"`
   (faster-whisper large-v3). Hindi words come back in Devanagari: rewrite every word into
   **romanized Hinglish** ("Claude ne ab traders ko bhi nahi chhoda"), keeping each word's
   `start`/`end`. Keep English words in English. Fix obvious mishearings ("क्लॉर्ड" → "Claude").
4. **Cut.** Remove silences, false starts and repeated takes (keep the best take). Write
   `work/<name>/cuts.json` (see `work/vn1132/cuts.json`: `proxyDir`, `srcDir`, `segments`
   with `clip`, `start`, `end`, `text`) and run
   `python tools/cut.py work/<name>/cuts.json engine/public/<name>`. Re-time the words to
   the cut video as `work/<name>/words.json` and copy it next to the video in
   `engine/public/<name>/`.
5. **Head follow (on by default):** `python tools/headtrack.py engine/public/<name>/src.mp4`
   writes `head.json`; set `"head": "head.json"` in the plan so the frame pans gently with
   the head. Turn it off if it fights the crop changes.
6. **Sounds:** `python tools/deep_sfx.py engine/public/<name>` makes `boom`, `riser`, `bell`.
7. **Plan.** Copy `work/vn1132/make_plan.py` to `work/<name>/make_plan.py`, change the
   captions, shots, scenes and sounds (section 4), run it to write
   `engine/public/<name>/plan.json`. Show the user a short beat table (time, words, scene,
   graphic) and ask about anything you can't infer (product names, numbers, links, photos).
   Then carry on.
8. **Render** from `engine/`:
   `npx remotion render src/index.ts Kinetic out/<name>.mp4 --props='{"reel":"<name>"}' --crf=10 --color-space=bt709`
   (`--color-space=bt709` is required, or the colours get tagged wrong.)
9. **Mix and export** to `output/<name>_edited.mp4`: H.264 `-crf 18 -preset slow`, `yuv420p`,
   AAC 192 kbps, `+faststart`. Voice at -14 LUFS integrated, true peak -1 dB, light cleanup
   `highpass=f=80,afftdn=nf=-25`.
10. **Check before saying done.** Make a contact sheet:
    `ffmpeg -i output/<name>_edited.mp4 -vf "fps=2,scale=240:-1,tile=8x4" work/<name>/out_sheet.jpg`
    and look at it next to the reference sheets: captions in sync, big words right, face
    never covered, text inside the safe area, numbers correct, **no brown/coral/tan anywhere**.
    Report the output path and anything you guessed.

---

## 3. The style: kinetic captions (wins over everything except the colour rule)

Taken from two reference reels: `ref-a-45s.mp4` (clean: white/black type scenes, icon tiles,
12 shots of about 3.4 s) and `ref-b-22s.mp4` (rich: collages, glow, pills, blur
transitions, 7 shots of about 2.6 s). **Mostly follow reel A.** From B take the blur
entrance, the pill, the number build and, when the topic suits it, one collage.

Never copy from the references: their @handles/watermarks, the cropped black label at the
top, rounded frame corners, typos, or the creators' faces, photos and words.

Sizes below are for 1080x1920.

### 3.1 Captions: the main thing

Captions are the design, not subtitles. Each phrase becomes a small stacked block of words
in mixed sizes, built word by word as it is spoken.

- **Block:** 2 to 7 words on 1 to 4 tight lines (line height about 0.8; lines nearly touch).
  Small words tuck into the gaps around the big word.
- **Two sizes:** connecting words about 65 px; the one or two words that carry the meaning
  170 to 190 px (2.5 to 3x larger). The block is about 45 to 70% of the width.
- **Filler phrases stay small:** "But", "deep down", "you want" appear alone at 65 px, one
  after another in the same spot. That makes the next big word hit harder.
- **Position:** on the chest, below the chin, never on the face (centre about y = 57%, or
  y = 68 to 83% for a close-up). On type scenes: y = 45 to 50%.
- **Nothing is shown before it is spoken.** The whole block is replaced when the phrase
  ends; the old block leaves in about 0.1 s.

| Use                            | Font                                        | Look                                    |
| ------------------------------ | ------------------------------------------- | --------------------------------------- |
| Small words                    | Inter Tight 600-700, letter spacing -0.03em | white, soft dark shadow                 |
| Big word over video            | Playfair Display italic 700-800             | white, soft dark shadow                 |
| Big word on white/black scenes | Inter Tight 700, spacing -0.05em            | black on white, white on black          |
| Strong statement (rare)        | Bebas Neue, capitals                        | white                                   |
| One emotional word (rare)      | Caveat (brush script)                       | accent colour, written on with a stroke |

- **Word entrance:** fade 0 → 100% while rising about 40 px, about 0.35 s, ease-out, starting
  on the spoken word. Optional (B): also blur 20 → 0 px.
- **Numbers** come in digit by digit, each growing from small, about 0.07 s apart.
- **Emphasis pill:** a rounded pill wipes in left → right behind one small phrase after it
  lands, in the reel's accent colour (red `#E0182D` once for the key turn). At most one per block.

**Caption markup in `make_plan.py`:** one token per word in `words.json`; `*word` = big,
`[` = pill, `/` = new line, `<40` at a line start shifts it left. Example:
`(2, CHEST, "apna ek naya / *AI *model / launch kiya hai,")`. Keep the speaker's punctuation.

### 3.2 Scenes and graphics

About a quarter of the reel has no speaker on screen. Rotate these, each tied to the words
that name it:

1. **White type scene** (`#FFFFFF`, 1.8 to 2.7 s): black type only, or a graphic above the
   words at y = 25 to 40% (e.g. a gear with a tick; three hexagon icons that join as each
   item is named). Use for the two or three strongest claims.
2. **Black type scene** (`#000000`, about 2 s): one small word, then one huge word. Use it
   **once**, right before the turn in the story.
3. **Icon tiles over the speaker:** three white tiles about 230 px wide, radius 20 px, solid
   black icons, under the caption. Each fades and rises in about 0.3 s apart; they stay
   until the cut. Use for lists.
4. **Progress card over the speaker:** white card, a black line grows left → right with a
   rolling gear at its tip, label in Playfair italic. Lasts the whole sentence. Use for processes.
5. **Photo cards (polaroids):** white frame, black label, each new one overlaps the last as
   it's named. All leave together: swing about 35° and slide off left in 0.25 s.
6. **Collage (optional):** pale grey wall, cut-out person in front of 5-6 square photos in
   one palette, text across the middle. Needs a person-segmentation model (not installed by
   default).
7. **Selection box (hook, first second only):** face area in black and white inside a thin
   white box with red corner handles, following the head.

The engine already has: stacked captions, white/black type scenes, icon tiles, progress
card, three cards, comment box, pill, red strike, flash and zoom-blur cuts, black-and-white
hook with selection box, and scene drawings (`phoneTap`, `mirror`, `cloud`, `paste`,
`vectorize`, `drop`, `scan`, `build`, `layers`, `laptop`). Add new drawings to `GRAPHICS`
in `kineticGraphics.tsx`.

### 3.3 Camera, cuts and transitions

- **Always a little movement:** slow push or drift on every shot, graphics included.
- **Hook, first 0.5 s:** zoom on the speaker (plus the selection box or a white flash). The
  first words are on screen within 0.1 to 0.5 s.
- **To a white or black scene:** hard cut, two empty frames, then the first word.
- **Between two speaker shots:** white flash (new shot starts overexposed and blurred,
  settles in 5 frames) or zoom blur (old shot blurs and shrinks for 8 frames, new shot
  starts at about 115% and blurred, settles in 8 frames).
- **Rhythm:** a cut every 2.5 to 3.5 s. With one camera angle, alternate the crop (100% and
  120%) at sentence ends. A new visual (cut, card, icon or big word) every 0.5 to 1 s.
- In `make_plan.py`, `shots` is a list of `(first word index, zoom, entry)` with entry
  `"cut"`, `"flash"` or `"zoom"`; `scenes` is `(first word, word after the last, "white"|"black", graphic)`.

### 3.4 Sound

- Voice leads at **-14 LUFS**, peaks -1.5 to -1.9 dBFS.
- **Few sounds, reused, low, and early.** One deep whoosh with a low boom (about 1.2 s) on
  the cuts, starting 0 to 0.35 s before each cut. A longer riser + hit (about 2.3 s) twice
  per reel, starting about 0.25 s before the cut; keep the riser at volume 0.3 or lower
  under speech (at 0.55 it hid the words). A high bell for two or three key moments.
- Small words get no sound. Clicks on icons and cards: very quiet or none.
- Optional: a low, dark music bed under 2 kHz to the last word
  (`python tools/music.py engine/public/<name>/bed.wav <seconds>`, about -27 LUFS).

### 3.5 Ending

**No end card.** The reel stops right after the last spoken word: no dimmed outro, no
Instagram icon, no @handle. In `make_plan.py` set `DUR` to the end of the voice. Add an end
card only if the user asks for one.

---

## 4. Colour rule (wins over every other colour, everywhere)

- **No coral, terracotta, brown or tan** (`#D97757`, `#C4553B`, `#9A6A35`, `#A67C45` or close
  shades) on text, pills, icons, cards, buttons or backgrounds. Only a real Claude logo
  keeps its own colour.
- **Palette:** black and white plus **one accent per reel** that suits the topic. Default
  accent: blue `#2563EB`.
- **Phone mockups:** screen background always white `#FFFFFF`, light grey placeholder
  content, dark text. Never fill the whole screen with a colour.
- **Buttons** (on phones and everywhere): solid colour with a white label/icon, never a white
  button on a coloured screen. Keep the colour after the tap (a tick or slight press shows it).

| Button does                                          | Colour                 |
| ---------------------------------------------------- | ---------------------- |
| Open, next, send, follow, install, any normal action | blue `#2563EB`         |
| Success, connect, allow, pay, done, start            | green `#15803D`        |
| Delete, stop, cancel, block, record, warning         | red `#DC2626`          |
| A real app's own button                              | that app's real colour |

In the engine, `Kinetic` already uses blue (`ACC`) and `PhoneTap` has a white screen and a
coloured button (`color` in the plan changes it).

---

## 5. Planning checklist (per reel)

1. Cut silences and repeated takes first; the pace depends on it.
2. Split the script into phrases. Mark the one or two big words in each.
3. Mark lists (icon tiles, hexagons, photo cards), processes (progress card), the turn
   (black scene, once) and the two or three strongest claims (white scenes).
4. Place cuts every 2.5 to 3.5 s, alternating crop 100%/120% and flash/zoom entries.
5. Put the big whoosh on cuts, the riser twice, the bell on two or three key moments.
6. Render, then check stills: face clear, big words right, nothing cut off at the edges,
   no brown/coral, numbers and names exactly as spoken.
