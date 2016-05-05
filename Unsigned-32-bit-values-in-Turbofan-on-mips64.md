There are `CheckedLoad` and `CheckedStore` operators in Turbofan that checks if the index/offset is within [0, length] range. On mips64 all the arithmetic instruction produce a signed 64-bit value even if they operate on 32-bit parameters, like `addu`. So if a
```
Node* base = m.PointerConstant(reinterpret_cast<byte*>(buffer) - pseudo_base);
Node* offset = m.Int32Add(m.Int32Constant(MAX_INT), mInt32Constant(1));
Node* len = m.Parameter(1);
Node* node = m.AddNode(machine.CheckedLoad(MachineType::Int32()), base, offset, len);
```
Turbofan code emitted then the offset will be a `0xffffffffnnnnnnnn` value on mips64 which causes an invalid address when added to `base` (`base` is a 64-bit pointer so the register containing the computed `offset` must be added with `dadd`).

Ben Titzer wrote in this topic:
It's an invariant preserved by all arithmetic. The offset may be computed by
some 32-bit arithmetic elsewhere. On x64 and arm64, all 32-bit arithmetic
instructions clear the upper bits of the destination register. We even have
assertions to catch cases where it does not hold.
...
Since there are no hardware instructions that do 32-bit arithmetic and zero the
upper bits, I recommend staying with this approach which masks the offsets in
the checked loads/stores. They should be far less frequent than arithmetic.