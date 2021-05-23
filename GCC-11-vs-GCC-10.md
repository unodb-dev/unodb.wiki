[commit](https://github.com/laurynas-biveinis/unodb/commit/6f98d225c29c56d739cca4dcb8cefcc3ba4d5ac0), GCC 10 vs 11.

- `micro_benchmark_key_prefix`: 3% slowdown (`unpredictable_prepend_key_prefix<unodb::db>`) to 2% speedup (`unpredictable_cut_key_prefix<unodb::db>`)

`--benchmark_filter=unodb::db`:
- `micro_benchmark_n4`: 3% slowdown (`minimal_n4_sequential_insert<unodb::db>/16`) to 3% speedup (`full_n4_sequential_insert<unodb::db>/4096`)

OUTDATED
- `micro_benchmark_node16`: 15% slowdown (`node16_sequential_add<unodb::db>/4096`) to 2% speedup (`shrink_node48_to_node16_randomly<unodb::db>/16383`)
- `micro_benchmark_node48`: 5% slowdown (`shrink_node256_to_node48_randomly<unodb::db>/8`) to 3% speedup (`full_node48_tree_full_scan<unodb::db>/128`)
- `micro_benchmark_node256`: 8% slowdown (`node256_random_add<unodb::db>/8`) to 4% speedup (`full_node256_tree_full_scan<unodb::db>/32768`)
