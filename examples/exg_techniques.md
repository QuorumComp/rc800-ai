# EXG Techniques

Native `EXG` swaps `T` with `F` — the only byte exchange — or `FT` with any 16-bit register pair. The assembler synthesizes `EXG R16,R16` for any two pairs; there is no byte exchange through `T`, so byte swaps route through `T` with `LD`. This file uses only native primitives.

## 3-Exchange via FT

Swap any two non-FT pairs by routing through FT. FT is restored at the end:

```
        ; swap BC and DE via FT
        exg     ft,bc          ; FT=oldBC, BC=oldFT
        exg     ft,de          ; FT=oldDE, DE=oldBC
        exg     ft,bc          ; FT=oldFT, BC=oldDE
        ; BC and DE exchanged, FT unchanged
```

`EXG FT,BC` swaps `T`↔`C` **and** `F`↔`B` in one instruction, which is why a pair is the unit of exchange: a pair's low byte is one exchange away from the hub, and its high byte arrives in `F`, which the hub already talks to natively.

## Swapping Bytes

There is no byte exchange through `T`, so a byte swap goes through the pair exchange: `EXG FT,BC` brings both bytes of `BC` to the hub, `EXG F,T` swaps them, and a second `EXG FT,BC` puts them back. Three exchanges, and `T`/`F` end as they started:

```
        ; Initial: T=$10, B=$20, C=$30
        exg     ft,bc          ; T<->C, F<->B
        exg     f,t            ; swap the two hub bytes
        exg     ft,bc          ; T<->C, F<->B
        ; Result:  B=$30, C=$20, T=$10 (T and F restored)
```

When the bytes are low halves of pairs, exchange whole pairs instead and let the `F`↔`B` half of the exchange carry the byte across.

## Register Permutation

Any permutation decomposes into swaps. All examples below use native `EXG` only.

### Cycle BC → DE → HL → BC

BC receives HL's value, DE receives BC's, HL receives DE's. This is a 3-cycle `(BC DE HL)` — it executes in 4 exchanges by streaming values through FT. The first exchange parks FT's original value in BC; subsequent exchanges deposit each carried value into the next register; the final exchange with BC restores FT:

```
        ; Initial: FT=x, BC=$1122, DE=$3344, HL=$5566
        exg     ft,bc          ; FT=$1122, BC=x     (park FT's original in BC)
        exg     ft,de          ; FT=$3344, DE=$1122 (stream $1122 into DE)
        exg     ft,hl          ; FT=$5566, HL=$3344 (stream $3344 into HL)
        exg     ft,bc          ; FT=x,     BC=$5566 (stream $5566 into BC, restore FT)
        ; Result:  BC=$5566, DE=$1122, HL=$3344, FT=x
```

k-cycle = k+1 exchanges. A 2-cycle `(BC DE)` is the 3-exchange swap: `EXG FT,BC; EXG FT,DE; EXG FT,BC`. Arbitrary permutations decompose into disjoint cycles and chain them sequentially — FT restores after each cycle. Bytes cycle the same way with `LD`, at the same k+1 instructions.

### Swap BC and HL via FT

```
        ; Initial: FT=x, BC=$1122, HL=$5566
        exg     ft,bc          ; FT=$1122, BC=x
        exg     ft,hl          ; FT=$5566, HL=$1122
        exg     ft,bc          ; FT=x,     BC=$5566
        ; Result:  BC=$5566, HL=$1122, FT=x (restored)
```

## Byte Reorganization Within FT

`EXG F,T` is native — it swaps the two bytes of FT. Use it to operate on both bytes without saving to another register.

### 16-bit AND (FT &= BC)

```
        ; FT=$ABCD, BC=$1234
        and     t,c            ; T = $CD & $34 = $04 (low byte)
        exg     f,t            ; F=$04, T=$AB (high byte exposed)
        and     t,b            ; T = $AB & $12 = $02 (high byte)
        exg     f,t            ; F=$02, T=$04 (restore order)
        ; FT=$0204
```

### Byte Swap Within FT

```
        ; FT=$ABCD
        exg     f,t            ; FT=$CDAB
```

## Swap FT:FT' with BC:BC'

Exchange the top two entries of the FT stack with the top two of the BC stack. All six instructions are native:

```
        ; Before: FT=$0001, FT'[1]=$0002  |  BC=$0003, BC'[1]=$0004
        swap    ft              ; FT=$0002, FT'[1]=$0001
        exg     ft,bc           ; FT=$0003, BC=$0002
        swap    ft              ; FT=$0001, FT'[1]=$0003
        swap    bc              ; BC=$0004, BC'[1]=$0002
        exg     ft,bc           ; FT=$0004, BC=$0001
        swap    ft              ; FT=$0003, FT'[1]=$0004
        ; After:  FT=$0003, FT'[1]=$0004  |  BC=$0001, BC'[1]=$0002
```

### Trace

| Step | FT | FT'[1] | BC | BC'[1] |
|------|----|--------|----|--------|
| Start | $0001 | $0002 | $0003 | $0004 |
| `SWAP FT` | $0002 | $0001 | $0003 | $0004 |
| `EXG FT,BC` | $0003 | $0001 | $0002 | $0004 |
| `SWAP FT` | $0001 | $0003 | $0002 | $0004 |
| `SWAP BC` | $0001 | $0003 | $0004 | $0002 |
| `EXG FT,BC` | $0004 | $0003 | $0001 | $0002 |
| `SWAP FT` | $0003 | $0004 | $0001 | $0002 |

The pattern alternates `SWAP` and `EXG` to walk both stacks in lockstep, exchanging corresponding entries. The final `SWAP FT` restores correct ordering.

### Trace with 32-bit values

When FT:FT' holds a 32-bit value (high word in FT, low word in FT'), this pattern swaps two 32-bit values between the FT and BC stacks:

```
        ; FT:FT' = $00010002 (high word $0001 in FT, low word $0002 in FT')
        ; BC:BC' = $00030004 (high word $0003 in BC, low word $0004 in BC')
        swap    ft              ; FT=$0002
        exg     ft,bc           ; FT=$0003, BC=$0002
        swap    ft              ; FT=$0001, FT'[1]=$0003
        swap    bc              ; BC=$0004, BC'[1]=$0002
        exg     ft,bc           ; FT=$0004, BC=$0001
        swap    ft              ; FT=$0003, FT'[1]=$0004
        ; FT:FT' = $00030004
        ; BC:BC' = $00010002
```
