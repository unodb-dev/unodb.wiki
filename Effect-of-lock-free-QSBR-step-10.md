[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/629016ccbe548fdae30e4cbfae20dd47844b2a69), [patch](https://github.com/laurynas-biveinis/unodb/commit/db5f4ec96e8fc96d5cd68aec186a98a6c2750ec7)

Speedups (negative means slowdowns):
* `parallel_get/1/70000`: -4%
* `parallel_get/2/70000`: 28%
* `parallel_get/4/70000`: 23%
* `parallel_get/8/70000`: -43%
* `parallel_get/16/70000`: -15%
* `parallel_get/1/2000000`: -2%
* `parallel_get/2/2000000`: 13%
* `parallel_get/4/2000000`: 18%
* `parallel_get/8/2000000`: -2%
* `parallel_get/16/2000000`:
* `parallel_insert_disjoint_ranges/1/70000`: 1%
* `parallel_insert_disjoint_ranges/2/70000`: 0%
* `parallel_insert_disjoint_ranges/4/70000`: 3%
* `parallel_insert_disjoint_ranges/8/70000`:
* `parallel_insert_disjoint_ranges/16/70000`: 
* `parallel_insert_disjoint_ranges/32/70000`: 
* `parallel_insert_disjoint_ranges/1/2000000`: 5%
* `parallel_insert_disjoint_ranges/2/2000000`: 13%
* `parallel_insert_disjoint_ranges/4/2000000`: 
* `parallel_insert_disjoint_ranges/8/2000000`:
* `parallel_insert_disjoint_ranges/16/2000000`:
* `parallel_insert_disjoint_ranges/32/2000000`: 
* `parallel_delete_disjoint_ranges/1/70000`:
* `parallel_delete_disjoint_ranges/2/70000`: 6%
* `parallel_delete_disjoint_ranges/4/70000`:
* `parallel_delete_disjoint_ranges/8/70000`:
* `parallel_delete_disjoint_ranges/16/70000`:
* `parallel_delete_disjoint_ranges/32/70000`:
* `parallel_delete_disjoint_ranges/1/2000000`:
* `parallel_delete_disjoint_ranges/2/2000000`: 6%
* `parallel_delete_disjoint_ranges/4/2000000`:
* `parallel_delete_disjoint_ranges/8/2000000`:
* `parallel_delete_disjoint_ranges/16/2000000`:
* `parallel_delete_disjoint_ranges/32/2000000`: