## Running tests

The test suites can be run on the build host using the simulator, or on target hardware. The target hardware must be running Linux and have Python 2.7 installed .<sup>[1](#fn1)</sup>  The tests can be run under `qemu` if target hardware is not available.

V8 has very thorough test suites. The suites `cctest`, `mjsunit`, `unittests`, `preparser` are part of the repo and are specific to testing V8 (they make internal assumptions about V8.)

### Running tests on build host using simulator

To run all these tests automatically after build use command:

    `make mipsel.release.check -j<x>`
    `make mipsel.optdebug.check -j<x>`

The `optdebug` tests don't take much longer, and do include significantly more internal testing using internal assertions that are not evaluated in release builds. 

Or the specific test suite can be run manually with following lines:

    `tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report cctest`

    `tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report mjsunit`

Optional parameter -j<x> can be used in lines for parallel execution of tests, where is <x> is number of parallel tasks.

Optional parameter `--no-presubmit` is used to skip code-formatting checks.

The parameter `--arch` may be `mipsel` or `mips64el` for little-endian. (The simulator does not support big-endian).

The parameter `--mode` can be `release`, `optdebug`, or `debug`. These should match the mode of the build you have just compiled. They actually just select one of these 3 build variants, which can co-exist. We typically use `optdebug` rather than `debug` for speed. It maybe useful to build `debug` versions occasionally, since they use `-O0`, can are useful for debugging with gdb. But the tests run very slowly.

To make a log file for later analysis:

    `tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report cctest 2>&1 | tee cctest.log`


### Running tests on target board

The easiest way to do this is to either build natively on your board hardware, or to cross-compile on x86 host, and then NFS mount the build directory on your target board. In either case, you will have the build artifacts and all the test sources in the right place so the test runner (run-tests.py) will know where to find everything.

Then you can run the same commands as above on your board: 

    `tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report cctest`

    `tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report mjsunit`

The parameter `--arch` maybe `mipsel` or `mips64el` for little-endian, or `mips` or `mips64` for big-endian. See [[Building v8 for BE with QEMU]] for more on big-endian testing.


### Additional test suites

There are also several external test suites that can be checked out and run. These are pure Javascript tests, and do not make internal assumptions about V8's implementation. This includes the industry standard ECMA-262 tests (in test262).

These are run via the same test runner, but the first time they are run, you must add the `--download-data` option, so the test runner will grab the current version of these suites.

These suites are `test262`, `mozilla`, `webkit`, `benchmarks`.

    `tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report test262`

    `tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report mozilla`

    `tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report webkit`

    `tools/run-tests.py -j8 --arch=mipsel --mode=release --timeout=240 --verbose --time --no-presubmit --report benchmarks`


## Test status files (skip lists)

Each of the tests suites has a `status` file, e.g., `test/mjsunit/mjsunit.status`. This file specifies any tests that are expected to fail, known to timeout, should be skipped, etc. We often refer to this latter feature as the **skip-list**. Tests can be put on the skip-list for all arch's or for specific arches, such as `mips`, `mips64el`, `arm`, etc.

The test-runner reads this file, and will skip the specified tests, or not count the known failures.

The standard practice by the Google V8 team is to put known fails on the skip-list, and create a tracking issue to fix them. In this way, a known-failing test can leave the buildbot green (as long as all other tests pass), and therefore allow us to easily spot new failures if/when they occur.<sup>[2](#fn2)</sup> 

We update the skip-lists in the Google repo for tests that affect all MIPS arch-variants, or more specifically, affect the `mipsel` or `mips64el` simulators, or the `mips` big-endian tests that are on Google's V8 buildbot.

We test many more variants and many more tests suites on the internal bots at MIPS, so we take the further step of modifying the skip-lists _locally_ for our internal buildbots, and creating github issues here in this repo for those tests.

------

<a name="fn1">1</a>: It is also possible to run the tests remotely, where the test-runner is on a host, and executes the tests via `ssh`. TODO: describe the details.

<a name="fn2">2</a>: It is an anti-pattern to leave a known failing test on the buildbots, making one or more test runs always red. The problem is that you _get used to_ the red, and you assume it is just the one test, and you don't check it daily, and then one day you look and there are 50 failures on that bot. You _must_ get the known fails into issues, and keep the bots green so you quicky spot new fails.
