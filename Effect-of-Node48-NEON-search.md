[baseline](https://github.com/laurynas-biveinis/unodb/commit/1444fc27e9a08c0c45794ece61aa31b7dcd73d9c), [commit](https://github.com/laurynas-biveinis/unodb/commit/aacef54383f7b6c234ef653c378f6774493a7758)

Speedups (negative means slowdowns):
* `n48_sequential_add<unodb::db>/2`: 5%
* `n48_sequential_add<unodb::db>/8`: 3%
* `n48_sequential_add<unodb::db>/64`: 8%
* `n48_sequential_add<unodb::db>/512`: 4%
* `n48_sequential_add<unodb::db>/4096`: 6%
* `n48_random_add<unodb::db>/2`: 4%
* `n48_random_add<unodb::db>/8`: 2%
* `n48_random_add<unodb::db>/64`: 6%
* `n48_random_add<unodb::db>/512`: 5%
* `n48_random_add<unodb::db>/4096`: