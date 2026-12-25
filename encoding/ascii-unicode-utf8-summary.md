# ASCII, Unicode and UTF-8 — Video Summary

**Source:** [Original YouTube video](https://youtu.be/rE5NpFDF4Fs?si=PeiZju9BDtdEEkjt)  
**Duration:** Approximately 9:45

## TL;DR

- **ASCII** maps 128 characters to numbers using 7 bits.
- **Unicode** assigns standardized code points to characters across languages.
- **UTF-8** encodes Unicode code points into 1–4 bytes, while preserving ASCII compatibility.
- Text corruption often happens when bytes are decoded using the wrong encoding. This is called **mojibake**.
- Use UTF-8 consistently across files, databases, and network communication.

## 1. The challenge of text (0:00)

Computers store numbers, not letters. Text must therefore be represented numerically and encoded into bytes. If software reads those bytes using the wrong encoding, the displayed text becomes garbled even though the original bytes may still be intact.

## 2. ASCII and its limitations (0:50)

ASCII, standardized in 1963, uses 7 bits to represent 128 values (`0–127`). It includes English letters, digits, punctuation and control characters, but cannot represent most non-English writing systems.

For example, uppercase `A` is decimal `65`, hexadecimal `0x41`, or binary `01000001` when stored in a byte.

## 3. The era of code pages (2:06)

Different regions used the eighth bit to extend the available space to 256 values. This produced incompatible encodings, such as Latin-1 and Windows-1256.

The same byte can represent different characters:

| Byte | Encoding | Character |
|---|---|---|
| `E1` | ISO-8859-1 (Latin-1) | á |
| `E1` | Windows-1256 | ل (lam) |
| `E1` | ISO-8859-6 | ف (fa) |

Bytes do not inherently identify their encoding. Decoding them with the wrong mapping produces mojibake.

## 4. Unicode: one universal character standard (2:50)

Unicode provides a universal character repertoire and assigns characters numerical identifiers called **code points**, conventionally written as `U+` followed by hexadecimal digits.

| Character | Code point |
|---|---|
| A | `U+0041` |
| ع (Arabic ain) | `U+0639` |
| ӯ (Cyrillic u with macron) | `U+04EF` |
| 😀 | `U+1F600` |

Unicode's code space extends from `U+0000` to `U+10FFFF`. Not every possible code point is assigned or represents a valid Unicode scalar value.

Unicode preserves the original ASCII values. A code point alone, however, does not specify how it should be stored as bytes.

## 5. Bridging the gap (3:48)

**Unicode defines what characters are; an encoding defines how their code points are represented as bytes.**

Using four bytes for every code point would be simple, but it would waste space for ASCII-heavy text and break compatibility with existing ASCII byte streams.

## 6. How UTF-8 works (4:27)

UTF-8 was designed by Ken Thompson and Rob Pike in 1992. It is a variable-width encoding that uses fewer bytes for smaller code points.

| Code point range | Bytes | Binary pattern |
|---|---:|---|
| `U+0000–U+007F` | 1 | `0xxxxxxx` |
| `U+0080–U+07FF` | 2 | `110xxxxx 10xxxxxx` |
| `U+0800–U+FFFF` | 3 | `1110xxxx 10xxxxxx 10xxxxxx` |
| `U+10000–U+10FFFF` | 4 | `11110xxx 10xxxxxx 10xxxxxx 10xxxxxx` |

The three-byte range excludes surrogate code points `U+D800–U+DFFF`. The `x` bits carry the code point's value.

- A leading `0` identifies a complete one-byte code point.
- Leading `110`, `1110` and `11110` identify the start of a two-, three- or four-byte sequence.
- Every continuation byte starts with `10`.

### Worked example: Arabic ain (ع)

```text
Code point:     U+0639
Payload bits:   11000 111001
UTF-8 pattern:  110xxxxx 10xxxxxx
Encoded bits:   11011000 10111001
Hexadecimal:    D8 B9
```

### More examples

| Text | UTF-8 bytes (hex) | Byte count |
|---|---|---:|
| `A` | `41` | 1 |
| `ع` | `D8 B9` | 2 |
| `你` | `E4 BD A0` | 3 |
| `你好` | `E4 BD A0 E5 A5 BD` | 6 |
| `😀` | `F0 9F 98 80` | 4 |

### Why UTF-8 is effective

- **Backward compatibility:** Every valid ASCII byte stream is also valid UTF-8, byte for byte.
- **Efficiency:** ASCII text requires only one byte per code point.
- **Universal coverage:** All Unicode scalar values can be encoded.
- **Self-synchronization:** Continuation-byte prefixes make it possible to recover character boundaries locally after corruption. This limits error propagation, although it does not guarantee that exactly one character will be affected.

## 7. Alternative Unicode encodings (7:02)

| Encoding | Size per Unicode scalar value | Main trade-off |
|---|---|---|
| UTF-8 | 1–4 bytes | ASCII-compatible and compact for ASCII-heavy text |
| UTF-16 | 2 or 4 bytes | Uses surrogate pairs for supplementary code points |
| UTF-32 | 4 bytes | Fixed-width code points, but higher storage costs in many cases |

JavaScript strings use UTF-16 code-unit semantics. Consequently, a single supplementary emoji occupies two code units:

```javascript
'😀'.length                     // 2 UTF-16 code units
[...'😀'].length                // 1 Unicode code point
new TextEncoder().encode('😀').length // 4 UTF-8 bytes
```

A user-perceived character (grapheme cluster) can consist of multiple code points, so even counting code points is not always sufficient.

## 8. Common production traps (7:38)

### PHP: byte length vs. character length

```php
strlen('你好');                // 6 bytes in UTF-8
mb_strlen('你好', 'UTF-8');    // 2 code points
```

Byte-based truncation may split a multibyte sequence, resulting in invalid UTF-8. A decoder may display the replacement character `�` (`U+FFFD`). Use multibyte-aware functions such as `mb_substr`, or grapheme-aware functions when dealing with user-perceived characters.

### MySQL: utf8mb3 vs. utf8mb4

MySQL's legacy `utf8` alias refers to `utf8mb3`, which supports at most three bytes per code point and cannot store supplementary characters such as many emoji.

Use **`utf8mb4`** for full Unicode support, including database columns and client connections.

### UTF-8 BOM (Byte Order Mark)

The UTF-8 BOM is the optional three-byte sequence `EF BB BF` at the beginning of a file. UTF-8 does not require it to determine byte order.

- For CSV files intended to be opened directly in Excel, a BOM can help Excel recognize UTF-8.
- Avoid a BOM in PHP source files, where it can cause premature output and `headers already sent` errors.
- Do not emit a BOM in network-transmitted JSON; some parsers reject it.
- Prefer UTF-8 without BOM by default unless a specific consumer requires or benefits from it.

## 9. Practical recommendations (9:10)

- Use UTF-8 for source code, text files and web content.
- Configure databases and client connections for full UTF-8 support (`utf8mb4` in MySQL).
- Declare the encoding where appropriate, e.g. `Content-Type: text/html; charset=utf-8`.
- Distinguish bytes, code units, code points and grapheme clusters when calculating string lengths or truncating text.
- Test with accented letters, non-Latin scripts, combining marks and emoji.

## Key terminology

| Term | Meaning |
|---|---|
| Code point | Numerical identifier in the Unicode code space |
| Code unit | Basic unit of an encoding, e.g. 8 bits in UTF-8 or 16 bits in UTF-16 |
| Grapheme cluster | A sequence of code points approximating a user-perceived character |
| Encoding | Rules for representing text numerically as code units/bytes |
| Mojibake | Garbled text caused by an encoding mismatch |
| Surrogate pair | Two UTF-16 code units representing a supplementary code point |
| BOM | Optional marker at the start of UTF-8 text |

> **Remember:** ASCII is the original small character table, Unicode is the universal character standard, and UTF-8 is a way to encode Unicode into bytes.

---
*Based on the supplied transcript. Obvious transcription errors were corrected and technical nuances clarified; the video itself was not independently reviewed.*
