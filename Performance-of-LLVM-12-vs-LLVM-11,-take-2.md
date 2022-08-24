[commit](https://github.com/laurynas-biveinis/unodb/commit/11199fabcf500523bdf4105d53d59a3adbf79779)

Filtered for `unodb::db`:
* `micro_benchmark_key_prefix`: 2% slowdown (`unpredictable_cut_key_prefix`) to 3% speedup (`unpredictable_prepend_key_prefix`)
* `micro_benchmark_n4`: 1% slowdown (`full_n4_to_minimal_sequential_delete/32768`) to 7% speedup (`n4_full_scan/100`)
* `micro_benchmark_n16`: 11% slowdown (`shrink_n48_to_n16_randomly/64`) to 14% speedup (`full_n16_tree_random_delete/64`)

Filtered for `unodb::olc_db`:
* `micro_benchmark_key_prefix`: 3% slowdown (`unpredictable_leaf_key_prefix_split`) to 3% speedup (`unpredictable_prepend_key_prefix`)
* `micro_benchmark_n4`: 7% slowdown (`full_n4_sequential_delete/32768`) to 0% slowdown (`full_n4_random_insert/32768`)
* `micro_benchmark_n16`: 5% slowdown (`full_n16_tree_random_delete/246000`) to 3% speedup (`shrink_n48_to_n16_randomly/64`)