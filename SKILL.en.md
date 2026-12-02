---
name: animasyon
description: "Load this skill first for any request to make an animation, reel, short or video; it picks which animation skill to use and sets the shared rules (folder, disk, language, delivery). Use when the user says 'make an animation', 'make a reel', 'make a video', 'make a short', 'a video in that style', 'something like this reel', or asks which animation skills are available."
---

# Animation router

Reply in the user's language. Keep it short and clear.

There are 6 animation/video skills with overlapping triggers. This skill picks the right one, then you load it with the Skill tool and follow its steps. If the shared rules below conflict with the chosen skill's rules, **this file wins** (these are the user's preferences).

## 1. Which skill?

| Request | Skill | Output | Tool |
|---|---|---|---|
| History/science story, 2D drawn characters in a 3D town, "like the bridge video" | `cartoon-3d-short` | 55-70 s vertical MP4 with narrator | three.js + Remotion |
| Fast explainer reel on a topic, voxel (block) character + cube mascot, word-by-word captions | `voxel-reels` | 30-60 s, 1080x1920, 60 fps MP4 | three.js + Remotion |
| Short film/promo in a specific art style (watercolor, ukiyo-e, neon, oil paint, satellite briefing…) or "which styles are there?" | `lemo-opuscar` | MP4 | its own library (`~/lemo-opuscar`) |
| Full-screen animated page explaining how something works (not a video) | `full-visual` | HTML artifact | SVG/canvas |
| **Prompts** that turn one scene into 10 animation styles (for Kling, Veo, Midjourney etc.) | `animation-style-pack` | Text prompts, no video | the user's generator |

Helpers (they don't produce video):
- `instagram-reel-reader`: if the user sends an Instagram link and says "make one like this", read it with this first. If you need the video, download it with `yt-dlp` into `%USERPROFILE%\Downloads\Instagram\` and extract frames with ffmpeg.
- `watch`: to watch a reference video (YouTube etc.) and get its transcript.

**If you can't choose**, ask one question: "A cartoon that tells a story (cartoon-3d-short), a fast explainer reel (voxel-reels), or a special art style (lemo-opuscar)?" If the topic is vague, suggest topics first, then a skill.

## 2. Shared rules (for all)

**Project folder:** `%USERPROFILE%\Videos\Animasyonlar\<project-name>\` (lowercase, hyphens). Set it up here even if the skill says otherwise. When done, leave the final MP4 in that folder as `final.mp4`.

**Disk (important):** Remotion copies the `public/` folder into the temp folder on every bundle and never deletes it; this filled 110 GB while `cartoon-3d-short` was being developed.
- Before every Remotion command: `$env:REMOTION_TMP=$env:TEMP=$env:TMP="$env:USERPROFILE\Videos\Animasyonlar\_remotion-tmp"` (in Bash `export REMOTION_TMP=... TEMP=... TMP=...`).
- When the project is finished and no render is running, delete the `remotion-webpack-bundle-*` and `puppeteer_dev_chrome_profile-*` folders inside `_remotion-tmp` (the folder exists only for this; tell the user how big it was).
- Check free space with `Get-PSDrive C` before starting; warn the user below 30 GB.

**Environment:** Windows 11, PowerShell. Needs Node, Python 3.13, ffmpeg, yt-dlp. Chrome: `C:/Program Files/Google/Chrome/Application/chrome.exe`. Install Remotion per project (`npm i` in the project folder), not globally. Use `--gl=angle` for GL.

**Language:** if the user hasn't said which language the voiceover and captions should be in, ask once before writing the script. This overrides any language rule inside the chosen skill.

**Voiceover:** the user's own voice or TTS. Free local options:
- **Chatterbox Multilingual** (livelier, voice cloning, GPU): `%USERPROFILE%\Tools\chatterbox\venv\Scripts\python.exe %USERPROFILE%\Tools\chatterbox\say.py --file text.txt out.wav --ref reference.wav --exag 0.6 --cfg 0.4` (one sentence per line; `--ref` is a clean 5-15 s recording, can be the user's own voice; ~30 s model load, ~1.3 s per second of audio). No word timings: align with Whisper for words.json.
- **Edge TTS** (`edge-tts`): gives word timings directly, but sounds flatter.
- **Turkish-only models** (`%USERPROFILE%\Tools\turkce-tts\`, each with its own venv and `*_dene.py` example): seslen-tts (CPU, 16 voices, 9 emotions), FreyaTTS (GPU, fast), Ahenk (5.4 GB GPU, most natural but slow; the default for Turkish, with emotion per sentence, see `ahenk_duygulu.py`).

If the user provides a recording of their voice, clone it (Chatterbox `--ref`); if not, remind them once before starting. When you need word timings (`words.json`), use the WhisperX/Whisper route in the `watch` skill. Ask before using any paid API (ElevenLabs etc.); never write keys into files or notes.

**Script approval:** topic → sourced facts → hook options → script. Don't render before the user approves the script. After approval, finish without asking.

**Copyright:** don't copy other channels' characters, scripts or music; references are for style only. Story and characters are our own.

**Long jobs:** run renders in the background (a 2K video takes ~10 min). First render a few low-scale stills, check them yourself, then do the full render.

## 3. Delivery
1. Send `final.mp4` with SendUserFile; give duration, resolution and folder path in one line.
2. Optional (Obsidian users): write a session note in the vault and add the video to your list of finished videos.
3. Clean up `_remotion-tmp`.

## 4. Lessons learned (first project: the Emu War)
- **Free TTS:** with `edge-tts` (pip), `WordBoundary` gives word timings directly (no Whisper needed). It leaves ~1.1 s between sentences; add a tighten step to cut gaps to 0.3 s, and use `+20%` speed.
- **Captions:** build chunks of ≤4 words from words.json (captions.json), highlight the spoken word in yellow; uppercase with the right locale (`toLocaleUpperCase("tr-TR")` for Turkish İ/ı).
- **File names on Windows:** two files differing only in letter case can't share a folder (`Emu.tsx` + `emu.ts` → tsc error).
- **Camera:** a `dolly` push moves the camera toward the target and can pass behind a foreground object; use `zoom` if there is one. Billboard characters always face the camera; one standing in front of it blocks the frame, so hide it for that shot.
- **Speed:** stills ~3-6 s per frame (a batch ~40 s); 2K render ~10-15 min.
