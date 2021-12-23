[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/3cd64541f6f50ed220373a65056a17ca96b1c875), [patch](https://github.com/laurynas-biveinis/unodb/pull/309/commits/c47d145c8f031afb0c6a688db53d6fa9e2dd44e7)

Speedups (negative means slowdowns):
* `parallel_get/1/70000`: -1%
* `parallel_get/2/70000`: 13%
* `parallel_get/4/70000`: 
* `parallel_get/8/70000`: 2%
* `parallel_get/16/70000`: 
* `parallel_get/1/2000000`: -1%
* `parallel_get/2/2000000`: 8%
* `parallel_get/4/2000000`: 1%
* `parallel_get/8/2000000`:
* `parallel_get/16/2000000`:
* `parallel_insert_disjoint_ranges/1/70000`:
* `parallel_insert_disjoint_ranges/2/70000`:
* `parallel_insert_disjoint_ranges/4/70000`:
* `parallel_insert_disjoint_ranges/8/70000`:
* `parallel_insert_disjoint_ranges/16/70000`: 
* `parallel_insert_disjoint_ranges/32/70000`: 
* `parallel_insert_disjoint_ranges/1/2000000`:
* `parallel_insert_disjoint_ranges/2/2000000`:
* `parallel_insert_disjoint_ranges/4/2000000`: 
* `parallel_insert_disjoint_ranges/8/2000000`:
* `parallel_insert_disjoint_ranges/16/2000000`:
* `parallel_insert_disjoint_ranges/32/2000000`: 
* `parallel_delete_disjoint_ranges/1/70000`: -1%
* `parallel_delete_disjoint_ranges/2/70000`: 1%
* `parallel_delete_disjoint_ranges/4/70000`: 1%
* `parallel_delete_disjoint_ranges/8/70000`:
* `parallel_delete_disjoint_ranges/16/70000`:
* `parallel_delete_disjoint_ranges/32/70000`:
* `parallel_delete_disjoint_ranges/1/2000000`: -2%
* `parallel_delete_disjoint_ranges/2/2000000`:
* `parallel_delete_disjoint_ranges/4/2000000`:
* `parallel_delete_disjoint_ranges/8/2000000`:
* `parallel_delete_disjoint_ranges/16/2000000`:
* `parallel_delete_disjoint_ranges/32/2000000`: