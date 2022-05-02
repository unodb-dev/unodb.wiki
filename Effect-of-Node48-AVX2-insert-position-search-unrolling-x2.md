[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/aad2f1b5ee0f03496987f64138a95fe9cc49f8b0), [patch](https://github.com/laurynas-biveinis/unodb/commit/339148e5b904c16f3641b45f558b8df36d9af5bb)

Speedups (negative means slowdowns):
* `n48_sequential_add<unodb::db>/2`: 4%
* `n48_sequential_add<unodb::db>/8`: 1%
* `n48_sequential_add<unodb::db>/64`: 3%
* `n48_sequential_add<unodb::db>/512`: 5%
* `n48_sequential_add<unodb::db>/4096`: 4%
* `n48_random_add<unodb::db>/2`: 8%
* `n48_random_add<unodb::db>/8`: 1%
* `n48_random_add<unodb::db>/64`: 5%
* `n48_random_add<unodb::db>/512`: 3%
* `n48_random_add<unodb::db>/4096`: 4%
