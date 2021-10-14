In the cold OLC algorithm paths, GCC 11 calls `try_read_unlock` instead of inlining it even though it should compile down to a single instruction, saving code size. Try forcing inlining by `__attribute__((always_inline,flatten))`.

