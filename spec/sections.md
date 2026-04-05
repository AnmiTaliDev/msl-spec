# Song Sections

Sections mark the structure of a piece. They are written in square brackets on their own line.

---

## 1. Syntax

```
[type]
[type:number]
[type:name]
```

---

## 2. Standard Section Types

| Tag | Description |
|---|---|
| `[verse]` | Verse (single) |
| `[verse:1]`, `[verse:2]` | Numbered verse |
| `[chorus]` | Chorus |
| `[pre-chorus]` | Pre-chorus |
| `[bridge]` | Bridge |
| `[intro]` | Introduction |
| `[outro]` | Outro |
| `[interlude]` | Interlude |
| `[solo]` | Instrumental solo |
| `[solo:guitar]` | Solo with instrument |
| `[breakdown]` | Breakdown |

---

## 3. Section References

If a section repeats unchanged, reference it instead of rewriting:

```
[repeat: chorus]
[repeat: verse:1]
```

The parser treats this as "insert the content of the named section".

---

## 4. Custom Names

Any custom section name can be used:

```
[hook]
[drop]
[verse:spoken]
```
