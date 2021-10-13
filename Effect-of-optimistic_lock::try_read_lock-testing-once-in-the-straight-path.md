[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/8cd27c18d52932c113b89df1dcf352291efe02c8), [patch](https://github.com/laurynas-biveinis/unodb/commit/5f9e912eec2d4aefcc7cce13920443c4ae723d67)

All tests filtered for `unodb::olc_db`.

* `micro_benchmark_key_prefix`: 2% slowdown (`unpredictable_get_shared_length`) to 2% speedup (`unpredictable_cut_key_prefix`)
* `micro_benchmark_n4`: 2% slowdown (`full_n4_random_deletes/100`) to 6% speedup (`full_n4_sequential_insert/32768`)
* `micro_benchmark_n16`: 9% slowdown (`grow_n4_to_n16_randomly/20`) to 2% speedup (`shrink_n48_to_n16_randomly/16383`)
* `micro_benchmark_n48`: 0% slowdown (`minimal_n48_tree_random_gets/4`) to 6% speedup (`grow_n16_to_n48_randomly/64`)
* `micro_benchmark_n256`: 3% slowdown (`minimal_n256_tree_random_gets/4`) to 5% speedup (`n256_random_add/64`)

TODO perf stat branch rate