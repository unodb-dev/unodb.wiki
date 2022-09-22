[commit](https://github.com/laurynas-biveinis/unodb/commit/0fc911a93486bca1e8c192c3cbe25a54102c4629)

Filtered for `unodb::db`:
* `micro_benchmark_key_prefix`: 1% speedup (`unpredictable_get_shared_length`) to 4% speedup (`unpredictable_prepend_key_prefix`)
* `micro_benchmark_n4`:
* `micro_benchmark_n16`:
* `micro_benchmark_n48`:
* `micro_benchmark_n256`:

Filtered for `unodb::olc_db`:
* `micro_benchmark_key_prefix`: 0% speedup (`unpredictable_get_shared_length`) to 2% speedup (`unpredictable_leaf_key_prefix_split`)
* `micro_benchmark_n4`:
* `micro_benchmark_n16`:
* `micro_benchmark_n48`:
* `micro_benchmark_n256`: