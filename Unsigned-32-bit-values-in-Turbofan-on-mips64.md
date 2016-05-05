There are `CheckedLoad` and `CheckedStore` operators in Turbofan that checks if the index/offset is within [0, length] range. On mips64 all the arithmetic instruction produce a signed 64-bit value even if they operate on 32-bit parameters, like `addu`. So if a
```
Node* base = m.PointerConstant(reinterpret_cast<byte*>(buffer) - pseudo_base);
Node* offset = m.Int32Add(m.Int32Constant(MAX_INT), mInt32Constant(1));
Node* len = m.Parameter(1);
Node* node = m.AddNode(machine.CheckedLoad(MachineType::Int32()), base, offset, len);
```
Turbofan code emitted then the offset will be a `0xffffffffnnnnnnnn` value on mips64 which causes an invalid address when added to `base` (`base` is a 64-bit pointer so the register containing the computed `offset` must be added with `dadd`).

Ben Titzer wrote in this topic:

"It's an invariant preserved by all arithmetic. The offset may be computed by
some 32-bit arithmetic elsewhere. On x64 and arm64, all 32-bit arithmetic
instructions clear the upper bits of the destination register. We even have
assertions to catch cases where it does not hold.

...

Since there are no hardware instructions that do 32-bit arithmetic and zero the
upper bits, I recommend staying with this approach which masks the offsets in
the checked loads/stores. They should be far less frequent than arithmetic."

I played with introducing TF Uint32Constant() node (a huge proposal CL) but that approach would solve only some part of this problem. And causes an other:
```
m.Branch(m.Word32Equal(m.Word32Xor(m.Int32Constant(0xffffffff), m.Parameter(0)),
                             m.Int32Constant(0)),
               &blocka, &blockb);
```
In this case (`TEST(RunWord32XorInBranch)`) Word32Xor is compiled to mips64 `nor`. Unfor†unately on mips there is no `nor, dnor` 32 and 64 bits instruction pair and nor operates only on 64-bit values (register contents) so the uint32_t `0xffffffff` looks as `0x00000000ffffffff` in a 64 bits register (and the test fails). I made a test .cc program:
```
#include <stdio.h>
#include <inttypes.h>

template <typename T>
T comp(T a, T b) {
    return a ^ b;
}

int main(int argc, char **argv) {
    uint32_t a = 0xffffffff;
    uint32_t b = 0xffffffff;

    printf("calling comp(0x%0x, 0x%0x)\n", a, b);
    uint32_t res = comp(a, b);
    printf("result is: 0x%x\n", res);
    return 0;
}
```
And the compiled assembly code sign extends with `sll	reg,reg,0x0` instructions the uint32_t parameters before executing the xor instruction:
```
   0:	67bdffe0 	daddiu	sp,sp,-32
   4:	ffbe0018 	sd	s8,24(sp)
   8:	03a0f02d 	move	s8,sp
   c:	0080182d 	move	v1,a0
  10:	00a0102d 	move	v0,a1
  14:	00031800 	sll	v1,v1,0x0
  18:	afc30000 	sw	v1,0(s8)
  1c:	00021000 	sll	v0,v0,0x0
  20:	afc20004 	sw	v0,4(s8)
  24:	8fc30000 	lw	v1,0(s8)
  28:	8fc20004 	lw	v0,4(s8)
  2c:	00621026 	xor	v0,v1,v0
  30:	03c0e82d 	move	sp,s8
  34:	dfbe0018 	ld	s8,24(sp)
  38:	67bd0020 	daddiu	sp,sp,32
  3c:	03e00008 	jr	ra
```
IMO we should follow this solution: all the uint32_t input values must be sign-extended to int64_t before executing an operation which don't have 32-bit version (we have addu/daddu but no slt/dslt -- only slt).