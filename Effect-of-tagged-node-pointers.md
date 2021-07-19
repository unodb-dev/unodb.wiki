[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/1a7eb0a49478a4af28ffb4ed6e9625a7c652ca63), [patch](https://github.com/laurynas-biveinis/unodb/commit/01a0dde7ffbf1a4f135b80562caea32296b5db83)

`micro_benchmark_key_prefix`: 2% slowdown (`unpredictable_get_shared_length`) to 15% speedup (`unpredictable_leaf_key_prefix_split`)

`unodb::db`:
- `micro_benchmark_n4`: 23% slowdown (`shrink_node16_to_n4_randomly<unodb::db>/16383`) to 30% speedup (`full_n4_sequential_insert<unodb::db>/65535`)
- `micro_benchmark_n16`: 335% slowdown (`full_n16_tree_random_delete<unodb::db>/246000`) to 15% speedup (`n16_random_add<unodb::db>/10`)
- `micro_benchmark_n48`:

`unodb::olc_db:
- `micro_benchmark_n4`: 23% slowdown (`n4_full_scan<unodb::olc_db>/512`) to 18% speedup (`minimal_n4_random_insert<unodb::db>/64`)
- `micro_benchmark_n16`: 22% slowdown (`full_n16_tree_full_scan<unodb::olc_db>/512`) to 13% speedup (`grow_n4_to_n16_randomly<unodb::olc_db>/64`)
- `micro_benchmark_n48`:
