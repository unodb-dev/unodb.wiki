[commit](https://github.com/laurynas-biveinis/unodb/commit/6f98d225c29c56d739cca4dcb8cefcc3ba4d5ac0), GCC 10 vs 11.

- `micro_benchmark_key_prefix`: 3% slowdown (`unpredictable_prepend_key_prefix<unodb::db>`) to 2% speedup (`unpredictable_cut_key_prefix<unodb::db>`)

`--benchmark_filter=unodb::db`:
- `micro_benchmark_n4`: 3% slowdown (`minimal_n4_sequential_insert<unodb::db>/16`) to 3% speedup (`full_n4_sequential_insert<unodb::db>/4096`)
- `micro_benchmark_n16`: 23% slowdown (`n16_sequential_add<unodb::db>/64`) to 3% speedup (`full_n16_tree_full_scan<unodb::db>/64`)
- `micro_benchmark_n48`: 7% slowdown (`full_n48_tree_random_delete<unodb::db>/192`) to 3% speedup (`full_n48_tree_full_scan<unodb::db>/4096`)
- `micro_benchmark_n256`: 2% slowdown (`full_n256_tree_sequential_delete<unodb::db>/512`) to 5% speedup (`full_n256_tree_full_scan<unodb::db>/32768`)
