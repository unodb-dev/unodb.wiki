[baseline](https://github.com/laurynas-biveinis/unodb/commit/0da0ab1235e05c06349e20034e8e91181e0a23af), [patch](https://github.com/laurynas-biveinis/unodb/commit/a9ade7809daf1c50dbd4e56056740e74772ebb4f)

Speedups (negative means slowdowns):
* `n48_sequential_add<unodb::db>/2`: 4%
* `n48_sequential_add<unodb::db>/8`: 5%
* `n48_sequential_add<unodb::db>/64`: 4%
* `n48_sequential_add<unodb::db>/512`: 2%
* `n48_sequential_add<unodb::db>/4096`: 2%
* `n48_random_add<unodb::db>/2`: 5%
* `n48_random_add<unodb::db>/8`: 6%
* `n48_random_add<unodb::db>/64`: 7%
* `n48_random_add<unodb::db>/512`: 3%
* `n48_random_add<unodb::db>/4096`: 5%