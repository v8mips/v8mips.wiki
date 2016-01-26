
1. Get and build WASM end-to-end: https://github.com/WebAssembly/wasm-e2e.
2. Build V8 for MIPS.
3. Replace d8, natives_blob.bin and snapshot_blob.bin in wasm-e2e/bin, with MIPS binaries.
4. Run /scripts/run.py, according to the instructions on wasm-e2e wiki (https://github.com/WebAssembly/wasm-e2e#running)

### WASM-e2e components
* LLVM compiles C source to .s format
To force the execution of particular Turbofan operators, it might be necessary to modify .s and .wast files. For reference, see AST semantics: https://github.com/WebAssembly/design/blob/master/AstSemantics.md 

To fix the error ReferenceError: WASM is not defined, apply: 
https://github.com/cierniak/wasm-e2e/commit/85cf49f4abe1943be5f591c3c4d9d4b1b40e9be5
