[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/92f6245d1c8a78ca233c8843a64d4ea61dcb8821), [patch](https://github.com/laurynas-biveinis/unodb/commit/0a0dffc2ae8a8fac82b9c555e7bff7f92a8747cf)

Speedups (negative means slowdowns):
* `n48_sequential_add<unodb::db>/2`: 5%
* `n48_sequential_add<unodb::db>/8`: 4%
* `n48_sequential_add<unodb::db>/64`: 5%
* `n48_sequential_add<unodb::db>/512`: 2%
* `n48_sequential_add<unodb::db>/4096`: 1%
* `n48_random_add<unodb::db>/2`: 2%
* `n48_random_add<unodb::db>/8`: 10%
* `n48_random_add<unodb::db>/64`: 6%
* `n48_random_add<unodb::db>/512`: 4%
* `n48_random_add<unodb::db>/4096`: 2%