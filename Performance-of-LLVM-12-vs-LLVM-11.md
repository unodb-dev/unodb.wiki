[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/34cbd4515495da6e97caff1a1ad9acc5483390ed), [patch](https://github.com/laurynas-biveinis/unodb/commit/a2426332c549cf48ff1b2f36d9d1c8378a5375bd) - essentially the patch commit compiled twice with different version.

Filtered for `unodb::db`:
- `micro_benchmark_key_prefix`: 3% slowdown (`unpredictable_leaf_key_prefix_split`) to 5% speedup (`unpredictable_prepend_key_prefix`)