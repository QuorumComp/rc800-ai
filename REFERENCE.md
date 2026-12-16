# RC800 Architecture Reference

## RC800 Architecture Background

The RC800 architecture is an experiment that explores what a hypothetical 8-bit CPU introduced in the mid to late 1980s might look like, if certain dogmas such as FWIW and RISC techniques had been applied.

It is inspired by several existing architectures, such as the Z80, MIPS, and 68000. The ISA has been designed to fit into a four-stage RISC pipeline. Internally, it has eight 8-bit registers. These are named `F` (for `F`lag), `T` (`T`emporary), `B`, `C`, `D`, `E`, `H`, and `L`. They can also be combined to form four 16-bit registers: `FT`, `BC`, `DE`, and `HL`. There is an extensive set of instructions that perform 16-bit operations, such as comparisons, shifts, and addition. There is also a program counter, interrupt enable flag, stack pointers, and a set of configuration registers.

The architecture features on-chip stacks, one per register pair. All registers can be pushed at once, enabling very fast interrupt response.

The first implementation is called RC811.

## Introduction

The RC811 (first implementation of the RC800 architecture) is an 8-bit CPU where every **native** instruction completes in exactly 4 clock cycles. No pipelining, no variable latency — just predictable, deterministic execution.

What makes it unusual:

- **Four independent register stacks** — BC, DE, HL, and FT each have their own 256-word on-chip stack. Push and pop any register in any order; there is no shared stack to corrupt.
- **T/FT hub architecture** — all data flows through T (8-bit) or FT (16-bit). This sounds restrictive but simplifies the instruction set and makes register clobbering obvious.
- **Synthesized instructions** — `motorrc8` fills gaps in the native instruction set (16-bit immediates, post-increment addressing, conditional execution) with safe, side-effect-free expansions.

This document covers everything from writing your first instruction to understanding the full instruction set. Start with [Quick Start](#quick-start) to get coding, then refer to later sections as needed.

## Quick Start

### Register Names
- 8-bit: `F`, `T`, `B`, `C`, `D`, `E`, `H`, `L`
- 16-bit: `FT`, `BC`, `DE`, `HL`

### Register Aliasing

16-bit pairs are views into adjacent 8-bit registers — not separate storage. Writing an 8-bit register silently modifies the containing pair. Z80 and x86 programmers will be familiar with this (for example, x86's `AX`/`AH`/`AL`). See [Register Aliasing](#register-aliasing-1) in the Register File section for the exact clobber-checking rules and a guide to reading the Native Instruction Table.

### The T Hub

All data flows through T (8-bit) or FT (16-bit). There are no register-to-register moves between any other pair — T/FT is the hub:

```
        ld      t,b             ; T <- B  (move to hub)
        ld      c,t             ; C <- T  (move from hub)
        ; effectively: C = B

        ld      ft,bc           ; FT <- BC  (16-bit move to hub)
        ld      de,ft           ; DE <- FT  (16-bit move from hub)
        ; effectively: DE = BC
```

Every arithmetic, logic, and comparison instruction targets T or FT. Think of T/FT as the accumulator: data goes in, gets processed, comes out.

A few common operations break this rule: `ADD R8, i8`, `CMP R8, i8`, and `LD R8, i8` can target any 8-bit register directly. Similarly, `ADD R16, s8` and `ADD R16, i16` work on any 16-bit register. These are the exceptions; most operations require T or FT. See the [Register Transfer](#register-transfer) section for the full constraint and the exact allowed transfer patterns.

### Instruction Categories

**T-centric operations** — most instructions operate on T:

| Category | Example | Effect |
|----------|---------|--------|
| Arithmetic | `ADD T,B` / `SUB T,5` | T = result |
| Bitwise | `AND T,B` / `OR T,$FF` | T = result |
| Comparison | `CMP T,B` | F = flags (T unchanged) |
| Load | `LD T,(BC)` / `LD T,42` | T = value |
| Store | `LD (BC),T` | memory = T |

**16-bit operations** — operate on FT or use FT as a pointer:

| Category | Example | Effect |
|----------|---------|--------|
| Arithmetic | `ADD FT,BC` / `ADD DE,1` | result in left operand |
| Load | `LD FT,BC` / `LD FT,$1234` | FT = value |
| Pointer math | `ADD FT,BC` / `ADD BC,1` | FT/BC = new address |
| Memory via FT | `LD T,(FT)` / `LD (FT),B` … `LD (FT),L` | byte ↔ memory[FT] |

**Synthesized spellings in these tables:** `LD T,(BC)`, `LD (BC),T` and the plain `LD (FT),R8` stores are `motorrc8` synthesized forms — the native step plus a walk back — shown plain here because the examples must not move the pointer. `LD T,(FT)` is one of the two native non-stepping hub loads. When the pointer may advance, the `(R16+)`/`(FT+)` step is one native instruction (see [Addressing Forms](#addressing-forms)).

**Flags:** Only `CMP` and `TST` set the condition codes, which live in `F`. Arithmetic, bitwise, load, store, and move instructions do not update flags *implicitly* — there is no implicit flag setting on this architecture. `F` is nonetheless an ordinary writable byte (the high half of `FT`), so anything that writes it replaces the condition codes with the value written: `LD F,(R16+)`, `LD FT,(R16)`, `EXT`, the flag constants, and the native `FT`-pointer byte step (`LD R8,(FT+)`, `LD (FT+),R8`), which advances `FT` and so writes its high half, `F`. (A plain FT access's `ADD FT,-1` walk also writes `F`, but it writes the pointer's own high byte back, so it restores the flags it passed through.) Do not read "loads do not update flags" as "loads through `F` preserve them".

**Flow control:**

| Instruction | Effect |
|-------------|--------|
| `J label` | Unconditional jump |
| `J/CC label` | Conditional jump (10 conditions) |
| `DJ R8,label` | Decrement and jump if non-zero |
| `JAL label` | Call; return address stored in HL |
| `J (HL)` | Return; jump to address in HL |

### Using Registers as Pointers

Any 16-bit pair can hold an address. The cheapest way to walk one is the byte step: a single native instruction that reads the byte and leaves the pointer on the next one.

```
        ld      bc,$1000        ; BC = pointer to memory
        ld      t,(bc+)         ; T = first byte, BC points to second
        ld      t,(bc+)         ; T = second byte, BC points to third
```

The plain spelling `ld t,(bc)` is still accepted and means "read without moving": `motorrc8` expands it to the stepped load plus a walk back (`ld t,(bc+)` / `add bc,-1`), two instructions where the step is one. Use it where the pointer must stay put, and `(bc+)` wherever the walk continues.

FT is also a pointer — and unlike BC/DE/HL, it can do 16-bit arithmetic directly:

```
        ld      ft,$1000        ; FT = pointer
        add     ft,de           ; FT += offset
        ld      t,(ft)          ; T = base[offset]
```

### Minimal Program

```
        SECTION "main",CODE
main:
        ld      bc,$1234        ; pointer
        ld      t,42            ; value
        lio     (bc),t          ; write to I/O
        j       main            ; loop forever
```

## Assembly

### Source Style

- The assembler is case-insensitive for both mnemonics and directives.
- Mnemonics and register names are commonly written in **lowercase** (e.g., `ld t,(bc+)`).
- Assembler directives are commonly written in **UPPERCASE** (e.g., `SECTION`, `GLOBAL`, `DB`).
- No space after the comma separator, for both instructions and directives (e.g., `ld t,(bc+)`, `SECTION "reset",CODE[0]`).
- Indentation uses **8 spaces** (not tab characters). A single 8-space indent separates the mnemonic from its operands, aligning operands at column 9. Labels and directives follow the same alignment.
- Blank lines delineate logical blocks: place a blank line after the function prologue, before the epilogue, and after `DJ` instructions that terminate a loop. This visually separates setup, main logic, and teardown.

### Literals

- Hexadecimal: `$1234` or `0x1234`
- Decimal: `42`
- Signed: `-87`

### Labels

- Global labels: `Label` (starts at column 0)
- Local labels: `.local` (scoped to enclosing global label)
- PC-relative: `@+67` (address relative to current PC)

### Register List Syntax

- **List syntax** (`/`): `PUSH BC/DE` pushes only BC and DE individually (two `PUSH` instructions). `POP BC/DE` pops them individually (two `POP` instructions; the pairs' rings are independent, so the list order does not affect the result). `PUSH BC/DE/HL` pushes all three (expands to `PUSHA` / `POP FT`). `POP BC/DE/HL` pops them (expands to `PUSH FT` / `POPA`).

### Addressing Forms

- Indirect: `(FT)`, `(BC)`, `(DE)`, `(HL)` — any 16-bit register pair
- Post-increment: `(FT+)`, `(BC+)`, `(DE+)`, `(HL+)` — advances the register by the access width after the access (8-bit → 1, 16-bit → 2)
- Store: `LD (R16), T` or `LD (R16+), T`
- Load: `LD T, (R16)` or `LD T, (R16+)`
- Single native byte accesses are: the post-increment forms over `BC`/`DE`/`HL` moving a hub byte (`LD T,(R16+)`, `LD (R16+),T`, and the `F` pair); the stepped byte forms through `FT` (`LD R8,(FT+)`, `LD (FT+),R8`, since 2026-11-12); the stepped code-load and I/O byte rows (`LCO T,(R16+)` `$0D–$0F`, `LIO (R16+),T` `$31–$33`, `LIO T,(R16+)` `$35–$37`, since 2026-11-13); and the four no-step cells that cannot ride a stepping row — the plain hub-byte loads `LD F,(FT)` (`$28`) and `LD T,(FT)` (`$29`), and the FT exception cells `LCO T,(FT)` (`$0C`) and `LIO T,(FT)` (`$34`), whose loaded byte is `T`, a half of the pointer. Every **plain** byte access that has a stepping counterpart is synthesized as the native step plus a walk back (`LD T,(BC)` = `LD T,(BC+)` / `ADD BC,-1`; `LD B,(FT)` = `LD B,(FT+)` / `ADD FT,-1`; `LIO (HL),T` = `LIO (HL+),T` / `ADD HL,-1`); the `(FT+)` spellings of the two exception cells synthesize as the cell plus `ADD FT,1`. The pre-decrement family was retired and `(-R16)` / `(-FT)` are operand errors. Every 16-bit stepped access is synthesized too. A stepped access through `FT` cannot move a hub byte at all: `T` and `F` are halves of the pointer being stepped, so `LD T,(FT+)`, `LD F,(FT+)`, `LD (FT+),T` and `LD (FT+),F` are operand errors ([stepped access](#post-increment-memory-access), [FT pointer](#8-bit-memory-access-through-ft-with-post-increment))

### I/O and Code Access

- Store: `LIO (R16), T` or `LIO (R16+), T` — general pairs only (`BC`, `DE`, `HL`); there is no I/O store through `FT`
- Load: `LIO T, (R16)` or `LIO T, (R16+)` — any 16-bit pair; `LCO T, (R16)` / `LCO T, (R16+)` work the same way through code space
- The stepped byte spellings are native (one instruction); the plain pair spellings are synthesized as the stepped cell plus a walk back. `LCO` is load-only (no store form)

### Directives

- `SECTION "name",CODE` — define a code section (use `CODE` without an address for user-land code; use `CODE[x]` only for interrupt handlers and BIOS at fixed addresses)
- `EQU` — equate a symbol to a value
- `DB` — define byte(s)
- `DW` — define word(s) (16-bit)
- `DS` — define (reserve) storage
- `MACRO` / `ENDM` — macro definition
- `IMPORT` — reference a symbol defined in another source file
- `GLOBAL` — export a symbol for use by other files

## Architecture Overview

### Pipeline Stages

1. **Decode/Register Read** — Opcode decoded, registers read
2. **Memory** — Memory/I/O access, trailing byte fetch at PC+1
3. **ALU/PC** — Arithmetic, logical operations, PC calculation
4. **Fetch/Register Write** — Write results, fetch next instruction

Memory stage precedes ALU (unusual for RISC) because 8-bit opcodes cannot carry immediates. A trailing byte is fetched at PC+1 in the memory stage and passed to the ALU.

### Opcodes

All opcodes are 8 bits. Instructions that appear to be 2 bytes wide actually fetch the second byte from memory at PC+1 during the memory stage. Any opcode with a second byte has the form `10------`, enabling trivial instruction prefetch.

### Addressing Modes

The 8-bit opcode space limits the number of available addressing modes. An instruction can take at most a single 8-bit immediate value as an optional operand, fetched at PC+1 during the memory stage. There is no native support for 16-bit immediates inline with an instruction.

To work with 16-bit values, the programmer must either:
- Load the value into a register first using separate byte loads, then use the register in the target instruction.
- Use a **synthesized instruction**, which `motorrc8` expands into a sequence of native instructions that produces the intended result.

Synthesized instructions have no side effects beyond their documented result — they do not modify flags, alter registers, or change state in any way other than the intended outcome.

### Memory and I/O

- 16-bit address bus, 8-bit data bus: 64 KiB address space
- Three access-type signals can expand to 384 KiB:
  - **CODE** — asserted for instruction fetch or `LCO` instruction
  - **IO** — asserted for `LIO` instruction
- **SYS** — asserted for interrupt handling or `SYS` instruction
- Endianness is not defined by the CPU; the system designer chooses

### Section Alignment

Sections are not aligned to any particular multiple.

## Register File

### General-Purpose Registers

| Name | Role |
|------|------|
| F | Flag register (holds comparison results), otherwise usable as a normal register. **Writable**: can be loaded directly with `LD F, i8` to set condition codes artificially (e.g., `LD F, FLAGS_EQ` to force "equal"). |
| T | Temporary/accumulator — most operations target T |
| B, C, D, E, H, L | General-purpose |

### F Register Tricks

The F register is fully writable, not just set by the ALU. This enables several patterns:

- **Force condition codes**: `LD F, 0` clears Z (NE/NZ), `LD F, $02` sets Z (EQ/Z).
- **F as carry lane for byte math**: There is no native "add with carry" instruction and no arithmetic instruction that updates the F register as a flag side effect. Only `CMP` and `TST` set F, and they do not produce an arithmetic result. To obtain a carry-out from an addition, use a 16-bit `ADD` on zero-extended 8-bit operands.

  Treat `FT` as a 16-bit temporary where `T` is bits 7:0 and `F` is bits 15:8. To add two unsigned 8-bit numbers in `T` and `C`:

  ```
          ; Inputs: T=a, C=b, B=0
          ; Outputs: T=(a+b) mod 256, F=carry-out (0 or 1)
          ld      f,0             ; FT = $00:a
          add     ft,bc           ; FT = $00:a + $00:b
                                  ; T = low byte of sum, F = carry
  ```

  `ADD FT, BC` is therefore the architecture's "add with carry-out" instruction. The carry is written into `F` as a normal register value, not as a flag side effect, but it can be used exactly like a carry flag. Read it back with `LD T,F` (the standard 8-bit T-hub path, 1 instruction) — do not use `LD BC,FT` (a 16-bit transfer that clobbers `BC`) just to reach `F`.

  This extends to add-with-carry. To add `a_i` (in `T`), `b_i` (in `C`), and an incoming carry, add the carry into the low byte first with a second 16-bit add:

  ```
          ; Inputs: T=a_i, C=b_i, E=carry_in (0 or 1), D=0, B=0
          ; Outputs: T=(a_i+b_i+carry_in) mod 256, F=carry_out
          ld      f,0             ; FT = $00:a_i
          add     ft,de           ; FT = $00:a_i + $00:carry_in
          add     ft,bc           ; FT += $00:b_i
  ```

  Because `F` is overwritten by `CMP` and `TST`, the carry is most useful when consumed immediately or saved to a callee-saved register before any comparison.

  For a complete multi-precision addition loop, see [add_mp](examples/add_mp.md).

- **Computed branch via FLAGS table**: `LD F,T` can inject a precomputed flags byte fetched from a code-space table via `LCO T,(FT)`, then a `J/CC` chain dispatches to a handler. See [computed_branch](examples/computed_branch.md). The robust construction distinguishes four categories using three "primary" composite conditions plus a fallthrough:

  | Slot | Condition | FLAGS value |
  |------|-----------|-------------|
  | 1 | `J/EQ` (Z=1) | `$02` `FLAGS_EQ` |
  | 2 | `J/LTU` (C=1, Z=0) | `$01` `FLAGS_LTU` |
  | 3 | `J/LT` (N⊕V=1, Z=0, C=0) | `$04` `FLAGS_NEGATIVE` (V=0) |
  | 4 | fallthrough | `$00` `FLAGS_NE` |

  Order the chain most-specific-first: a multi-bit FLAGS value satisfies several conditions (e.g. `$03` takes both `J/EQ` and `J/LTU`), so the first matching condition must be the most exclusive. `$08` (`FLAGS_OVERFLOW`) is not a new distinguishable slot — it sets N⊕V=1 just like `$04`, so it collides under `J/LT`. Going beyond four categories requires the composite `J/CC` conditions (`J/LE`, `J/LEU`, `J/GT`, `J/GTU`, `J/GE`, `J/NE`), at the cost of fragile bit budgeting, or a 16-bit jump table in code space.

**Note**: F is primarily a flags register. Although it can be used as a normal register, its contents are overwritten by `CMP` and `TST`, so any value stored in F is only reliably available for the brief window between writes and the next comparison. In practice, F-as-data is most useful inside tight loops where no comparison occurs between the value being produced and consumed.

### 16-Bit Register Pairs

Formed by combining adjacent 8-bit registers:

| Pair | Bits 15:8 | Bits 7:0 | Notes |
|------|-----------|----------|-------|
| FT | F | T | Used for 16-bit arithmetic, shifts, comparisons. **Primary multi-word register**: the FT stack is the standard location for 32-bit and larger values. |
| BC | B | C | Commonly used for I/O port addressing |
| DE | D | E | |
| HL | H | L | Holds return address for `JAL` |

Each pair is a 16-bit view into the same physical storage as its two 8-bit halves.

### Register Aliasing

The 16-bit pairs `FT`, `BC`, `DE`, and `HL` are **not separate storage** from the 8-bit registers `F`, `T`, `B`, `C`, `D`, `E`, `H`, and `L`. Each pair is a 16-bit view of the same physical 16-bit register. The first-named register holds bits 15:8, and the second-named register holds bits 7:0:

```
        16-bit register FT
   ┌─────────┬─────────┐
   │    F    │    T    │
   │  15:8   │   7:0   │
   └─────────┴─────────┘
```

The same layout applies to `BC`, `DE`, and `HL`.

Because the pair and its constituent bytes are the same hardware register, any write to an 8-bit register immediately changes the 16-bit view, and any write to a 16-bit pair immediately changes the two 8-bit registers it overlaps.

#### Clobber Rule

> **Writing any 8-bit register changes the value of its parent 16-bit pair (the other byte keeps its old value, but the pair as a whole is no longer meaningful). Writing any 16-bit pair changes both of its 8-bit halves.**

Use this rule to check every instruction that writes a register. If the parent pair is currently live, the instruction clobbers it.

> **WARNING — `FT`, `T`, and `F` are the same physical register.**
>
> Any instruction that writes `FT` also writes `T` and `F`. Any instruction that writes `T` or `F` changes the corresponding byte of `FT`. There is no "abstract 16-bit value" separate from its two bytes. Operations such as `SWAP FT`, `LD BC,FT`, `ADD FT,BC`, and `LD FT,BC` all modify the physical `T` and `F` registers.

A useful mental model: whenever you see `FT`, read it as `F:T`. `ADD FT,BC` is really `ADD F:T, B:C`. `SWAP FT` really swaps the two bytes `F` and `T` with the stack word. Thinking this way makes it impossible to forget that a 16-bit operation on `FT` destroys whatever was in `T` or `F`.

#### Register Membership Lookup

| 8-bit register | Parent pair |
|---|---|
| `F` | `FT` |
| `T` | `FT` |
| `B` | `BC` |
| `C` | `BC` |
| `D` | `DE` |
| `E` | `DE` |
| `H` | `HL` |
| `L` | `HL` |

Conversely:

| 16-bit pair | High byte | Low byte |
|---|---|---|
| `FT` | `F` | `T` |
| `BC` | `B` | `C` |
| `DE` | `D` | `E` |
| `HL` | `H` | `L` |

#### What this means in practice

```
        ; BC = $1234
        ld      c,0             ; C changes, so BC is now $1200
        ; B is still $12, but the full 16-bit value of BC is now $1200
```

On a machine with independent registers, writing `C` would not affect `BC`. On the RC800 architecture, it does.

#### Examples of aliasing bugs

- `LD T, (BC)` reads from memory into `T`. Because `T` is the low byte of `FT`, the `FT` pair is no longer meaningful as a 16-bit value. `F` itself is not modified, but any live 16-bit value in `FT` is destroyed.
- `ADD B, i8` modifies `B`, which is the high byte of `BC`. The `BC` pair is now partially corrupted.
- `PUSH BC` saves both `B` and `C`, but may also use `FT` internally if `motorrc8` synthesizes the instruction.

**Rule of thumb**: every instruction that writes an 8-bit register clobbers the containing 16-bit pair as a whole. The other byte of the pair keeps its old value, but the 16-bit value is no longer meaningful. Check the [Native Instruction Table](#native-instruction-table) to see which 16-bit pairs are affected by each instruction; the Clobbers column lists the parent pair for every written 8-bit register.

#### Common aliasing traps

- **Any instruction that writes `FT` also writes `T` and `F`.** `SWAP FT`, `LD BC,FT`, `ADD FT,BC`, `ADD FT,DE`, `LS FT,R8`, etc. all modify the physical `T` and `F` registers.
- **Any instruction that writes `T` or `F` clobbers `FT`.** `LD T,R8`, `LD F,i8`, `CMP T,R8`, `CMP R8,i8`, and `DJ T` all write one byte of `FT`, so the old 16-bit value of `FT` is no longer valid.
- **16-bit transfers clobber both bytes of the destination.** `LD BC,FT` writes both `B` and `C`.
- **The `SWAP FT` instruction is not a logical pointer swap.** It exchanges the full 16-bit value `F:T` with the top of the FT stack, so `T` and `F` are overwritten.
- **The `Clobbers` column in the Native Instruction Table means the parent pair is no longer meaningful, not that the other byte is modified.** `LD T,(FT)` writes only `T`; `F` keeps its old value, but the combined value of `FT` — the pointer it just read through — is invalid.

#### How to read the Native Instruction Table

The table has three columns: **Reads**, **Writes**, and **Clobbers**.

- **Reads** uses the notation `r8/r8/... - r16/r16/...`: direct byte operands on the left of `-`, and their parent 16-bit pairs on the right.
- **Writes** lists the registers the instruction actually modifies. A cell may name an 8-bit register (`T`), a 16-bit pair (`FT`, `BC`, `DE`, `HL` — both bytes written), or a pair spelled as its two halves (`F/T`, `B/C`, `D/E`, `H/L`, or a list such as `F/T/B/C`). The slash spelling is not a third kind of write: it names the same whole pair, so `F/T` and `FT` must be counted alike. A stepped row writes its pointer pair as well as its data byte, e.g. `LD C,(FT+)` writes `C` and `FT`. The table has 33 rows that name a pair with the literal token, and 95 that write a whole pair once the 62 halves-only spellings are included (36 of those exactly `F/T`); the [Native Instruction Table's legend](#instructions) carries the same counts.
- **Clobbers** is the parent-pair closure of **Writes**: every pair containing a written byte, plus any pair named in **Writes** itself. A pair clobbered through only one written byte keeps its other byte — only the old 16-bit value is no longer valid.

Separating **Writes** (actual register modifications) from **Clobbers** (parent-pair validity loss) makes it clear that writing `T` does not write `F` — a common misinterpretation when a single column mixes the two.

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `LD T,(FT)` | `F/T - FT` | T | FT |

**Reading this row:**
- `Reads F/T - FT`: the instruction reads `F` and `T` (the pointer), and therefore the parent pair `FT`.
- `Writes T`: the instruction writes only `T`.
- `Clobbers FT`: because `T` is the low byte of `FT`, the 16-bit value of `FT` is no longer valid. The `F` register itself is **not** modified.

A stepped native data-memory load has the same shape with its pointer pair named in `Reads`: the stepped `LD T,(BC+)` reads `B/C - BC`, writes `T`, and advances `BC` by one. The plain data load through a general pair, `LD T,(BC)`, is synthesized (`LD T,(BC+)` / `ADD BC,-1`): net, it writes `T` and clobbers `FT` (because `T` is a half of `FT`), but the walk back restores `BC`, so the pointer is not left clobbered — the stepped row’s register effect minus the step, at the cost of a second instruction. Neither instruction writes `F`, so the condition codes survive.

Another non-obvious example:

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `CMP B,I8` | `B - BC` | F | FT |

**Reading this row:**
- `Reads B - BC`: the instruction reads `B` and its parent pair `BC`.
- `Writes F`: the instruction writes only `F`.
- `Clobbers FT`: because `F` is the high byte of `FT`, the 16-bit value of `FT` is no longer valid. The `T` register itself is **not** modified.

#### Non-obvious clobbers

| Instruction | Writes | Clobbers |
|---|---|---|
| `CMP T,R8` | `F` | `FT` |
| `CMP R8,I8` | `F` | `FT` |
| `TST R16` | `F` | `FT` |
| `LD T,(FT)` | `T` | `FT` |
| `LD F,(FT)` | `F` | `FT` |
| `LD R8,(FT+)` | `R8` and `FT` | parent pair of `R8` and `FT` |
| `LD T,(R16+)` | `T` and the stepped pair | `FT` and that pair |
| `LD F,(R16+)` | `F` and the stepped pair | `FT` and that pair |
| `ADD R8,I8` | `R8` | parent pair of `R8` |
| `LD F,I8` | `F` | `FT` |

This is the most common source of bugs on the RC800 architecture. When mixing 8-bit and 16-bit operations, trace the containing pair of every 8-bit register to verify no live 16-bit value is silently clobbered.

**F as data is destroyed by `CMP` and `TST`.** Although F can hold user data between writes (see [F Register Tricks](#f-register-tricks)), any `CMP` or `TST` instruction overwrites F with comparison flags. Do not use F as a temporary hold across a comparison — save the value in H or L (callee-saved, already pushed/popped at function boundaries) instead:

```
        ld      t,(bc+)         ; T = byte to save
        ld      h,t             ; H = byte (safe across comparisons)
        ld      t,(de+)         ; T = another byte
        cmp     t,h             ; F = Flags[T - H] — H survives, F overwritten
```

#### Flags survival across T/F writes

Because the `Clobbers` column reports parent-pair validity loss — not byte modification (see the [Clobbers column note](#how-to-read-the-native-instruction-table) above) — the flag byte `F` is preserved by any instruction whose **Writes** column lists only `T`, and `T` is preserved by any instruction whose **Writes** column lists only `F`.

Practical consequence: after `CMP T,I8`, `CMP R8,I8`, or `TST R16` sets flags in `F`, a following instruction that writes only `T` — such as `ADD T,I8`, `SUB T,I8`, `LD T,R8`, or `LD T,(FT)` — leaves those flags intact. (The synthesized plain load `LD T,(BC)` also leaves them intact: it is the stepped load plus `ADD BC,-1`, and neither the pointer step nor the walk back writes `F`.) An immediately subsequent conditional instruction (`INST/CC`, `J/CC`) therefore reads the original comparison flags, not a stale or destroyed copy.

```
        cmp     t,1             ; F <- Flags[T - 1]
        add     t,2             ; T += 2 ; writes T only, F preserved
        j/ne    @+2             ; skips the add iff original T == 1 (reads F)
        add     t,4             ; executes only on the EQ path
```

Without the `T`-write-only property of `ADD T,I8`, computing a value from `T` between a `CMP` and the conditional that consumes its flags would require a separate register to hold the comparison result. The [`nibble_to_hex`](examples/nibble_to_hex.md) example relies on this idiom to convert a 4-bit value to ASCII in a single pass.

**Caveat:** the inverse does not hold — an instruction that writes `F` (e.g., another `CMP`, `TST`, or `LD F,I8`) destroys the flags even if `T` survives. Re-derive flag liveness from the table whenever a new instruction is inserted between the `CMP` and the conditional consumer.

#### How to check synthesized instructions

The [Native Instruction Table](#native-instruction-table) only lists native instructions. A synthesized instruction’s columns are the **net** effect of its expansion — what the whole sequence leaves changed, not every register it passes through:

1. Find the expansion in the [Synthesized Instructions](#synthesized-instructions) section.
2. Look up each native instruction in the [Native Instruction Table](#native-instruction-table).
3. Apply the Clobber Rule to the registers the sequence **leaves changed**: if an 8-bit register is left written, the whole pair is clobbered. A pointer that the expansion steps and then walks back is restored, so it is not clobbered; a pointer it leaves advanced is.

**Example:** `LD FT, (BC)` is synthesized by `motorrc8` as three native instructions:

```
        ld      t,(bc+)         ; T = low byte, BC advances
        ld      f,(bc+)         ; F = high byte, BC advances
        add     bc,-2           ; BC back to the base address
```

`T` and `F` take the two data bytes and `BC` is stepped twice and walked back, so it ends holding its original address. The word is in `FT`, which is fully overwritten. The pair `BC` is only borrowed as the address and is valid again at the end; by the table's own row, `LD FT,(BC)` writes `F/T` and clobbers `FT`, not `BC`. This is the same three-instruction shape the 16-bit table gives for `LD FT,(R16)`.

### 32-Bit Value Convention (`ft:ft'`)

The FT stack is the standard mechanism for multi-word values. A 32-bit value is stored as:
- **FT** (register) = high word (most significant)
- **FT'** (top of FT stack, accessed via `SWAP FT`) = low word

The high word is always in the register, the low word is one `SWAP` away. This matches the [calling convention](StandardCallingConvention.md) for multi-word parameters and return values ("MSW in R, next word in R'").

### Register Stacks

Each 16-bit register pair has its own 256-word (16-bit word) on-chip stack. The register acts as a window into the top of its stack — it is **not** separate storage from the stack. Firmware convention defines `RC8_STACK_SIZE` as `256`.

- **PUSH r** — duplicates top value, decrements stack pointer
- **POP r** — increments stack pointer, loads new top into register
- **SWAP r** — exchanges register with next stack entry
- **PICK r,i8** — replaces register with the entry at the immediate index. Index 0 = the register itself (current top), index 1 = the last pushed value, index 2 = the one before that, and so on. Only the named pair is written — `T` and every other register survive.
- **STOW r,i8** — writes the register into the entry at the immediate index. The register and SP are unchanged, and only the named pair is read. All four pairs work, `STOW FT,i` included. See [Register-Stack Local Variables](#register-stack-local-variables) for using `PICK`/`STOW` as a local-variable frame.

#### Power-up state

The register stack RAM is **not initialised**. After power-up or reset, the contents of all stack entries — and therefore the values read by `POP`, `PICK` and `SWAP` below the current top — are undefined. The ISA gives no startup guarantee for the register stacks: software must write every value it later reads (`LD r16,...`, `PUSH`, ...). Do not rely on zeros or on any other power-up pattern. The emulator currently zeroes its stack; that is an emulator detail, not part of the architecture.

#### Stack Pointer Direction and Depth

The stack grows **downward**: SP starts at `$FF` (empty) and each `PUSH` decrements it toward `$00`. So `$FF` means 0 entries, `$FE` means 1 entry, and `$00` means 255 entries. The raw SP value is inverted relative to depth; number of entries = `$FF - SP`, computable in one instruction via `NOT T` after `LCR T,(C)`. The `RC8_SP_*` configuration registers (see [Configuration Registers](#configuration-registers)) expose these SP values for read and write via `LCR`.

#### Overflow and Underflow

The two ends of a register stack behave **asymmetrically**: overflow is a
fault, underflow is silent.

- **Overflow (push side).** `PUSH`/`PUSHA` with the pair's SP at `$00`
  (255 entries — the stack is full) raises the stack-overflow fault
  (`$0020`, NMI mode, cancel-and-restart): the push is discarded, SP and
  the register are unchanged. See [Interrupt Handling](#interrupt-handling).
- **Underflow (pop side) never faults.** No instruction checks the empty
  end of the stack:
  - `POP`/`POPA` with SP at `$FF` (empty): the pointer increments and
    **wraps to `$00`**, and the register loads entry `$00` — the deepest
    cell, undefined after power-up.
  - `SWAP` at SP `$FF` exchanges the register with entry `$00`. At SP
    `$00`, `PUSH` faults but `SWAP` does not — it exchanges entries `$00`
    and `$01`.
  - `PICK`/`STOW` compute `SP + #i8` modulo 256: an index that runs off
    either end wraps silently around the ring of cells.
  - An `LCR` SP write takes any value; no bound is checked.

The trap this creates: one stray extra `POP` leaves SP at `$00`, where the
stack *looks* empty (depth `$FF − SP` = 0) but the next `PUSH` faults as
an overflow — reported at the push, far from the pop that caused it. A
stack-overflow fault on a pair whose depth should be nowhere near full is
almost always a pop-accounting bug, not a depth problem. Inside the NMI
service, where the overflow fault is suppressed, even the push side wraps
silently (`$00` → `$FF`), so handlers must keep their stacks balanced by
construction.

#### Writing the SP Clobbers the Register

Because the register is a live view into `Stack[SP]`, writing the SP via `LCR (C),T` changes the register content to reflect `Stack[new_SP]` — the register does not retain its previous value. Treat any SP write as clobbering the register pair. Load a known value into the register after the SP write if its content is needed.

#### Interrupt Safety of SP Manipulation

Advancing the SP (discarding entries) is safe with interrupts enabled — an interrupt handler's balanced `PUSH`/`POP` temporarily uses the freed region but restores SP on return, leaving reachable entries below the new SP intact. **Rewinding** the SP (decreasing it to restore previously discarded entries) is **not** safe with interrupts enabled: an interrupt handler's `PUSH` overwrites the freed entries, and even a balanced `PUSH`/`POP` leaves the handler's value in memory at the freed address, so the rewind exposes garbage. Disable interrupts (`DI`/`EI`) around any discard-and-rewind window, or use a register stack that no interrupt handler touches.

See [`examples/lcr_stack_pointer.md`](examples/lcr_stack_pointer.md) for worked examples of LCR-based SP manipulation (discard, rewind, empty, depth query).

**Unique architecture feature:** Because each register pair has its own independent stack, there is no shared memory stack. This means you do not need to push and pop register pairs in a specific order — `PUSH BC; PUSH DE; POP BC; POP DE` is perfectly valid, unlike architectures with a single shared stack where LIFO order is mandatory.

#### Register-Stack Architecture

The fundamental model: **the register IS the stack top**. Each register (FT, BC, DE, HL) is a window into `Stack[SP]` — the register value and the top stack entry are the same physical storage. This differs from traditional architectures where the register and stack are separate entities.

**Traditional architecture model:**
```
AX register ──> $1234
Stack top   ──> $5678  (separate storage)

PUSH AX:  copies $1234 to stack; AX still holds $1234
POP AX:   loads stack top into AX; stack top unchanged
```

**RC800 register-stack model:**
```
FT register ──┐
              ├──> Stack[SP] = $1234  (same physical storage)
Stack[SP]  ───┘

Before PUSH FT:
  FT = $1234, Stack[SP] = $1234

After PUSH FT:
  FT = $1234, Stack[SP] = $1234, Stack[SP+1] = $1234
  (SP decremented; both register and stack top still hold $1234)

After POP FT:
  FT = Stack[SP+1], SP incremented
  (loads next stack entry into register)
```

**Key implications:**

- **Writing the register writes the stack top.** `LD FT, $5678` sets both FT and `Stack[SP]` to `$5678`. The register is not a separate copy.

- **PUSH duplicates the current value.** After `PUSH FT`, both `Stack[SP]` (the register) and `Stack[SP+1]` hold the same value. The register still holds the original value because it IS `Stack[SP]`.

- **POP loads the next entry.** `POP FT` increments SP and loads `Stack[SP]` into FT. The register now holds whatever was at the next stack position.

- **The register is not "above" the stack.** It is the top entry. There is no separate register value that gets pushed onto the stack; the register value and stack top are identical.

This model applies to all four register stacks (FT, BC, DE, HL). Each register is a window into its own stack's top entry.

**Common Mistakes:**

- **`PUSH FT` followed by `SWAP FT` is a no-op.** After `PUSH FT`, both FT and `Stack[SP+1]` contain the same value. Swapping them exchanges identical values, leaving the stack unchanged. This pattern cannot be used to copy or duplicate elements.

- **`PUSH FT` duplicates, it does not "push the register."** The instruction creates a copy of the current TOS on the stack below. It does not move FT to a new stack position while leaving the old position empty. After push, FT and `Stack[SP+1]` are identical.

- **`PICK`/`STOW` take an immediate index and touch nothing else.** `PICK BC,2` reads `Stack[BC][2]`; `STOW DE,1` writes `Stack[DE][1]`. Index 0 is the register itself, so `PICK r,0` and `STOW r,0` are no-ops. Neither instruction reads `T`, moves SP, or writes flags — there is no register-operand form.

#### Using the FT Stack for RPN Calculations

The RC800 has a limited register set (only BC, DE, HL as general-purpose pairs). When complex calculations require more temporary storage than registers provide, the FT stack serves as an unlimited data stack for RPN (Reverse Polish Notation) calculations. Using the register-stack model described above, FT serves as TOS (top-of-stack), with stack entries below at `Stack[SP+1]`, `Stack[SP+2]`, etc.

```
        FT register          = TOS      (index 0)
        Stack[SP + 1]        = 2nd      (index 1, last pushed value)
        Stack[SP + 2]        = 3rd      (index 2)
        Stack[SP + 3]        = 4th      (index 3)
        ...
```

This model maps naturally to RPN calculators and stack-based languages. Common stack operations:

| Operation | Stack effect | RC800 instruction | Meaning |
|---|---|---|---|
| dup | `( a -- a a )` | `PUSH FT` | Duplicate TOS |
| drop | `( a -- )` | `POP FT` | Drop TOS, load next |
| swap | `( a b -- b a )` | `SWAP FT` | Exchange TOS with 2nd |
| over | `( a b -- a b a )` | `PUSH FT` / `SWAP FT` | Copy 2nd to TOS |

**Pushing a value** follows a two-step pattern. The first value is loaded directly into FT (FT becomes TOS). Each subsequent value requires `PUSH FT` first to save the current TOS, then `LD FT,value` to load the new TOS:

```
        ld      ft,3         ; FT=3, stack: [3]        (first value, just load)
        push    ft           ; save 3 below FT
        ld      ft,4         ; FT=4, stack: [3, 4]     (second value)
        push    ft           ; save 4 below FT
        ld      ft,5         ; FT=5, stack: [3, 4, 5]  (third value)
```

**Binary operations** `( a b -- result )` consume two stack entries and produce one. The stack depth decreases by 1. The pattern is: save TOS to a scratch register, pop to get the second operand, and operate. The result lands in FT which is already TOS — **no `PUSH FT` needed**:

```
        ; Stack: [a, b]  (FT = b, Stack[SP+1] = a)
        ld      bc,ft        ; BC = b (save TOS)
        pop     ft           ; FT = a (2nd becomes TOS)
        add     ft,bc        ; FT = a + b (result is TOS)
        ; Stack: [a+b]      (depth decreased by 1)
```

**Unary operations** `( a -- result )` replace TOS in place. The stack depth is unchanged. Just modify FT directly:

```
        neg     ft           ; FT = -a (TOS replaced, depth unchanged)
```

**Stack depth changes** for common operations:

| Operation | Depth change | Example |
|---|---|---|
| Binary op (add, sub, mul, ...) | -1 | `( a b -- a+b )` |
| Unary op (neg, abs, invert) | 0 | `( a -- -a )` |
| `PUSH FT` (dup) | +1 | `( a -- a a )` |
| `POP FT` (drop) | -1 | `( a -- )` |
| `SWAP FT` | 0 | `( a b -- b a )` |

This RPN approach is useful whenever register pressure is high — for example, in expression evaluators, interpreters, or complex mathematical calculations. The FT stack provides 256 entries of temporary storage without consuming any registers.

See [`rpn_stack_machine.md`](examples/rpn_stack_machine.md) for a complete RPN calculator implementation.


### Register Stack Patterns

**`SWAP FT` as 32-bit accessor**: `SWAP FT` exchanges FT with the top of the FT stack. Since the high word lives in FT and the low word on the stack, `SWAP FT` is the way to access the low word of a 32-bit value:

```
        ld ft,$1234        ; low word
        push ft            ; stack[1] = low word
        ld ft,$5678        ; FT = high word
        ; FT:FT' = $56781234 — high word in FT, low word one SWAP away
        swap ft            ; FT = $1234 (low word), $5678 on stack
        ; ... work with low word ...
        swap ft            ; FT = $5678 (high word), $1234 on stack
```

**`PICK`/`STOW` immediate index**: `PICK r,i8` and `STOW r,i8` take their stack index as an immediate operand byte. Index 0 = the register itself (current top), index 1 = the last pushed value, index 2 = the one before that. All four pairs accept both instructions, and the access writes nothing beyond the named pair.

**Byte-by-byte operations using `EXG F,T`**: When performing 16-bit operations byte-by-byte on FT, use `EXG F,T` to swap between bytes without needing to save/restore through other registers:

```
        ; Example: 16-bit AND with value in BC
        and     t,c          ; operate on low byte (T & C)
        exg     f,t          ; F = low result, T = old F (high byte)
        and     t,b          ; operate on high byte (T & B)
        exg     f,t          ; F = high result, T = low result
        ; FT now contains the 16-bit result
```

This pattern works because `EXG F,T` swaps the F and T registers, allowing you to operate on one byte, swap to expose the other byte in T, operate on it, then swap back to restore the first byte to T.

All registers can be pushed/popped simultaneously (`PUSHA`/`POPA`), enabling fast interrupt response.

#### Register-Stack Local Variables

`PICK` and `STOW` make a register stack a frame of locals that can be read and updated in place without moving SP. Use BC or DE for the frame (HL carries the return address). The register is the scratch slot at depth 0, the locals are at depths 1..N, and the caller's saved pair is at depth N+1.

```
        ; two 16-bit locals on the DE stack
        push    de              ; save caller DE
        ld      de,0            ; clear the duplicate: depth 0 = scratch
        push    de              ; allocate a zero local
        push    de              ; allocate a zero local
        ; depth 0 = scratch, 1 = local 1, 2 = local 2, 3 = caller DE

        pick    de,2
        add     de,4
        stow    de,2           ; local 2 = local 2 + 4

        ; local 1 = (local 1 << 1) + BC, using FT
        pick    de,1
        exg     ft,de           ; FT = local, DE = FT before the exchange
        ls      ft,1
        add     ft,bc
        exg     ft,de           ; FT restored, DE = result
        stow    de,1
```

`PICK` and `STOW` are one instruction per fixed-slot access and clobber nothing outside the frame pair. The double `EXG` above only exists because the shift and add are FT-centric operations; it restores FT and leaves the result in DE. The other pair holds the pre-exchange FT, so leave it untouched until the second exchange; a `PUSH`/`POP FT` there also changes the FT stack pointer.

The epilogue discards the scratch slot and the locals with `POP`; each pop loads the next entry, so the last one restores the saved pair. For N locals that is N+1 pops (the scratch slot and the N locals, then the saved pair). For a large frame, use `LCR` and park the return value first.

A complete function, exercised by the firmware's `mathtest` program:

```
; --
; -- local_rmw
; --   Demonstrates register-stack locals: store the first argument in a
; --   local, update a second local in place, then run an FT-only operation
; --   on it and write it back.
; --
; -- Inputs:
; --   FT: x
; --   BC: y
; --
; -- Outputs:
; --   FT: ((x + 4) << 1) + y
; --
        SECTION "local_rmw",CODE
local_rmw:
        push    de
        ld      de,0
        push    de
        push    de
        ; depth 0 = scratch, 1 = local 1, 2 = local 2, 3 = caller DE

        ld      de,ft
        stow    de,2           ; local 2 = x

        pick    de,2           ; DE = local 2
        add     de,4
        stow    de,1           ; local 1 = x + 4

        pick    de,1           ; DE = local 1
        exg     ft,de           ; FT = local 1, DE = x
        ls      ft,1
        add     ft,bc
        exg     ft,de           ; FT = x, DE = result
        stow    de,1           ; local 1 = (x + 4) << 1 + y

        pick    de,1           ; DE = local 1
        ld      ft,de           ; return value

        pop     de              ; discard scratch
        pop     de              ; discard local 1, DE = local 2
        pop     de              ; discard local 2, DE = caller DE
        j       (hl)
```

`local_rmw` preserves BC and DE, uses FT as the caller-saved return register, and leaves HL untouched. Two test vectors exercise it, including the 16-bit wrap of `x + 4`:

| x | y | Expected FT | Result |
|---|---|---|---|
| `$FFFF` | `$0000` | `$0006` | `$0006` |
| `$2222` | `$1111` | `$555D` | `$555D` |

### Configuration Registers

Accessed via `LCR` instruction using C register as index:

| Index | Constant | Content |
|-------|----------|---------|
| $00 | `RC8_SP_FT` | FT stack pointer |
| $01 | `RC8_SP_BC` | BC stack pointer |
| $02 | `RC8_SP_DE` | DE stack pointer |
| $03 | `RC8_SP_HL` | HL stack pointer |
| $04 | `RC8_SP_LOW` | Stack lower bound |
| $05 | `RC8_SP_HIGH` | Stack upper bound |

### Special Registers

| Name | Description |
|------|-------------|
| PC | 16-bit program counter, starts at $0000 on reset |
| IEF | Interrupt enable flag, controlled by `EI`/`DI` |

## Condition Codes

**Only `CMP` and `TST` set the F register.** Arithmetic, bitwise, load, store, and move instructions do not update flags; there is no implicit flag setting on this architecture. F is tested only by `J/CC` (and the conditional forms that expand to it); `DJ` branches on its decremented register operand, not on flags. The F register is fully writable, so condition codes can also be set directly by writing to F:

| Bit | Value | Name |
|-----|-------|------|
| 0 | $01 | Carry (C) |
| 1 | $02 | Zero (Z) |
| 2 | $04 | Negative (N) |
| 3 | $08 | Overflow (V) |

### Flag Constants

Firmware convention defines these named constants (from `rc800.i`):

| Constant | Value | Meaning |
|----------|-------|---------|
| `FLAGS_CARRY` | $01 | Carry flag |
| `FLAGS_ZERO` | $02 | Zero flag |
| `FLAGS_NEGATIVE` | $04 | Negative flag |
| `FLAGS_OVERFLOW` | $08 | Overflow flag |
| `FLAGS_Z` | $02 | Alias for FLAGS_ZERO |
| `FLAGS_NZ` | $00 | Not zero (clears all flags) |
| `FLAGS_NE` | $00 | Alias for FLAGS_NZ (not equal) |
| `FLAGS_EQ` | $02 | Alias for FLAGS_Z (equal) |
| `FLAGS_LTU` | $01 | Alias for FLAGS_CARRY (unsigned less than) |

Common values: `LD F, 0` clears Z (NE/NZ), `LD F, $02` sets Z (EQ/Z), `LD F, $04` sets N (LT/N).

| Code | Meaning | Alt |
|------|---------|-----|
| LE | Signed less than or equal | Z or (N xor V) |
| GT | Signed greater than | not (Z or (N xor V)) |
| LT | Signed less than | N xor V |
| GE | Signed greater than or equal | not (N xor V) |
| LEU | Unsigned less than or equal | Z or C |
| GTU | Unsigned greater than | not (Z or C) |
| LTU (or CS) | Unsigned less than | C (carry set) |
| GEU (or CC) | Unsigned greater than or equal | not C (carry clear) |
| EQ | Equal | Z (zero) |
| NE | Not equal | NZ (not zero) |

## Interrupts

### Interrupt Modes (ascending priority)

1. **User** — normal execution
2. **System** — entered via `SYS` instruction
3. **Int** — external interrupt (maskable via `DI`/`EI`)
4. **NMI** — non-maskable interrupt

Higher modes can interrupt lower modes. A mode cannot interrupt itself. `RETI` returns to the previously active mode.

The illegal-instruction and stack-overflow faults enter NMI mode and **never nest**: while the NMI service runs — including a fault handler — both faults are suppressed. An illegal opcode executed inside the NMI service is not reported and its effect is **undefined**; a push against a full stack there is not reported either and wraps the pointer silently (`$00` → `$FF`). The NMI service itself must be fault-free. Stack **underflow is never reported anywhere**: pops, swaps, picks and stows have no bounds check at any privilege level (see [Overflow and Underflow](#overflow-and-underflow)).

### Interrupt Handling

When an interrupt fires:
1. HL is pushed onto its stack
2. Return PC is stored in HL
3. PC is set to the entry address (code at this address may then jump to the handler)

For the fault vectors (`$0018`, `$0020`) the saved address is the **cancelled instruction's own address**: `RETI` re-executes it (cancel-and-restart). The overflowing push is discarded, not executed, so a stack-overflow handler must free stack cells before returning or the retry faults again.

### Entry Addresses

These are not jump vectors — the CPU sets PC directly to the address, and the code placed there decides what to do (typically jumping to the actual handler).

| Address | Constant | Purpose |
|---------|----------|---------|
| $0000 | `RC8_VECTOR_RESET` | Reset (power-up) |
| $0008 | `RC8_VECTOR_NMI` | Non-maskable external interrupt |
| $0010 | `RC8_VECTOR_ILLEGAL_IRQ` | Illegal interrupt (`SYS` used in SYS handler) |
| $0018 | `RC8_VECTOR_ILLEGAL_OP` | Illegal instruction |
| $0020 | `RC8_VECTOR_STACK_OVFL` | Stack overflow |
| $0028 | `RC8_VECTOR_EXT_INT` | External interrupt |
| $0038–$003F | | Reserved |
| $0040–$07FF | SYS entry points (vector byte × 8) |

## Calling Convention

### Parameter Passing

Parameters are assigned **left to right** over a claimed set. An 8-bit param takes the first unclaimed register of the byte lanes **T, B, C, D, E**; a 16-bit param takes the first unclaimed pair of **FT, BC, DE** — a pair is unclaimed only if **both** of its bytes are free (a word claims both bytes, so a byte in T blocks the FT pair). `HL` is never used for a register param because `JAL` overwrites it with the return address.

- **D1 — extension is the callee's.** A register byte carries only its 8 bits; the callee extends per the declared type (sign for signed, zero for unsigned) and the caller guarantees nothing about the neighbouring byte. Stack cells are the exception: they carry the extension in the high byte.
- **D2 — spill is a phase boundary.** The first param that cannot be placed starts the stack phase; every later param goes to the stack even if a slot frees up.

- **8-bit param** — the first unclaimed lane of T, B, C, D, E; with no lane left, one 16-bit word on the HL stack (value in the low byte, extension in the high byte per the declared type)
- **16-bit param** — the first fully-free pair of FT, BC, DE, or one 16-bit word on the HL stack
- **Multi-word (≥32-bit)** — a wide FIRST param (3–8 bytes) rides the FT stack as a word ladder: MSW in `FT`, the next word at `FT'`, LSW deepest at `FT^(W-1)` for a `W`-word value. The caller pushes the words LSW-first and leaves the MSW in the register; the callee consumes the ladder by popping `W-1` cells (one less word than the value uses). Other wide params spill onto the HL stack; see [32-Bit Value Convention](#32-bit-value-convention-ftft) and [StandardCallingConvention.md](StandardCallingConvention.md).
- **Variadic functions** take all their arguments on the stack — the callee's static window — with no register params. **Aggregates** pass by hidden pointer: the register value is the pointer word, whatever the struct weighs, never a value ladder.

**Examples** (the family standard's table):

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

A hole is possible and is **not mined**: in `f(u8 a, u8 b, u16 c)` the word takes DE and C stays free — no later byte param is back-filled into it (D2). Put 16-bit params first to give them access to FT: prefer `f(u16, u8)` → FT, B over `f(u8, u16)` → T, BC.

**Return value** comes back in **FT** (T for a byte result; multi-word returns ride the same FT word ladder, MSW in the register). **BC and DE are callee-saved — across ordinary calls and returning kernel `SYS` calls alike; FT is caller-saved (scratch).** HL is the **link register**, not a fourth callee-saved pair: `JAL` writes the return address into it, the callee preserves the link (the standard `push hl` prologue / `pop hl` epilogue) and returns via `J (HL)`; the caller's pre-`JAL` HL is the caller's business. A `SYS`/`RETI` pair restores the HL value present at the `sys` instruction automatically; non-returning exits (the kernel's `SysExit`) are exempt from preservation-after-return.

### Stack Parameters

Parameters that do not fit in registers are passed on the HL stack. Each parameter occupies one 16-bit word regardless of size. For 8-bit parameters, the value is in the low byte; the high byte is sign-extended for signed types (`s8`) and zero-extended for unsigned types (`u8`).

**Caller responsibilities:**

1. Push the stack parameters onto the HL stack in **reverse declaration order** (first stack param pushed last), so the first param ends up nearest the return address.
2. Load the register parameters into their assigned lanes and pairs (8-bit: their T/B/C/D/E lane — only its 8 bits; the caller guarantees nothing about the pair-mate, D1. 16-bit: their FT/BC/DE pair).
3. `JAL` — it writes the return address into the **HL register** (not the stack), so **no sacrificial slot is needed**; the callee's `push hl` materialises the return-address cell on the HL stack.

```
        ; call f(u8 a, u16 b, u16 c, s8 d, u8 e)
        ; registers: T=a, BC=b, DE=c  |  stack: d(s8), e(u8)
        ld      t,arg_e
        ld      f,0            ; zero-extend (u8)
        ld      hl,ft
        push    hl             ; e on HL stack (last param pushed first)
        ld      t,arg_d
        ext                    ; sign-extend (s8)
        ld      hl,ft
        push    hl             ; d on HL stack (first stack param pushed last)
        ld      ft,arg_c       ; c via FT (the only pair-transfer route)
        ld      de,ft          ; DE = c (argreg 4: the pair's first register)
        ld      bc,arg_b       ; BC = b (argreg 2: the pair's first register)
        ld      t,arg_a        ; T = a (the byte lane — only its 8 bits, D1) — LAST: c's transfer used FT
        jal     f              ; JAL writes the return address into HL (register) — no sacrificial slot
```

**Stack layout at `JAL` time (the caller's SP = S):**

```
  Stack[S]    = free — the callee's `push hl` materialises the RA cell here
  Stack[S+1]  = d (first stack param, pushed last)
  Stack[S+2]  = e (last stack param, pushed first)
  HL register = the return address (JAL writes the register only — a plain
                register write does not update a stack cell)
```

The first stack parameter sits one cell above the caller's SP — the RA cell the callee's `push hl` materialises lands just below it — and later parameters sit at ever-higher indices, so a callee consumes them in declaration order.

The compilers' emitted convention differs in *who pops*: the emitted callee ingests the params into its frame and leaves them in place, and the emitted caller pops them after the return. The hand-written patterns here and in `examples/stack_params.md` clean up callee-side — at any call boundary, caller and callee must agree on one discipline.

**Callee responsibilities:**

There are two strategies for accessing stack parameters. The callee should employ whichever fits best, or combine them.

**Strategy 1 — `PICK` (params stay on stack):**

`PUSH HL` duplicates the return address on the HL stack, shifting params to higher indices. `PICK HL,nn` reads a parameter at a fixed index without disturbing the return address. Parameters remain on the stack and can be re-read at any time — useful when a param is accessed multiple times or conditionally.

```
        push    hl             ; dup ret; params shift to index 2+
        pick    hl,2          ; HL=arg1 (first stack param)
        ld      t,l            ; T=arg1 low byte
        pick    hl,3          ; HL=arg2
        ld      t,l
        ; ... params remain on stack for later access ...
```

The index is an immediate, so `PICK` clobbers nothing but its target pair: FT and the FT stack top survive the read, and a live `FT:FT'` pair needs no parking around it.

**Strategy 2 — swap-pop (params consumed as accessed):**

No `PUSH HL` needed. `SWAP HL` exchanges HL with `Stack[SP+1]`, placing the parameter in HL and the return address into `Stack[SP+1]`. The parameter in HL can be used directly as an operand (`ADD T,L`, `ADD FT,HL`, `LD (BC),L`, etc.) — no register save needed when the value is consumed immediately. `POP HL` advances SP and reloads HL from `Stack[SP]` (which now holds the return address). Params are discarded as they are consumed — the stack is cleaned up incrementally.

```
        swap    hl             ; HL=arg1 (closest to ret)
        add     ft,hl          ; use HL directly as operand
        pop     hl             ; HL=ret restored, arg1 discarded

        swap    hl             ; HL=arg2
        add     t,l            ; use L directly
        pop     hl             ; HL=ret restored, arg2 discarded
        ; ... stack is clean, no further cleanup needed ...
```

When a parameter must be reused across multiple operations, save it to a callee-saved register byte between swap and pop:

```
        swap    hl             ; HL=arg
        ld      t,l            ; T=arg low byte
        ld      d,t            ; D=arg (saved for later use)
        pop     hl             ; HL=ret restored
```

**Combining strategies:** a function might `PICK` a frequently-accessed parameter (like a loop bound or pointer) and swap-pop the rest. The `PUSH HL` is only needed if `PICK` is used.

**Stack cleanup:**

After accessing parameters, any remaining entries on the HL stack must be discarded. If there are just a few entries, individual `POP HL` instructions are fine. For many entries, use `LCR` to advance the HL stack pointer in bulk:

```
        ; Discard N+1 entries (the RA cell + N stack params)
        ld      c,RC8_SP_HL
        lcr     t,(c)          ; T = SP_HL
        add     t,N+1          ; advance past remaining entries
        lcr     (c),t          ; SP_HL = new value
        ; HL = Stack[new_SP] = return address (if aligned correctly)
```

**Epilogue — saving the return value:**

The callee computes its result in FT. The epilogue saves the result on the FT stack, puts the return address into FT for HL restoration, cleans up the HL stack, then recovers the result:

```
        ; FT = result, HL = ret
        push    ft             ; dup result on FT stack
        ld      ft,hl          ; FT=ret (overwrites dup; original result preserved below)
        pop     de/bc          ; restore callee-saved
        pop     hl             ; discard the RA cell (the push hl dup)
        ld      hl,ft          ; HL=ret
        pop     ft             ; FT=result (restored from FT stack)
        j       (hl)
```

`PUSH FT` duplicates the result. `LD FT,HL` overwrites the duplicate with the return address while the original result survives at `Stack[SP_FT+1]`. `POP FT` at the end restores it.

**Nested calls:**

When the callee makes a nested call, the inner callee's HL stack cleanup will discard outer stack entries. Save the return address in FT before the inner call:

```
        push    ft             ; save FT
        ld      ft,hl          ; FT=ret
        ; ... set up inner call, jal inner ...
        pop     hl             ; discard the inner call's stack args (no slot)
        ld      hl,ft          ; restore outer ret
        pop     ft             ; restore FT
```

**Prologue/epilogue for functions with stack parameters** (swap-pop variant):

```
f:
        push    bc/de          ; callee-saved (NOT hl)

        ; swap-pop each stack param — no slot: the RA rides in the HL
        ; register; each swap parks it in the consumed cell, each pop loads it back
        swap    hl; ld t,l; pop hl
        ; ... body: compute result in FT ...

        pop     de/bc          ; restore callee-saved — HL is still ret
        j       (hl)             ; the result is already in FT
```

**Prologue/epilogue for functions with stack parameters** (`PICK` variant):

```
f:
        push    hl             ; save ret on HL stack
        push    bc/de          ; callee-saved

        ; PICK each stack param at fixed index (immediate, clobbers nothing else)
        pick    hl,2          ; HL=arg1
        ; ... body: compute result in FT ...

        push    ft             ; save result
        ld      ft,hl          ; FT=ret
        pop     de/bc          ; restore callee-saved
        ; discard remaining HL stack entries (pops or lcr)
        pop     hl             ; discard ret dup
        pop     hl             ; discard argN
        pop     hl             ; discard ret (saved in FT)
        ld      hl,ft          ; HL=ret
        pop     ft             ; FT=result
        j       (hl)
```

**Prologue/epilogue for functions without stack parameters** (standard):

```
f:
        push    bc/de/hl
        ; ... body ...
        pop     hl/de/bc
        j       (hl)
```

### Return Values

- Returned in FT (or on FT stack for multi-word: the same word ladder, MSW left in the register, remaining words pushed LSW-first; the caller pops W-1 cells).
- **8-bit returns**: When returning an 8-bit value in T, there is no need to clear F. The caller reads only T for an 8-bit result, so the contents of F are irrelevant. Only clear F when the return value is genuinely 16-bit and the high byte must be zero.

### Preserved Registers

- **Callee-saves**: BC, DE (including stack values).
- **Caller-saves**: FT (always assumed destroyed by callee).
- **HL**: holds the return address set by `JAL`. Management depends on the function type:
  - **No stack parameters**: standard `PUSH BC/DE/HL` / `POP HL/DE/BC`
  - **Swap-pop variant**: prologue pushes only `BC/DE` (not HL). Params are consumed via `SWAP HL` / `POP HL`, which naturally preserves HL=ret between each pair (the swap parks the RA in the consumed cell, the pop loads it back). No slot exists, so the epilogue returns straight through the preserved HL.
  - **PICK variant**: prologue `PUSH HL` duplicates ret (shifting params to higher indices). Epilogue discards all remaining HL stack entries (ret dup, ret, and all params) via individual `POP HL` or `LCR` advance.

### Subroutines

- `JAL (r16)` copies the return address into HL (does NOT push).
- Non-leaf subroutines must save/restore HL themselves.
- Return via `J (HL)`.

### Prologue/Epilogue Optimization

Use register-list `PUSH`/`POP` forms in function prologues and epilogues (`PUSH BC/DE/HL`, `POP HL/DE/BC`, etc.). `motorrc8` can choose compact synthesized sequences automatically.

- `PUSHA`/`POPA` execute in the same time as a single-register `PUSH`/`POP`.
- For procedures that do not return a value in FT, `PUSHA`/`POPA` is usually the fastest full-save prologue/epilogue.
- Any save set can be expressed in at most two instructions: either individual pushes/pops (for 1-2 registers), or `PUSHA` followed by one compensating `POP`, or one compensating `PUSH` followed by `POPA` (for 3 registers).
- This is why register-list syntax is preferred: it lets `motorrc8` pick the best encoding or expansion strategy.

**Functions with stack parameters** use a different prologue/epilogue. See [Stack Parameters](#stack-parameters) for details. The key difference: HL is not part of the standard `PUSH BC/DE/HL` save set — it is managed through the HL stack. The swap-pop variant never pushes HL and no slot exists: ret rides in the HL register, each `SWAP HL` parks it in the consumed param's cell and the `POP HL` loads it back. The PICK variant pushes HL in the prologue to materialise the RA cell (shifting params to index 2+ for `PICK`), then discards the RA cell and the remaining params in the epilogue.

**Functions with locals** can keep them on a callee-saved register stack and update them in place with `PICK`/`STOW`; see [Register-Stack Local Variables](#register-stack-local-variables).

### Register Allocation and Optimization

Treat register allocation as a first-class part of routine design, not as a cleanup step. Keep long-lived values in registers that the operations using them do not clobber, and verify those read/write effects against the Native Instruction Table.

Prefer maintaining useful derived state, such as a live data pointer, when recomputing it would require repeated address arithmetic or register transfers. Use the independent register stacks as local storage when recursion or nested calls need values preserved across calls.

When optimizing a routine, first understand the allocation strategy and then re-derive it for the current inputs, outputs, and clobber constraints. Similar-looking code is not a substitute for independently checking register lifetimes, stack balance, and algorithmic correctness.

Because every data path routes through `T` or `FT`, the choice of algorithm and the assignment of registers are tightly coupled. A design that looks optimal on paper may become awkward when every move must pass through the hub. When a routine fights the register set, reconsider the representation: pointer-based subranges, live pointers, and stack-saved temporaries often eliminate the need for repeated register-to-register transfers.

## Instruction Set Reference

### Notation

- `R8` — 8-bit register (F, T, B, C, D, E, H, L)
- `R16` — 16-bit register pair (FT, BC, DE, HL)
- `i8` — 8-bit immediate value
- `s8` — signed 8-bit immediate (-128 to +127)
- `i16` — 16-bit immediate value
- `CC` — condition code
- `Code[addr]` — byte fetched from code memory at addr
- `Data[addr]` — byte fetched from/stored to data memory at addr
- `IO[addr]` — byte from/to I/O space at addr
- `CR[n]` — configuration register at index n
- `Flags[x - y]` — sets F to comparison flags of x minus y

---

### Arithmetic

#### ADD T, R8
Add 8-bit register to T.
```
T <- T + R8
```
Opcode: `01000rrr`

#### ADD FT, R16
Add 16-bit register to FT.
```
FT <- FT + R16
```
Opcode: `111111rr`

#### ADD R8, i8
Add immediate byte to 8-bit register.
```
PC <- PC + 1
R8 <- R8 + Code[PC]
```
Opcode: `10100rrr`

#### ADD R16, s8
Add signed immediate byte to 16-bit register.
```
PC <- PC + 1
R16 <- R16 + SignExtend(Code[PC])
```
Opcode: `100111rr`

#### ADD R16, i16
Add immediate 16-bit value to 16-bit register.
- **Synthesized** by `motorrc8`.

#### SUB T, R8
Subtract 8-bit register from T.
```
T <- T - R8
```
Opcode: `01010rrr` (r=1 invalid)

#### SUB FT, R16
Subtract 16-bit register from FT.
```
FT <- FT - R16
```
Opcode: `111110rr` (r=0 invalid)

**`SUB R16,R16` is only native for FT.** There is no `SUB BC,DE`, `SUB DE,BC`, etc. `motorrc8` synthesizes these forms as `EXG BC,FT` / `SUB FT,DE` / `EXG BC,FT` — the exchanges leave both FT and the source untouched. Hand-written, subtracting two non-FT 16-bit registers routes through FT: `LD FT,BC` / `SUB FT,DE` / `LD BC,FT`. Subtracting immediates from any 16-bit register (`SUB BC,s8`, `SUB DE,i16`) is synthesized via `ADD` with a negated immediate.

#### SUB R8, i8 / SUB R16, s8 / SUB R16, i16
Subtract immediate values.
- **Synthesized** by `motorrc8`.

#### NEG T
Negate T (two's complement).
```
T <- -T
```
Opcode: `01010001`

#### NEG FT
Negate FT (two's complement).
```
FT <- -FT
```
Opcode: `11111000`

`NEG F` is **synthesized** as `NOT F` / `ADD F,$01` (two instructions, and the hub byte is left alone). `NEG BC`/`NEG DE`/`NEG HL` are **synthesized** as `EXG R16,FT` / `NEG FT` / `EXG R16,FT` (see [Register-to-Register ALU](#register-to-register-alu-via-exg)). Negating `B`, `C`, `D`, `E`, `H` or `L` is an operand error: spell it `LD T,B` / `NEG T` / `LD B,T`.

#### EXT
Sign-extend T into F.
```
F <- if T[7] == 1 then $FF else $00
```
Opcode: `01001001`

---

### Bitwise

#### AND T, R8
```
T <- T & R8
```
Opcode: `01101rrr` (r=1 invalid)

#### AND T, i8
```
PC <- PC + 1
T <- T & Code[PC]
```
Opcode: `10110001`

#### OR T, R8
```
T <- T | R8
```
Opcode: `01100rrr` (r=1 invalid)

#### OR T, i8
```
PC <- PC + 1
T <- T | Code[PC]
```
Opcode: `10110000`

#### XOR T, R8
```
T <- T ^ R8
```
Opcode: `01110rrr` (r=1 invalid)

#### XOR T, i8
```
PC <- PC + 1
T <- T ^ Code[PC]
```
Opcode: `10110010`

#### NOT F
One's complement of F.
```
F <- ~F
```
Opcode: `00110000`

#### NOT T / NOT FT
One's complement.
- **Synthesized** by `motorrc8`.

`NOT` for `B`, `C`, `D`, `E`, `H`, `L` is **not synthesized** — that expansion opened with the byte exchange through `T`, which is out of the instruction set. Spell it `LD T,B` / `XOR T,$FF` / `LD B,T`.

#### LS FT, R8
Left-shift FT by amount in 8-bit register (masked to 4 bits).
```
FT <- FT << (R8 & 0xF)
```
Opcode: `11110rrr` (r=0,1 invalid)

#### LS FT, i8
Left-shift FT by immediate amount (masked to 4 bits).
```
PC <- PC + 1
FT <- FT << (Code[PC] & 0xF)
```
Opcode: `10111010`

#### RS FT, R8
Logical right-shift FT by amount in 8-bit register (masked to 4 bits).
```
FT <- FT >> (R8 & 0xF)
```
Opcode: `11100rrr` (r=0,1 invalid)

#### RS FT, i8
Logical right-shift FT by immediate amount (masked to 4 bits).
```
PC <- PC + 1
FT <- FT >> (Code[PC] & 0xF)
```
Opcode: `10111000`

#### RSA FT, R8
Arithmetic right-shift FT by amount in 8-bit register (masked to 4 bits). Sign bit is preserved.
```
FT <- FT >>> (R8 & 0xF)
```
Opcode: `11101rrr` (r=0,1 invalid)

#### RSA FT, i8
Arithmetic right-shift FT by immediate amount (masked to 4 bits).
```
PC <- PC + 1
FT <- FT >>> (Code[PC] & 0xF)
```
Opcode: `10111001`

---

### Comparison

#### CMP T, R8
Set F to flags of T minus the 8-bit register.
```
F <- Flags[T - R8]
```
Opcode: `01001rrr` (r=1 invalid)

#### CMP R8, i8
Set F to flags of the 8-bit register minus the immediate byte.
```
PC <- PC + 1
F <- Flags[R8 - Code[PC]]
```
Opcode: `10101rrr`

#### CMP FT, R16
Set F to flags of FT minus the 16-bit register.
```
F <- Flags[FT - R16]
```
Opcode: `110011rr` (r=0 invalid)

#### TST R16
Set F to flags of the 16-bit register minus zero.
```
F <- Flags[R16 - 0]
```
Opcode: `110101rr`

---

### Register Transfer

**CRITICAL CONSTRAINT: DO NOT ATTEMPT DIRECT REGISTER-TO-REGISTER TRANSFERS.**

Every `LD` instruction that moves data between registers **must** have `T` (8-bit) or `FT` (16-bit) as one of the two operands. There is no opcode for any other combination. Attempting `LD DE, BC`, `LD C, B`, `LD E, D`, etc. will produce an assembler error — these instructions do not exist.

**8-bit transfers: always route through `T`**

```
        ld t, b        ; T <- B
        ld c, t        ; C <- T   (effectively C = B)
```

Or exchange with the hub:

```
        exg f, t       ; swap T and F (the only byte exchange)
        exg ft, bc     ; swap FT and BC: T<->C and F<->B at once
```

**16-bit transfers: always route through `FT`**

```
        ld ft, bc      ; FT <- BC
        ld de, ft      ; DE <- FT   (effectively DE = BC)
```

**There is no exception to this rule.** If you need to copy a value between two registers, one of them must be `T` (8-bit) or `FT` (16-bit). Otherwise, insert an intermediate step through `T`/`FT`.

#### Thinking in T/FT

The syntax `LD T, R8` / `LD R8, T` may suggest symmetric register-to-register moves, but the mental model is better framed as **directional transfers through the accumulator**:

- `LD T, r8` = **"move to T"** (load T from a source register)
- `LD r8, T` = **"move from T"** (store T into a destination register)

This pattern is not limited to `LD` — it applies across the instruction set. Arithmetic instructions (`ADD`, `AND`, `OR`, `XOR`, `CMP`, etc.) always operate on `T` as the accumulator. When an instruction accepts two register operands, one is almost invariably `T` (8-bit) or `FT` (16-bit). Think of T/FT as the hub through which all register data flows, not as peers among equals. `motorrc8` expands the missing non-hub ALU forms (`ADD B,D`, `CMP BC,DE`-style operands) into `EXG`-based sequences through the hub — see [Register-to-Register ALU](#register-to-register-alu-via-exg) — but the hub remains the underlying data path.

#### LD R8, i8
Load immediate byte into 8-bit register.
```
PC <- PC + 1
R8 <- Code[PC]
```
Opcode: `10000rrr`

#### LD T, R8
Load T from 8-bit register.
```
T <- R8
```
Opcode: `01011rrr` (r=1 invalid)

#### LD R8, T
Load 8-bit register from T.
```
R8 <- T
```
Opcode: `01111rrr` (r=1 invalid)

#### LD FT, R16
Load FT from 16-bit register.
```
FT <- R16
```
Opcode: `110110rr` (r=0 invalid)

#### LD R16, FT
Load 16-bit register from FT.
```
R16 <- FT
```
Opcode: `110100rr` (r=0 invalid)

#### LD R16, i16
Load 16-bit immediate into register.
- **Synthesized** by `motorrc8`.

#### EXG T, F
Exchange T with F — the only byte exchange.
```
Temp <- T
T <- F
F <- Temp
```
Opcode: `00010000`

There is no `EXG T,R8` row: the `$10–$1F` block is the stepped-byte `LD` family (see [Post-increment Memory Access](#post-increment-memory-access)), and its three `FT`-pointer cells (`$14`, `$18`, `$1C`) are illegal opcodes (they take the illegal-instruction fault), so exchanging `T` with `B`, `C`, `D`, `E`, `H` or `L` takes a pair exchange (`EXG FT,BC` swaps `T`↔`C` and `F`↔`B` together) or a pair of `LD`s through the hub.

#### EXG FT, R16
Exchange FT with a 16-bit register.
```
Temp <- FT
FT <- R16
R16 <- Temp
```
Opcode: `110010rr` (r=0 invalid)

---

### Memory Access

#### LD T, (FT)
Load T from data memory at address in FT. One of the two plain hub-byte loads — the only plain byte accesses that are a single instruction. FT does not step: the loaded byte is a half of the pointer, so these two loads can never ride the stepping row.
```
T <- Data[FT]
```
Opcode: `00101001` ($29) since 2026-11-13 — the cell the `LIO T,(HL)` pair row left when that row gained the step. It lived at `$09` between 2026-11-12 and the lco-step swap, at `$29` briefly on 2026-11-12, and at `$04` before that; every old cell is an illegal opcode now, so a stale binary faults rather than silently skipping the load. `LD F,(FT)` is the companion load, `$28` (`00101000`), writing `F`.

The plain load through a general pair — `LD T,(BC)`, `LD T,(DE)`, `LD T,(HL)` — is still accepted source syntax but is **synthesized** as `LD T,(R16+)` / `ADD R16,-1` (2 instructions, 3 bytes). The encodings those loads used to own (`$05–$07`) were retired on 2026-11-12 and are illegal opcodes: they take the illegal-instruction fault.

#### LD (R16), T
Store T to data memory at address in R16. **Synthesized** by `motorrc8` as `LD (R16+),T` / `ADD R16,-1` (2 instructions, 3 bytes).
```
Data[R16] <- T
```
The encodings this store used to own (`$01–$03`) were retired on 2026-11-12 and are illegal opcodes; `$00` is NOP and `$04` is one of the holes left beside it. There is no plain store of a hub byte through `FT` at all — `LD (FT),T` and `LD (FT),F` are operand errors; store an 8-bit register with the native `LD (FT+),R8` (or its synthesized plain spelling `LD (FT),R8`) instead.

#### LD R8, (FT+)
Load 8-bit register from data memory at address in FT, then advance FT by 1.
```
R8 <- Data[FT]
FT <- FT + 1
```
Opcode: `00101rrr` — `r=2…7` are `B C D E H L`; `r=0`/`r=1` ($28/$29) are the plain hub-byte loads (`LD F,(FT)` / `LD T,(FT)`), kept out of the stepping row because a hub byte cannot ride the pointer the step installs. The plain source spelling `LD R8,(FT)` is **synthesized** as `LD R8,(FT+)` / `ADD FT,-1` (2 instructions, 3 bytes).

#### LD (FT+), R8
Store 8-bit register to data memory at address in FT, then advance FT by 1.
```
Data[FT] <- R8
FT <- FT + 1
```
Opcode: `00100rrr` — `r=2…7`; $20/$21 illegal, as above. The plain spelling `LD (FT),R8` is **synthesized** as `LD (FT+),R8` / `ADD FT,-1`.

#### LIO T, (R16)
Load T from I/O space at address in R16. Any 16-bit register pair (FT, BC, DE, HL) is valid. The pair cells **step in place** since 2026-11-13 (lco-step); the FT cell is the exception — the loaded byte is `T`, a half of the very pointer — so `LIO T,(FT)` never steps.
```
T <- IO[R16]
R16 <- R16 + 1        (pairs only; FT unchanged)
```
Opcodes: `001101rr` — `$34` is `LIO T,(FT)` (unchanged pointer), `$35–$37` are `BC`/`DE`/`HL` (each stepped). The plain source spellings `LIO T,(BC)` etc. are **synthesized** as the stepped cell plus `ADD R16,-1` (2 instructions, 3 bytes); the plain pair cells they used to own were retired on 2026-11-13. `LIO T,(FT+)` is synthesized as `LIO T,(FT)` / `ADD FT,1`.

#### LIO (R16), T
Store T to I/O space at address in R16. Valid through a general pair (BC, DE, HL); the `r=0` cell (`$30`) is `NOT F`, so there is no I/O store through `FT` at all. The cells **step in place** since 2026-11-13.
```
IO[R16] <- T
R16 <- R16 + 1
```
Opcodes: `001100rr` — `$31–$33` are `BC`/`DE`/`HL`, each stepped. The plain spelling `LIO (BC),T` is **synthesized** as `LIO (BC+),T` / `ADD BC,-1`.

#### LCO T, (R16)
Load T from code memory at address in R16. Asserts the CODE signal. Any 16-bit register pair (FT, BC, DE, HL) is valid. The pair cells **step in place** since 2026-11-13 (lco-step); the FT cell is the same exception as `LIO T,(FT)` and never steps.
```
T <- Code[R16]
R16 <- R16 + 1        (pairs only; FT unchanged)
```
Opcodes: `000011rr` — `$0C` is `LCO T,(FT)` (unchanged pointer), `$0D–$0F` are `BC`/`DE`/`HL` (each stepped). The plain pair spellings are **synthesized** as the stepped cell plus `ADD R16,-1`; `LCO T,(FT+)` is synthesized as `LCO T,(FT)` / `ADD FT,1`.

#### LCR T, (C)
Load T from configuration register indexed by C.
```
T <- CR[C]
```
Opcode: `00001011`

#### LCR (C), T
Store T to configuration register indexed by C.
```
CR[C] <- T
```
When C selects one of the `RC8_SP_*` registers (`$00`–`$03`), this **writes a
stack pointer** — and the pair it moves is chosen by C's value, so it cannot be
named statically. Treat the affected pair as clobbered, as
[Stack Pointer Access](#configuration-registers) describes.

Opcode: `00001010`

---

### Stack Operations

#### PUSH R16
Duplicate register onto its stack (decrements the pointer; the register remains as stack top).
```
Push R16
```
Opcode: `110000rr`

#### POP R16
Restore register from its stack (increments the pointer; the register becomes the new stack top).
```
Pop R16
```
Opcode: `110001rr`

#### PUSHA
Push all 16-bit registers onto their stacks simultaneously.
```
Push FT, BC, DE, HL
```
Opcode: `11101000`

#### POPA
Pop all 16-bit registers from their stacks simultaneously.
```
Pop FT, BC, DE, HL
```
Opcode: `11101001`

**Stack width:** Each register stack is a 16-bit word stack. `PUSH R16` stores the full 16-bit value of the register, and `POP R16` restores a full 16-bit value. The two 8-bit halves are saved and restored together as a single word.

```
        ; FT = $ABCD
        push    ft              ; stack[FT] <- $ABCD
        ; F and T still hold $AB and $CD
        pop     ft              ; FT <- stack[FT]
        ; F and T are restored together as $ABCD
```

**PUSHA/POPA efficiency:** `PUSHA` and `POPA` are not sequences of four individual pushes/pops. They are single instructions that push or pop all four 16-bit registers (FT, BC, DE, HL) simultaneously and take roughly the same time as a single `PUSH`/`POP`.

#### SWAP R16
Exchange register (stack top) with next stack entry.
```
Swap R16 with Stack[r][1]
```
Opcode: `110111rr`

#### SWAPA
Swap all registers with their next stack entries.
```
Swap FT, BC, DE, HL with their respective next stack entries
```
Opcode: `11001100`

#### PICK R16,i8
Replace register (stack top) with the stack entry at the immediate index. Index 0 = the register itself (current top), index 1 = the last pushed value, index 2 = the entry before that, and so on deeper into the stack. After PICK, the register holds the picked value and thus becomes the new stack top. Only the named pair is written; `T`, the flags and the stack pointer are unchanged.
```
PC <- PC + 1
R16 <- Stack[r][Code[PC]]
```
Opcode: `101111rr`, followed by the index byte `i8`

#### STOW R16,i8
Write the register into the stack entry at the immediate index. Index 0 writes the register's own (topmost) entry with its current value, which is a no-op; index 1 writes the entry below, and so on. The register and the stack pointer are unchanged, and no flags are written. All four pairs are valid, `STOW FT,i` included.
```
PC <- PC + 1
Stack[r][Code[PC]] <- R16
```
Opcode: `101101rr`, followed by the index byte `i8`

An index past the current stack depth writes an unused entry; it does not trap. The value becomes visible if the stack later grows or the stack pointer is rewound.

```
        stow    bc,4           ; entry 4 of the BC stack <- BC
        pick    bc,4           ; BC = entry 4 of the BC stack
```

The index is always the immediate operand — there is no register-indexed form. A variable depth needs the access expressed differently (for example, rewinding the stack pointer with `LCR`, see [Stack Pointer Access](#configuration-registers)).

`PICK` and `STOW` together form a local-variable frame; see [Register-Stack Local Variables](#register-stack-local-variables).

---

### Program Flow

#### NOP
No operation.
```
PC <- PC + 1
```
Opcode: `00000000`

#### J s8
Unconditional relative jump.
```
PC <- PC + 1
PC <- PC + SignExtend(Code[PC])
```
Opcode: `10011010`

**Long jumps:** the displacement is a signed 8-bit offset (−128 to +127 bytes from the next instruction). When a target is out of range, `JAL label` is the compact unconditional-jump form: it expands to `LD HL, label` / `JAL (HL)`, reaches any address, and has the same code size and execution time as `LD HL, label` / `J (HL)`. The catch is that `JAL` writes HL again with the return address, so HL is clobbered. Use it only when HL is dead across the jump; otherwise write `LD HL, label` / `J (HL)` explicitly so the side effect is visible in the source.

`JAL` can also be made conditional with the usual `/CC` suffix — `JAL/EQ label`, `JAL/NE label`, and so on. That is a conditional absolute jump with no trampoline: the condition is tested before the synthesized load and jump, so HL is only clobbered when the branch is taken. The flags survive because neither `LD HL` nor `JAL (HL)` writes F.

#### J (R16)
Indirect jump through 16-bit register.
```
PC <- R16
```
Opcode: `001111rr`

#### JAL (R16)
Jump and link — stores return address in HL.
```
HL <- PC + 1
PC <- R16
```
Opcode: `001110rr`

#### JAL i16
Jump to absolute address, store return in HL.
- **Synthesized** by `motorrc8`: `LD HL, i16; JAL (HL)`
- Also used as the long-jump form for out-of-range `J` targets; see [J s8](#j-s8).

#### J/CC s8
Conditional relative jump based on F register flags. This is a **native** instruction (not synthesized) — it is the fundamental branching primitive. Other conditional constructs (e.g., `INST/CC`) are synthesized by expanding to `J/!CC` to skip the target instruction.
```
PC <- PC + 1
if (F satisfies CC) then
    PC <- PC + SignExtend(Code[PC])
else
    PC <- PC + 1
```
Opcode: `1001cccc` (`cccc` = 0–9; `$9A` and `$9B` are `J s8` and `SYS i8`)

For the meanings of the condition codes (`LE`, `GT`, `LT`, `GE`, `LEU`, `GTU`, `LTU`/`CS`, `GEU`/`CC`, `EQ`/`Z`, `NE`/`NZ`), see the [Condition Codes](#condition-codes) section.

#### DJ R8, s8
Decrement register, jump if non-zero. **Important:** DJ decrements *first*, then tests. Load the exact iteration count into the register before the loop — do not pre-decrement.
```
PC <- PC + 1
R8 <- R8 - 1
if (R8 != 0) then
    PC <- PC + SignExtend(Code[PC])
else
    PC <- PC + 1
```
Opcode: `10001rrr`

Although commonly used for counted loops, `DJ` is also useful for early-exit checks. Load a countdown value, then use `DJ` to decrement it and branch only when the result is non-zero; execution falls through when the value reaches zero. This can avoid a separate decrement and zero comparison when a function needs to return early based on a bounded count.

**Nested DJ for counts > 256**: Since DJ operates on an 8-bit register, counts above 255 require two nested DJ loops. The convention is to pre-load a 16-bit value into DE, then loop on E (inner) and D (outer):

```
        ; count = n (16-bit)
        sub de,1
        add d,1
        add e,1
.loop   ; ... body ...
        dj e,.loop
        dj d,.loop
```
The `SUB DE,1; ADD D,1; ADD E,1` idiom converts count N into the pair `(N-1)/256 + 1, (N-1)%256 + 1` so both loops execute the correct number of iterations.

#### SYS i8
Software interrupt; PC is set to (immediate × 8).
```
SYSF <- 1
Push to the HL stack
HL <- (PC + 2)                ; the return address is stored in the pair
PC <- Code[PC + 1] * 8
```
`SYS` therefore has **two** effects on the `HL` pair, and they are different
things: the **stack push** moves the pair's pointer and leaves a cell behind, and
the **register write** puts the return address in the pair itself. The interrupt
entry above describes the same two effects, and the [Native Instruction
Table](#native-instruction-table) row for `SYS I8` lists `HL` in **Writes** for
the second of them.

**What the pushed word is, is not settled.** The hardware pushes the value the
pair holds *at the time of the push*; whether that is the old `HL` or the return
address depends on the order the push and the write are committed in, and the
hardware and the simulator do not obviously agree on it. The pair's **register**
value after a `SYS` is not in doubt — it is the return address — but the cell left
on the stack is, and `RETI` pops the pair rather than reading it.

**Pointer arguments must live in shared memory.** During `SYS` the kernel's MMU
configuration maps only the lower 16 KiB to kernel space, so a pointer argument
addressing ordinary memory below `$4000` is kernel-invisible — the kernel reads
and writes its own bank at that address, not the caller's structure. Client
structures passed to syscalls belong in the linker's shared sections
(`DATA_S`/`BSS_S`, CPU addresses >= `$4000`; see the HC800 linker
documentation, `asmotor/doc/LinkerHC800.md`).

Opcode: `10011011`

---

### System Control

#### EI
Enable external interrupts.
```
IEF <- 1
```
Opcode: `01101001` ($69) since 2026-11-12 — it moved from `$08` (the interim home of `LD F,(FT)`, illegal since 2026-11-13) to the retired self-form hole directly under `RETI`'s row neighbour; `DI` sits above it.

#### DI
Disable external interrupts.
```
IEF <- 0
```
Opcode: `01100001` ($61) since 2026-11-12 — moved from `$09` (the interim home of `LD T,(FT)`, illegal since 2026-11-13), directly under `RETI`.

#### RETI
Return from interrupt.
```
PC <- HL
Pop HL stack
Resume previous interrupt mode
```
Opcode: `01011001`

#### RETI/CC
Conditional return from interrupt.
- **Synthesized** by `motorrc8`: `J/!CC,@+2` / `RETI`

---

## Native Instruction Table

Complete table of all native (non-synthesized) instruction permutations.

### Register Mapping Note

For the 16-bit/8-bit register mapping and clobber-checking rules, see [Register Aliasing](#register-aliasing-1) in the Register File section.

### Instructions

**Reads notation**: `r8/r8/... - r16/r16/...`.

- Left side of `-`: 8-bit registers used directly by the operation, plus child bytes of any explicit 16-bit operands.
- Right side of `-`: 16-bit registers used directly by the operation, plus parent pairs of any explicit 8-bit operands.
- **Writes** lists the registers the instruction actually modifies. A cell may name an 8-bit register (`T`), a 16-bit pair (`FT`, `BC`, `DE`, `HL` — both bytes written), or a pair spelled as its two halves (`F/T`, `B/C`, `D/E`, `H/L`, or a list such as `F/T/B/C`). The slash spelling is not a third kind of write: it names the same whole pair, so `F/T` counts exactly as `FT` does. A stepped row writes its pointer pair as well as its data byte, e.g. `LD C,(FT+)` writes `C` and `FT`. **Counting (of the 230 rows):** 33 rows name at least one pair with the literal pair token — the reading the machine-checked cross-check uses (`gen.py`'s `PAIRBYTES` test, one verdict row per such row in `REFERENCE-HANDREVIEW.md`, all `agree`). 95 rows write a whole pair once the `F/T`-style halves spellings are included: the same 33 plus 62 rows that name their pair(s) only as halves, 36 of those exactly `F/T`.
- **Clobbers** is the parent-pair closure of **Writes**: every 16-bit pair containing a written byte, plus any pair named in **Writes** itself. For a pair clobbered only through one written byte, the other byte is not changed and remains valid as an independent 8-bit value (e.g., `F` survives instructions that write only `T`, so flags set by `CMP` persist across a following `ADD T,I8`). See [Flags survival across T/F writes](#flags-survival-across-tf-writes) for the idiom.
- Non-register side effects (stack state, `PC`, `IEF`) are appended after `;` in the Clobbers column.

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `ADD T,F` | F/T - FT | T | FT |
| `ADD T,T` | T - FT | T | FT |
| `ADD T,B` | T/B - FT/BC | T | FT |
| `ADD T,C` | T/C - FT/BC | T | FT |
| `ADD T,D` | T/D - FT/DE | T | FT |
| `ADD T,E` | T/E - FT/DE | T | FT |
| `ADD T,H` | T/H - FT/HL | T | FT |
| `ADD T,L` | T/L - FT/HL | T | FT |
| `ADD FT,BC` | F/T/B/C - FT/BC | F/T | FT |
| `ADD FT,DE` | F/T/D/E - FT/DE | F/T | FT |
| `ADD FT,HL` | F/T/H/L - FT/HL | F/T | FT |
| `ADD F,I8` | F - FT | F | FT |
| `ADD T,I8` | T - FT | T | FT |
| `ADD B,I8` | B - BC | B | BC |
| `ADD C,I8` | C - BC | C | BC |
| `ADD D,I8` | D - DE | D | DE |
| `ADD E,I8` | E - DE | E | DE |
| `ADD H,I8` | H - HL | H | HL |
| `ADD L,I8` | L - HL | L | HL |
| `ADD FT,S8` | F/T - FT | F/T | FT |
| `ADD BC,S8` | B/C - BC | B/C | BC |
| `ADD DE,S8` | D/E - DE | D/E | DE |
| `ADD HL,S8` | H/L - HL | H/L | HL |
| `SUB T,F` | F/T - FT | T | FT |
| `SUB T,B` | T/B - FT/BC | T | FT |
| `SUB T,C` | T/C - FT/BC | T | FT |
| `SUB T,D` | T/D - FT/DE | T | FT |
| `SUB T,E` | T/E - FT/DE | T | FT |
| `SUB T,H` | T/H - FT/HL | T | FT |
| `SUB T,L` | T/L - FT/HL | T | FT |
| `SUB FT,BC` | F/T/B/C - FT/BC | F/T | FT |
| `SUB FT,DE` | F/T/D/E - FT/DE | F/T | FT |
| `SUB FT,HL` | F/T/H/L - FT/HL | F/T | FT |
| `NEG T` | T - FT | T | FT |
| `NEG FT` | F/T - FT | F/T | FT |
| `EXT` | T - FT | F | FT |
| `AND T,F` | F/T - FT | T | FT |
| `AND T,B` | T/B - FT/BC | T | FT |
| `AND T,C` | T/C - FT/BC | T | FT |
| `AND T,D` | T/D - FT/DE | T | FT |
| `AND T,E` | T/E - FT/DE | T | FT |
| `AND T,H` | T/H - FT/HL | T | FT |
| `AND T,L` | T/L - FT/HL | T | FT |
| `AND T,I8` | T - FT | T | FT |
| `OR T,F` | F/T - FT | T | FT |
| `OR T,B` | T/B - FT/BC | T | FT |
| `OR T,C` | T/C - FT/BC | T | FT |
| `OR T,D` | T/D - FT/DE | T | FT |
| `OR T,E` | T/E - FT/DE | T | FT |
| `OR T,H` | T/H - FT/HL | T | FT |
| `OR T,L` | T/L - FT/HL | T | FT |
| `OR T,I8` | T - FT | T | FT |
| `XOR T,F` | F/T - FT | T | FT |
| `XOR T,B` | T/B - FT/BC | T | FT |
| `XOR T,C` | T/C - FT/BC | T | FT |
| `XOR T,D` | T/D - FT/DE | T | FT |
| `XOR T,E` | T/E - FT/DE | T | FT |
| `XOR T,H` | T/H - FT/HL | T | FT |
| `XOR T,L` | T/L - FT/HL | T | FT |
| `XOR T,I8` | T - FT | T | FT |
| `NOT F` | F - FT | F | FT |
| `LS FT,B` | F/T/B - FT/BC | F/T | FT |
| `LS FT,C` | F/T/C - FT/BC | F/T | FT |
| `LS FT,D` | F/T/D - FT/DE | F/T | FT |
| `LS FT,E` | F/T/E - FT/DE | F/T | FT |
| `LS FT,H` | F/T/H - FT/HL | F/T | FT |
| `LS FT,L` | F/T/L - FT/HL | F/T | FT |
| `LS FT,I8` | F/T - FT | F/T | FT |
| `RS FT,B` | F/T/B - FT/BC | F/T | FT |
| `RS FT,C` | F/T/C - FT/BC | F/T | FT |
| `RS FT,D` | F/T/D - FT/DE | F/T | FT |
| `RS FT,E` | F/T/E - FT/DE | F/T | FT |
| `RS FT,H` | F/T/H - FT/HL | F/T | FT |
| `RS FT,L` | F/T/L - FT/HL | F/T | FT |
| `RS FT,I8` | F/T - FT | F/T | FT |
| `RSA FT,B` | F/T/B - FT/BC | F/T | FT |
| `RSA FT,C` | F/T/C - FT/BC | F/T | FT |
| `RSA FT,D` | F/T/D - FT/DE | F/T | FT |
| `RSA FT,E` | F/T/E - FT/DE | F/T | FT |
| `RSA FT,H` | F/T/H - FT/HL | F/T | FT |
| `RSA FT,L` | F/T/L - FT/HL | F/T | FT |
| `RSA FT,I8` | F/T - FT | F/T | FT |
| `CMP T,F` | F/T - FT | F | FT |
| `CMP T,B` | T/B - FT/BC | F | FT |
| `CMP T,C` | T/C - FT/BC | F | FT |
| `CMP T,D` | T/D - FT/DE | F | FT |
| `CMP T,E` | T/E - FT/DE | F | FT |
| `CMP T,H` | T/H - FT/HL | F | FT |
| `CMP T,L` | T/L - FT/HL | F | FT |
| `CMP F,I8` | F - FT | F | FT |
| `CMP T,I8` | T - FT | F | FT |
| `CMP B,I8` | B - BC | F | FT |
| `CMP C,I8` | C - BC | F | FT |
| `CMP D,I8` | D - DE | F | FT |
| `CMP E,I8` | E - DE | F | FT |
| `CMP H,I8` | H - HL | F | FT |
| `CMP L,I8` | L - HL | F | FT |
| `CMP FT,BC` | F/T/B/C - FT/BC | F | FT |
| `CMP FT,DE` | F/T/D/E - FT/DE | F | FT |
| `CMP FT,HL` | F/T/H/L - FT/HL | F | FT |
| `TST FT` | F/T - FT | F | FT |
| `TST BC` | B/C - BC | F | FT |
| `TST DE` | D/E - DE | F | FT |
| `TST HL` | H/L - HL | F | FT |
| `LD F,I8` | — - — | F | FT |
| `LD T,I8` | — - — | T | FT |
| `LD B,I8` | — - — | B | BC |
| `LD C,I8` | — - — | C | BC |
| `LD D,I8` | — - — | D | DE |
| `LD E,I8` | — - — | E | DE |
| `LD H,I8` | — - — | H | HL |
| `LD L,I8` | — - — | L | HL |
| `LD T,F` | F - FT | T | FT |
| `LD T,B` | B - BC | T | FT |
| `LD T,C` | C - BC | T | FT |
| `LD T,D` | D - DE | T | FT |
| `LD T,E` | E - DE | T | FT |
| `LD T,H` | H - HL | T | FT |
| `LD T,L` | L - HL | T | FT |
| `LD F,T` | T - FT | F | FT |
| `LD B,T` | T - FT | B | BC |
| `LD C,T` | T - FT | C | BC |
| `LD D,T` | T - FT | D | DE |
| `LD E,T` | T - FT | E | DE |
| `LD H,T` | T - FT | H | HL |
| `LD L,T` | T - FT | L | HL |
| `LD FT,BC` | B/C - BC | F/T | FT |
| `LD FT,DE` | D/E - DE | F/T | FT |
| `LD FT,HL` | H/L - HL | F/T | FT |
| `LD BC,FT` | F/T - FT | B/C | BC |
| `LD DE,FT` | F/T - FT | D/E | DE |
| `LD HL,FT` | F/T - FT | H/L | HL |
| `EXG T,F` | F/T - FT | F/T | FT |
| `EXG FT,BC` | F/T/B/C - FT/BC | F/T/B/C | FT/BC |
| `EXG FT,DE` | F/T/D/E - FT/DE | F/T/D/E | FT/DE |
| `EXG FT,HL` | F/T/H/L - FT/HL | F/T/H/L | FT/HL |
| `LD T,(FT)` | F/T - FT | T | FT |
| `LD F,(FT)` | F/T - FT | F | FT |
| `LD B,(FT+)` | F/T - FT | B/FT | FT/BC |
| `LD C,(FT+)` | F/T - FT | C/FT | FT/BC |
| `LD D,(FT+)` | F/T - FT | D/FT | FT/DE |
| `LD E,(FT+)` | F/T - FT | E/FT | FT/DE |
| `LD H,(FT+)` | F/T - FT | H/FT | FT/HL |
| `LD L,(FT+)` | F/T - FT | L/FT | FT/HL |
| `LD (FT+),B` | F/T/B - FT/BC | FT | FT |
| `LD (FT+),C` | F/T/C - FT/BC | FT | FT |
| `LD (FT+),D` | F/T/D - FT/DE | FT | FT |
| `LD (FT+),E` | F/T/E - FT/DE | FT | FT |
| `LD (FT+),H` | F/T/H - FT/HL | FT | FT |
| `LD (FT+),L` | F/T/L - FT/HL | FT | FT |
| `LD T,(BC+)` | B/C - BC | T/BC | FT/BC |
| `LD T,(DE+)` | D/E - DE | T/DE | FT/DE |
| `LD T,(HL+)` | H/L - HL | T/HL | FT/HL |
| `LD F,(BC+)` | B/C - BC | F/BC | FT/BC |
| `LD F,(DE+)` | D/E - DE | F/DE | FT/DE |
| `LD F,(HL+)` | H/L - HL | F/HL | FT/HL |
| `LD (BC+),T` | T/B/C - FT/BC | BC | BC |
| `LD (DE+),T` | T/D/E - FT/DE | DE | DE |
| `LD (HL+),T` | T/H/L - FT/HL | HL | HL |
| `LD (BC+),F` | F/B/C - FT/BC | BC | BC |
| `LD (DE+),F` | F/D/E - FT/DE | DE | DE |
| `LD (HL+),F` | F/H/L - FT/HL | HL | HL |
| `LIO T,(FT)` | F/T - FT | T | FT |
| `LIO T,(BC+)` | B/C - BC | T/BC | FT/BC |
| `LIO T,(DE+)` | D/E - DE | T/DE | FT/DE |
| `LIO T,(HL+)` | H/L - HL | T/HL | FT/HL |
| `LIO (BC+),T` | T/B/C - FT/BC | BC | BC |
| `LIO (DE+),T` | T/D/E - FT/DE | DE | DE |
| `LIO (HL+),T` | T/H/L - FT/HL | HL | HL |
| `LCO T,(FT)` | F/T - FT | T | FT |
| `LCO T,(BC+)` | B/C - BC | T/BC | FT/BC |
| `LCO T,(DE+)` | D/E - DE | T/DE | FT/DE |
| `LCO T,(HL+)` | H/L - HL | T/HL | FT/HL |
| `LCR T,(C)` | C - BC | T | FT |
| `LCR (C),T` | T/C - FT/BC | — | — ; SP |
| `PUSH FT` | F/T - FT | — | — ; FT (stack) |
| `PUSH BC` | B/C - BC | — | — ; BC (stack) |
| `PUSH DE` | D/E - DE | — | — ; DE (stack) |
| `PUSH HL` | H/L - HL | — | — ; HL (stack) |
| `POP FT` | — - — | F/T | FT ; FT (stack) |
| `POP BC` | — - — | B/C | BC ; BC (stack) |
| `POP DE` | — - — | D/E | DE ; DE (stack) |
| `POP HL` | — - — | H/L | HL ; HL (stack) |
| `PUSHA` | F/T/B/C/D/E/H/L - FT/BC/DE/HL | — | — ; FT (stack)/BC (stack)/DE (stack)/HL (stack) |
| `POPA` | — - — | F/T/B/C/D/E/H/L | FT/BC/DE/HL ; FT (stack)/BC (stack)/DE (stack)/HL (stack) |
| `SWAP FT` | F/T - FT | F/T | FT ; FT (stack) |
| `SWAP BC` | B/C - BC | B/C | BC ; BC (stack) |
| `SWAP DE` | D/E - DE | D/E | DE ; DE (stack) |
| `SWAP HL` | H/L - HL | H/L | HL ; HL (stack) |
| `SWAPA` | F/T/B/C/D/E/H/L - FT/BC/DE/HL | F/T/B/C/D/E/H/L | FT/BC/DE/HL ; FT (stack)/BC (stack)/DE (stack)/HL (stack) |
| `PICK FT,i8` | — | F/T | FT ; FT (stack) |
| `PICK BC,i8` | — | B/C | BC ; BC (stack) |
| `PICK DE,i8` | — | D/E | DE ; DE (stack) |
| `PICK HL,i8` | — | H/L | HL ; HL (stack) |
| `STOW FT,i8` | F/T - FT | — | — ; FT (stack) |
| `STOW BC,i8` | B/C - BC | — | — ; BC (stack) |
| `STOW DE,i8` | D/E - DE | — | — ; DE (stack) |
| `STOW HL,i8` | H/L - HL | — | — ; HL (stack) |
| `NOP` | — - — | — | — |
| `J S8` | — - — | — | — ; PC |
| `J (FT)` | F/T - FT | — | — ; PC |
| `J (BC)` | B/C - BC | — | — ; PC |
| `J (DE)` | D/E - DE | — | — ; PC |
| `J (HL)` | H/L - HL | — | — ; PC |
| `JAL (FT)` | F/T - FT | H/L | HL ; PC |
| `JAL (BC)` | B/C - BC | H/L | HL ; PC |
| `JAL (DE)` | D/E - DE | H/L | HL ; PC |
| `JAL (HL)` | H/L - HL | H/L | HL ; PC |
| `J/LE S8` | F - FT | — | — ; PC |
| `J/GT S8` | F - FT | — | — ; PC |
| `J/LT S8` | F - FT | — | — ; PC |
| `J/GE S8` | F - FT | — | — ; PC |
| `J/LEU S8` | F - FT | — | — ; PC |
| `J/GTU S8` | F - FT | — | — ; PC |
| `J/LTU S8` | F - FT | — | — ; PC |
| `J/GEU S8` | F - FT | — | — ; PC |
| `J/EQ S8` | F - FT | — | — ; PC |
| `J/NE S8` | F - FT | — | — ; PC |
| `DJ F,S8` | F - FT | F | FT ; PC |
| `DJ T,S8` | T - FT | T | FT ; PC |
| `DJ B,S8` | B - BC | B | BC ; PC |
| `DJ C,S8` | C - BC | C | BC ; PC |
| `DJ D,S8` | D - DE | D | DE ; PC |
| `DJ E,S8` | E - DE | E | DE ; PC |
| `DJ H,S8` | H - HL | H | HL ; PC |
| `DJ L,S8` | L - HL | L | HL ; PC |
| `SYS I8` | — - — | H/L | HL ; HL (stack)/PC |
| `EI` | — - — | — | — ; IEF |
| `DI` | — - — | — | — ; IEF |
| `RETI` | H/L - HL | H/L | HL ; HL (stack)/PC |

### Native Instruction Notes

- **Reads/Writes/Clobbers notation**: see [How to read the Native Instruction Table](#how-to-read-the-native-instruction-table) for column definitions and a worked `CMP B,I8` example.
- **Stack operations in the table:** For `PUSH R16`, the **Reads** column lists the two bytes of the 16-bit register that is pushed as a single word. The `; R16 (stack)` side effect in the **Clobbers** column means the value is duplicated onto that register's independent 16-bit stack. For `POP R16`, the **Writes** column lists the two bytes that are updated when the popped 16-bit word is loaded back into the register, and the **Clobbers** column lists the affected parent pair. `PUSHA`/`POPA` do the same for all four pairs at once.
- **Stack operation semantics** (`PUSH`/`POP`/`SWAP`/`PICK`/`STOW`): see [Register Stacks](#register-stacks) and the [PUSH](#push-r16)/[POP](#pop-r16)/[SWAP](#swap-r16)/[PICK](#pick-r16i8)/[STOW](#stow-r16i8) instruction subsections.
- **J/CC condition codes**: `LE`, `GT`, `LT`, `GE` (signed), `LEU`, `GTU`, `LTU`/`CS`, `GEU`/`CC` (unsigned), `EQ`/`Z` (equal), `NE`/`NZ` (not equal). All read F to evaluate the condition.
- **LIO/LCO**: Assert IO or CODE signal respectively during the memory access.
- **LCO** has no store form (only load).
- **Retired plain `LIO`/`LCO` spellings (2026-11-13, lco-step):** `LIO T,(BC)`, `LIO T,(DE)`, `LIO T,(HL)`, `LIO (BC),T`, `LIO (DE),T`, `LIO (HL),T`, `LCO T,(BC)`, `LCO T,(DE)` and `LCO T,(HL)` are **not native** and have no opcode. They survive only as compiler-internal pseudo-accesses (the RC8 backend expands them in its text pass, `rc8ExpandPlainByteAccesses`, before emitting) and as `motorrc8` synthesized source (the stepped cell plus `ADD R16,-1`, 2 instructions / 3 bytes); `sdasrc8` rejects them by policy. The native cells are the stepped `LIO T,(R16+)`, `LIO (R16+),T` and `LCO T,(R16+)` rows above; `LIO T,(FT)` and `LCO T,(FT)` are the two non-stepping exception cells.
- **DJ** decrements the register first, then tests the *decremented register* for zero — it never reads the flags, so `DJ F` touches `F` only as its counter operand, not as a condition source. The register is listed in the **Writes** column because it is always modified; `PC` is listed after `;` in the **Clobbers** column because it may be modified.
- **reti** takes PC from the **HL register** (`PC <- HL`), then pops the HL stack (restoring the HL value and rebalancing the ring), then resumes the previous interrupt mode. The pseudocode in the [RETI](#reti) subsection (`PC <- HL` / `Pop HL stack`) and the RTL docs are the authority: the popped cell is **not** the PC source.

---

## Synthesized Instructions

`motorrc8` — the project assembler (`asmotor/xasm/rc8/`, the firmware toolchain's assembler) — generates these convenience forms as safe sequences of native instructions with no unintended side effects. Use of synthesized instructions is encouraged — they produce the same machine code as the expanded form but yield shorter, more readable source.

**"Synthesized" in this document means synthesized by `motorrc8`.** The RC800 has two assemblers, and only one of them synthesizes:

- `motorrc8` (the project assembler) expands the forms in this section. It is the assembler the firmware build and the [Instruction Set](#instruction-set) sections use.
- `sdasrc8` (the SDCC assembler used by the RC8 compiler backend, `sdcc/sdas/asrc8/`) is **strictly native by policy**. It rejects every synthesized spelling in this section with a diagnostic naming the native code to write instead.

Measured: `ld ft,$1234`, `push bc/de`, `sub bc,1`, `ld/eq t,1`, `neg bc` and `jal label` all assemble under `motorrc8` and all fail under `sdasrc8`. When checking this reference against the SDCC assembler, those rejections are not documentation bugs — the division is deliberate: `motorrc8` expands, `sdasrc8` does not.

**Cycle counting**: each synthesized instruction expands to the number of native instructions listed in its "Expands To" column. Every native instruction costs 4 cycles. When counting cycles or instructions per loop iteration, count the *expanded* form, not the source form — for example, the plain `LD C,(FT)` is one source instruction but two native instructions (`LD C,(FT+)` + `ADD FT,-1` = 8 cycles), while the stepped `LD C,(FT+)` is a single native instruction (4 cycles).

### Synthesized Instruction Table

Instructions synthesized by `motorrc8` into sequences of native instructions. The **Reads** column uses the same `r8/r8/... - r16/r16/...` notation as the native table. The **Writes** column lists the registers the spelling leaves changed — an 8-bit register name, or a 16-bit pair where the whole pair is written — and the **Clobbers** column is its parent-pair closure. Both are **net** effects, taken after the whole expansion: a transient step that the spelling walks back is not listed. Non-register side effects (stack state, `PC`) are appended after `;` in the Clobbers column.

#### Immediate Loading

| Instruction | Reads | Writes | Clobbers | Expands To |
|---|---|---|---|---|
| `LD FT,I16` | — - — | F/T | FT | Two `LD` instructions; optimized for FT (see below) |
| `LD BC,I16` | — - — | B/C | BC | `LD B, high` / `LD C, low` |
| `LD DE,I16` | — - — | D/E | DE | `LD D, high` / `LD E, low` |
| `LD HL,I16` | — - — | H/L | HL | `LD H, high` / `LD L, low` |

For `LD FT, i16`, `motorrc8` optimizes based on the immediate value:
- `LD FT, $00xx` → `LD T, xx` / `EXT` (3 bytes)
- `LD FT, $xxxx` where both bytes equal → `LD T, xx` / `LD F, T` (3 bytes)
- All other values → `LD F, high` / `LD T, low` (4 bytes)

#### Arithmetic with Immediates (SUB)

Native `SUB` supports only register-to-register. These forms are synthesized by expanding to `ADD` with a negated immediate. They do **not** set F flags — only `CMP` and `TST` set flags.

| Instruction | Reads | Writes | Clobbers | Expands To |
|---|---|---|---|---|
| `SUB F,I8` | F - FT | F | FT | `ADD F, -i8` |
| `SUB T,I8` | T - FT | T | FT | `ADD T, -i8` |
| `SUB B,I8` | B - BC | B | BC | `ADD B, -i8` |
| `SUB C,I8` | C - BC | C | BC | `ADD C, -i8` |
| `SUB D,I8` | D - DE | D | DE | `ADD D, -i8` |
| `SUB E,I8` | E - DE | E | DE | `ADD E, -i8` |
| `SUB H,I8` | H - HL | H | HL | `ADD H, -i8` |
| `SUB L,I8` | L - HL | L | HL | `ADD L, -i8` |
| `SUB FT,S8` | F/T - FT | F/T | FT | `ADD FT, -s8` |
| `SUB BC,S8` | B/C - BC | B/C | BC | `ADD BC, -s8` |
| `SUB DE,S8` | D/E - DE | D/E | DE | `ADD DE, -s8` |
| `SUB HL,S8` | H/L - HL | H/L | HL | `ADD HL, -s8` |
| `SUB FT,I16` | F/T - FT | F/T | FT | `ADD FT, -i16` (further expanded) |
| `SUB BC,I16` | B/C - BC | B/C | BC | `ADD BC, -i16` (further expanded) |
| `SUB DE,I16` | D/E - DE | D/E | DE | `ADD DE, -i16` (further expanded) |
| `SUB HL,I16` | H/L - HL | H/L | HL | `ADD HL, -i16` (further expanded) |

#### 16-bit ADD with Immediate

| Instruction | Reads | Writes | Clobbers | Expands To |
|---|---|---|---|---|
| `ADD FT,I16` | F/T - FT | F/T | FT | `ADD FT, s8` if it fits; otherwise split into low-byte and high-byte adjustments |
| `ADD BC,I16` | B/C - BC | B/C | BC | `ADD BC, s8` if it fits; otherwise split into low-byte and high-byte adjustments |
| `ADD DE,I16` | D/E - DE | D/E | DE | `ADD DE, s8` if it fits; otherwise split into low-byte and high-byte adjustments |
| `ADD HL,I16` | H/L - HL | H/L | HL | `ADD HL, s8` if it fits; otherwise split into low-byte and high-byte adjustments |

#### NOT

| Instruction | Reads | Writes | Clobbers | Expands To |
|---|---|---|---|---|
| `NOT T` | T - FT | T | FT | `XOR T, $FF` |
| `NOT FT` | F/T - FT | F/T | FT | `XOR T, $FF` / `NOT F` |

#### Jump and Link with Immediate

| Instruction | Reads | Writes | Clobbers | Expands To |
|---|---|---|---|---|
| `JAL I16` | — - — | H/L | HL ; PC | `LD HL, i16` / `JAL (HL)` |

#### Post-increment Memory Access

A stepped byte access through a **general pointer** (`BC`, `DE`, `HL`) is native when the byte moved is a hub byte; the stepped byte forms through `FT` (`LD R8,(FT+)`, `LD (FT+),R8`) are native too since 2026-11-12; every other step — every 16-bit access — is synthesized by `motorrc8` (see the sections below). **Pre-decrement was retired on 2026-11-12**: stepped accesses only step up, and `(-R16)` / `(-FT)` are operand errors.

**A stepped access advances its pointer by the width of the access**: an 8-bit access by 1, a 16-bit access by 2. Plain `(R16)` / `(FT)` forms leave the pointer unchanged; post-increment `(R16+)` adds the width. Little-endian means the low byte is always accessed first.

**Byte post-increment through a general pointer is native**: `LD T,(R16+)`, `LD (R16+),T`, `LD F,(R16+)` and `LD (R16+),F` over `BC`/`DE`/`HL` are the twelve stepped encodings of the `$10-$1F` block. The data byte is always a hub byte — `T` or `F` — and the stepped pointer is always `BC`, `DE` or `HL`. `FT` as the stepped pointer is illegal there: the byte would land inside the pointer being stepped — the FT-pointer stepped bytes are the separate `$22-$27`/`$2A-$2F` rows, which move general bytes only.

**Target constraint**: the native post-increment byte forms move the hub bytes only. There is no `LD C,(DE+)`, `LD B,(BC+)`, etc. — to step an 8-bit register other than `T`/`F`, use `FT` as the pointer: `LD R8,(FT+)` and `LD (FT+),R8` are native single-byte instructions since 2026-11-12; see [8-bit Memory Access through FT with Post-increment](#8-bit-memory-access-through-ft-with-post-increment).

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `LD T,(BC+)` | B/C - BC | T/B/C | FT/BC |
| `LD T,(DE+)` | D/E - DE | T/D/E | FT/DE |
| `LD T,(HL+)` | H/L - HL | T/H/L | FT/HL |
| `LD F,(BC+)` | B/C - BC | F/B/C | FT/BC |
| `LD F,(DE+)` | D/E - DE | F/D/E | FT/DE |
| `LD F,(HL+)` | H/L - HL | F/H/L | FT/HL |
| `LD (BC+),T` | T/B/C - FT/BC | B/C | BC |
| `LD (DE+),T` | T/D/E - FT/DE | D/E | DE |
| `LD (HL+),T` | T/H/L - FT/HL | H/L | HL |
| `LD (BC+),F` | F/B/C - FT/BC | B/C | BC |
| `LD (DE+),F` | F/D/E - FT/DE | D/E | DE |
| `LD (HL+),F` | F/H/L - FT/HL | H/L | HL |

**A plain byte access is synthesized — through a general pair, through `FT`, and via `LIO`/`LCO` alike.** The plain pair byte loads and stores were retired from the ISA on 2026-11-12 — `$01–$07` are illegal opcodes that take the illegal-instruction fault (`LD T,(FT)` moved out of `$04` to `$29` the same day, so the whole `$00` row except NOP is holes) — and when the FT byte rows gained the step that same day the plain FT forms retired with them. On 2026-11-13 (lco-step) the code-load and I/O byte rows converted in place too, so the plain `LIO`/`LCO` pair spellings retired with them; the hub loads took up residence at the cells they left (`$28`/`$29`), and the interim `$08`/`$09` joined the illegals. `motorrc8` expands the source syntax as the native step plus a walk back:

- `LD T, (R16)` → `LD T, (R16+)` / `ADD R16, -1`
- `LD (R16), T` → `LD (R16+), T` / `ADD R16, -1`
- `LD R8, (FT)` → `LD R8, (FT+)` / `ADD FT, -1`
- `LD (FT), R8` → `LD (FT+), R8` / `ADD FT, -1`
- `LIO (R16), T` / `LIO T, (R16)` / `LCO T, (R16)` → the stepped cell / `ADD R16, -1`
- `LCO T, (FT+)` / `LIO T, (FT+)` → `LCO T, (FT)` / `ADD FT, 1` — the exception cells do not step, so the walk *forward* is synthesized

That is 2 instructions and 3 bytes where the stepped form is 1 and 1, so when the pointer's end value is dead or compensable, write the stepped form. Only six kinds of byte access stay a single instruction: the four no-step cells (the hub-byte loads `LD F,(FT)` at `$28` and `LD T,(FT)` at `$29`, the FT exception cells `LCO T,(FT)` at `$0C` and `LIO T,(FT)` at `$34`) and the stepped forms themselves; a hub byte has no stepped or plain-store form through `FT` (stepping `FT` would clobber the byte being moved), and `LD F,(R16)` / `LD (R16),F` are not offered either — take the native `ld f,(r16+)` and step back when the post-increment shape will do. A conditional plain access (`/CC`) wraps the whole expansion in its skip, so a skipped access skips its walk back too. Neither the step nor the walk back writes `F` when the pointer is a general pair — only `CMP` and `TST` set the flags implicitly. When the pointer is `FT`, both the step and the walk back write the whole 16-bit pointer, whose high half **is** `F`, but the rows are net: in the **plain** load and the **plain** store the walk back lands the pointer on its original value, so `F` returns to the byte it held and the condition codes survive, while the **stepped** load and store (`LD R8,(FT+)`, `LD (FT+),R8`) have no walk back and end one byte on, so the access replaces the condition codes. An access that *moves* `F` (`LD F,(FT)`, a plain hub load) replaces them by definition.

#### 16-bit Memory Loads/Stores through R16

Loading or storing a full 16-bit register pair through a non-FT pointer requires synthesized sequences. The rows are **net**: the plain forms walk the pointer back with `ADD R16,-2`, so they leave `BC`/`DE`/`HL` unchanged; the stepped forms advance it by 2. A plain store's only effect is the memory write; every register is where it was.

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `LD FT,(BC)` | B/C - BC | F/T | FT |
| `LD FT,(DE)` | D/E - DE | F/T | FT |
| `LD FT,(HL)` | H/L - HL | F/T | FT |
| `LD (BC),FT` | F/T/B/C - FT/BC | — | — |
| `LD (DE),FT` | F/T/D/E - FT/DE | — | — |
| `LD (HL),FT` | F/T/H/L - FT/HL | — | — |
| `LD FT,(BC+)` | B/C - BC | F/T/B/C | FT/BC |
| `LD FT,(DE+)` | D/E - DE | F/T/D/E | FT/DE |
| `LD FT,(HL+)` | H/L - HL | F/T/H/L | FT/HL |
| `LD (BC+),FT` | F/T/B/C - FT/BC | B/C | BC |
| `LD (DE+),FT` | F/T/D/E - FT/DE | D/E | DE |
| `LD (HL+),FT` | F/T/H/L - FT/HL | H/L | HL |

**Expansions** (the stepped access advances the pointer by 2 — see [width rule](#post-increment-memory-access); two native steps always leave the pointer two above where they started, which is why the plain forms walk it back):
- `LD FT, (R16+)` → `LD T, (R16+)` / `LD F, (R16+)`
- `LD (R16+), FT` → `LD (R16+), T` / `LD (R16+), F`
- `LD FT, (R16)` → `LD T, (R16+)` / `LD F, (R16+)` / `ADD R16, -2`
- `LD (R16), FT` → `LD (R16+), T` / `LD (R16+), F` / `ADD R16, -2`

The hub halves carry the word: `T` takes the low byte and `F` the high byte, each by a native stepped byte access. The `ADD R16,-2` pointer walk changes only the general pair, not `F`, so the walk itself leaves the condition codes alone. The **load** does not: whether plain or stepped, its high byte lands in `F`, so `LD FT,(R16)` and `LD FT,(R16+)` **replace the condition codes**. A **store** leaves the hub unchanged net — it reads `T` and `F` into memory — so `LD (R16),FT` and `LD (R16+),FT` leave the condition codes as they found them; but `F` is also the high half of the word being stored, so the stored value carries whatever was in `F`. Keep a test on the far side of a load, or re-test.

#### 16-bit Memory Loads/Stores through FT

Loading or storing a full 16-bit register pair through `FT` is also synthesized, and costs more than through a general pair: the native stepped bytes step general pairs, so `FT` has to be *lent* to the data pair. `EXG FT,R16` hands the pointer to `R16` and parks the data in the hub, the two native stepped accesses run through the borrowed pointer, and `EXG FT,R16` returns the stepped pointer and the loaded word (a store keeps its value in `R16` across the swap). The rows are **net**: the plain forms walk `FT` back with `ADD FT,-2` and leave it unchanged; the stepped forms advance it by 2. A plain store's only effect is the memory write; every register is where it was.

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `LD BC,(FT)` | F/T - FT | B/C | BC |
| `LD DE,(FT)` | F/T - FT | D/E | DE |
| `LD HL,(FT)` | F/T - FT | H/L | HL |
| `LD (FT),BC` | F/T/B/C - FT/BC | — | — |
| `LD (FT),DE` | F/T/D/E - FT/DE | — | — |
| `LD (FT),HL` | F/T/H/L - FT/HL | — | — |
| `LD BC,(FT+)` | F/T - FT | F/T/B/C | FT/BC |
| `LD DE,(FT+)` | F/T - FT | F/T/D/E | FT/DE |
| `LD HL,(FT+)` | F/T - FT | F/T/H/L | FT/HL |
| `LD (FT+),BC` | F/T/B/C - FT/BC | F/T | FT |
| `LD (FT+),DE` | F/T/D/E - FT/DE | F/T | FT |
| `LD (FT+),HL` | F/T/H/L - FT/HL | F/T | FT |

**Expansions (for BC/DE/HL through FT indirect;** a stepped access advances the borrowed pointer by 2 — see [width rule](#post-increment-memory-access)**):**
- `LD R16, (FT+)` → `EXG FT,R16` / `LD T, (R16+)` / `LD F, (R16+)` / `EXG FT,R16`
- `LD (FT+), R16` → `EXG FT,R16` / `LD (R16+), T` / `LD (R16+), F` / `EXG FT,R16`
- `LD R16, (FT)` → `EXG FT,R16` / `LD T, (R16+)` / `LD F, (R16+)` / `EXG FT,R16` / `ADD FT, -2`
- `LD (FT), R16` → `EXG FT,R16` / `LD (R16+), T` / `LD (R16+), F` / `EXG FT,R16` / `ADD FT, -2`

The low byte is always accessed first (little-endian): `T` carries it, `F` the high byte. `ADD FT,-2` is not flag-neutral as a register write — `F` is the high half of `FT`, so the adjustment writes it — but the rows are net: in the **plain** load and the **plain** store the walk back lands the pointer on its original value, so `F` ends holding the byte it held before the access and the condition codes survive. The **stepped** load and store have no walk back: `FT` finishes two bytes on, its high half becomes the high byte of the new address, and the access replaces the condition codes. The direction does not change that split: the general pair carries the word in either direction, and `FT` holds the pointer. Keep a test on the far side of a stepped FT word access, or re-test.

#### 8-bit Memory Access through FT with Post-increment

The native `LD R8, (FT+)` and `LD (FT+), R8` instructions transfer any 8-bit register (B, C, D, E, H, L) through the FT pointer and advance it. The post-increment rows step `FT` as they step the **general pairs**; the **plain** access through `FT` is the synthesized one: `LD R8,(FT)` is the native step followed by `ADD FT,-1`, and likewise for the store (`LD (FT),R8` is `LD (FT+),R8` / `ADD FT,-1`).

The hub bytes are the exception. A load of `F` or `T` through `FT` writes the half of the very pointer it reads, so no step can follow it; a store of `F` or `T` through `FT` has no form at all, plain or stepped, because the data byte and the stepped pointer are the same register. `LD F,(FT+)`, `LD T,(FT+)`, `LD (FT+),F` and `LD (FT+),T` are therefore operand errors, and there is no plain `LD (FT),F` or `LD (FT),T` either. Reach the byte through a general pair instead, where the hub-byte step is a single native instruction.

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `LD B,(FT+)` | F/T - FT | B/F/T | FT/BC |
| `LD C,(FT+)` | F/T - FT | C/F/T | FT/BC |
| `LD D,(FT+)` | F/T - FT | D/F/T | FT/DE |
| `LD E,(FT+)` | F/T - FT | E/F/T | FT/DE |
| `LD H,(FT+)` | F/T - FT | H/F/T | FT/HL |
| `LD L,(FT+)` | F/T - FT | L/F/T | FT/HL |
| `LD (FT+),B` | F/T/B - FT/BC | F/T | FT |
| `LD (FT+),C` | F/T/C - FT/BC | F/T | FT |
| `LD (FT+),D` | F/T/D - FT/DE | F/T | FT |
| `LD (FT+),E` | F/T/E - FT/DE | F/T | FT |
| `LD (FT+),H` | F/T/H - FT/HL | F/T | FT |
| `LD (FT+),L` | F/T/L - FT/HL | F/T | FT |

**Expansions:**
- `LD R8, (FT)` → `LD R8, (FT+)` / `ADD FT, -1`
- `LD (FT), R8` → `LD (FT+), R8` / `ADD FT, -1`

#### LIO with Post-increment

Byte I/O is native in the stepped cells over a general pair (`BC`, `DE`, `HL`); the plain spellings are synthesized as the step plus a walk back. `LIO T,(FT)` (`$34`) is the one native non-stepping byte cell — the loaded byte is `T`, a half of the pointer — and there is no I/O store through `FT` in any shape, plain or stepped, so `LIO (FT),T` and `LIO (FT+),T` are operand errors. Word forms exist only through a general pair. The `IO` access-type signal is asserted through each native step.

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `LIO T,(BC+)` | B/C - BC | T/B/C | FT/BC |
| `LIO T,(DE+)` | D/E - DE | T/D/E | FT/DE |
| `LIO T,(HL+)` | H/L - HL | T/H/L | FT/HL |
| `LIO (BC+),T` | T/B/C - FT/BC | B/C | BC |
| `LIO (DE+),T` | T/D/E - FT/DE | D/E | DE |
| `LIO (HL+),T` | T/H/L - FT/HL | H/L | HL |

**Byte cells are native and stepped** since 2026-11-13 (lco-step): `LIO T,(BC+)` is `$35`, `LIO (BC+),T` is `$31`, and so on — the plain spellings are the synthesized ones (stepped cell plus `ADD R16,-1`). The exception is `LIO T,(FT)` (`$34`): the load writes the half of the pointer it would step, exactly as with `LD`, so that cell never steps and `LIO T,(FT+)` synthesizes as `LIO T,(FT)` / `ADD FT,1`. There is no I/O store through `FT` in any shape.

**Word forms differ from `LD`.** The word is two native stepped byte-I/O accesses through the pair pointer, low byte first, with an `EXG F,T` between them (which also preserves `FT` across a store): 4 instructions post-increment, 5 plain (the plain form walks the pointer back with `ADD R16,-2`). Net, the plain form returns the pointer and the stepped form advances it by two; a word load writes the word into `FT` (so `F` takes the high byte and the condition codes are replaced), while a word store only reads `FT` (so the flags survive). Word forms exist only through a **general pair** (`BC`/`DE`/`HL`); a word form through `FT` is an operand error. The `IO` access-type signal is asserted through each native step.

#### LCO with Post-increment

Byte code loads are native in the stepped cells over a general pair (`BC`, `DE`, `HL`); the plain spellings are synthesized as the step plus a walk back. `LCO T,(FT)` (`$0C`) is the one native non-stepping byte cell — the loaded byte is `T`, a half of the pointer. Word forms exist only through a general pair. `LCO` is load-only (no store form), so `LCO (R16),FT` and its stepped forms are operand errors.

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `LCO T,(BC+)` | B/C - BC | T/B/C | FT/BC |
| `LCO T,(DE+)` | D/E - DE | T/D/E | FT/DE |
| `LCO T,(HL+)` | H/L - HL | T/H/L | FT/HL |

**The byte cell is native and stepped** since 2026-11-13 (lco-step): `LCO T,(BC+)` is `$0D`, `LCO T,(DE+)` is `$0E`, `LCO T,(HL+)` is `$0F`; the plain spellings are synthesized (stepped cell plus `ADD R16,-1`). `LCO T,(FT)` (`$0C`) is the same FT exception as `LIO T,(FT)` — the loaded byte is `T`, half of the pointer — so it never steps, and `LCO T,(FT+)` synthesizes as `LCO T,(FT)` / `ADD FT,1`. The word load forms follow the `LIO` word pattern (two native stepped byte accesses, an `EXG F,T` between them: 4 instructions post-increment, 5 plain); net, the word lands in `FT`, so `F` takes the high byte and the condition codes are replaced. The `CODE` access-type signal is asserted through each native step.

#### Multi-register Stack Operations

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `PUSH BC/DE/HL` | B/C/D/E/H/L - BC/DE/HL | — | — ; BC (stack)/DE (stack)/HL (stack) |
| `POP BC/DE/HL` | — - — | B/C/D/E/H/L | BC/DE/HL ; BC (stack)/DE (stack)/HL (stack) |

**Expansions:**
- `PUSH BC/DE/HL` → `PUSHA` / `POP FT` (push all except FT)
- `POP BC/DE/HL` → `PUSH FT` / `POPA` (pop all except FT)
- `PUSH R16/R16` → individual `PUSH` per listed register
- `POP R16/R16` → individual `POP` per listed register
- `SWAP R16/R16` → individual `SWAP` per listed register

Register lists use `/` to separate registers, e.g., `PUSH FT/HL`, `PUSH BC/DE/HL`.

#### EXG Register-to-Register (not involving T/FT)

Only whole pairs exchange here; a byte-to-byte exchange would have to travel through `T`, and the byte exchange row (`EXG T,R8`) is not part of the instruction set — `$11–$17` are illegal opcodes.

| Instruction | Reads | Writes | Clobbers |
|---|---|---|---|
| `EXG BC,DE` | B/C/D/E - BC/DE | B/C/D/E | BC/DE |
| `EXG BC,HL` | B/C/H/L - BC/HL | B/C/H/L | BC/HL |
| `EXG DE,HL` | D/E/H/L - DE/HL | D/E/H/L | DE/HL |

**Expansions:**
- `EXG R16, R16` → `EXG FT, src` / `EXG FT, dest` / `EXG FT, src` (3-exchange via FT)

A byte swap is spelled with moves — `LD T,B` / `LD B,C` / `LD C,T` exchanges `B` and `C` in three instructions and leaves `T` holding the old `B`.

#### Register-to-Register ALU (via EXG)

`ADD`, `SUB`, `AND`, `OR`, `XOR` and `CMP` natively take only `T` (8-bit) or `FT` (16-bit) as destination. The 16-bit register-to-register forms are synthesized as an exchange thunk, and the 8-bit ones only when the destination is `F`, whose exchange is the native `EXG T,F`; the exchanges restore the operands and the hub register, so nothing besides the documented result is modified.

| Instruction | Reads | Writes | Clobbers | Expands To |
|---|---|---|---|---|
| `ADD/SUB/AND/OR/XOR F,R8` | F/R8 - FT/R8 | F | FT | `EXG F,T` / `OP T,src` / `EXG F,T` |
| `ADD/SUB R16,R16` (dest ≠ FT) | R8/R8 - R16/R16 | dest R16 | dest pair | `EXG dest,FT` / `OP FT,src` / `EXG dest,FT` |
| `CMP F,R8` | F/R8 - FT/R8 | F | FT | `EXG F,T` / `CMP T,src` |
| `CMP R16,R16` (dest ≠ FT) | R8/R8 - R16/R16 | F | FT | `PUSH dest` / `EXG FT,dest` / `CMP FT,src` / `LD T,dest.lo` / `POP dest` |

A byte destination other than `F` (`ADD B,D`, `CMP E,H`, …) is an operand error, with or without synthesis: its expansion needed `EXG T,R8`, which is out of the instruction set. Spell it through the hub by hand — `LD T,B` / `ADD T,D` / `LD B,T`, or `EXG FT,BC` / `ADD T,D` / `EXG FT,BC` when the destination is a pair's low byte and the hub must survive.

- When the source is the hub register (`ADD F,T`, `SUB DE,FT`, `CMP BC,FT`), the middle instruction reads the destination instead — it holds the pre-exchange hub value after the first exchange.
- `AND`, `OR` and `XOR` are 8-bit instructions, so they have no 16-bit forms.
- `CMP R16,R16` costs 5 instructions (20 cycles) and uses one pair-stack slot transiently (push/pop are balanced, even in the conditional form). When FT is free, the native `CMP FT,R16` after `LD FT,dest` is cheaper; prefer it in cycle-critical code. The expansion saves the destination's high byte on the pair stack because CMP destroys `F`, and carries the hub's low byte in the destination's low byte across the exchange.
- `CMP` sets the comparison flags in `F` exactly as the native form does; the other ALU forms never touch `F`.
- `CMP F,R8` is the one exception: the destination is the flags register itself, so the closing exchange would carry the fresh flags out of `F`. It expands to just `EXG F,T` / `CMP T,src` and leaves `T` holding the old `F` value.

**Self-operations** (`OP X,X`) collapse to a direct expansion instead of the thunk; byte doubling (`ADD B,B`) is the exception that stays an error, since doubling a byte needs the byte exchange:

| Instruction | Writes | Expands To | Notes |
|---|---|---|---|
| `ADD F,F` | F | `EXG F,T` / `ADD T,T` / `EXG F,T` | doubling |
| `ADD R16,R16` | dest R16 | `EXG` / `LS FT,1` / `EXG` | doubling |
| `SUB X,X`, `XOR X,X` | X | `LD X,0` (16-bit via the immediate-load synthesis) | |
| `AND X,X`, `OR X,X` | — | *(nothing)* | assembler warns — likely a typo |
| `CMP X,X` | F | `LD F,$02` | assembler warns; the result is statically equal (FLAGS_EQ) |

#### Template Synthesized Instructions

The following cannot be fully enumerated as they apply to any instruction or any valid register combination:

| Syntax | Expands To | Notes |
|---|---|---|
| `INST/CC operands` | `J/!CC,@+n` / `INST operands` | Any native instruction + any CC. `J/CC` itself is native — it is the primitive used to synthesize these forms. |
| `J/CC (R16)` | `J/!CC,@+2` / `J (R16)` | 10 CCs × 4 R16 = 40 permutations |
| `PUSH R16/R16` | Individual `PUSH` per register | Any subset of FT, BC, DE, HL (15 combos) |
| `POP R16/R16` | Individual `POP` per register | Any subset of FT, BC, DE, HL (15 combos) |
| `SWAP R16/R16` | Individual `SWAP` per register | Any subset of FT, BC, DE, HL (15 combos) |

**Conditional execution:** Any instruction can be made conditional by appending `/CC`. `motorrc8` emits a native `J/!CC` (inverted condition) that skips the instruction if the condition is not met. For example, `LD/EQ T, 1` becomes `J/NE, @+2` / `LD T, 1`. The special form `J/CC (R16)` expands to `J/!CC, @+2` / `J (R16)`. For a conditional absolute long jump, `JAL/CC label` needs no preloaded register; it clobbers HL only when taken.

### Synthesized Instruction Notes

- **Expansion**: Each synthesized instruction expands to a safe sequence of native instructions with no unintended side effects. The exact expansion may vary based on assembler optimizations.
- **SUB synthesized forms**: Do **not** set F flags — only `CMP` and `TST` set flags.
- **Post-increment**: The pointer register is modified as a side effect of the synthesized sequence.
- **INST/CC**: The `!CC` is the inverse condition (for example, `EQ` → `NE`, `LT` → `GE`).
- **Self-operations**: `AND X,X` and `OR X,X` warn and emit nothing; `CMP X,X` warns and emits `LD F,$02`.

---

## Practical Tips and Common Idioms

Core syntax and assembler conventions are in [Quick Start](#quick-start). This section focuses on usage patterns and idioms.

### Conditional Execution — `INST/CC`
Any instruction can be made conditional by appending `/CC`. `motorrc8` emits a `J/!CC` that skips the instruction when the condition is not met.

| Pattern | Expands To | Use Case |
|---------|-----------|----------|
| `LD/GTU C,T` | — - — ; `J/LEU/@+2`/`LD C/T` | — - — ; Unsigned max: `C = max(C, T)` |
| `LD/LTU C,T` | — - — ; `J/GEU/@+2`/`LD C/T` | — - — ; Unsigned min: `C = min(C, T)` |
| `LD/EQ T,1` | — - — ; `J/NE/@+2`/`LD T/1` | — - — ; Conditional assignment |
| `INC/NE T` | — - — ; `J/EQ/@+2`/`INC T` | — - — ; Conditional increment |

This is the preferred idiom for single-instruction conditionals — it avoids branching overhead and is more compact than a full if-then-else.

### DJ — Decrement-Then-Test

`DJ R8, label` decrements the register **first**, then tests for zero — load the exact iteration count (no pre-decrement). For the full pseudocode, nested-DJ idiom for counts > 256, and the canonical loop pattern, see [DJ R8, s8](#dj-r8-s8).

### DJ Jump-to-End Trick
When the first iteration seeds a running value (max, min, accumulator, etc.), you can avoid pre-decrementing the counter and checking for empty or length=1 by jumping directly to the `DJ` instruction at the bottom. `DJ` decrements first, so with count=1 it decrements to 0 and exits immediately — no out-of-bounds access, no flag manipulation needed:

```
        ld      b,count          ; B = length (exact count, no adjustment)
        ; ... set up pointer (e.g. DE) ...
        ; ... process first element, seed running value ...
        j       .loop_end        ; jump straight to DJ
.loop
        ; ... process next element, update running value ...
.loop_end
        dj      b,.loop          ; DJ handles length=1 naturally
        ; ... extract result ...
```

See the [Examples](#examples) section below for concrete, fully-commented implementations (max, sum, popcount, sort, recursion, stack-pointer manipulation, etc.).

### H and L as Loop Counters

H and L are the preferred registers for `DJ` loop counters. Because HL is callee-saved, the callee must PUSH/POP HL anyway. Using H or L as the counter means the `PUSH`/`POP` that preserves HL also preserves the remaining iterations — no extra save/restore overhead for the counter itself.

This is especially valuable when T is used as an input parameter or scratch register, and BC/DE are occupied with pointers or accumulators.

```
        ; T = count, BC = pointer
        push    bc/de/hl
        ld      h,t             ; counter in H (preserved by push/pop hl)
.loop
        ld      t,(bc+)         ; T is scratch — safe to clobber
        ; ... process T ...
        dj      h,.loop         ; H decrements, preserved across any calls
        pop     hl/de/bc
        j       (hl)
```

When both H and L are needed (e.g., nested loops), they can each hold a counter independently since `DJ` operates on the 8-bit register without affecting the other byte of HL.

#### Splitting H/L Between Counter and Accumulator

The same independence lets H and L serve two *different* roles at once: one half as the `DJ` loop counter, the other half as a single-byte running value (max, min, running total's low byte, etc.). Since HL is pushed/popped as a pair regardless, this fits an entire "scan array, track one running value" function into just `PUSH BC/HL` / `POP HL/BC` — no `DE` needed at all:

```
        ; T = length, BC = pointer
        push    bc/hl

        ld      h,t             ; H = loop counter = length
        ld      t,(bc+)         ; T = arr[0]
        ld      l,t             ; L = running value, seeded from arr[0]
        j       .loop_end       ; DJ jump-to-end trick handles length=1

.loop
        ld      t,(bc+)         ; T = arr[i]
        cmp     t,l             ; F <- Flags[T - L]
        ld/gtu  l,t             ; L = T if T > L (unsigned) — running max

.loop_end
        dj      h,.loop

        ld      t,l             ; T = return value

        pop     hl/bc
        j       (hl)
```

This combines three idioms — DJ jump-to-end, H/L as counter, and `INST/CC` conditional assignment — into a minimal-register-pressure scan loop. Prefer this pattern over reaching for `DE` whenever a function needs exactly one loop counter and one accumulator alongside a pointer parameter.

### SUB Does Not Set Flags
`SUB R8, i8` is synthesized as `ADD R8, -i8`, which does **not** set the F register flags. Only `CMP` and `TST` set flags. If you need to test the result of a subtraction, use `CMP` instead.

### Zero-Initialization
`LD FT, 0` is synthesized by `motorrc8` as `LD T, 0` / `EXT` (3 bytes total), sign-extending the zero in T into F. This is the most compact way to clear FT.

### PUSH/POP FT as a One-Instruction Temporary

`PUSH FT` / `POP FT` is the most compact way to hold a single byte across a few instructions when no other register is free. Although `FT` is caller-saved, it is still a valid operand for the stack instructions. Use it as a temporary in short regions where no comparison or other `FT`-clobbering operation occurs between the save and the restore. A common use is swapping two bytes through memory.

### Pointer-Based Subranges

For routines that walk a byte array, represent subranges as pointer pairs (`start`, `end`) rather than base-plus-index. This avoids the repeated `FT = base + index` address computations required by the T/FT hub and keeps the inner loop compact. Recursive divide-and-conquer algorithms naturally accept pointer bounds, which also simplifies parameter passing.

### Stepped Byte Walks: Keep the Cursor in BC/DE/HL

The stepped byte block steps the *general* pairs in hardware, so a byte walk through `BC`, `DE` or `HL` is one instruction per byte (`ld t,(bc+)`, 4 cycles), and a hub-byte word walk is two (`ld ft,(bc+)`). A **plain** (non-stepping) byte through a general pair costs two instructions and three bytes (`ld t,(bc)` is `ld t,(bc+)` / `add bc,-1`, 8 cycles), and the plain byte through `FT` costs the same (`ld b,(ft)` is `ld b,(ft+)` / `add ft,-1`) — so when the pointer's end value is dead or compensable, write `(r16+)` and skip the walk back. The native byte step through `FT` is one instruction (`ld b,(ft+)`), a word costs four (the `EXG FT,R16` borrow dance), and the hub bytes cannot be stepped through `FT` at all. Keep the cursor in a callee-saved pair while walking and let the hub carry the value being moved; if a routine receives its pointer in `FT`, `exg ft,bc` hands it to a pair for one instruction (and `exg ft,bc` again hands it back, stepped). See [Post-increment Memory Access](#post-increment-memory-access).

### SWAP FT as Dual Accumulator

`SWAP FT` exchanges the full 16-bit FT register with the next entry on the FT stack, effectively giving you two working accumulators in the FT domain. This is useful when BC and DE are both occupied as pointers and a second scratch value is needed. `PUSH FT` first creates the second slot, then `SWAP FT` alternates between the two values. Remember that `SWAP FT` clobbers both F and T — extract any byte you need to keep (via `LD R8,T` or `LD R8,F`) before swapping.

```
        ; FT = acc_a (incoming), DE = seed for acc_b
        push    ft              ; stack[1] = acc_a, FT = acc_a
        ld      ft,de           ; FT = acc_b
        ; FT = acc_b, stack[1] = acc_a

        swap    ft              ; FT = acc_a, stack[1] = acc_b
        add     ft,bc           ; FT = acc_a + BC
        swap    ft              ; FT = acc_b, stack[1] = acc_a + BC
        add     ft,de           ; FT = acc_b + DE

        ; Collect: FT = acc_b + DE, stack[1] = acc_a + BC
        swap    ft              ; FT = acc_a + BC, stack[1] = acc_b + DE
        ld      de,ft           ; DE = acc_a + BC
        pop     ft              ; FT = acc_b + DE, stack cleaned
```

This fits two independent 16-bit running values into the FT register and its stack, leaving BC and DE free for pointer duty. Avoid this pattern when a comparison or other F-writing instruction appears between swaps — the flags will be destroyed by the next `SWAP FT`.

### EXG Techniques

Native `EXG` swaps `T` with `F`, or `FT` with any 16-bit pair. `motorrc8` synthesizes `EXG R16,R16` for any two pairs with a 3-exchange through `FT`. There is no byte exchange through `T`: exchanging two bytes routes through `T` with `LD`, or through a pair exchange when the bytes are the low halves of a pair.

**3-exchange via FT**: swap any two non-FT pairs by routing through FT. FT is restored:

```
        ; swap BC and DE (FT restored)
        exg     ft,bc          ; FT=oldBC, BC=oldFT
        exg     ft,de          ; FT=oldDE, DE=oldBC
        exg     ft,bc          ; FT=oldFT, BC=oldDE
```

**EXG vs LD**: `EXG` swaps (both values preserved). `LD` through the hub copies (source preserved, destination overwritten, 2 instructions). Swapping two bytes takes three `LD`s — `LD T,B` / `LD B,C` / `LD C,T`, which leaves `T` holding `B`'s old value. Use an exchange when you need to reorganize values without losing either; use a copy when you only need the destination.

**Register permutation — cycle technique**: any permutation of the three pairs decomposes into disjoint cycles. A k-cycle `(r1 r2 r3 ... rk)` (r1 gets rk's value, r2 gets r1's, etc.) executes in k+1 exchanges by streaming values through FT. The first exchange parks FT's original value in r1; subsequent exchanges deposit each carried value into the next register; the final exchange with r1 restores FT:

```
        ; Cycle (BC DE HL): BC gets HL, DE gets BC, HL gets DE
        ; Before: FT=x, BC=b, DE=d, HL=h
        exg     ft,bc          ; FT=b,  BC=x    (park FT's original in BC)
        exg     ft,de          ; FT=d,  DE=b    (stream b into DE)
        exg     ft,hl          ; FT=h,  HL=d    (stream d into HL)
        exg     ft,bc          ; FT=x,  BC=h    (stream h into BC, restore FT)
        ; After:  BC=h, DE=b, HL=d, FT=old FT
```

k registers, k+1 exchanges, FT restored. A 2-cycle `(BC DE)` is the 3-exchange swap above. Arbitrary permutations chain disjoint cycles sequentially — FT restores after each cycle, so they compose cleanly. Bytes cycle the same way with `LD` instead of `EXG`, at the same k+1 instructions: `LD T,B` / `LD B,C` / `LD C,T` swaps `B` and `C` and leaves `T` holding `B`'s old value.

**Byte reorganization within FT**: `EXG F,T` is native — it swaps the two bytes of FT. Use it for byte-by-byte 16-bit operations without saving to another register:

```
        ; 16-bit AND: FT &= BC (byte by byte)
        and     t,c            ; T = T & C (low byte)
        exg     f,t            ; F = low result, T = old F (high byte)
        and     t,b            ; T = T & B (high byte)
        exg     f,t            ; F = high result, T = low result
        ; FT now contains the 16-bit AND result
```

**Swap FT:FT' with BC:BC'**: exchange the top two entries of the FT stack with the top two of the BC stack, using six native instructions:

```
        ; Before: FT=a, FT'[1]=a'  |  BC=b, BC'[1]=b'
        swap    ft              ; FT=a'
        exg     ft,bc           ; FT=b, BC=a'
        swap    ft              ; FT=a, FT'[1]=b
        swap    bc              ; BC=b', BC'[1]=a'
        exg     ft,bc           ; FT=b', BC=a
        swap    ft              ; FT=b, FT'[1]=b'
        ; After:  FT=b, FT'[1]=b'  |  BC=a, BC'[1]=a'
```

See [`examples/exg_techniques.md`](examples/exg_techniques.md) for fully traced examples.

### Four Independent Stacks as Scratch Space

The FT, BC, DE, and HL stacks are fully independent 16-bit word stacks. While BC, DE, and HL are primarily used for callee-saved register storage, each stack can serve as independent scratch space. `PUSH BC` does not affect the DE or HL stacks, so you can use one stack as a temporary buffer, another for parameter passing, and still another for loop counters — all without interfering. `PICK R16,i8` gives O(1) indexed reads and `STOW R16,i8` O(1) indexed writes into any of the four stacks (the index is an immediate, and the access touches no other register), and `LCR` can read or write the stack pointer directly for bulk rewind or depth queries. When data-segment memory is scarce, the register stacks are a natural place to park intermediate values that do not need to survive a function return.

### Stepped FT accesses for pointer walks

The stepped FT forms `LD R8,(FT+)` and `LD (FT+),R8` (native, one byte each since 2026-11-12) are the natural way to walk a buffer through FT: the access and the advance are one instruction, and the pointer ends where the next access begins.

```
        ; Load two consecutive bytes into B and C, FT left ready for the next
        ld      b,(ft+)         ; B = mem[FT],  FT = FT + 1
        ld      c,(ft+)         ; C = mem[FT],  FT = FT + 2
```

The plain spellings `LD R8,(FT)` / `LD (FT),R8` survive as source syntax but are **synthesized** (stepped access plus `ADD FT,-1`, 3 bytes) — reach for them only when the pointer genuinely must stand still; that walk back is the one thing the plain spelling buys over the native step. Loading into T (`LD T,(FT)`, `$29`) or F (`LD F,(FT)`, `$28`) is the plain hub-byte load: single instruction, FT unchanged as a stored value — but writing T or F rewrites that half of FT, so the pointer pair is destroyed either way. For the full list of destinations, see the `LD R8,(FT+)` rows in the Native Instruction Table.

### Anti-Patterns: Do and Don't

#### Don't: Push result after a binary stack operation

Because the register IS the stack top (see [Register-Stack Architecture](#register-stack-architecture)), binary operations leave the result in the register, which is already the stack top. Adding `PUSH FT` after the operation duplicates the result — the stack ends up one entry deeper than it should be.

**Anti-pattern:**
```
        ld      bc,ft        ; BC = b (TOS)
        pop     ft           ; FT = a (2nd)
        add     ft,bc        ; FT = a + b
        push    ft           ; WRONG: duplicates result, stack: [..., a+b, a+b]
```

**Correct:**
```
        ld      bc,ft        ; BC = b (TOS)
        pop     ft           ; FT = a (2nd)
        add     ft,bc        ; FT = a + b (TOS), stack: [..., a+b]
```

The only time `PUSH FT` is correct after an operation is when the operation is meant to *preserve* the original TOS (e.g., computing a value while keeping the stack unchanged). For standard `( a b -- result )` semantics, no push is needed.

#### Don't: Load via T when the FT pointer must survive

**Anti-pattern:**
```
        ld t,(ft)
        ld b,t
```

**Why it's wrong:** `LD T, (FT)` overwrites `T`, which is the low byte of the `FT` pair. If `FT` is being used as a pointer, this destroys the pointer. The direct-looking `LD R8, (FT)` keeps it: it is *synthesized* — the native stepped load plus `ADD FT,-1`, so 2 instructions, 3 bytes and 8 cycles. The `T` route is 2 instructions, 2 bytes and 8 cycles, so it saves one byte but leaves the pointer's low half holding the loaded value.

**Preferred:**
```
        ld b,(ft)      ; B = *(FT), FT pointer preserved
```

The native `LD R8, (FT+)` family (`00101rrr`) steps the pointer as it loads: `$28`/`$29` are the non-stepping hub-byte cells (`LD F,(FT)` / `LD T,(FT)`), and `$2A–$2F` are the six general bytes. The plain `LD R8, (FT)` spelling adds `ADD FT,-1`, so it preserves the pointer's value. Reserve `LD T, (R16)` for cases where `R16` is not `FT` and the byte must land in `T` — and if the pointer is allowed to advance, take the native `LD T, (R16+)` instead: one instruction where the plain form is two.

When you need two consecutive bytes through `FT` and the pointer may advance, take the native step twice — 2 native instructions, 2 bytes, 8 cycles:
```
        ld      b,(ft+)         ; B = *(FT), FT += 1
        ld      c,(ft+)         ; C = *(FT), FT += 1 (the original FT+1)
```

The plain spelling costs 5 native instructions, 8 bytes and 20 cycles: each `LD R8,(FT)` is `LD R8,(FT+)` / `ADD FT,-1` (2 instructions, 3 bytes), and the explicit `ADD FT,1` between them is one more instruction (2 bytes, 4 cycles). It also leaves `FT` one byte on, not where it started. If `FT` must end where it began, add `ADD FT,-2` to the stepped pair (3 instructions, 4 bytes, 12 cycles); the plain pair plus a final `ADD FT,-1` is 6 instructions, 10 bytes and 24 cycles.

This is especially useful after computing a target address in `FT` where `T` held intermediate data that has already been consumed (e.g., `SUB T,1` to compute an offset, then `LD C,(FT)` to read the value at that address — synthesized, so the pointer's value survives).

#### Don't: Attempt any direct register-to-register transfer without T or FT

**Anti-pattern:**
```
        ld      de,bc           ; ILLEGAL — no such instruction exists
        ld      c,b             ; ILLEGAL — no such instruction exists
        ld      e,d             ; ILLEGAL — no such instruction exists
```

**Every register transfer must involve `T` (8-bit) or `FT` (16-bit).** There is no opcode for moving data between any two other registers. For the canonical `T`/`FT` routing code patterns (e.g., `LD T,B` / `LD C,T`, or `LD FT,BC` / `LD DE,FT`), see the [Register Transfer](#register-transfer) section and [The T Hub](#the-t-hub) in Quick Start.

This is a common gotcha when copying a pointer from a callee-saved register to a scratch register. The assembler will not silently accept `LD DE, BC` — it is an illegal instruction.

### Callee-Saved Discipline

When writing a function that may call other functions, remember:
- **Must save/restore**: BC, DE, HL (callee-saved).
- **No save needed**: FT (caller-saved, always assumed destroyed).
- **No save needed**: F and T (part of caller-saved FT).
- **Must save/restore the containing pair**: if you modify B or C, you have modified BC; if you modify D or E, you have modified DE; if you modify H or L, you have modified HL. Save and restore the 16-bit pair, not the individual byte.

A practical approach: if you need BC for pointer arithmetic but must preserve it, save and restore BC around the work with push/pop.

### Optimizations

#### Eliminate redundant accumulator round-trips

When computing an offset that is already in T, avoid copying it to another register just to subtract. Operate on T directly when the original value has already been consumed. See the [Register Transfer](#register-transfer) section for the full T/FT hub rule.

```
        ; Before: 3 instructions to compute count-1 in E
        ld      d,t             ; D = count
        sub     d,1             ; D = count - 1
        ld      t,d             ; T = count - 1
        ld      e,t             ; E = count - 1

        ; After: 2 instructions — subtract in-place on T
        sub     t,1             ; T = count - 1
        ld      e,t             ; E = count - 1
```

This pairs well with the `LD R8, (FT)` form: after `SUB T,1` the low byte of FT is the offset, and `LD R8, (FT)` reads through the computed address without needing T to hold the result. It is a synthesized spelling — `LD R8,(FT+)` / `ADD FT,-1`, 2 instructions, 3 bytes, 8 cycles — that restores FT; if the pointer may advance, the native `LD R8,(FT+)` is one instruction.

### Recursion Patterns

#### Saving Parameters Across Recursive Calls

A parameter passed in T must be saved in a callee-saved register (B, C, D, E, H, or L) before the first recursive call, so it can be recovered to compute further arguments:

```
        ; T = n, need fib(n-1) and fib(n-2)
        ld      b,t             ; save n in callee-saved B
        sub     t,1
        jal     fibonacci       ; FT = fib(n-1)
        push    ft              ; save fib(n-1)
        ld      t,b             ; restore n
        sub     t,2
        jal     fibonacci       ; FT = fib(n-2)
```

B is preferred because it is part of BC (already pushed/popped at function boundaries), so no extra save/restore overhead.

#### Saving Multiple Parameters with PICK

When a recursive routine needs more than one parameter preserved across a recursive call, the independent register stacks are the cleanest storage. Push the parameter register, then retrieve it with a single `PICK` at the known depth. For example, after pushing `BC` and `DE` at function entry, `PICK BC,1` restores the saved `BC`, and `PICK DE,1` restores the saved `DE`, both without disturbing the stack and without clobbering anything else — FT, the return register, survives both retrievals.

#### POP vs SWAP for Stack Retrieval

`POP R16` increments the stack pointer and loads the new top into the register. This retrieves a stacked value **and** cleans up the stack in one instruction — preferred over `SWAP` followed by `POP` to discard the swapped-out entry:

```
        ; stack: [fib(n-1)], FT = fib(n-2)
        ld      bc,ft           ; BC = fib(n-2)
        pop     ft              ; FT = fib(n-1), stack cleaned
        add     ft,bc           ; FT = fib(n-1) + fib(n-2)
```

```
        ; Anti-pattern: swap then pop to discard
        ld      bc,ft           ; BC = fib(n-2)
        swap    ft              ; FT = fib(n-1), stack: [fib(n-2)]
        add     ft,bc           ; FT = fib(n-1) + fib(n-2)
        pop     ft              ; discard fib(n-2) — extra instruction
```

#### Stack Discipline in Recursive Functions

Every `PUSH FT` must have a matching `POP FT` before the function returns. A missed pop leaks one stack entry per call frame, which accumulates and eventually causes stack overflow. The reverse error is sneakier: an extra pop underflows **silently** and turns the next push into an overflow fault far from the bug (see [Overflow and Underflow](#overflow-and-underflow)). A practical rule: count pushes and pops in the recursive path — they must match.

#### Check Base Cases Before Pushing Callee-Saved Registers

If a recursive function has a trivial base case, test it before pushing callee-saved registers. The leaf path can then return after saving only the return address. Pushing `BC`, `DE`, and other callee-saved registers only when recursion is actually needed avoids unnecessary stack traffic and keeps the fast path compact.

#### Commutative Operations Avoid Double-Swap

When combining two values where one is on the stack and one is in FT, save FT first, then `POP` the stacked value. Do not `SWAP` to reorder operands for a commutative operation like `ADD`:

```
        ; stack: [a], FT = b
        ld      bc,ft           ; BC = b
        pop     ft              ; FT = a
        add     ft,bc           ; FT = a + b  (same as b + a)
```

The double-swap pattern (`SWAP FT; LD BC,FT; SWAP FT; ADD FT,BC`) reverses the operands of `ADD` unnecessarily — addition is commutative, so the reversal wastes an instruction.

## Examples

Concrete, fully-commented implementations of common patterns and idioms live in the [`examples/`](examples/) directory. Each file documents the algorithm, register allocation rationale, and the full source with inline comments.

| Example | File | Demonstrates |
|---|---|---|
| Max of an array | [`u8_max.md`](examples/u8_max.md) | DJ jump-to-end trick; H/L split between counter and running value; `INST/CC` conditional assignment |
| Sum of u8 array into u16 | [`sum_u8_array.md`](examples/sum_u8_array.md) | 16-bit accumulator in DE with FT as scratch add register; zero-extension via `LD F,0` |
| Multiprecision add | [`add_mp.md`](examples/add_mp.md) | F-as-carry-lane pattern; source added to destination in place; in-out pointers in BC/DE; two 16-bit adds per byte; `PUSH BC` / `POP BC` saves the destination pointer around scratch reuse; `LD (BC+),T` store-and-advance in one native step; carry extracted via `LD T,F` / `LD L,T` |
| Bubble sort | [`bubble_sort_u8.md`](examples/bubble_sort_u8.md) | Nested DJ loops (H outer, L inner); saving the base pointer on the BC stack around an inner loop that clobbers C |
| Quicksort | [`quicksort_u8.md`](examples/quicksort_u8.md) | Recursion with callee-saved stack frames; `PICK` to recover saved base/count; `LD R8,(FT)` (synthesized: the native step plus `ADD FT,-1`) to load pivot without clobbering T; FT stack to preserve intermediate values across recursive calls |
| Recursive Fibonacci | [`fibonacci.md`](examples/fibonacci.md) | Saving parameters in callee-saved B across calls; `PUSH FT`/`POP FT` to stack intermediate results; `SWAP`/`POP` idiom for retrieval |
| Population count (PICK table) | [`popcount_array.md`](examples/popcount_array.md) | **Stale since 2026-11-05** — the `PICK`/`STOW` index became an immediate, so the file's runtime-indexed table lookup is no longer expressible and the example needs a different algorithm; the old technique it documents is `PICK` as an O(1) lookup table, building a 16-entry table on the DE stack, nibble splitting, and the break-even analysis vs. the naive per-bit loop |
| LCR stack pointer manipulation | [`lcr_stack_pointer.md`](examples/lcr_stack_pointer.md) | Reading/writing register stack pointers via `LCR`; bulk discard/rewind in 3 instructions; stack depth query |
| Nibble to ASCII hex | [`nibble_to_hex.md`](examples/nibble_to_hex.md) | `INST/CC` conditional add; `'0'` base offset + conditional 7 for 'A'-'F' shift; no callee-saved registers needed |
| setjmp/longjmp via LCR | [`setjmp_longjmp.md`](examples/setjmp_longjmp.md) | Saving/restoring all 4 register stack pointers via `LCR`; `PUSH HL` to capture return address; PUSH-duplicate survival across `LD C,i8` clobbering; `ADD T,1` to compensate for prologue pushes contaminating `SP_FT`, `SP_BC`, `SP_HL`; `PUSH FT`/`POP FT` to save the buffer pointer across the `SP_BC` restore (since `LD C,i8` clobbers `Stack[SP_BC]` at the restore point) |
| Computed branch via FLAGS table | [`computed_branch.md`](examples/computed_branch.md) | 256-entry `FLAGS_*` dispatch table in code space; `LCO T,(FT)` lookup; `LD F,T` flag injection; `J/CC` chain with most-specific-first ordering; disjoint-range opcode dispatch where a value table cannot branch and a `CMP` cascade bloats |
| RPN stack machine (Forth-like) | [`rpn_stack_machine.md`](examples/rpn_stack_machine.md) | **Stale since 2026-11-05** — the `PICK`/`STOW` index became an immediate, so the dynamic-depth words (`n@`, `pick`) are no longer expressible, though the static `PICK FT,n` forms remain valid; still demonstrated: FT stack as Forth data stack, `PUSH FT` = `dup`, `POP FT` = `drop`, `SWAP FT` = `swap`, BC as second-operand holding cell, operand pattern for all binary operations, and the full token-based interpreter dispatch |
| Stack parameter passing | [`stack_params.md`](examples/stack_params.md) | HL stack parameter spillover; caller push order with NO slot (`JAL` writes the RA into the HL register); callee `PUSH HL` / swap-pop parameter access; epilogue to save result and restore return address; nested call handling |
