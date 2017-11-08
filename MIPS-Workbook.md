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
4. T: Rewrite this code segment so it uses jump instruction instead of branch instruction
```
0x40000000   beq a0, a1, +8
0x40000004   addiu a0, a0, 4
0x40000008   addiu a1, a1, 4
0x4000000c
```
5: Rewrite the code segment from 4. using j instruction