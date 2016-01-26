### Compile and run C source 

1. Get and build WASM end-to-end: https://github.com/WebAssembly/wasm-e2e.
2. Build V8 for MIPS.
3. Replace d8, natives_blob.bin and snapshot_blob.bin in wasm-e2e/bin, with MIPS binaries.
4. Run /scripts/run.py, according to the instructions on wasm-e2e wiki (https://github.com/WebAssembly/wasm-e2e#running)

### Wasm-e2e components

Components of wasm-e2e can be called separately:

* LLVM compiles C source to .s format.
 
        $ ./bin/wacc -fno-builtin c_file_path -o s_file_path -I .

* s2wasm converts .s to .wast

        $ ./bin/s2wasm s_file_path -o wast_file_path

* sexpr-wasm converts .wast to .wasm

        $ ./bin/sexpr-wasm wast_file_path -o wasm_file_path

To force the execution of particular Turbofan operators, it might be necessary to modify .s and .wast files and avoid LLVM optimizations. For reference on modifying .wast files, see AST semantics: https://github.com/WebAssembly/design/blob/master/AstSemantics.md

### Running wasm in v8 
To run the obtained .wasm file, use 

        $ path_to_mips_d8  --expose-wasm --always-opt [--trace-turbo --trace-turbo-graph --print_code] /test/wasm.js -- path_to_wasm_file

Currently, this produces the error: **ReferenceError: WASM is not defined**. To fix the issue, apply: 
https://github.com/cierniak/wasm-e2e/commit/85cf49f4abe1943be5f591c3c4d9d4b1b40e9be5
