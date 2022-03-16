[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/e9a7ef9d2a00f7146f3ac3441af7c082efbfad6c), [patch](https://github.com/laurynas-biveinis/unodb/commit/68fc34e322f5c87fc489a3e07311b8ce9114109a)

Speedups (negative means slowdowns):
* `parallel_get/1/70000`: 2%
* `parallel_get/2/70000`:
* `parallel_get/4/70000`:
* `parallel_get/8/70000`:
* `parallel_get/16/70000`:
* `parallel_get/1/2000000`: -1%
* `parallel_get/2/2000000`: -4%
* `parallel_get/4/2000000`: 1%
* `parallel_get/8/2000000`:
* `parallel_get/16/2000000`:
* `parallel_insert_disjoint_ranges/1/70000`:
* `parallel_insert_disjoint_ranges/2/70000`:
* `parallel_insert_disjoint_ranges/4/70000`: 1%
* `parallel_insert_disjoint_ranges/8/70000`: -2%
* `parallel_insert_disjoint_ranges/16/70000`:
* `parallel_insert_disjoint_ranges/32/70000`:
* `parallel_insert_disjoint_ranges/1/2000000`:
* `parallel_insert_disjoint_ranges/2/2000000`:
* `parallel_insert_disjoint_ranges/4/2000000`:
* `parallel_insert_disjoint_ranges/8/2000000`:
* `parallel_insert_disjoint_ranges/16/2000000`:
* `parallel_insert_disjoint_ranges/32/2000000`:
* `parallel_delete_disjoint_ranges/1/70000`:
* `parallel_delete_disjoint_ranges/2/70000`:
* `parallel_delete_disjoint_ranges/4/70000`: 6%
* `parallel_delete_disjoint_ranges/8/70000`: 14%
* `parallel_delete_disjoint_ranges/16/70000`: 14%
* `parallel_delete_disjoint_ranges/32/70000`: 13%
* `parallel_delete_disjoint_ranges/1/2000000`:
* `parallel_delete_disjoint_ranges/2/2000000`:
* `parallel_delete_disjoint_ranges/4/2000000`: 5%
* `parallel_delete_disjoint_ranges/8/2000000`:
* `parallel_delete_disjoint_ranges/16/2000000`: 8%
* `parallel_delete_disjoint_ranges/32/2000000`: 17%
