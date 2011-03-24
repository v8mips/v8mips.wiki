There are a few unique characteristics to the mips instruction set and ABI, and these have had significant effect on our implementation of v8 for mips. Some of these are significant architectural features, while others are just small implementation details.

# MIPS Reference Material

Currently on the [[
# Architecture and ABI issues.

## No CPU condition codes.

All info is kept in the register set. Compare instructions set values in registers, and branch instructions test values in registers.

This is encapsulated in v8 macro-assembler Branch() instruction, which generates the appropriate pairs of compare and branch instructions. However this Branch() macro requires passing two additional operands in addition to label and condition: either two registers, or a register and a constant.

So arm code that looks like this:

```c
    __ cmp(r0, r1);
    __ b(lt, label);
```
Will look in mips like this:
```c
    __ Branch(label, lt, a0, a1);
    __ b(lt, label);
```

And that will generate the following mips instructions:
    slt at, a0, a1;           # if (a0 < a1) at = 1 else at = 0;
    bne label, at, zero_reg   # zero_reg is always 0, shorthand mnemnic: bnez label, at
    nop;                      # In branch delay slot, see below.


# Smaller implementation details.