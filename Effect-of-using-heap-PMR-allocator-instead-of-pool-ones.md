[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/09b1aef7478f8dde9da4ea9137d02ba86567a493), [patch](https://github.com/laurynas-biveinis/unodb/commit/9a63cf68836a508d6e1b575e0053c693421f97a5)

`unodb::db`:
- `micro_benchmark_key_prefix`: 22% speedup (`unpredictable_prepend_key_prefix`) to 11% slowdown (`unpredictable_cut_key_prefix`)
- `micro_benchmark_n4`: 16% speedup (`minimal_n4_sequential_insert<unodb::db>/255`) to 65% slowdown (`shrink_node16_to_n4_randomly<unodb::db>/16383`)
- `micro_benchmark_n16`: 6% speedup (`shrink_n48_to_n16_sequentially<unodb::db>/4`) to 79% slowdown (`shrink_n48_to_n16_sequentially<unodb::db>/16383`)
- `micro_benchmark_n48`: 18% speedup (`n48_sequential_add<unodb::db>/4096`) to 163% slowdown (`grow_n16_to_n48_sequentially<unodb::db>/4096`)
- `micro_benchmark_n256`: 5% speedup (`grow_n48_to_n256_sequentially<unodb::db>/8`) to 205% slowdown (`grow_n48_to_n256_sequentially<unodb::db>/64`)

`unodb::olc_db`:
- `micro_benchmark_key_prefix`: 7% speedup (`unpredictable_cut_key_prefix`) to 2% slowdown (`unpredictable_get_shared_length`)
- `micro_benchmark_n4`: 12% speedup (`shrink_node16_to_n4_sequentially<unodb::olc_db>/64`) to 30% slowdown (`shrink_node16_to_n4_randomly<unodb::olc_db>/16383`)
- `micro_benchmark_n16`: 15% speedup (`grow_n4_to_n16_sequentially<unodb::olc_db>/64`) to 33% slowdown (`shrink_n48_to_n16_randomly<unodb::olc_db>/16383`)
- `micro_benchmark_n48`: 11% speedup (`grow_n16_to_n48_sequentially<unodb::olc_db>/8`) to 64% slowdown (`grow_n16_to_n48_sequentially<unodb::olc_db>/8192`)
- `micro_benchmark_n256`: 6% speedup (`grow_n48_to_n256_sequentially<unodb::olc_db>/2`) to 125% slowdown (`grow_n48_to_n256_sequentially<unodb::olc_db>/2048`)

