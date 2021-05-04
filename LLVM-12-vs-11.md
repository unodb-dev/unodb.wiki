Performance of `unodb::db` microbenchmarks compiled with LLVM 12 vs LLVM 11:
- `micro_benchmark_key_prefix`: 5% slowdown (`unpredictable_cut_key_prefix`) to 22% speedup (`unpredictable_prepend_key_prefix`)
- `micro_benchmark_node4`: 12% slowdown (`full_node4_sequential_delete<unodb::db>/32768`) to 7% speedup (`shrink_node16_to_node4_sequentially<unodb::db>/4096`)
- `micro_benchmark_node16`: 2% slowdown (`node16_random_add<unodb::db>/512`) to 12% speedup (`grow_node4_to_node16_sequentially<unodb::db>/4096`)
- `micro_benchmark_node48`: 7% slowdown (`node48_random_add<unodb::db>/2`) to 4% speedup (`minimal_node48_tree_full_scan<unodb::db>/64`)
- `micro_benchmark_node256`: 6% slowdown (`grow_node48_to_node256_randomly<unodb::db>/8`) to 3% speedup (`full_node256_tree_full_scan<unodb::db>/4096`)