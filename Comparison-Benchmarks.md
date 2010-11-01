Arm versus Mips benchmarks on v8, using Sunspider 0.9.1 and v8-Benchmark v6.

* The arm platform is the BeagleBoard, a 500 MHz A8, with 256K L2 cache.

* The mips platform is the Sigma 8564, a 500 MHz 24K, with no L2 cache.

* Both boards are running Linux, and benchmarks are done with standalone version of v8.


On 10/31/10, MIPS is still on an older version of v8, version 2.2.9 from May of 2010.

We will show 3 comparisons:

  1. Latest Arm v8 versus current Mips v8. (Their best with our best).

  2. The same version of v8 (2.2.9) on both, which is closer to a hardware benchmark.

  3. Comparing Arm 2.2.9 v8 with the latest Arm version (2.5.2), to show what gains we hope to achieve on mips via rebasing.


### Latest Arm v8 (2.5.2) versus current Mips v8 (2.2.9)

<pre><code>
============================================      ============================================
RESULTS (means and 95% confidence intervals)      RESULTS (means and 95% confidence intervals)
--------------------------------------------      --------------------------------------------
Total:                 12721.0ms +/- 2.1%         Total:                 11105.0ms +/- 0.1%
--------------------------------------------      --------------------------------------------
                                                  
  3d:                   2493.4ms +/- 3.9%           3d:                   1742.8ms +/- 0.1%
    cube:                660.0ms +/- 1.4%             cube:                539.2ms +/- 0.2%
    morph:              1229.6ms +/- 7.7%             morph:               698.0ms +/- 0.2%
    raytrace:            603.8ms +/- 1.0%             raytrace:            505.6ms +/- 0.3%
                                                  
  access:                946.6ms +/- 2.6%           access:               1207.0ms +/- 0.1%
    binary-trees:         58.4ms +/- 22.6%            binary-trees:         52.8ms +/- 1.1%
    fannkuch:            317.6ms +/- 8.3%             fannkuch:            480.8ms +/- 0.1%
    nbody:               477.4ms +/- 1.9%             nbody:               455.6ms +/- 0.1%
    nsieve:               93.2ms +/- 16.0%            nsieve:              217.8ms +/- 0.3%
                                                  
  bitops:                701.8ms +/- 1.3%           bitops:                952.8ms +/- 0.3%
    3bit-bits-in-byte:    46.8ms +/- 15.2%            3bit-bits-in-byte:    99.2ms +/- 0.6%
    bits-in-byte:        127.4ms +/- 2.4%             bits-in-byte:        188.0ms +/- 0.0%
    bitwise-and:         219.0ms +/- 3.9%             bitwise-and:         307.8ms +/- 0.3%
    nsieve-bits:         308.6ms +/- 3.0%             nsieve-bits:         357.8ms +/- 0.5%
                                                  
  controlflow:            53.4ms +/- 27.0%          controlflow:            62.0ms +/- 0.0%
    recursive:            53.4ms +/- 27.0%            recursive:            62.0ms +/- 0.0%
                                                  
  crypto:                670.0ms +/- 10.3%          crypto:                666.0ms +/- 0.5%
    aes:                 291.2ms +/- 11.9%            aes:                 317.2ms +/- 0.3%
    md5:                 219.0ms +/- 10.2%            md5:                 182.2ms +/- 0.3%
    sha1:                159.8ms +/- 21.9%            sha1:                166.6ms +/- 2.5%
                                                  
  date:                 1746.4ms +/- 1.4%           date:                 1949.6ms +/- 0.3%
    format-tofte:        583.2ms +/- 4.7%             format-tofte:        752.0ms +/- 0.9%
    format-xparb:       1163.2ms +/- 0.4%             format-xparb:       1197.6ms +/- 0.7%
                                                  
  math:                 2184.8ms +/- 6.1%           math:                 1260.2ms +/- 0.1%
    cordic:              368.0ms +/- 15.5%            cordic:              425.2ms +/- 0.2%
    partial-sums:       1645.0ms +/- 6.8%             partial-sums:        625.4ms +/- 0.2%
    spectral-norm:       171.8ms +/- 14.5%            spectral-norm:       209.6ms +/- 0.3%
                                                  
  regexp:                502.0ms +/- 14.3%          regexp:                447.2ms +/- 0.3%
    dna:                 502.0ms +/- 14.3%            dna:                 447.2ms +/- 0.3%
                                                  
  string:               3422.6ms +/- 2.5%           string:               2817.4ms +/- 0.3%
    base64:              140.0ms +/- 19.1%            base64:              187.0ms +/- 0.0%
    fasta:               369.0ms +/- 16.7%            fasta:               561.8ms +/- 0.6%
    tagcloud:           1228.2ms +/- 1.6%             tagcloud:            913.6ms +/- 0.4%
    unpack-code:        1330.8ms +/- 3.2%             unpack-code:         882.8ms +/- 0.2%
    validate-input:      354.6ms +/- 5.1%             validate-input:      272.2ms +/- 2.0%
                                                  
---                                               ---
Richards: 148                                     Richards: 130
DeltaBlue: 104                                    DeltaBlue: 89.8
Crypto: 170                                       Crypto: 98.9
RayTrace: 85.7                                    RayTrace: 62.7
EarleyBoyer: 416                                  EarleyBoyer: 379
RegExp: 65.5                                      RegExp: 55.5
Splay: 125                                        Splay: 149
----                                              ----
Score (version 6): 134                            Score (version 6): 112

</code></pre>



### V8 version 2.2.9 on Arm and Mips

<pre><code>
============================================      ============================================
RESULTS (means and 95% confidence intervals)      RESULTS (means and 95% confidence intervals)
--------------------------------------------      --------------------------------------------
Total:                 16847.2ms +/- 1.9%         Total:                 11105.0ms +/- 0.1%
--------------------------------------------      --------------------------------------------
                                                  
  3d:                   3385.2ms +/- 5.1%           3d:                   1742.8ms +/- 0.1%
    cube:                704.2ms +/- 0.6%             cube:                539.2ms +/- 0.2%
    morph:              2087.2ms +/- 5.1%             morph:               698.0ms +/- 0.2%
    raytrace:            593.8ms +/- 17.1%            raytrace:            505.6ms +/- 0.3%
                                                  
  access:               1130.2ms +/- 3.0%           access:               1207.0ms +/- 0.1%
    binary-trees:         61.2ms +/- 14.5%            binary-trees:         52.8ms +/- 1.1%
    fannkuch:            370.0ms +/- 2.9%             fannkuch:            480.8ms +/- 0.1%
    nbody:               561.8ms +/- 4.9%             nbody:               455.6ms +/- 0.1%
    nsieve:              137.2ms +/- 17.3%            nsieve:              217.8ms +/- 0.3%
                                                  
  bitops:                726.6ms +/- 8.6%           bitops:                952.8ms +/- 0.3%
    3bit-bits-in-byte:    63.0ms +/- 11.9%            3bit-bits-in-byte:    99.2ms +/- 0.6%
    bits-in-byte:        124.0ms +/- 16.4%            bits-in-byte:        188.0ms +/- 0.0%
    bitwise-and:         214.0ms +/- 17.3%            bitwise-and:         307.8ms +/- 0.3%
    nsieve-bits:         325.6ms +/- 13.4%            nsieve-bits:         357.8ms +/- 0.5%
                                                  
  controlflow:            52.0ms +/- 18.7%          controlflow:            62.0ms +/- 0.0%
    recursive:            52.0ms +/- 18.7%            recursive:            62.0ms +/- 0.0%
                                                  
  crypto:                959.0ms +/- 5.8%           crypto:                666.0ms +/- 0.5%
    aes:                 431.0ms +/- 3.2%             aes:                 317.2ms +/- 0.3%
    md5:                 285.0ms +/- 9.5%             md5:                 182.2ms +/- 0.3%
    sha1:                243.0ms +/- 12.1%            sha1:                166.6ms +/- 2.5%
                                                  
  date:                 2978.2ms +/- 1.2%           date:                 1949.6ms +/- 0.3%
    format-tofte:        967.4ms +/- 3.3%             format-tofte:        752.0ms +/- 0.9%
    format-xparb:       2010.8ms +/- 0.7%             format-xparb:       1197.6ms +/- 0.7%
                                                  
  math:                 2734.2ms +/- 2.6%           math:                 1260.2ms +/- 0.1%
    cordic:              416.6ms +/- 14.6%            cordic:              425.2ms +/- 0.2%
    partial-sums:       2160.4ms +/- 2.3%             partial-sums:        625.4ms +/- 0.2%
    spectral-norm:       157.2ms +/- 16.8%            spectral-norm:       209.6ms +/- 0.3%
                                                  
  regexp:                533.0ms +/- 4.1%           regexp:                447.2ms +/- 0.3%
    dna:                 533.0ms +/- 4.1%             dna:                 447.2ms +/- 0.3%
                                                  
  string:               4348.8ms +/- 3.3%           string:               2817.4ms +/- 0.3%
    base64:              189.0ms +/- 16.0%            base64:              187.0ms +/- 0.0%
    fasta:               668.4ms +/- 14.8%            fasta:               561.8ms +/- 0.6%
    tagcloud:           1282.0ms +/- 4.9%             tagcloud:            913.6ms +/- 0.4%
    unpack-code:        1899.0ms +/- 1.0%             unpack-code:         882.8ms +/- 0.2%
    validate-input:      310.4ms +/- 20.2%            validate-input:      272.2ms +/- 2.0%
                                                  
---                                               ---
Richards: 85.1                                    Richards: 130
DeltaBlue: 73.3                                   DeltaBlue: 89.8
Crypto: 85.2                                      Crypto: 98.9
RayTrace: 72.5                                    RayTrace: 62.7
EarleyBoyer: 250                                  EarleyBoyer: 379
RegExp: 55.4                                      RegExp: 55.5
Splay: 75.5                                       Splay: 149
----                                              ----
Score (version 6): 87.8                           Score (version 6): 112
</code></pre>



### Arm version 2.2.4 compared to Arm 2.5.2.

This hints at the potential for future gain in v8 for mips, as we move from current to head of tree.

<pre><code>
============================================      ============================================
RESULTS (means and 95% confidence intervals)      RESULTS (means and 95% confidence intervals)
--------------------------------------------      --------------------------------------------
Total:                 16847.2ms +/- 1.9%         Total:                 12721.0ms +/- 2.1%
--------------------------------------------      --------------------------------------------
                                                  
  3d:                   3385.2ms +/- 5.1%           3d:                   2493.4ms +/- 3.9%
    cube:                704.2ms +/- 0.6%             cube:                660.0ms +/- 1.4%
    morph:              2087.2ms +/- 5.1%             morph:              1229.6ms +/- 7.7%
    raytrace:            593.8ms +/- 17.1%            raytrace:            603.8ms +/- 1.0%
                                                  
  access:               1130.2ms +/- 3.0%           access:                946.6ms +/- 2.6%
    binary-trees:         61.2ms +/- 14.5%            binary-trees:         58.4ms +/- 22.6%
    fannkuch:            370.0ms +/- 2.9%             fannkuch:            317.6ms +/- 8.3%
    nbody:               561.8ms +/- 4.9%             nbody:               477.4ms +/- 1.9%
    nsieve:              137.2ms +/- 17.3%            nsieve:               93.2ms +/- 16.0%
                                                  
  bitops:                726.6ms +/- 8.6%           bitops:                701.8ms +/- 1.3%
    3bit-bits-in-byte:    63.0ms +/- 11.9%            3bit-bits-in-byte:    46.8ms +/- 15.2%
    bits-in-byte:        124.0ms +/- 16.4%            bits-in-byte:        127.4ms +/- 2.4%
    bitwise-and:         214.0ms +/- 17.3%            bitwise-and:         219.0ms +/- 3.9%
    nsieve-bits:         325.6ms +/- 13.4%            nsieve-bits:         308.6ms +/- 3.0%
                                                  
  controlflow:            52.0ms +/- 18.7%          controlflow:            53.4ms +/- 27.0%
    recursive:            52.0ms +/- 18.7%            recursive:            53.4ms +/- 27.0%
                                                  
  crypto:                959.0ms +/- 5.8%           crypto:                670.0ms +/- 10.3%
    aes:                 431.0ms +/- 3.2%             aes:                 291.2ms +/- 11.9%
    md5:                 285.0ms +/- 9.5%             md5:                 219.0ms +/- 10.2%
    sha1:                243.0ms +/- 12.1%            sha1:                159.8ms +/- 21.9%
                                                  
  date:                 2978.2ms +/- 1.2%           date:                 1746.4ms +/- 1.4%
    format-tofte:        967.4ms +/- 3.3%             format-tofte:        583.2ms +/- 4.7%
    format-xparb:       2010.8ms +/- 0.7%             format-xparb:       1163.2ms +/- 0.4%
                                                  
  math:                 2734.2ms +/- 2.6%           math:                 2184.8ms +/- 6.1%
    cordic:              416.6ms +/- 14.6%            cordic:              368.0ms +/- 15.5%
    partial-sums:       2160.4ms +/- 2.3%             partial-sums:       1645.0ms +/- 6.8%
    spectral-norm:       157.2ms +/- 16.8%            spectral-norm:       171.8ms +/- 14.5%
                                                  
  regexp:                533.0ms +/- 4.1%           regexp:                502.0ms +/- 14.3%
    dna:                 533.0ms +/- 4.1%             dna:                 502.0ms +/- 14.3%
                                                  
  string:               4348.8ms +/- 3.3%           string:               3422.6ms +/- 2.5%
    base64:              189.0ms +/- 16.0%            base64:              140.0ms +/- 19.1%
    fasta:               668.4ms +/- 14.8%            fasta:               369.0ms +/- 16.7%
    tagcloud:           1282.0ms +/- 4.9%             tagcloud:           1228.2ms +/- 1.6%
    unpack-code:        1899.0ms +/- 1.0%             unpack-code:        1330.8ms +/- 3.2%
    validate-input:      310.4ms +/- 20.2%            validate-input:      354.6ms +/- 5.1%

---                                               ---
Richards: 85.1                                    Richards: 148
DeltaBlue: 73.3                                   DeltaBlue: 104
Crypto: 85.2                                      Crypto: 170
RayTrace: 72.5                                    RayTrace: 85.7
EarleyBoyer: 250                                  EarleyBoyer: 416
RegExp: 55.4                                      RegExp: 65.5
Splay: 75.5                                       Splay: 125
----                                              ----
Score (version 6): 87.8                           Score (version 6): 134
</code></pre>

Percentage improvement on Arm:  
 
  * *Sunspider    - 24.4%*
  
  * *v8-benchmark - 34.4%*