[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/34cbd4515495da6e97caff1a1ad9acc5483390ed), [patch](https://github.com/laurynas-biveinis/unodb/commit/a2426332c549cf48ff1b2f36d9d1c8378a5375bd) - essentially the patch commit compiled twice with different version.

Filtered for `unodb::db`:
- `micro_benchmark_key_prefix`: 3% slowdown (`unpredictable_leaf_key_prefix_split`) to 5% speedup (`unpredictable_prepend_key_prefix`)
- `micro_benchmark_n4`: 12% slowdown (`full_n4_to_minimal_random_delete<unodb::db>/4096`) to 5% speedup (`shrink_node16_to_n4_randomly<unodb::db>/25`)
- `micro_benchmark_n16`: 4% slowdown (`full_n16_tree_sequential_delete<unodb::db>/32768`) to 8% speedup (`shrink_n48_to_n16_randomly<unodb::db>/64`)
- `micro_benchmark_n48`: 6% slowdown (`n48_random_add<unodb::db>/8`) to 4% speedup (`grow_n16_to_n48_sequentially<unodb::db>/64`)
- `micro_benchmark_n256`: 57% slowdown (`full_n256_tree_full_scan<unodb::db>/512`) to 2% speedup (`grow_n48_to_n256_sequentially<unodb::db>/2`)