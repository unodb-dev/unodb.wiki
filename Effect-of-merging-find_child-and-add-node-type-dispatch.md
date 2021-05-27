[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/02006c0720e06446fc47475dff4437599040ee1c), [patch commit](https://github.com/laurynas-biveinis/unodb/commit/30a8e44e2df549e31d885def3edcc1f4c798c1bd)

Filtered for `(grow|add).*unodb::db`, except for `micro_benchmark_n4`, filtered for `insert.*unodb::db`:
- `micro_benchmark_n4`: 1% speedup (`full_n4_sequential_insert<unodb::db>/65535`) to 2% speedup (`full_n4_sequential_insert<unodb::db>/100`)
- `micro_benchmark_n16`: 0% to 18% speedup (`n16_sequential_add<unodb::db>/4096`)
- `micro_benchmark_n48`: 3% slowdown (`n48_random_add<unodb::db>/8`) to 2% speedup (`grow_n16_to_n48_sequentially<unodb::db>/64`)
- `micro_benchmark_n256`: 4% slowdown (`n256_sequential_add<unodb::db>/512`) to 5% speedup (`n256_sequential_add<unodb::db>/8`)

Same for `olc_db`:
- `micro_benchmark_n4`: 7% slowdown (`full_n4_random_insert<unodb::olc_db>/32768`) to 2% slowdown (`minimal_n4_sequential_insert<unodb::olc_db>/16`)
- `micro_benchmark_n16`: 0% to 12% slowdown (`n16_random_add<unodb::olc_db>/512`)
- `micro_benchmark_n48`: 0% to 8% slowdown (`n48_random_add<unodb::olc_db>/512`)