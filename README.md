# presenter_video_clips

Make and verify short presenter video clips that keep one character and look identical across clips.

This skill was distilled from a real production run: a presenter video series
(voxel host, 16:9, ~10s clips) where every clip had to cut together as one
video. The rules in `SKILL.md` are the ones that survived user corrections —
logo mismatches between clips, disappearing clothing lettering, and joins
that jumped when adjacent framings differed.

## What it covers

- **Split to the clip cap** — one clip at a time, each script short enough to
  finish inside ~10 seconds; split longer scripts at sentence boundaries.
- **Keep the look identical** — copy the locked character description word for
  word into every prompt; same background, palette, and framing across clips.
- **Verify every logo frame by frame** — check the start, middle, and end;
  a logo can look right in one frame and duplicate, morph, or lose a part in
  another. If the generator keeps redrawing a logo wrong, generate without
  it and composite the exact logo file instead.
- **Verify every clip before delivery** — transcribe the full audio and
  compare every word with the script; check the last frame's brightness
  against a mid-clip frame (no fade to black); check the last word's timing.
- **Join clips cleanly** — short dissolves, no black gaps or frozen frames;
  match framing by zoom/crop (or use a slide) when adjacent clips differ,
  and transcribe the audio across every join.

## Install

Copy this folder into your agent's skills directory, for example:

```text
~/.claude/skills/presenter_video_clips/
```

or, for Muse, under `~/workspace/custom-skills/`.

## Notes

- The skill is generator-agnostic: it assumes a video tool that takes a text
  prompt (plus an optional first-frame image and a resume/snapshot id) and
  returns ~10s clips. Wire it to whatever video generation your setup has.
- Character, logo, and background references are per-project: keep a locked
  character description and the exact logo files alongside your project, and
  paste them into every clip prompt verbatim.

## License

MIT — see [LICENSE](LICENSE).
