Performance of `unodb::db` microbenchmarks compiled with LLVM 12 vs LLVM 11 (parent of the LLVM 12 support commit is https://github.com/laurynas-biveinis/unodb/commit/11a1115610bf55a1ee0e55ba022a7c9e04aa3359):
- `micro_benchmark_key_prefix`: 3% slowdown (`unpredictable_prepend_key_prefix`) to no difference (`unpredictable_get_shared_length`)
- `micro_benchmark_node4`: 3% slowdown (`minimal_node4_random_insert<unodb::db>/255`) to 8% speedup (`full_node4_sequential_delete<unodb::db>/512`)
- `micro_benchmark_node16`: 8% slowdown (`shrink_node48_to_node16_sequentially<unodb::db>/512`) to 8% speedup (`node16_sequential_add<unodb::db>/4096`)
- `micro_benchmark_node48`: 14% slowdown (`full_node48_tree_random_delete<unodb::db>/512`) to 4% speedup (`shrink_node256_to_node48_sequentially<unodb::db>/4`)
- `micro_benchmark_node256`: 8% slowdown (`grow_node48_to_node256_randomly<unodb::db>/512`) to 7% speedup (`node256_sequential_add<unodb::db>/8`)