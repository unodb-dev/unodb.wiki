[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/e788f5d93ca51d7aa083ecf8e153de4c0363fc9c), [patch](https://github.com/laurynas-biveinis/unodb/commit/1b3369c7937c2e97000a566664727d00b5d1e9b6)

All tests run with `--benchmark_filter=unodb::db`.

- `micro_benchmark_key_prefix`: 2% slowdown (`unpredictable_cut_key_prefix<unodb::db>`) to 3% speedup (`unpredictable_get_shared_length<unodb::db>`)
- `micro_benchmark_node4`: 12% slowdown (`shrink_node16_to_node4_sequentially<unodb::db>/512`) to 3% speedup (`node4_full_scan<unodb::db>/100`)
- `micro_benchmark_node16`: 15% slowdown (`node16_sequential_add<unodb::db>/4096`) to 2% speedup (`shrink_node48_to_node16_randomly<unodb::db>/16383`)
- `micro_benchmark_node48`: 5% slowdown (`shrink_node256_to_node48_randomly<unodb::db>/8`) to 3% speedup (`full_node48_tree_full_scan<unodb::db>/128`)
- `micro_benchmark_node256`: 8% slowdown (`node256_random_add<unodb::db>/8`) to 4% speedup (`full_node256_tree_full_scan<unodb::db>/32768`)
