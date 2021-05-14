Previously, the internal node add path dispatched twice: once for `is_full` call, then for `add` call. Avoid this by moving the node fullness check into `add`, and making it return whether the add was successful or the node was full.

[Baseline commit](https://github.com/laurynas-biveinis/unodb/commit/e788f5d93ca51d7aa083ecf8e153de4c0363fc9c), [patch](https://github.com/laurynas-biveinis/unodb/commit/3a5124f3f09b4b82d25766f21907d53ef1d93b5c)

Benchmarks filtered with `(grow|add).*unodb::db`, except for Node4 filtered with `insert.*unodb::db`.

- `micro_benchmark_node4`: 4% slowdown (`minimal_node4_sequential_insert<unodb::db>/16`) to 3% speedup (`full_node4_sequential_insert<unodb::db>/32768`) 
- `micro_benchmark_node16`: 1% slowdown (`grow_node4_to_node16_sequentially<unodb::db>/64`) to 3% speedup (`grow_node4_to_node16_randomly<unodb::db>/64`)
- `micro_benchmark_node48`:
- `micro_benchmark_node256`:
