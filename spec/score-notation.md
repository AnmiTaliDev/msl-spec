# Score Notation

Score blocks are enclosed in `\begin{score}` … `\end{score}`. Inside, MSL linear notation is used.

---

## 1. Opening a Block

```
\begin{score}
\clef{treble}
\key{Am}
\time{4/4}
...
\end{score}
```

`\clef`, `\key`, `\time` go at the start of the block. All three are optional — if absent, they are inherited from the metadata.

---

## 2. Clefs (`\clef`)

| Value | Description |
|---|---|
| `treble` | Treble clef (default) |
| `bass` | Bass clef |
| `alto` | Alto clef |
| `tenor` | Tenor clef |

---

## 3. Note Syntax

Each note is a token of the form:

```
[pitch][octave].[duration][modifiers]
```

**Pitch** — letter A–G, optionally followed by `#` (sharp) or `b` (flat).  
**Octave** — digit, using Scientific Pitch Notation: `A4` = 440 Hz.  
**Duration** — required:

| Symbol | Duration |
|---|---|
| `w` | Whole |
| `h` | Half |
| `q` | Quarter |
| `e` | Eighth |
| `s` | Sixteenth |
| `t` | Thirty-second |

**Modifiers** (after duration, no space):

| Symbol | Meaning |
|---|---|
| `.` | Dotted note (×1.5) |
| `..` | Double dotted |
| `~` | Tie to next note |

### Examples

```
A4.q       -- A4, quarter
C5.h.      -- C5, dotted half
F#4.e      -- F#4, eighth
Bb3.w      -- Bb3, whole
G4.q~      -- G4, tied to next
```

---

## 4. Rests

```
r.q        -- quarter rest
r.h.       -- dotted half rest
```

---

## 5. Barlines

```
|          -- single barline
||         -- double barline
|.         -- final barline
|:         -- repeat start
:|         -- repeat end
```

Barlines can appear as standalone tokens on a line or between notes.

---

## 6. Articulations

Written as attributes in curly braces after a note:

```
A4.q{slur-start}  B4.q  C5.q{slur-end}
```

| Attribute | Description |
|---|---|
| `{staccato}` | Staccato |
| `{tenuto}` | Tenuto |
| `{accent}` | Accent |
| `{fermata}` | Fermata |
| `{trill}` | Trill |
| `{slur-start}` | Begin slur |
| `{slur-end}` | End slur |

---

## 7. Dynamics

Dynamics are standalone tokens:

```
\ppp  \pp  \p  \mp  \mf  \f  \ff  \fff
\cresc  \decresc
```

---

## 8. Multiple Voices in One Block

```
\begin{score}
\voice{1}
E5.h  D5.h
|
\voice{2}
C4.h  B3.h
|
\end{score}
```
