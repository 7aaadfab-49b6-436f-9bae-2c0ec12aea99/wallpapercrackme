# wallpapercrackme

A crackme (`wallpaper`) that asks for a password and prints a flag if it's correct.

## Files

- `wallpaper`: the binary.
- `wallpaper_annotated.txt`: annotated disassembly.

## Result

**Status:** Solved

**Password:** `1001223210123010301233322110103321001`
**Flag:** `CMO{1001223210123010301233322110103321001}`

## How it works

Internally, the password is a sequence of digits `0`-`3`. Each digit performs
a swap inside a 64-bit value built from the sixteen hex nibbles. After all 37
digits, that value must match an exact target. There's no stored password
string to find, just this transform. It was solved with a meet-in-the-middle
search: build swap sequences forward from the start and backward from the
target, and match them in the middle.

## Gotcha

Input must end with a plain `\n`, not `\r\n`. Otherwise:

```
printf '1001223210123010301233322110103321001\n' | ./wallpaper
```
