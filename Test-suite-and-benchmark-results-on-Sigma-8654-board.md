Here are the test suite results run on Sigma 8654 board:

|_. Test |_. Expected |_. 10/18|
|_. mjsunit | 493 |_. 455 | 
|_. cctest | 620 |_. 569 | 
|_. mozilla | 1750 |_. 1729 | 
|_. sputnik | 5246 |_. 5241 | 

h2. Performance tests.
|_. Test |_. 10/18 |
|_. sunspider  |_. 11318 | 
|_. v8bench |_.  123 | 


h2. Sunspider details.

<pre><code>

============================================
RESULTS (means and 95% confidence intervals)
--------------------------------------------
Total:                 11318.0ms +/- 212.6%
--------------------------------------------

  3d:                   1796.5ms +/- 0.2%
    cube:                552.8ms +/- 0.4%
    morph:               713.5ms +/- 0.1%
    raytrace:            530.3ms +/- 0.1%

  access:               1296.8ms +/- 0.1%
    binary-trees:         54.0ms +/- 2.4%
    fannkuch:            557.0ms +/- 0.0%
    nbody:               478.5ms +/- 0.2%
    nsieve:              207.3ms +/- 0.4%

  bitops:                995.3ms +/- 0.3%
    3bit-bits-in-byte:   101.8ms +/- 0.8%
    bits-in-byte:        189.5ms +/- 0.5%
    bitwise-and:         329.8ms +/- 0.2%
    nsieve-bits:         374.3ms +/- 0.2%

  controlflow:            62.5ms +/- 1.5%
    recursive:            62.5ms +/- 1.5%

  crypto:                680.5ms +/- 0.4%
    aes:                 345.3ms +/- 0.4%
    md5:                 176.0ms +/- 0.7%
    sha1:                159.3ms +/- 0.5%

  date:                 1965.0ms +/- 0.5%
    format-tofte:        766.5ms +/- 0.4%
    format-xparb:       1198.5ms +/- 0.6%

  math:                 1298.5ms +/- 0.2%
    cordic:              439.8ms +/- 0.5%
    partial-sums:        643.5ms +/- 0.1%
    spectral-norm:       215.3ms +/- 0.4%

  regexp:                446.0ms +/- 0.0%
    dna:                 446.0ms +/- 0.0%

  string:               2777.0ms +/- 0.3%
    base64:              214.5ms +/- 0.4%
    fasta:               574.0ms +/- 0.8%
    tagcloud:            831.5ms +/- 0.4%
    unpack-code:         886.3ms +/- 0.8%
    validate-input:      270.8ms +/- 1.1%

</code></pre>

h2. v8 benchmark details.

<pre><code>

Richards: 110
DeltaBlue: 90.1
Crypto: 66.4
RayTrace: 75.1
EarleyBoyer: 351
RegExp: 67.9
Splay: 368
----
Score (version 5): 123

</code></pre>

