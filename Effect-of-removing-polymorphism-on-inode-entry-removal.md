[Baseline commit](https://github.com/laurynas-biveinis/unodb/commit/2a2b73b099d9f32bf255a10f80d264cf0cc8adfa), [patch](https://github.com/laurynas-biveinis/unodb/commit/51160afda5acbd370621604ab9098e981581bad1)

- `micro_benchmark_node4`: 4% slowdown (`shrink_node16_to_node4_randomly<unodb::db>/25`) to 2% speedup (`full_node4_to_minimal_sequential_delete<unodb::db>/32768`)
- `micro_benchmark_node16`: 2% slowdown (`full_node16_tree_sequential_delete<unodb::db>/512`) to 2% speedup (`shrink_node48_to_node16_randomly<unodb::db>/4`)
- `micro_benchmark_node48`: 3% slowdown (`full_node48_tree_sequential_delete<unodb::db>/192_mean`) to 2% speedup (`full_node48_tree_random_delete<unodb::db>/192`)

### `perf stat` on `full_node48_tree_sequential_delete<unodb::db>/192_mean`