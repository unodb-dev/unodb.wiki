[commit](https://github.com/laurynas-biveinis/unodb/commit/6d328b0a61b9f40dd28c6b625a925f66c195218f)

Filtered for `unodb::db`:
* `micro_benchmark_key_prefix`: 2% slowdown (`unpredictable_cut_key_prefix`) to 0% slowdown (`unpredictable_leaf_key_prefix_split`)

Filtered for `unodb::olc_db`:
* `micro_benchmark_key_prefix`: 2% speedup (`unpredictable_get_shared_length`)