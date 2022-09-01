[commit](https://github.com/laurynas-biveinis/unodb/commit/11199fabcf500523bdf4105d53d59a3adbf79779)

Filtered for `unodb::db`:
* `micro_benchmark_key_prefix`: 3% slowdown (`unpredictable_prepend_key_prefix`) to 0% speedup (`unpredictable_cut_key_prefix`)
* `micro_benchmark_n4`: 10% slowdown (`n4_full_scan/100`) to 0% speedup (`minimal_n4_sequential_insert/64`)
* `micro_benchmark_n16`:
* `micro_benchmark_n48`:
* `micro_benchmark_n256`:

Filtered for `unodb::olc_db`:
* `micro_benchmark_key_prefix`: 2% slowdown (`unpredictable_get_shared_length`) to 1% slowdown (`unpredictable_prepend_key_prefix`)
* `micro_benchmark_n4`: 3% slowdown (`n4_full_scan/512`) to 4% speedup (`full_n4_sequential_delete/65534`)
* `micro_benchmark_n16`: 
* `micro_benchmark_n48`:
* `micro_benchmark_n256`: