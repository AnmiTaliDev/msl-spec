# Chord + Text Mode

This is the primary mode for songs with chords. A chord is inserted directly into the text line in square brackets. The opening bracket position corresponds to where the chord sounds above the syllable.

---

## 1. Basic Syntax

```
[Am]Autumn [F]came to the [C]city,
[G]rain [Am]taps at the [E]window.
```

When rendered, chords rise above the text line, aligned to the character before which the bracket appears.

---

## 2. Chord over Empty Text

If a chord sounds but there is no text (a hold or rest), write the chord with a space:

```
[Am]Long note rings out [F] [C]
```

---

## 3. Chord Notation

Chords use standard English notation:

| Element | Syntax | Example |
|---|---|---|
| Major | `[C]` | C major |
| Minor | `[Am]` | A minor |
| Seventh | `[G7]`, `[Dm7]` | |
| Major seventh | `[Cmaj7]` | |
| Augmented | `[Caug]` or `[C+]` | |
| Diminished | `[Bdim]` or `[B°]` | |
| Half-diminished | `[Bm7b5]` | |
| Sus2, Sus4 | `[Csus2]`, `[Asus4]` | |
| Added | `[Cadd9]` | |
| Slash chord | `[G/B]`, `[Am/E]` | |
| Roman numeral | `[bVII]` | relative notation |

Sharp: `#`. Flat: `b`. Examples: `[F#m]`, `[Bb]`, `[Ebmaj7]`.

---

## 4. Chord-Only Line

A line with no text is an instrumental passage:

```
[Am] [F] [C] [G]
```

---

## 5. Multiple Voices

```
%voice soprano
[Am]Autumn [F]came

%voice alto
[Am]Autumn [F]came
```
