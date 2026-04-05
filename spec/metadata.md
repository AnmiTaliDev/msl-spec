# Metadata

The metadata block is opened and closed by three hyphens `---` on their own line. The syntax inside is YAML.

```
---
title:  "Song Title"
artist: "Artist Name"
...
---
```

---

## 1. Required Fields

| Field | Type | Description |
|---|---|---|
| `title` | string | Song title |
| `artist` | string | Artist name |
| `key` | string | Key signature (`C`, `Am`, `F#m`, etc.) |
| `time` | string | Time signature (`4/4`, `3/4`, `6/8`, etc.) |
| `tempo` | integer | Tempo in BPM |
| `copyright` | string | Copyright notice |

---

## 2. Optional Music Fields

| Field | Type | Description |
|---|---|---|
| `album` | string | Album name |
| `year` | integer | Release year |
| `capo` | integer | Capo fret number |
| `tuning` | string | Guitar tuning (default: `EADGBe`) |
| `genre` | string | Genre |
| `language` | string | Lyric language (ISO 639-1, e.g. `en`) |

---

## 3. Legal Fields

| Field | Type | Description |
|---|---|---|
| `license` | string | SPDX identifier (`CC-BY-NC-4.0`) or free text |
| `publisher` | string | Publisher or `Self-released` |
| `lyrics_by` | string or list | Lyricist(s) |
| `music_by` | string or list | Composer(s) |
| `arranged_by` | string or list | Arranger(s) — optional |
| `isrc` | string | ISRC recording code |
| `iswc` | string | ISWC work code |
| `performance_rights` | string | Rights management organization |

---

## 4. Multiple Values

Multiple values use a YAML list:

```yaml
lyrics_by:
  - Ivan Ivanov
  - Maria Petrova
```

---

## 5. Example

```yaml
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
```
