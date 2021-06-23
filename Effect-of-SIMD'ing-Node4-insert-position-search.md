Branch 1: [baseline commit](https://github.com/laurynas-biveinis/unodb/commit/4a57c682bbe2755dc02af011baf434d6a4ee0459), [patch](https://github.com/laurynas-biveinis/unodb/commit/ca9033cd47fef8d7343bc8974aeffd5fa2f492af).

- `micro_benchmark_n4 --benchmark_filter=insert.*unodb::db`: 3% speedup to 3% slowdown
- `micro_benchmark_n16 --benchmark_filter=grow.*unodb::db`: 0% to 3% slowdown

Branch 2 (`_mm_cmple_epu8´): [baseline commit](https://github.com/laurynas-biveinis/unodb/commit/ca1c533320504a988788a84b36abcb52ff0aef6d), [patch](https://github.com/laurynas-biveinis/unodb/commit/ebe2a3fcbb4eb2d2eb63d807a0845aac1645e6ca).

- `micro_benchmark_n4 --benchmark_filter=insert.*unodb::db`: 1% slowdown to 4% speedup
- `micro_benchmark_n16 --benchmark_filter=grow.*unodb::db`: 5% slowdown to 16% speedup

Branch 3: (@justinasvd version with `__builtin_ctzl`): [baseline commit](https://github.com/laurynas-biveinis/unodb/commit/ca1c533320504a988788a84b36abcb52ff0aef6d), [patch](https://github.com/laurynas-biveinis/unodb/commit/5954dc42f83cf68eba38044e6e921ddfc62e0879).

- `micro_benchmark_n4 --benchmark_filter=insert.*unodb::db`: 2% slowdown to 4% speedup
- `micro_benchmark_n16 --benchmark_filter=grow.*unodb::db`: 4% to 0% slowdown
