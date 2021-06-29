Branch 1: [baseline commit](https://github.com/laurynas-biveinis/unodb/commit/68dafb35eefebd3de8d5f636528f54a07f09fc5d), [patch](https://github.com/laurynas-biveinis/unodb/commit/ca9033cd47fef8d7343bc8974aeffd5fa2f492af).

- `micro_benchmark_n4 --benchmark_filter=insert.*unodb::db`: 3% speedup to 3% slowdown
- `micro_benchmark_n16 --benchmark_filter=grow.*unodb::db`: 3% to 0% slowdown

Branch 2 (`_mm_cmple_epu8` with exact clamp): [baseline commit](https://github.com/laurynas-biveinis/unodb/commit/ca1c533320504a988788a84b36abcb52ff0aef6d), [patch](https://github.com/laurynas-biveinis/unodb/commit/8d33bedeffb4d9b529553df78591b6b64febe2e4).

- `micro_benchmark_n4 --benchmark_filter=insert.*unodb::db`: 1% to 5% speedup
- `micro_benchmark_n16 --benchmark_filter=grow.*unodb::db`: 2% slowdown to 16% speedup

Branch 3: (@justinasvd version with `__builtin_ctzl`): [baseline commit](https://github.com/laurynas-biveinis/unodb/commit/ca1c533320504a988788a84b36abcb52ff0aef6d), [patch](https://github.com/laurynas-biveinis/unodb/commit/5954dc42f83cf68eba38044e6e921ddfc62e0879).

- `micro_benchmark_n4 --benchmark_filter=insert.*unodb::db`: 2% slowdown to 4% speedup
- `micro_benchmark_n16 --benchmark_filter=grow.*unodb::db`: 4% to 0% slowdown

Branch 4 (jvd horizontal sum): [baseline commit](https://github.com/laurynas-biveinis/unodb/commit/68dafb35eefebd3de8d5f636528f54a07f09fc5d), [patch](https://github.com/laurynas-biveinis/unodb/commit/dc70fc146a7f8beb65eb6209824d1e9a2e0c7d01)

- `micro_benchmark_n4 --benchmark_filter=insert.*unodb::db`: 1% slowdown to 3% speedup
- `micro_benchmark_n16 --benchmark_filter=grow.*unodb::db`: 4% slowdown to 16% speedup

Branch 4 vs Branch 2:

- `micro_benchmark_n4 --benchmark_filter=insert.*unodb::db`: 2% slowdown to 7% speedup
- `micro_benchmark_n16 --benchmark_filter=grow.*unodb::db`: 1% slowdown to 1% speedup

All above branches are at Sandy Bridge level. Once support for later CPUs is added, check jvd bextr code.