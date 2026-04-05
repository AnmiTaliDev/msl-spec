# MSL (Music Sheet Language) Format Specification

---

## Overview

MSL is a plain-text format for representing songs with chords, lyrics, tablature, and musical notation. It is designed to be:

- **Human-readable** — simple syntax, no special editor required
- **Machine-parsable** — strict structure for reliable processing
- **Versatile** — supports chord sheets, tablature, sheet notation, and combined modes

## File Structure

An MSL file consists of two zones:

```
[metadata block]
[song body]
```

The metadata block uses YAML syntax enclosed between `---` markers. The song body contains sections, chords, lyrics, directives, and notation blocks.

Blank lines are ignored and used for readability.

## Documentation

| File | Description |
|---|---|
| [spec/file-structure.md](spec/file-structure.md) | General file structure and parsing rules |
| [spec/metadata.md](spec/metadata.md) | Metadata block: required, optional, and legal fields |
| [spec/sections.md](spec/sections.md) | Song sections: types, syntax, and references |
| [spec/chords-text.md](spec/chords-text.md) | Chord + text mode: basic syntax, chord notation, multiple voices |
| [spec/score-notation.md](spec/score-notation.md) | Score notation: clefs, notes, rests, barlines, articulations, dynamics |
| [spec/score-lyrics.md](spec/score-lyrics.md) | Score + lyrics mode: simultaneous notation and syllables |
| [spec/tablature.md](spec/tablature.md) | Tablature: chord fingering and ASCII tab blocks |
| [spec/directives.md](spec/directives.md) | Directives: transpose, capo, repeat, volta, tempo changes, etc. |
| [spec/octaves-durations.md](spec/octaves-durations.md) | Octave system and note duration reference |
| [spec/comments.md](spec/comments.md) | Comment syntax |

## Quick Example

```
---
title:       "House of the Rising Sun"
artist:      "Traditional"
key:         "Am"
time:        "6/8"
tempo:       72
language:    "en"
license:     "Public Domain"
copyright:   "Public Domain"
---

[intro]

%tab Am: x-0-2-2-1-0
%tab C:  x-3-2-0-1-0
%tab D:  x-x-0-2-3-2
%tab F:  1-3-3-2-1-1
%tab E:  0-2-2-1-0-0

[verse:1]

And it's [Am]been the [C]ruin of [D]many a poor [F]boy,
And [Am]God, I [E]know I'm [Am]one. [E]
```

## License

This specification is licensed under [CC BY-SA 4.0](LICENSE).
