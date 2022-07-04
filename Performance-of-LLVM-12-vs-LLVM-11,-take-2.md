[commmit](https://github.com/laurynas-biveinis/unodb/commit/7bea5e7b5ca54b40ab9dd25a487f2fee310464ba)

Filtered for `unodb::db`:
* `micro_benchmark_key_prefix`: 2% speedup (`unpredictable_get_shared_length`) to 6% speedup (`unpredictable_prepend_key_prefix`)

Filtered for `unodb::olc_db`:
* `micro_benchmark_key_prefix`: 2% slowdown (`unpredictable_get_shared_length`) to 1% speedup (`unpredictable_cut_key_prefix`)