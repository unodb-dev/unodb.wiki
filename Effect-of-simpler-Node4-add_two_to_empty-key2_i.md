[baseline commit](https://github.com/laurynas-biveinis/unodb/commit/36a3946354afafcd8560b2d8478a2336767e76c4), [patch](https://github.com/laurynas-biveinis/unodb/commit/1fd96fc790a4d88985bee1da264d5eefbfa7576f)

Speedups (negative means slowdowns):
* minimal_n4_sequential_insert<unodb::db>/16: 1%
* minimal_n4_sequential_insert<unodb::db>/64: 1%
* minimal_n4_sequential_insert<unodb::db>/255: 1%
* minimal_n4_random_insert<unodb::db>/16: 1%
* minimal_n4_random_insert<unodb::db>/64: -0%
* minimal_n4_random_insert<unodb::db>/255: -1%
