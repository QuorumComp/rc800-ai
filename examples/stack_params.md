# Stack Parameter Passing

Demonstrates the HL stack parameter spillover calling convention. When a function has more parameters than available registers, the excess parameters are pushed onto the HL stack by the caller. The callee accesses them via either the `PICK` strategy (params stay on stack) or the swap-pop strategy (params consumed as accessed), and cleans up the stack in the epilogue.

### Signature

```
f(u8 a, u16 b, u16 c, s8 d, u8 e) → u16 result
```

Five parameters: three fit in registers (T, BC, DE), two spill to the HL stack (d as signed, e as unsigned). The 8-bit param `a` occupies T (making FT unavailable), so `b` and `c` take BC and DE. The return value is 16-bit in FT.

### Register Allocation

| Register | Role | Rationale |
|----------|------|-----------|
| T | Parameter a / scratch accumulator | First 8-bit param; caller-saved; reused for d+e accumulation |
| F | Saved a | High byte of FT; survives swap-pop (only touches HL) |
| B | Part of parameter b | Callee-saved, pushed |
| C | Part of parameter b (low byte) | Callee-saved, pushed; low byte of b |
| D | Saved d+e / DJ counter | Callee-saved; holds intermediate sum, then serves as DJ loop counter |
| E | Part of parameter c (low byte) | Callee-saved; low byte of c |
| FT | Partial sum (a+b+c) / accumulator / result | Caller-saved; holds multiplicand, then product accumulator, then final result |
| HL | Return address / stack access | swap-pop uses HL directly as operand — no register save needed |

### Caller

```
        ; call stack_f(a, b, c, d, e)
        ; registers: T=a, BC=b, DE=c  |  stack: d(s8), e(u8)

        ; NO sacrificial slot: JAL stores the return address into the HL
        ; REGISTER — the stack top is the register, not a cell — so the
        ; caller pushes only the params. The callee's push hl (when its
        ; prologue pushes) materialises the RA cell just below them.

        ; Push stack params in reverse declaration order
        ld      t,e_val
        ld      f,0            ; zero-extend e (u8)
        ld      hl,ft
        push    hl             ; e on HL stack (last param pushed first)

        ld      t,d_val
        ext                    ; sign-extend d (s8)
        ld      hl,ft
        push    hl             ; d on HL stack (first param pushed last)

        ; Load register params.  a goes last: it lives in T, and LD FT,c
        ; clobbers T.
        ld      bc,b_val
        ld      ft,c_val
        ld      de,ft
        ld      t,a_val

        jal     stack_f
        ; FT = result
```

**Stack layout at `JAL` time (the caller's SP = S):**

```
  Stack[S]    = free — the callee's push hl materialises the RA cell here
  Stack[S+1]  = d  (first stack param, pushed last, closest to the RA cell)
  Stack[S+2]  = e  (last stack param, pushed first)
  HL register = the return address (JAL writes the register only; a plain
                register write does not update a stack cell)
```

### Callee — Swap-pop Variant

The swap-pop strategy extracts each parameter and discards it, incrementally cleaning the stack. No `PUSH HL` needed — HL=ret is naturally preserved between each swap-pop.

```
; --
; -- stack_f
; --   stack_f(u8 a, u16 b, u16 c, s8 d, u8 e) → u16
; --   Computes: (a + low(b) + low(c)) * (d + e)
; --
; -- Inputs:
; --   T: a, BC: b, DE: c
; --   HL stack[1]: d (s8, low byte), stack[2]: e (u8, low byte)
; --
; -- Outputs:
; --   FT: (a + low(b) + low(c)) * (d + e) (u16)
; --
        SECTION "stack_f",CODE
stack_f:
        ld      f,t            ; F=a (save before T is reused)
        push    bc/de          ; callee-saved (NOT hl)

        ; Compute (d + e) via swap-pop — use L directly as operand
        ld      t,0            ; T=0, accumulator
        swap    hl             ; HL=d (first param, closest to ret)
        add     t,l            ; T += d (L used directly, no register save)
        pop     hl             ; HL=ret restored, d discarded
        swap    hl             ; HL=e
        add     t,l            ; T += e
        pop     hl             ; HL=ret restored, e discarded
        ld      d,t            ; D=d+e (save in callee-saved for multiply)

        ; Compute (a + b + c) in FT
        ld      t,f            ; T=a (restored from F)
        ld      f,0            ; FT=0:a
        add     t,c            ; T=a+low(b)
        add     t,e            ; T=a+low(b)+low(c); FT=0:(a+b+c)

        ; Multiply: FT * (d+e) → FT via repeated addition
        ld      bc,ft          ; BC=multiplicand (save a+b+c)
        ld      ft,0           ; FT=0 (product accumulator)
        cmp     d,0
        j/z     .mul_end
.mul
        add     ft,bc          ; FT += multiplicand
        dj      d,.mul
.mul_end
        ; FT = result

        ; Epilogue — no slot was pushed and the swap-pops consumed the
        ; params: HL is still the return address and the result is in FT
        pop     de/bc          ; restore callee-saved
        j       (hl)
```

### Callee — `PICK` Variant

The `PICK` strategy reads parameters at fixed indices without discarding them. `PUSH HL` saves the return address, shifting params to index 2+. Each read is a single `PICK HL,nn`. Params remain on the stack for repeated or conditional access. Cleanup happens in the epilogue.

```
f_pick:
        push    hl             ; dup ret; params shift to index 2+
        push    bc/de          ; callee-saved

        pick    hl,2          ; HL=d (first stack param, closest to ret)
        ld      t,l
        ld      d,t            ; D=d

        pick    hl,3          ; HL=e (second stack param, deeper)
        ld      t,l
        ld      e,t            ; E=e
        ; ... params remain on stack for later access ...

        ; ... body: compute result in FT ...

        ; Epilogue — clean up HL stack (no slot: the cells are the RA dup
        ; and the two params)
        push    ft             ; save result
        ld      ft,hl          ; FT=ret
        pop     de/bc          ; restore callee-saved
        pop     hl             ; discard the RA cell (ret dup)
        pop     hl             ; discard d
        pop     hl             ; discard e
        ld      hl,ft          ; HL=ret
        pop     ft             ; FT=result
        j       (hl)
```

For many stack parameters, bulk cleanup via `LCR` is more compact than individual pops:

```
        push    ft             ; save result
        ld      ft,hl          ; FT=ret
        pop     de/bc          ; restore callee-saved
        ld      de,ft          ; DE=ret (save; LCR clobbers FT)
        ld      c,RC8_SP_HL    ; C = SP_HL index
        lcr     t,(c)          ; T = SP_HL
        add     t,3            ; advance past the RA cell, d, e
        lcr     (c),t          ; SP_HL = new value
        ld      ft,de          ; FT = ret (restore from DE)
        ld      hl,ft          ; HL = ret
        pop     ft             ; FT=result
        j       (hl)
```

### Combined Strategy

A function might `PICK` a frequently-accessed parameter and swap-pop the rest:

```
f_combined:
        push    hl             ; dup ret for PICK
        push    bc/de          ; callee-saved

        pick    hl,2          ; HL=d (accessed multiple times in loop)
        ld      t,l
        ld      d,t            ; D=d

        pop     hl             ; discard ret dup, back to swap-pop mode
        swap    hl             ; HL=d (already saved in D)
        pop     hl             ; discard d, HL=ret restored
        swap    hl             ; HL=e
        ld      t,l
        ld      e,t            ; E=e
        pop     hl             ; HL=ret restored, e discarded
        ; ... body uses D repeatedly, E once ...
```

### Notes

**Using HL directly as operand**: between `SWAP HL` and `POP HL`, the parameter sits in HL and can be used directly: `ADD T,L`, `ADD FT,HL`, `LD (BC),L`, `AND T,H`, etc. No register save is needed when the parameter is consumed immediately. This is the primary benefit of swap-pop — it eliminates the intermediate save step. When a parameter must be reused across multiple operations, saving to a callee-saved register byte is still necessary.

**Parameter `a` survival**: `T` is clobbered by swap-pop. Save `a` in F (`LD F,T`) before param extraction — F survives because swap/pop only touches HL. The `PICK` variant is gentler: `PICK HL,nn` touches only HL, so FT survives the parameter reads themselves (the example still routes through `LD T,l` to move the value onward). Both variants therefore leave the parameter in a callee-saved byte (`D`/`E`) rather than in FT.

**Swap-pop mechanics**: `SWAP HL` exchanges HL with `Stack[SP+1]`. The old HL value (ret_addr) is written to `Stack[SP+1]`. `POP HL` advances SP and reloads HL from `Stack[SP]` — which now holds ret_addr. The parameter is available in HL between swap and pop. With no slot this works untouched: at callee entry the first param is at `Stack[SP+1]` and the RA rides in the HL register until the first swap parks it.

**The compilers' convention (ground truth)**: the emitted callees ingest the stack params into their frame and leave them in place; the emitted caller pops them after the return. A five-parameter probe shows the whole shape: the caller pushes e then d — no slot — and pops twice after the `jal`; the framed callee reads the two spilled params with `pick hl,#(F+2+k)` (F = its frame-cell count) and its epilogue pops only the frame cells and the RA cell. The hand-written patterns in this file clean up callee-side instead; at any boundary, caller and callee must agree on one discipline.

**Extension discipline**: `d` is declared `s8` — the caller sign-extends with `EXT`. `e` is declared `u8` — the caller zero-extends with `LD F,0`. The callee reads only the low byte (`L`) for 8-bit params; the high byte is available if sign-extension is needed for arithmetic.

**Signed params and full-word access**: for signed arithmetic that depends on the sign extension, use the full HL word:

```
        swap    hl             ; HL=d=$FFFF (sign-extended)
        add     ft,hl          ; FT += d (full 16-bit, directly)
        pop     hl             ; HL=ret
```

For 8-bit params where only the low byte is needed (e.g., array indexing), `ADD T,L` is sufficient.

**Stack balance**: caller pushes 2 entries (e, d) — no slot: the RA rides in the HL register. Callee pops 2 total for swap-pop (the 2 swap-pops — each pop loads the RA back out of the cell its swap parked it in). PICK variant pushes 1 extra (the RA cell) and pops 3 in the epilogue (RA cell + 2 params). LCR advances by 3. Net: zero. All four register stacks are balanced on return.

### Worked Trace (swap-pop variant)

Assume `a=1, b=$0002, c=$0003, d=-1 (s8, $FF), e=4`. Expected: `(1+low($0002)+low($0003)) * (-1+4) = 6 * 3 = 18`.

**Caller:**
```
   push e:  HL=$0004 (zero-extended), SP_HL decremented
   push d:  HL=$FFFF (sign-extended), SP_HL decremented
   jal stack_f: HL register=ret_addr (no slot pushed — the param cells are untouched)
```

**Callee prologue:**
```
  ld f,t:   F=1 (save a)
  push bc/de:  BC=$0002, DE=$0003 saved on stacks
```

**Swap-pop d (L used directly):**
```
  ld t,0:   T=0 (accumulator for d+e)
  swap hl:  HL=$FFFF (d, sign-extended), Stack[SP+1]=ret
  add t,l:  T=0+$FF=$FF (L used directly as operand)
  pop hl:   HL=ret, SP_HL incremented
```

**Swap-pop e (L used directly):**
```
  swap hl:  HL=$0004 (e), Stack[SP+1]=ret
  add t,l:  T=$FF+4=$03 (low byte; signed wrap: -1+4=3)
  pop hl:   HL=ret, SP_HL incremented
  ld d,t:   D=$03 (save d+e for multiply)
```

**Body:**
```
  a+b+c: T=F(1), LD F,0, T+C(2)+E(3) = 6, FT=$0006
  d+e:   D=$03 (signed: -1+4=3; low-byte wrap gives correct result)
  mul:   ld bc,ft → BC=$0006, ld ft,0 → FT=$0000
         cmp d,0 → not zero, fall through
         iter1: add ft,bc → FT=$0006, dj d → D=2, jump
         iter2: add ft,bc → FT=$000C, dj d → D=1, jump
         iter3: add ft,bc → FT=$0012, dj d → D=0, exit
         FT = 18 ($0012)
```

**Note on signed params**: `ADD T,L` reads only the low byte. For d=-1 ($FF), L=$FF, so T=0+$FF=$FF; adding e=4 next gives $FF+4=$03 — the low-byte wrap happens to produce the correct signed result (-1+4=3). This works whenever the signed sum fits in 8 bits. When the result may exceed 8 bits, use `ADD FT,HL` to incorporate the full sign-extended value.

**Epilogue:**
```
  pop de/bc: BC=$0002, DE=$0003 restored — HL is still ret (no slot pop)
  j (hl):   return — the result ($0012) is already in FT
```

### Nested Call Pattern

When `f` calls another function that uses stack parameters, the inner callee's HL cleanup will discard outer stack entries. Save the outer return address before the inner call:

```
        push    ft             ; save FT
        ld      ft,hl          ; FT=ret (save outer return address)
        ; ... set up inner call params, jal inner ...
        ; If the inner callee consumed its own stack params (the swap-pop
        ; discipline) there is nothing to advance. If it left them in place
        ; (the compilers' convention — the caller pops), advance SP past
        ; them: N cells, no slot:
        ld      c,RC8_SP_HL    ; C = SP_HL index
        lcr     t,(c)          ; T = SP_HL
        add     t,N            ; N = inner stack param count
        lcr     (c),t          ; SP_HL = new value
        ld      hl,ft          ; restore outer ret
        pop     ft             ; restore FT
```
