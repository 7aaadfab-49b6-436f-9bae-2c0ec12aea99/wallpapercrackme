# wallpapercrackme

Reverse-engineering notes for `wallpaper`, a small static x86-64 ELF crackme.
The program prompts for a password, runs it through a custom bit-scrambling
check, and on success prints a flag in the form `CMO{...}`.

## Files

- `wallpaper` — the original binary.
- `wallpaper_annotated.txt` — full instruction-by-instruction disassembly
  with inline comments and indentation reflecting the actual control-flow
  nesting (loops, inner sub-loops, and the jump table are indented under
  the block they belong to, rather than laid out flat).

## Program structure (high level)

1. **Prompt + read** — writes `"enter password"` to stdout, reads up to 38
   bytes from stdin into a fixed buffer.
2. **Loop #1 (allow-list scan)** — walks the input backward, byte by byte,
   and checks each byte's value against a fixed 64-bit bitmask. Any byte
   not marked "allowed" fails immediately.
3. **Loop #2 (per-character scrambler)** — the core of the check. Walks
   the input forward, character by character, maintaining a single 64-bit
   "accumulator" that starts at a fixed constant:
   - an inner sub-loop repeatedly rotates the accumulator and peels off a
     nibble until it hits a zero nibble, recording how many rotation
     "steps" that took;
   - the character's value (plus a fixed offset) is checked against a
     second bitmask — failing here also aborts immediately;
   - a 4-way jump table picks one of four fixed constants based on the
     character's position/value;
   - that constant drives a further sequence of rotate operations
     performed directly on a stack slot (not a register) to fold the
     character into the accumulator.
4. **Final check** — after the last character, the accumulator is XORed
   against three fixed 64-bit constants in sequence. The password is only
   correct if the result is *exactly* zero.
5. **Result** — success prints `"good job, validate with CMO{<your input>}"`
   (it echoes back whatever was typed, it does not print a stored secret);
   failure from any of the three checks above prints `"wrong password"`.

## Key takeaway

There is no plaintext password stored anywhere in the binary — correctness
is emergent from the algorithm above evaluating to zero. There's no
instruction that compares the input against a fixed string, so this isn't
solvable by patching a jump or reading a memory address; it requires
either working the transform out algebraically or driving it forward
programmatically.

## Status

Disassembly and annotation complete. Solving the check itself is still
in progress.
