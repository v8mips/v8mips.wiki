Q: What is the difference between branch and branch compact instructions?
T. Here is an example of code that uses branch instructions with delay slot. Rewrite the code using BEQC instruction so that at the end of execution values in a0, a1, a2 are same as in the original example.
```
addiu a0, zero_reg, 0
addiu a1, zero_reg, 10
addiu v0, zero_reg, 0
loop: addu v0, v0, a0
beq a0, a1, loop
addiu a0, a0, 1
```
3. Q: What is the difference between branch and jump instructions?
4. T: The jump destination has moved from 0x4100000c to 0x5100000c. Rewrite the code segments using appropriate instructions in order to reflect this.
```
0x41000000   beq a0, a1, +8
0x41000004   addiu a0, a0, 4
0x41000008   addiu a1, a1, 4
0x4100000c
```
5: Have a look at the code segment bellow. Rewrite it using J instruction instead of JR instruction.
```
0x41000000   lui, a1, 0x4100
0x41000004   ori  a1, 0x2328
0x41000008   jr a1
0x4100000c   nop
```
6. Why we can't use J instruction if destination address of the jump is 0x51002328?
7. What is the difference between Jump and Jump And Link instructions?
7. Here is a sequence of MIPS instructions that performs addition of four numbers. The input parameters are stored in registers a0, a1, a2 and a3 and output is in register v0. Convert this sequence to a procedure. Write a call that calls the procedure but only if all arguments are different from one another.
```
addu v0, a0, a1
addu v0, v0, a2
addu v0, v0, a3
```
8. MIPS Release 2 doesn't have an instruction that loads the current value of program counter. Write a code segment that loads the value of PC to register a0 (hint: BAL instruction). Is it possible to write a code sequence that is smaller than three instructions?
9. Describe the differences between N32 and O32 ABI?
10. Given is the code snippet that calls some subroutine using MIPS64 N64 ABI. Explain what each instruction does in the context of N64. Rewrite the code for MIPS32 O32 ABI.
```
daddiu sp, sp, -16
sd t0, sp(8)
sd t1, sp(0)
mov a0, t0
mov a1, t1
mov a2, s1
mov a3, s2
mov a4, s3
jalr s0
nop
ld t1, sp(0)
ld t0, sp(8)
daddiu sp, sp, 16
```
11. What is FP32 and FP64 floating-point unit mode? Is FPXX a floating-point unit mode?
12. Here is a code snippet. What is the result if the code is executed in FP32 and what is the result if code is executed in FP64. Rewrite the code so it gives the same result regardless of the floating-point unit mode. Please give both ways on how to achieve this (both MTHC1 and using memory location 0(sp))
```
mtc1 f0, a0
mtc1 f1, a1
mtc1 f2, a2
mtc1 f3, a3
add.d f4, f0, f2
mfc1 f4, a0
mfc1 f5, a1
```
13. V8 generated following MIPS assembler for O32 ABI, but unfortunately it fails with a wrong value. The programmer has determined that if he replaces f20 with f18, everything works correctly. Why is that? Fix the bellow code so f20 is used but the error doesn't happen
```
add.d f20, f12, f14
jalr a0
nop
add.d f20, f0, f20
```

14. Two code snippets are given, one is for MIPS32r6 and the other is for MIPS64r6. If the value in register f2 is equal to value in register f0, then a0 should contain 1, otherwise 0. This code works on MIPS32 but fails on MIPS64. Find the error and fix it. Port the change to MIPS32.

```
MIPS32r6                  MIPS64r6
CMP.EQ.S f4, f2, f0       CMP.EQ.S f4, f2, f0
MFC1 a0 ,f4               DMFC1 a0, f4
SRL a0, a0, 31            DSRL32 a0, a0, 31
```
15. What is PIC? What are the main properites of PIC?

16. A code snippets that is used to call C function on MIPS is given bellow. Somebody had an idea to increase it's performance by removing ORI function and putting the offset in the offset part of JIALC function. But after he did it, the program started crashing? Why did this happen?

```
lui	t9,0x7652         lui	t9,0x7653
ori	t9,t9,0xe454      jialc	t9,-7084
jialc	t9,0
```