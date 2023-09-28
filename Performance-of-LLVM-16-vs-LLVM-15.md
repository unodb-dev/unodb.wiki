[commit](https://github.com/laurynas-biveinis/unodb/commit/6d328b0a61b9f40dd28c6b625a925f66c195218f)

Filtered for `unodb::db`:
* `micro_benchmark_key_prefix`: 2% slowdown (`unpredictable_prepend_key_prefix`) to 0% slowdown (`unpredictable_get_shared_length`)
* `micro_benchmark_n4`: 15% slowdown (`n4_full_scan/65535`) to 3% speedup (`n4_full_scan/100`)
* `micro_benchmark_n16`:
* `micro_benchmark_n48`:
* `micro_benchmark_n256`:

Filtered for `unodb::olc_db`:
* `micro_benchmark_key_prefix`: 0% slowdown (`unpredictable_get_shared_length`) to 1% speedup (`unpredictable_prepend_key_prefix`)
* `micro_benchmark_n4`: 0% slowdown (`shrink_node16_to_n4_sequentially/25`) to 21% speedup (`n4_full_scan/32768`)
* `micro_benchmark_n16`:
* `micro_benchmark_n48`:
* `micro_benchmark_n256`: