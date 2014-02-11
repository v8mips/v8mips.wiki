We are early in development of v8 for mips64. This page is just holding bits of info about development, building, and testing.

## Run tests suites faster.

We currently fail a lot of tests, and at the moment, a lot of those are pointer alignment errors. The simulator drops into the internal debugger in this case, which is nice during development, but causes the test runner to time out on these tests. It is very slow. I added a new flag which defaults true, but we can set false when running the test runner, to make these tests just fail fast and exit:

     tools/run-tests.py -j8 --arch=mipsel64 --mode=release --extra-flags="--no-sim-dbg-addr" --timeout=240 --verbose --time --no-presubmit --report mjsunit


     tools/run-tests.py -j8 --arch=mipsel64 --mode=debug --extra-flags="--no-sim-dbg-addr" --timeout=240 --verbose --time --no-presubmit --report mjsunit 2>&1 | tee 0210-mjsd.log
     tools/run-tests.py -j8 --arch=mipsel64 --mode=debug --extra-flags="--no-sim-dbg-addr" --timeout=240 --verbose --time --no-presubmit --report cctest 2>&1 | tee 0210-ccd.log

Here are just the assembler tests which we should run frequently, to ensure the simulator is working right.

     tools/run-tests.py -j8 --arch=mipsel64 --mode=debug --extra-flags="--no-sim-dbg-addr" --timeout=240 --verbose --time --no-presubmit --report cctest/test-assembler-mips