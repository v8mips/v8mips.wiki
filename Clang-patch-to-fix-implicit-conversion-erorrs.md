    diff --git a/src/mips64/cpu-mips64.cc b/src/mips64/cpu-mips64.cc
    index 9c600bf..d5129eb 100644
    --- a/src/mips64/cpu-mips64.cc
    +++ b/src/mips64/cpu-mips64.cc
    @@ -37,7 +37,7 @@ void CpuFeatures::FlushICache(void* start, size_t size) {
       cacheflush(
         reinterpret_cast<intptr_t>(start), reinterpret_cast<intptr_t>(end), 0);
     #else  // ANDROID
    -  int res;
    +  long res;
       // See http://www.linux-mips.org/wiki/Cacheflush_Syscall.
       res = syscall(__NR_cacheflush, start, size, ICACHE);
       if (res) {
    diff --git a/test/cctest/test-assembler-mips64.cc b/test/cctest/test-assembler-mips64.cc
    index 1fe7cfe..e198786 100644
    --- a/test/cctest/test-assembler-mips64.cc
    +++ b/test/cctest/test-assembler-mips64.cc
    @@ -4470,8 +4470,8 @@ uint64_t run_align(uint64_t rs_value, uint64_t rt_value, uint8_t bp) {
       F2 f = FUNCTION_CAST<F2>(code->entry());
     
       uint64_t res =
    -      reinterpret_cast<uint64_t>(CALL_GENERATED_CODE(f, rs_value,
    -                                                        rt_value,
    +      reinterpret_cast<uint64_t>(CALL_GENERATED_CODE(f, (int) rs_value,
    +                                                        (int) rt_value,
                                                             0, 0, 0));
     
       return res;
    @@ -5384,7 +5384,7 @@ uint64_t run_dsll(uint64_t rt_value, uint16_t sa_value) {
       F2 f = FUNCTION_CAST<F2>(code->entry());
     
       uint64_t res =
    -    reinterpret_cast<uint64_t>(CALL_GENERATED_CODE(f, rt_value, 0, 0, 0, 0));
    +    reinterpret_cast<uint64_t>(CALL_GENERATED_CODE(f, (int) rt_value, 0, 0, 0, 0));
     
       return res;
     }
