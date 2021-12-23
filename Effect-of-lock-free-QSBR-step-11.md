[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/00aed9825aa922577c6977ae05f290fd347e3210), [patch](https://github.com/laurynas-biveinis/unodb/commit/7acb87e2e4618baa5e8bed90ce623c34cf08f70b)

Speedups (negative means slowdowns):
* `parallel_get/1/70000`: 1%
* `parallel_get/2/70000`: 12%
* `parallel_get/4/70000`: 14%
* `parallel_get/8/70000`:
* `parallel_get/16/70000`: 3%
* `parallel_get/1/2000000`: 0%
* `parallel_get/2/2000000`: 2%
* `parallel_get/4/2000000`: 11%
* `parallel_get/8/2000000`:
* `parallel_get/16/2000000`:
* `parallel_insert_disjoint_ranges/1/70000`: -0%
* `parallel_insert_disjoint_ranges/2/70000`: 1%
* `parallel_insert_disjoint_ranges/4/70000`:
* `parallel_insert_disjoint_ranges/8/70000`:
* `parallel_insert_disjoint_ranges/16/70000`: 
* `parallel_insert_disjoint_ranges/32/70000`: 
* `parallel_insert_disjoint_ranges/1/2000000`:
* `parallel_insert_disjoint_ranges/2/2000000`: 1%
* `parallel_insert_disjoint_ranges/4/2000000`: 
* `parallel_insert_disjoint_ranges/8/2000000`:
* `parallel_insert_disjoint_ranges/16/2000000`:
* `parallel_insert_disjoint_ranges/32/2000000`: 
* `parallel_delete_disjoint_ranges/1/70000`: -1%
* `parallel_delete_disjoint_ranges/2/70000`: 3%
* `parallel_delete_disjoint_ranges/4/70000`:
* `parallel_delete_disjoint_ranges/8/70000`:
* `parallel_delete_disjoint_ranges/16/70000`:
* `parallel_delete_disjoint_ranges/32/70000`: -5%
* `parallel_delete_disjoint_ranges/1/2000000`:
* `parallel_delete_disjoint_ranges/2/2000000`: 4%
* `parallel_delete_disjoint_ranges/4/2000000`:
* `parallel_delete_disjoint_ranges/8/2000000`:
* `parallel_delete_disjoint_ranges/16/2000000`:
* `parallel_delete_disjoint_ranges/32/2000000`: