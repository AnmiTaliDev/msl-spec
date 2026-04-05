# Directives

Directives start with `%` and appear on their own line.

---

## 1. Directive Reference

| Directive | Example | Description |
|---|---|---|
| `%transpose` | `%transpose +3` | Shift all chords/notes by semitones |
| `%capo` | `%capo 3` | Override capo for following sections |
| `%repeat` | `%repeat 2` | Play next section N times |
| `%volta` | `%volta 1` | Begin first/second ending |
| `%volta-end` | `%volta-end` | End a volta bracket |
| `%voice` | `%voice soprano` | Switch part/voice |
| `%tempo` | `%tempo 80 "Andante"` | Change tempo inline |
| `%time` | `%time 3/4` | Change time signature |
| `%key` | `%key F#m` | Change key |
| `%chords` | `%chords Am F C G` | Declare chord set for diagram generation |
| `%note` | `%note "Play quietly"` | Performer instruction (freeform text) |

---

## 2. Reset Directives

`%transpose 0` resets transposition. `%capo 0` removes the capo.

---

## 3. Volta Brackets

```
|:
[verse:1]
...shared part...

%volta 1
...first time only...
%volta-end

%volta 2
...second time only...
%volta-end
:|
```
