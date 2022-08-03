[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/90a618f657f60dbae204f3e4a70c8d9713d4ad6e), [patch](https://github.com/laurynas-biveinis/unodb/commit/94d765567ffbe2f090e374cb81ae5f4de1c9b6c0)

Speedups (negative means slowdowns):
* `n4_full_scan<unodb::db>/100`: 14%
* `n4_full_scan<unodb::db>/512`: 12%
* `n4_full_scan<unodb::db>/4096`: 12%
* `n4_full_scan<unodb::db>/32768`: 12%
* `n4_full_scan<unodb::db>/65535`: 12%
* `n4_random_gets<unodb::db>/100`: -0%
* `n4_random_gets<unodb::db>/512`:
* `n4_random_gets<unodb::db>/4096`: -1%
* `n4_random_gets<unodb::db>/32768`:
* `n4_random_gets<unodb::db>/65535`:
