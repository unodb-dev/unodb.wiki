[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/502863b1177250049fa977dcfa0f246d15781dda), [patch](https://github.com/laurynas-biveinis/unodb/commit/2240690e92a0d05cb225147c4f4b70dd9d048046)

Speedups (negative means slowdowns):
* `n48_sequential_add<unodb::db>/2`: -1%
* `n48_sequential_add<unodb::db>/8`: 5%
* `n48_sequential_add<unodb::db>/64`: 5%
* `n48_sequential_add<unodb::db>/512`: 2%
* `n48_sequential_add<unodb::db>/4096`: 3%
* `n48_random_add<unodb::db>/2`: 3%
* `n48_random_add<unodb::db>/8`: -1%
* `n48_random_add<unodb::db>/64`: 1%
* `n48_random_add<unodb::db>/512`: 2%
* `n48_random_add<unodb::db>/4096`: 3%
