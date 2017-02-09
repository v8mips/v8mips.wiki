Soft-float support was removed in April 2013, with the commit ecfa9675a23c1810b2da84ea8544f8e8acb4510a.

In order to build and benchmark V8 with soft-float support, do the following:
1. Checkout 102c5170c2cd06db9b16c307bed4c483dbc1e2a4 (last commit before soft-float support was removed)
2. Get GYP:
`cd build
git clone https://chromium.googlesource.com/external/gyp`
3. Change build/common.gypi to ignore warnings
`diff --git a/build/common.gypi b/build/common.gypi
index a3c9ed0..efe4378 100644
--- a/build/common.gypi
+++ b/build/common.gypi
@@ -98,7 +98,7 @@
 
     'v8_use_snapshot%': 'true',
     'host_os%': '<(OS)',
-    'werror%': '-Werror',
+    'werror%': '-w',
 
     # With post mortem support enabled, metadata is embedded into libv8 that
     # describes various parameters of the VM for use by debuggers. See`