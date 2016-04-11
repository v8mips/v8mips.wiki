## Smi tagging for Garbage Collector safety

A fix CL had to be done for https://codereview.chromium.org/1694833002/ -- MIPS: Support r6 max, min floating point instructions to ensure GC safety (for a stub call ?).
```
__ SmiTag(a0);
__ SmiTag(a3);
...
ToNumberStub stub(masm->isolate());
__ CallStub(&stub);
...
__ SmiUntag(a3);
__ SmiUntag(a0);
```
Enclosing SmiTag()/SmiUntag() code was added to a call of a stub function. From our point of view the tagging/untagging is quite useless (a0 and a3 is not used inside the tagged block -- v8 tests were passed without those instructions). But there was a chromium failure when GC was activated from the code of the ToNumber stub (I guess). The chromium bug:
https://bugs.chromium.org/p/chromium/issues/detail?id=598651

The bugreport:
"This is (without tagging) not GC save. There exists a path (at least on the simulator) to trigger
a GC from ToNumberStub which expects values on the stack to be properly tagged."

A call trace can be found in the last message from Michael Lippautz at
https://codereview.chromium.org/1694833002/