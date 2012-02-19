Welcome to the v8 for mips wiki.

A port of the Google V8 Javascript engine to the MIPS architecture. We have the support of the Google V8 team and our code has been accepted into the official V8 repository. 

Google V8 release branches 3.7 and later fully support MIPS.

However, the MIPS development takes place here. The Google V8 bleeding_edge branch is sometimes broken for MIPS, as we port and upstream changes corresponding to their latest work. Sometimes it takes a few days for these commits to land. If you need the very latest build, you should probably get it here.

A recent change that has not been upstreamed to Google yet, is support for Loongson processors, on the loongson-dev branch. We hope to have this upstreamed to Google for their 3.9 release.

Here are some links to help you get started, this first set is general v8 background:

* [[Building Google v8]]

* [[Javascript and v8 design resources]]

The following links are v8mips specific:

* [[Building v8 for mips]]

* [[Building v8 for mips with GYP]]

* [[MIPS instruction set and v8]]

* [[Intro to v8mips code generation]]

* [[Debugging mips v8]]

* [[Branch descriptions and git usage convention]]

* [[Submitting changes upstream to Google]]


Here are some current testing and benchmark results:

* [[Test suite results on simulator]]
* [[Test suite and benchmark results on Sigma 8654 board]]
* [[Comparison Benchmarks]]
* [RT-RK Buildbot for V8 MIPS](http://www.rt-rk.com/mips-buildbot/)
* [Buildbot results (old)](https://github.com/paul99/v8m-rb/wiki/RTRK-Buildbot-results)

