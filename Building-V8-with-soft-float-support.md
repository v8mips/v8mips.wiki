Soft-float support was removed in April 2013, with the commit ecfa9675a23c1810b2da84ea8544f8e8acb4510a.

In order to build and benchmark V8 with soft-float support, do the following:
1. Checkout 102c5170c2cd06db9b16c307bed4c483dbc1e2a4 (last commit before soft-float support was removed)

2. Get GYP:

    `cd build`

   ` git clone https://chromium.googlesource.com/external/gyp`

3. Change build/common.gypi to ignore warnings

    `@@ -98,7 +98,7 @@`

    `-    'werror%': '-Werror',`

    `+    'werror%': '-w',`

4. Set environment variables for toolchain as usual, and run `make mipsel.release`

5. Use memusg https://gist.github.com/netj/526585 to measure memory usage.