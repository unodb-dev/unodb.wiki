[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/56e1f7e2f64cc591ebe61b70f10538a039c79734), [patch](https://github.com/laurynas-biveinis/unodb/commit/a28f4dcf9283036b2e24bf78bf54d62bf8cd4feb)

Benchmarking `unodb::db`, filtered for `(delete|shrink).*unodb::db`, except for n256, filtered for `delete.*unodb::db`:
- `micro_benchmark_n4`: 1% slowdown (`shrink_node16_to_n4_randomly<unodb::db>/25`) to 8% speedup (`shrink_node16_to_n4_sequentially<unodb::db>/4096`)
- `micro_benchmark_n16`: 3% slowdown (`shrink_n48_to_n16_randomly<unodb::db>/16383`) to 16% speedup (`full_n16_tree_sequential_delete<unodb::db>/4096`)
- `micro_benchmark_n48`: 3% slowdown (`shrink_n256_to_n48_sequentially<unodb::db>/4`) to 6% speedup (`shrink_n256_to_n48_sequentially<unodb::db>/512`)
- `micro_benchmark_n256`: 2% speedup (`full_n256_tree_random_delete<unodb::db>/4096`) to 8% speedup (`full_n256_tree_random_delete<unodb::db>/192`)

Same for `unodb::olc_db`:
- `micro_benchmark_n4`: 2% slowdown (`shrink_node16_to_n4_randomly<unodb::olc_db>/25`) to 7% speedup (`full_n4_to_minimal_sequential_delete<unodb::olc_db>/32768`)
- `micro_benchmark_n16`:
- `micro_benchmark_n48`:
- `micro_benchmark_n256`:
