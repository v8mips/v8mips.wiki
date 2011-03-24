There are a few unique characteristics to the mips instruction set and ABI, and these have had significant effect on our implementation of v8 for mips. Some of these are significant architectural features, while others are just small implementation details.

## MIPS Reference Material

* "See MIPS Run":http://www.amazon.com/See-MIPS-Run-Dominic-Sweetman/dp/0120884216 book is an excellent reference.
* "MIPS documentation site":http://www.mips.com/products/product-materials/processor/mips-architecture/  You need to register for the site, but it is quick and painless. And there are lots of good documents.
* "MIPS32r2 instruction set reference":http://www.cs.cornell.edu/courses/cs3410/2008fa/MIPS_Vol2.pdf. This one is publicly available, but it is *OLD*. Get a current one from MIPS if you can.

## Architecture and ABI issues.

### No CPU condition codes.

All info is kept in the register set. Compare instructions set values in registers, and branch instructions test values in registers.

This is encapsulated in v8 macro-assembler Branch() instruction, which generates the appropriate pairs of compare and branch instructions. However this Branch() macro requires passing two additional operands in addition to label and condition: either two registers, or a register and a constant.

So arm code that looks like this:

```c
    __ cmp(r0, r1);
    __ b(lt, &label);
```
Will look in mips like this:
```c
    __ Branch(&label, lt, a0, Operand(a1));
```

And that will generate the following mips instructions:
    slt at, a0, a1;            # set-less-than: if (a0 < a1) at = 1 else at = 0;
    bne label, at, zero_reg;   # zero_reg is always 0, shorthand mnemnic: bnez label, at
    nop;                       # In branch delay slot, see below.


# Smaller implementation details.