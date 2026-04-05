# Tablature

---

## 1. Single Chord Fingering

`%tab` on one line defines a chord's fingering. Strings are listed from thinnest to thickest (e → E), separated by hyphens.

```
%tab Am: 0-1-2-2-0-x
%tab G:  3-0-0-0-2-3
%tab F:  1-1-2-3-3-1
```

`x` means a muted string.

Default string order (standard tuning): `e B G D A E`.  
Non-standard tuning is declared in the metadata `tuning` field.

---

## 2. ASCII Tablature Block

```
%tab-block
e|---0---3---2---0---|
B|---1---0---3---1---|
G|---2---0---2---2---|
D|---2---0---0---2---|
A|---0---2-------0---|
E|-------3-----------|
%end
```

### Rules

- Each line starts with the string name and `|`.
- Numbers are fret positions.
- Hyphens fill space between positions.
- `|` inside the block marks a barline.

### Technique Symbols

| Symbol | Technique |
|---|---|
| `h` | Hammer-on |
| `p` | Pull-off |
| `b` | Bend |
| `r` | Release bend |
| `v` | Vibrato |
| `/` | Slide up |
| `\` | Slide down |
| `~` | Tremolo |
| `x` | Mute |

### Example

```
%tab-block
e|---5b7---7p5---3/5---|
B|---------------------|
%end
```
