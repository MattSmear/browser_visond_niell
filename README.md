# browser_visond, Niell lab: blinks and gaze shifts

99 units of one recording from Cris Niell's lab, with its blinks and its gaze shifts, drawn as a raster and
played as music in the browser: every spike plays one note, every gaze shift a hand clap, every blink a bass drum. It
is the ViSoND midimatrix (https://github.com/Smear-Lab/ViSoND) played note for note by a SoundFont player.

**Open it:** https://mattsmear.github.io/browser_visond_niell/ in Chrome (the only browser tried), and press **Play**. The first Play
downloads the instrument file (148 MB), then plays.

## What is on the page

From the top: **Gaze shifts** (3,509, one mark each at its time) and **Blinks** (440), then the units (one
row per unit). The units are in the order of their unit numbers, unit 1 at the top, and the pitch follows the unit
number: unit 99 is the lowest note and unit 1 the highest. The 60 units whose firing rate goes up after a gaze
shift play the Yamaha Grand Piano; the 39 units whose rate goes down play the Dulcimer. Up or down is the sign of each unit's
largest change from its baseline rate in the 0 to 300 ms after the gaze shifts (10 ms bins, baseline = the 200 ms
before), worked out from the spikes. Each unit's colors run from its own 5th percentile firing rate (lightest) to
its 95th (darkest).

- Zoom time with the mouse wheel; pan by dragging; click a spot to read it. **Help** lists the rest.
- **Speed** sets how fast the picture scrolls and the notes play, compared with real time.
- **Sound settings** changes volume, scale, key, how many notes the units share, the lowest note, the instrument
  of each kind of unit, the drum sound of the gaze shifts and of the blinks, and how long the notes ring.

## The recording

99 units, none dropped, 1,941,025 spikes, 45 minutes. The video of the recording is shown above the lanes (1278 x 480, 62.5 frames a second, 81 MB; its time is the recording's time).

## What is here

- `index.html` and the `.js` files: the viewer from SteinmetzLab/rasterViewer
  (https://github.com/SteinmetzLab/rasterViewer, forked at https://github.com/MattSmear/rasterViewer
  with its author's blessing), changed to draw and play ViSoND data (`visond_mode.js`, `visond_player.js`, `visond_clip.js`,
  `save_files.js`, `roll_dots.js`, `spiral_sound.js`, `video_panel.js`, edits to `viewer.js` and `traces.js`). That repository has no license file.
- `data/`: the session, in the viewer's file format (spike times, one row per unit) and `player.json` (the blink and
  gaze-shift times, the instruments, the pitches).
- `video/`: the video of the recording, shown above the lanes; its time is the recording's time.
- `soundfont/`: **FluidR3_GM** by Frank Wen, MIT license (`soundfont/FluidR3_GM-copyright.txt`).
  The file is stored in 4 parts because GitHub refuses files over 100 MB. The page joins
  them and checks the length and the SHA-256 (`74594e8f4250680adf590507a306655a299935343583256f3b722c48a1bc1cb0`) before using it.
- `vendor/`: the player, copied unchanged from npm: spessasynth_lib and spessasynth_core
  (Apache-2.0), stb-vorbis (Apache-2.0), fflate (MIT). The Save menu writes video with mediabunny (MPL-2.0), unchanged too.
  Versions and checksums: `vendor/SOURCES.txt`.

No license has been chosen yet for the changes made in this repository.

## Drum sounds

The drum sounds are samples of a real Roland TR-808 Rhythm Composer: *Roland TR-808 Rhythm Composer Sound Sample Set 1.0.0* (1994) by
Michael Fischer (Technopolis), 116 sounds recorded from the machine, 16 bits, 44.1 kHz. They are in the TidalCycles repository
https://github.com/tidalcycles/sounds-tr808-fischer, whose LICENSE file is CC0 1.0. `data/drum_samples.sf2` holds them; the page's **Sound settings** offers them under Drums.
