Effect of replacing `ffs_nonzero` with `__builtin_ctz`:

- On `micro_benchmark_key_prefix --benchmark_filter=unpredictable_get_shared_length<unodb::db>`: 6% improvement
- On `micro_benchmark_n48 --benchmark_filter=add.*unodb::db`: 1% slowdown to 2% improvement