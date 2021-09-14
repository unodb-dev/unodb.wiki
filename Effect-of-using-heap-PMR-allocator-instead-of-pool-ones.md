[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/09b1aef7478f8dde9da4ea9137d02ba86567a493), [patch](https://github.com/laurynas-biveinis/unodb/commit/9a63cf68836a508d6e1b575e0053c693421f97a5)

`unodb::db`:
- `micro_benchmark_key_prefix`: 22% speedup (`unpredictable_prepend_key_prefix`) to 11% slowdown (`unpredictable_cut_key_prefix`)
- `micro_benchmark_n4`: 16% speedup (`minimal_n4_sequential_insert<unodb::db>/255`) to 65% slowdown (`shrink_node16_to_n4_randomly<unodb::db>/16383`)
- `micro_benchmark_n16`:
- `micro_benchmark_n48`:
- `micro_benchmark_n256`:

`unodb::olc_db`:
- `micro_benchmark_key_prefix`: 7% speedup (`unpredictable_cut_key_prefix`) to 2% slowdown (`unpredictable_get_shared_length`)
- `micro_benchmark_n4`: 12% speedup (`shrink_node16_to_n4_sequentially<unodb::olc_db>/64`) to 30% slowdown (`shrink_node16_to_n4_randomly<unodb::olc_db>/16383`)
- `micro_benchmark_n16`:
- `micro_benchmark_n48`:
- `micro_benchmark_n256`:

