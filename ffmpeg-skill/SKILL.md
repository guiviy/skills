# FFmpeg Skill — Local Video Editor for Coding Agents

Source: github.com/kajisho5/ffmpeg-skill (MIT, ~9.7k stars). Give a coding agent a video editor: 42 local FFmpeg tools with a machine-readable contract and an MCP server, for Claude Code, Cursor and Codex. Cut, captions, reframe, loudness, platform exports. No cloud, no API keys.

## When to use it

- Use it whenever a video file needs cutting, joining, reframing, captioning, silence removal, loudness normalisation or a platform export — especially the user's AI short-video work (10-second clips, 9:16 vertical, splicing multi-episode compilations).
- Use it instead of hand-writing raw `ffmpeg` commands: the typed tools build the filter graph, probe the result and verify duration, frame size and audio before reporting success.
- Use it for batch work on a folder of clips and for whole-edit project rendering.
- Do not use it to decide what to cut, whether a deliverable is approvable, or what a caption should say — it is the hands, not the brain. The user's cue text is burned as written, never rewritten.

## Install

- One command does setup: `npx ffmpeg-skill setup` — installs the skill for every agent it finds (`~/.claude`, `~/.cursor`, `~/.codex`, `~/.agents`), installs FFmpeg when `ffmpeg` is not on PATH, and ends with `doctor`.
- Requirements: `ffmpeg` and `python3` on PATH. Offline, on footage you would rather not upload. Python standard library only, no dependencies.
- MCP: every tool is also callable as an MCP tool. `tools/list` advertises a core 12 by default to keep client context small; set `FFMPEG_SKILL_MCP_FULL=1` to list all 42. Every tool is reachable by name through `tools/call` either way.
- Run `contract --json` to read the machine-readable contract for every tool: what it takes, what it writes, which FFmpeg components it needs and how the result is verified.

## The workflow: probe → edit → verify

- Every job starts with `probe.py`: decide from the measured duration, fps, resolution, colour and audio layout, never from the file name.
- Call typed tools with named options (for example `--aspect 9:16 --fit pad`); the tool builds the FFmpeg command and filter graph. Nothing runs through a shell; no filter graph is accepted from the caller.
- After every edit, verify: the tools probe the source and the written file, so check the actual duration, frame size and audio before reporting success.
- Source files are protected: a destination that matches a declared input is refused, and direct edits require `--overwrite` to replace an existing output.

## Core tools

| Task | Command |
| --- | --- |
| Probe a file | `probe.py <file>` |
| Cut / join | `cut.py`, `join.py` |
| Reframe to vertical | `fit.py --aspect 9:16 --fit crop` (or `--fit pad`) |
| Animated / karaoke captions | `caption.py --animate pop --karaoke` |
| Silence removal | `silence.py --threshold -35` |
| Loudness normalisation | `loudness.py -I -14 --tp -1` |
| Check a deliverable | `check.py`, `look.py` (contact sheet) |
| Render a whole edit | `render.py` (project file) |
| Batch a folder | `batch.py` (add `--watch` for a watch job) |

- Also available: overlays and motion graphics, HDR → SDR and LUTs, audio clean-up and typed dynamics, sync with drift correction, multicam, delivery checks.
- Optional local transcription (never uploaded): `caption.py --transcribe` and `silence.py --transcribe` use a local speech engine (Parakeet or whisper) when installed, or take a transcript you already have. Set `FFMPEG_SKILL_ASR_ENGINE` / `FFMPEG_SKILL_ASR_MODEL` for machine defaults.

## Splicing rule (learned the hard way)

- Never splice segments with different fps/timebases (for example a 30 fps title card + 24 fps clips) with the concat demuxer and `-c copy`: it can silently drop or shift whole segments while the container duration still looks right.
- Always use the concat filter with per-input `fps` + `setpts=PTS-STARTPTS` normalisation and re-encode, then verify both stream durations and one spot frame per segment before delivering.

## Review page

- After an edit, run `npx ffmpeg-skill review project.json --result run.json` (or `python3 scripts/_review.py` from a checkout). It writes one local HTML file showing sources, every step with its checks, the result in a phone frame with the platform's safe area, and a timeline. Nothing is uploaded; the page speaks English, Japanese, Korean and Chinese.

## Gotchas

- 42 tools exist because each operation is a separate typed script; the MCP surface intentionally advertises only 12 by default.
- Silence removal and captions are stable, but word timestamps for karaoke depend on the transcription engine installed.
- HDR to SDR conversion works but watch colour shifts; verify with `look.py` contact sheets.
- FFmpeg 6.1, 7.1, 8 and 9 are tested in CI. Keep the skill in step with the installed version; outdated skill text can describe tools or parameters that changed.
