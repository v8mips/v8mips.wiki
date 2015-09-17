    diff --git a/build/toolchain.gypi b/build/toolchain.gypi
    index 2163171..f9fc45b 100644
    --- a/build/toolchain.gypi
    +++ b/build/toolchain.gypi
    @@ -356,6 +356,9 @@
                   ['ld_r_path!=""', {
                     'ldflags': ['-Wl,--rpath=<(ld_r_path)'],
                   }],
    +              [ 'clang==1', {
    +                'cflags': ['-integrated-as'],
    +              }],
                 ],
               }],
             ],
    @@ -405,7 +408,12 @@
                           'FPU_MODE_FP64',
                         ],
                         'cflags!': ['-mfp32', '-mfpxx'],
    -                    'cflags': ['-mips32r6', '-Wa,-mips32r6'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips32r6'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips32r6'],
                         'ldflags': ['-mips32r6'],
                       }],
                       ['mips_arch_variant=="r2"', {
    @@ -432,7 +440,12 @@
                             'cflags': ['-mfp32'],
                           }],
                         ],
    -                    'cflags': ['-mips32r2', '-Wa,-mips32r2'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips32r2'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips32r2'],
                         'ldflags': ['-mips32r2'],
                       }],
                       ['mips_arch_variant=="r1"', {
    @@ -440,7 +453,12 @@
                           'FPU_MODE_FP32',
                         ],
                         'cflags!': ['-mfp64', '-mfpxx'],
    -                    'cflags': ['-mips32', '-Wa,-mips32'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips32'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips32'],
                         'ldflags': ['-mips32'],
                       }],
                       ['mips_arch_variant=="rx"', {
    @@ -449,7 +467,12 @@
                           'FPU_MODE_FPXX',
                         ],
                         'cflags!': ['-mfp64', '-mfp32'],
    -                    'cflags': ['-mips32', '-Wa,-mips32', '-mfpxx'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips32'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips32', '-mfpxx'],
                         'ldflags': ['-mips32'],
                       }],
                     ],
    @@ -588,7 +611,12 @@
                           'FPU_MODE_FP64',
                         ],
                         'cflags!': ['-mfp32', '-mfpxx'],
    -                    'cflags': ['-mips32r6', '-Wa,-mips32r6'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips64r6'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips32r6'],
                         'ldflags': ['-mips32r6'],
                       }],
                       ['mips_arch_variant=="r2"', {
    @@ -615,12 +643,22 @@
                             'cflags': ['-mfp32'],
                           }],
                         ],
    -                    'cflags': ['-mips32r2', '-Wa,-mips32r2'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips32r2'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips32r2'],
                         'ldflags': ['-mips32r2'],
                       }],
                       ['mips_arch_variant=="r1"', {
                         'cflags!': ['-mfp64', '-mfpxx'],
    -                    'cflags': ['-mips32', '-Wa,-mips32'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips32'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips32'],
                         'ldflags': ['-mips32'],
                       }],
                       ['mips_arch_variant=="rx"', {
    @@ -629,7 +667,12 @@
                           'FPU_MODE_FPXX',
                         ],
                         'cflags!': ['-mfp64', '-mfp32'],
    -                    'cflags': ['-mips32', '-Wa,-mips32', '-mfpxx'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips32'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips32', '-mfpxx'],
                         'ldflags': ['-mips32'],
                       }],
                       ['mips_arch_variant=="loongson"', {
    @@ -638,7 +681,12 @@
                           'FPU_MODE_FP32',
                         ],
                         'cflags!': ['-mfp64', '-mfp32', '-mfpxx'],
    -                    'cflags': ['-mips3', '-Wa,-mips3'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips3'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips3'],
                       }],
                     ],
                   }, {
    @@ -783,12 +831,22 @@
                       }],
                       ['mips_arch_variant=="r6"', {
                         'defines': ['_MIPS_ARCH_MIPS64R6',],
    -                    'cflags': ['-mips64r6', '-mabi=64', '-Wa,-mips64r6'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips64r6'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips64r6', '-mabi=64'],
                         'ldflags': ['-mips64r6', '-mabi=64'],
                       }],
                       ['mips_arch_variant=="r2"', {
                         'defines': ['_MIPS_ARCH_MIPS64R2',],
    -                    'cflags': ['-mips64r2', '-mabi=64', '-Wa,-mips64r2'],
    +                    'conditions': [
    +                      [ 'clang==0', {
    +                        'cflags': ['-Wa,-mips64r2'],
    +                      }],
    +                    ],
    +                    'cflags': ['-mips64r2', '-mabi=64'],
                         'ldflags': ['-mips64r2', '-mabi=64'],
                       }],
                     ],
