# Standard Calling Convention

The RC800 family standard for passing parameters and returning values — the
convention the family's compilers implement (sdcc's rc8 port and Millfork's
rc800 backend) and the convention hand-written assembler code should follow
to interoperate with compiled code.

The authoritative machine-level copy of this standard lives in the RTL core
repository: `hc800/rtl/rc800/docs/StandardCallingConvention.md` (the `hc800`
submodule of the hc800-meta tree — referenced by name, since it lives in
another repository and has no relative link from here). The user-facing
statement is [`REFERENCE.md`](REFERENCE.md), Calling Convention; this file is
the short standard statement the reference links to.

## Notation

Each register is a stack. `FT` is the current (topmost) value; `FT'` is the
next value (the one a `POP FT` loads); `FT''` and so on. `R` may be any
16-bit register; `R'` the cell below it.

## Parameter passing

Parameters are assigned **left to right** over a claimed set:

- **8-bit param** — the first unclaimed register of the byte lanes
  **T, B, C, D, E**.
- **16-bit param** — the first unclaimed pair of **FT, BC, DE**; a pair is
  unclaimed only if **both** of its bytes are free — a word claims both
  bytes, so a byte in T blocks the FT pair.
- **HL is never a register parameter** — `jal` writes the return address
  into it.

A hole in the assignment is possible — `f(u8 a, u8 b, u16 c)` takes T, B
and DE, leaving C free — and holes are **not mined**: the first parameter
that cannot be placed starts the stack phase, and every later parameter
goes to the stack even if a slot frees up (spill is a phase boundary).

**Extension is the callee's.** A register byte carries only its 8 bits;
the callee extends per the declared type (sign for signed, zero for
unsigned). The caller guarantees nothing about the neighbouring byte. A
stack cell, by contrast, carries its extension in the high byte.

### Examples

| Signature | Assignment |
|-----------|-----------|
| `f(u8 a, u8 b)` | T, B |
| `f(u16 a, u16 b)` | FT, BC |
| `f(u16 a, u8 b)` | FT, B |
| `f(u8 a, u16 b)` | T, BC |
| `f(u8 a, u16 b, u8 c)` | T, BC, D |
| `f(u8 a, u8 b, u16 c)` | T, B, —, DE (hole at C) |
| `f(u8 a, u8 b, u8 c, s8 d, u8 e)` | T, B, C, D, E |
| `f(u16 a, u16 b, u16 c)` | FT, BC, DE |

When the first parameter is 8-bit (taking T), the FT pair is blocked — T
is its low byte — so the first 16-bit parameter falls back to BC. Put
16-bit parameters first to give them access to FT: prefer `f(u16, u8)`
(FT, B) over `f(u8, u16)` (T, BC).

## Stack parameters

Parameters that cannot be placed in registers ride the HL stack, one
16-bit word each — the value in the low byte, its extension in the high
byte per the declared type. They are pushed in **reverse declaration
order** (the first stack param pushed last), so the first stack parameter
ends up nearest the return address and the callee consumes them in
declaration order. The return address itself arrives in the HL register
(`jal` writes it; it is not a pushed parameter). The stack-parameter
mechanics — the callee's read strategies and cleanup — are in
[`REFERENCE.md`](REFERENCE.md) (Stack Parameters).

## Multi-word values (≥ 32 bits)

The general form is a **word ladder**: a value of `W` words occupies the
register and the `W-1` cells below it — MSW in `R`, the next word at `R'`,
down to the LSW at `R^(W-1)`. The caller builds the ladder by pushing the
words least-significant first and leaving the MSW in the register; the
callee reads word `k` with `pick R,k` and **consumes the ladder by popping
`W-1` cells** — one less word than the value uses, because the register
word is not a cell. Multi-word **return values** use the same ladder, MSW
topmost.

A **wide first parameter (3–8 bytes)** keeps the FT ladder: MSW in `FT`,
the remaining words pushed LSW-first on the FT stack; the callee ingests
the ladder into its frame and pops the `W-1` cells. Other wide parameters
ride the HL stack as plain cells.

## Return value, save rules

The result comes back in **FT** (T for a byte result). **BC and DE are
callee-saved — across ordinary calls and returning kernel `SYS` calls alike;
FT is caller-saved (scratch).** HL is the **link register**, not a fourth
callee-saved pair: `JAL` writes the return address into it, the callee
preserves the link (the standard `push hl` prologue / `pop hl` epilogue) and
returns via `J (HL)` — the caller's pre-`JAL` HL is the caller's business. A
`SYS`/`RETI` pair restores the HL value present at the `sys` instruction
automatically; non-returning exits (the kernel's `SysExit`) are exempt from
preservation-after-return.

## Variadic functions and aggregates

Variadic functions take **all** their arguments on the stack — the
callee's static window — with no register parameters. Aggregates (structs)
are passed by **hidden pointer**: the register value of an aggregate
parameter is its pointer word, whatever the struct weighs (a 1-byte struct
still claims a whole pair), never by value ladder.