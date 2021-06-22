[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/4a57c682bbe2755dc02af011baf434d6a4ee0459), [patch](https://github.com/laurynas-biveinis/unodb/commit/ca9033cd47fef8d7343bc8974aeffd5fa2f492af).

- `micro_benchmark_n4 --benchmark_filter=insert.*unodb::db`: 3% speedup to 3% slowdown
- `micro_benchmark_n16 --benchmark_filter=grow.*unodb::db`: 0% to 3% slowdown