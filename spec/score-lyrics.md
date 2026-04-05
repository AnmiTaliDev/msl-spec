# Score + Lyrics Mode

Simultaneous notation of notes and syllables. Uses `\begin{score+lyrics}` … `\end{score+lyrics}`.

---

## 1. Syntax

Each line is one note and one syllable, separated by a space. The syllable is in quotes.

```
\begin{score+lyrics}
\clef{treble}  \key{Am}  \time{4/4}

A4.q   "Au-"
E5.q   "tumn"
F4.h   "has"
E4.h   "come"
|
G4.q   "to the"
A4.h.  "town"
r.e    ""
\end{score+lyrics}
```

---

## 2. Syllable Continuation

A trailing hyphen in `"Au-"` means the word continues in the next syllable. `_` means the note is a continuation of the previous syllable (melisma):

```
A4.q  "lo-"
B4.q  "_"
C5.h  "ve"
```

---

## 3. Empty Syllable

A note without text (instrumental passage):

```
G4.q  ""
```
