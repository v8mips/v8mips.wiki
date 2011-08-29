There are a few unique characteristics to the mips instruction set and ABI, and these have had significant effect on our implementation of v8 for mips. Some of these are significant architectural features, while others are just small implementation details.

## MIPS Reference Material

* [[MIPS32r2 instruction set reference|https://github.com/downloads/paul99/v8m-rb/MD00086-2B-MIPS32BIS-AFP-03.01.pdf]]. This is the latest version from MIPS. (More documents available on the following link.)
* [[MIPS documentation site|http://www.mips.com/products/product-materials/processor/mips-architecture/]]  You need to register for the site, but it is quick and painless. There are lots of good documents.
* [[See MIPS Run|http://www.amazon.com/See-MIPS-Run-Dominic-Sweetman/dp/0120884216]] book is an excellent reference.

## Architecture and ABI issues.

### No CPU condition codes.

All info is kept in the register set. Compare instructions set values in registers, and branch instructions test values in registers.

This is encapsulated in v8 macro-assembler Branch() instruction, which generates the appropriate pairs of compare and branch instructions. However this Branch() macro requires passing two additional operands in addition to label and condition: either two registers, or a register and a constant.

So arm code that looks like this:

    __ cmp(r0, r1);
    __ b(lt, &label);

Will look in mips like this:

    __ Branch(&label, lt, a0, Operand(a1));

And that will generate the following mips instructions:

    slt at, a0, a1;            # set-less-than: if (a0 < a1) at = 1 else at = 0;
    bne label, at, zero_reg;   # zero_reg is always 0, shorthand mnemnic: bnez label, at
    nop;                       # In branch delay slot, see below.

The above function signature for Branch() causes mips-specific changes in the arch-independent files jump-target.cc, jump-target-light.cc, and jump-target-light.h.

The lack of condition codes causes issues in v8 code that implicitly pass condition-codes from one code-generation function to another, such as CodeGenerator::GenerateIsObject(), CodeGenerator::GenerateIsRegExp(), etc. We have a method to support this, but it is not as elegant as I would like. 

### Delay slot after branches and jumps.

The instruction _after_ a branch or jump is always executed, regardless of whether the branch is taken or not taken.

These are called "branch-delay slots".

Our macro-assembler fills these slots with a nop, unless the programmer explicitly asks to use it. (But the assembler does not fill delay slots automatically, and use of assembler branch mnemonics without filling delay slots properly has been a source of occasional bugs. We prefer to use macro-assembler Branch() for this reason.)

It is part of our optimization plans to use these delay slots more effectively in v8.

Note that on a conditional branch, the instruction in the delay slot is executed regardless of whether the branch is taken or not, however, if the delay-slot instruction modifies a register that the conditional-branch is testing, the update of the register will happen _after_ the branch-test is performed.

### No pc-relative loads and stores.

Arm uses PC-relative loads to access a constant pool where 32-bit constants (e.g., object pointers) exist in their natural 32-bit state. The v8 ObjectVisitors rely on this to traverse and update these constants.

Since mips does not have PC-relative loads, 32-bit constants are loaded to registers via a pair of instructions, each of which loads 16-bits:

    __ lui(t9, 0xXXXX);      # load upper immediate.
    __ ori(t9, t9, 0xYYYY);  # or immediate.

This pair of instructions is emitted by the li() macro-instruction (load-immediate).

Some of the arch-independent changes to support mips involve adding RelocInfo pointers to some of the ObjectVisitors, so that GC and Serialization code can access and modify pointers encoded in these instruction pairs, using mips routines in class RelocInfo.

### ABI return register.

Arg 0 passed to function in a0, return value comes back in v0, whereas on Arm, both are in r0. (There are occasional 64-bit returns, which use both v0 and v1.)

### ABI argument slots.

The o32 ABI for mips, mandates that for C calling convention, slots for all passed arguments be allocated on the stack when calling a function. Even though the first four arguments are passed in registers a0 thru a3, there are _phantom_ argument slots allocated on the stack. In optimization mode -O0, gcc will write to the stack in these locations. This just adds a bit of confusion to argument passing to C functions. This is mostly hidden in helper functions.

### Branch distance, Trampoline Pool and Branching modes.

Branches in mips have a signed 16-bit offset (measured in words, not bytes) so a branch can go +/- 128K bytes. For branches longer than that (which are frequent in the native reg-exp code, and occasionally occur elsewhere), we use special technique for branching. Code being generated for Branch() macro-assembler function will vary depending on the mode we are in for branching.

We have two different modes:

* _regular-branches_ (where Branch macro-assm generates regular branch instructions).
* _jr-mode_ (where Branch macro-assm function generates following set of instructions).

Instructions generated for a branch in jr_mode:

    Label skip;
    Condition neg_cond = NegateCondition(cond);
    BranchShort(&skip, neg_cond, rs, rt);
    Jr(L, bdslot);
    bind(&skip);

Where BranchShort is the same macro-assm instruction generated for branching in _regular-branches_ mode.
We need this _jr-mode_ to compensate mips branching limitation in cases where we have huge functions (> 1MB of generated code), where branching from one point in the function to the other is impossible to do with regular branches.

This problem was initially solved using trampoline pools that proved to have serious limitations, especially in real-life scenarios (some pages on the web have JavaScript functions that exhaust trampoline pool mechanism).
Switching between _regular-branches_ and _jr-mode_ is done automatically.


####Trampolines
Mips does not use constant pools, so we co-opted the v8 mechanism for arm constant pool emission and blocking for our trampoline pool.

The trampoline pool has been added to the assembler, so long jumps (i.e. those which can not be encoded in branch offset) would be available. It was desirable for us to use the linking/patching system already available with the labels, but therefore we had to emit trampoline pool once the distance from the start (or the end the of the previous trampoline pool) is close to the maximum branch offset. 

The trampoline pool consists of two parts. The first and the main block is a set of unused branches which point to the first instruction after the trampoline pool. If there is a need for long jumps, for instance, to branch from A to B, we first branch from A to the first available branch slot in the pool_1, then we branch to the first available branch slot in the next pool_2 slot, and the last, we branch to a desired code position B.

    ......
    ......
    ..A...
    ......
    pool_1
    ......
    ......
    pool_2
    ......
    ..B...
    ......

####New adaptive mechanism for Branch code generation

In this new implementation, we only emit one trampoline. If code is big enough, so it needs more than one trampoline, than we say that this code is not optimal and we switch to _jr-mode_. And from that point all Branch macro-asm instructions generate code that uses JR macro-assm instruction (it is actually combination of the _lui_, _ori_ and _jr_ assembler instructions), which will always work (however big the branch is). 

This _jr-mode_ approach has one drawback. Code generated with this method is not PIC (position independent code) and thus extra reloc information recording is needed every time Branch instruction is issued. Also, when code is being moved (via garbage collector, or serializer) this _jr_ based Branches need to be patched. This is not the optimal scenario, but it is only triggered for functions that are extremely big, where crucial factor is to survive the code generation, and not to have the most optimal code. 

We added one optimization to this _jr-mode_, where, although we emitted trampoline, if we have branching to a known distance (label is being bound) that is near enough, we will emit regular branch instruction (and thus save unnecessary reloc info recording, etc).