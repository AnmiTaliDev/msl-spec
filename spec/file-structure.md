# File Structure

**Version:** 1.0  
**File extension:** `.msl`  
**Encoding:** UTF-8

---

## 1. General Structure

An MSL file consists of two zones in strict order:

```
[metadata block]
[song body]
```

The metadata block comes first, exactly once. The body is everything that follows. Inside the body, any sections and blocks may appear in any order.

Blank lines between blocks are ignored and used for readability.

---

## 2. Metadata Block

The metadata block is opened and closed by three hyphens `---` on their own line. The syntax inside is YAML.

For full details on metadata fields, see [metadata.md](metadata.md).

---

## 3. Song Body

The body may contain:

- **Sections** — marked with square brackets (e.g., `[verse]`, `[chorus]`)
- **Chord + text lines** — chords inline with lyrics
- **Directives** — lines starting with `%`
- **Score blocks** — `\begin{score}` … `\end{score}`
- **Score + lyrics blocks** — `\begin{score+lyrics}` … `\end{score+lyrics}`
- **Tablature blocks** — `%tab-block` … `%end`
- **Comments** — lines starting with `;;`

---

## 4. Encoding

MSL files must be encoded in UTF-8. No BOM (Byte Order Mark) should be present.

---

## 5. Line Endings

Both Unix (`\n`) and Windows (`\r\n`) line endings are supported. Parsers should normalize line endings before processing.
