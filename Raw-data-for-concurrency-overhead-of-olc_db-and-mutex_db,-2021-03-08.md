[Commit](https://github.com/laurynas-biveinis/unodb/commit/fc931c62e068e1a5a24642773abdb04ad08a5e33)

# micro_benchmark_key_prefix
## olc_db
````
$ python3 ../../3rd_party/benchmark/tools/compare.py filters ./micro_benchmark_key_prefix unodb::db unodb::olc_db --benchmark_repetitions=9
RUNNING: ./micro_benchmark_key_prefix --benchmark_repetitions=9 --benchmark_filter=unodb::db --benchmark_out=/tmp/tmpjmvb2rny
2021-03-08T05:19:16+01:00
Running ./micro_benchmark_key_prefix
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 0.20, 0.13, 0.11
----------------------------------------------------------------------------------------------------------------
Benchmark                                                      Time             CPU   Iterations UserCounters...
----------------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<unodb::db>                 0.806 us        0.806 us       870424 items_per_second=26.0471M/s
unpredictable_get_shared_length<unodb::db>                 0.804 us        0.805 us       870424 items_per_second=26.1017M/s
unpredictable_get_shared_length<unodb::db>                 0.803 us        0.804 us       870424 items_per_second=26.1193M/s
unpredictable_get_shared_length<unodb::db>                 0.804 us        0.805 us       870424 items_per_second=26.0948M/s
unpredictable_get_shared_length<unodb::db>                 0.806 us        0.806 us       870424 items_per_second=26.0411M/s
unpredictable_get_shared_length<unodb::db>                 0.804 us        0.804 us       870424 items_per_second=26.1132M/s
unpredictable_get_shared_length<unodb::db>                 0.805 us        0.806 us       870424 items_per_second=26.0643M/s
unpredictable_get_shared_length<unodb::db>                 0.804 us        0.804 us       870424 items_per_second=26.1073M/s
unpredictable_get_shared_length<unodb::db>                 0.804 us        0.805 us       870424 items_per_second=26.0859M/s
unpredictable_get_shared_length<unodb::db>_mean            0.804 us        0.805 us            9 items_per_second=26.0861M/s
unpredictable_get_shared_length<unodb::db>_median          0.804 us        0.805 us            9 items_per_second=26.0948M/s
unpredictable_get_shared_length<unodb::db>_stddev          0.001 us        0.001 us            9 items_per_second=28.7936k/s
unpredictable_leaf_key_prefix_split<unodb::db>              17.7 us         17.7 us        39467 items_per_second=14.2659M/s
unpredictable_leaf_key_prefix_split<unodb::db>              17.8 us         17.7 us        39467 items_per_second=14.2115M/s
unpredictable_leaf_key_prefix_split<unodb::db>              17.7 us         17.7 us        39467 items_per_second=14.2622M/s
unpredictable_leaf_key_prefix_split<unodb::db>              17.7 us         17.7 us        39467 items_per_second=14.2291M/s
unpredictable_leaf_key_prefix_split<unodb::db>              17.7 us         17.7 us        39467 items_per_second=14.2549M/s
unpredictable_leaf_key_prefix_split<unodb::db>              17.8 us         17.7 us        39467 items_per_second=14.2005M/s
unpredictable_leaf_key_prefix_split<unodb::db>              17.7 us         17.7 us        39467 items_per_second=14.2469M/s
unpredictable_leaf_key_prefix_split<unodb::db>              17.7 us         17.7 us        39467 items_per_second=14.2252M/s
unpredictable_leaf_key_prefix_split<unodb::db>              17.7 us         17.7 us        39467 items_per_second=14.2321M/s
unpredictable_leaf_key_prefix_split<unodb::db>_mean         17.7 us         17.7 us            9 items_per_second=14.2365M/s
unpredictable_leaf_key_prefix_split<unodb::db>_median       17.7 us         17.7 us            9 items_per_second=14.2321M/s
unpredictable_leaf_key_prefix_split<unodb::db>_stddev      0.028 us        0.028 us            9 items_per_second=22.615k/s
unpredictable_cut_key_prefix<unodb::db>                     18.3 us         18.3 us        38312 items_per_second=13.7795M/s
unpredictable_cut_key_prefix<unodb::db>                     18.3 us         18.3 us        38312 items_per_second=13.7956M/s
unpredictable_cut_key_prefix<unodb::db>                     18.3 us         18.3 us        38312 items_per_second=13.7787M/s
unpredictable_cut_key_prefix<unodb::db>                     18.3 us         18.3 us        38312 items_per_second=13.7795M/s
unpredictable_cut_key_prefix<unodb::db>                     18.3 us         18.3 us        38312 items_per_second=13.7767M/s
unpredictable_cut_key_prefix<unodb::db>                     18.3 us         18.3 us        38312 items_per_second=13.7984M/s
unpredictable_cut_key_prefix<unodb::db>                     18.3 us         18.3 us        38312 items_per_second=13.7818M/s
unpredictable_cut_key_prefix<unodb::db>                     18.3 us         18.3 us        38312 items_per_second=13.8012M/s
unpredictable_cut_key_prefix<unodb::db>                     18.3 us         18.3 us        38312 items_per_second=13.7703M/s
unpredictable_cut_key_prefix<unodb::db>_mean                18.3 us         18.3 us            9 items_per_second=13.7846M/s
unpredictable_cut_key_prefix<unodb::db>_median              18.3 us         18.3 us            9 items_per_second=13.7795M/s
unpredictable_cut_key_prefix<unodb::db>_stddev             0.015 us        0.014 us            9 items_per_second=10.8889k/s
unpredictable_prepend_key_prefix<unodb::db>                 21.9 us         21.9 us        32022 items_per_second=11.5156M/s
unpredictable_prepend_key_prefix<unodb::db>                 21.9 us         21.8 us        32022 items_per_second=11.5378M/s
unpredictable_prepend_key_prefix<unodb::db>                 21.9 us         21.9 us        32022 items_per_second=11.5319M/s
unpredictable_prepend_key_prefix<unodb::db>                 21.9 us         21.9 us        32022 items_per_second=11.5327M/s
unpredictable_prepend_key_prefix<unodb::db>                 21.9 us         21.8 us        32022 items_per_second=11.5403M/s
unpredictable_prepend_key_prefix<unodb::db>                 21.9 us         21.9 us        32022 items_per_second=11.5245M/s
unpredictable_prepend_key_prefix<unodb::db>                 21.9 us         21.9 us        32022 items_per_second=11.5324M/s
unpredictable_prepend_key_prefix<unodb::db>                 21.9 us         21.9 us        32022 items_per_second=11.5214M/s
unpredictable_prepend_key_prefix<unodb::db>                 21.9 us         21.9 us        32022 items_per_second=11.5296M/s
unpredictable_prepend_key_prefix<unodb::db>_mean            21.9 us         21.9 us            9 items_per_second=11.5296M/s
unpredictable_prepend_key_prefix<unodb::db>_median          21.9 us         21.9 us            9 items_per_second=11.5319M/s
unpredictable_prepend_key_prefix<unodb::db>_stddev         0.015 us        0.015 us            9 items_per_second=7.86929k/s
RUNNING: ./micro_benchmark_key_prefix --benchmark_repetitions=9 --benchmark_filter=unodb::olc_db --benchmark_out=/tmp/tmp_urdo0ar
2021-03-08T05:20:50+01:00
Running ./micro_benchmark_key_prefix
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 0.93, 0.41, 0.21
--------------------------------------------------------------------------------------------------------------------
Benchmark                                                          Time             CPU   Iterations UserCounters...
--------------------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<unodb::olc_db>                  1.97 us         1.97 us       354042 items_per_second=10.6409M/s
unpredictable_get_shared_length<unodb::olc_db>                  1.97 us         1.97 us       354042 items_per_second=10.6409M/s
unpredictable_get_shared_length<unodb::olc_db>                  1.97 us         1.97 us       354042 items_per_second=10.6425M/s
unpredictable_get_shared_length<unodb::olc_db>                  1.97 us         1.97 us       354042 items_per_second=10.6434M/s
unpredictable_get_shared_length<unodb::olc_db>                  1.97 us         1.98 us       354042 items_per_second=10.6205M/s
unpredictable_get_shared_length<unodb::olc_db>                  1.97 us         1.98 us       354042 items_per_second=10.6194M/s
unpredictable_get_shared_length<unodb::olc_db>                  1.97 us         1.98 us       354042 items_per_second=10.6291M/s
unpredictable_get_shared_length<unodb::olc_db>                  1.97 us         1.97 us       354042 items_per_second=10.641M/s
unpredictable_get_shared_length<unodb::olc_db>                  1.97 us         1.97 us       354042 items_per_second=10.6357M/s
unpredictable_get_shared_length<unodb::olc_db>_mean             1.97 us         1.97 us            9 items_per_second=10.6348M/s
unpredictable_get_shared_length<unodb::olc_db>_median           1.97 us         1.97 us            9 items_per_second=10.6409M/s
unpredictable_get_shared_length<unodb::olc_db>_stddev          0.002 us        0.002 us            9 items_per_second=9.49283k/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>              49.0 us         49.0 us        14294 items_per_second=5.14516M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>              49.0 us         49.0 us        14294 items_per_second=5.14792M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>              49.0 us         48.9 us        14294 items_per_second=5.15056M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>              49.0 us         49.0 us        14294 items_per_second=5.14709M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>              49.1 us         49.0 us        14294 items_per_second=5.13868M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>              49.1 us         49.1 us        14294 items_per_second=5.13708M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>              49.0 us         49.0 us        14294 items_per_second=5.1433M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>              49.1 us         49.0 us        14294 items_per_second=5.1397M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>              49.1 us         49.1 us        14294 items_per_second=5.13672M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>_mean         49.0 us         49.0 us            9 items_per_second=5.14291M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>_median       49.0 us         49.0 us            9 items_per_second=5.1433M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>_stddev      0.049 us        0.048 us            9 items_per_second=5.08359k/s
unpredictable_cut_key_prefix<unodb::olc_db>                     52.3 us         52.2 us        13296 items_per_second=4.8274M/s
unpredictable_cut_key_prefix<unodb::olc_db>                     52.6 us         52.5 us        13296 items_per_second=4.79943M/s
unpredictable_cut_key_prefix<unodb::olc_db>                     52.5 us         52.4 us        13296 items_per_second=4.80915M/s
unpredictable_cut_key_prefix<unodb::olc_db>                     52.6 us         52.5 us        13296 items_per_second=4.79993M/s
unpredictable_cut_key_prefix<unodb::olc_db>                     52.5 us         52.5 us        13296 items_per_second=4.80162M/s
unpredictable_cut_key_prefix<unodb::olc_db>                     52.7 us         52.6 us        13296 items_per_second=4.79082M/s
unpredictable_cut_key_prefix<unodb::olc_db>                     52.6 us         52.6 us        13296 items_per_second=4.79214M/s
unpredictable_cut_key_prefix<unodb::olc_db>                     52.7 us         52.7 us        13296 items_per_second=4.78374M/s
unpredictable_cut_key_prefix<unodb::olc_db>                     52.7 us         52.6 us        13296 items_per_second=4.79094M/s
unpredictable_cut_key_prefix<unodb::olc_db>_mean                52.6 us         52.5 us            9 items_per_second=4.79946M/s
unpredictable_cut_key_prefix<unodb::olc_db>_median              52.6 us         52.5 us            9 items_per_second=4.79943M/s
unpredictable_cut_key_prefix<unodb::olc_db>_stddev             0.139 us        0.141 us            9 items_per_second=12.8819k/s
unpredictable_prepend_key_prefix<unodb::olc_db>                 62.2 us         62.1 us        11277 items_per_second=4.05489M/s
unpredictable_prepend_key_prefix<unodb::olc_db>                 62.1 us         62.0 us        11277 items_per_second=4.06276M/s
unpredictable_prepend_key_prefix<unodb::olc_db>                 62.1 us         62.0 us        11277 items_per_second=4.06206M/s
unpredictable_prepend_key_prefix<unodb::olc_db>                 62.2 us         62.2 us        11277 items_per_second=4.05446M/s
unpredictable_prepend_key_prefix<unodb::olc_db>                 62.2 us         62.2 us        11277 items_per_second=4.05467M/s
unpredictable_prepend_key_prefix<unodb::olc_db>                 62.2 us         62.2 us        11277 items_per_second=4.0544M/s
unpredictable_prepend_key_prefix<unodb::olc_db>                 62.1 us         62.0 us        11277 items_per_second=4.06128M/s
unpredictable_prepend_key_prefix<unodb::olc_db>                 62.2 us         62.1 us        11277 items_per_second=4.0558M/s
unpredictable_prepend_key_prefix<unodb::olc_db>                 62.2 us         62.2 us        11277 items_per_second=4.05364M/s
unpredictable_prepend_key_prefix<unodb::olc_db>_mean            62.2 us         62.1 us            9 items_per_second=4.05711M/s
unpredictable_prepend_key_prefix<unodb::olc_db>_median          62.2 us         62.1 us            9 items_per_second=4.05489M/s
unpredictable_prepend_key_prefix<unodb::olc_db>_stddev         0.057 us        0.057 us            9 items_per_second=3.75584k/s
Comparing unodb::db to unodb::olc_db (from ./micro_benchmark_key_prefix)
Benchmark                                                                                   Time             CPU      Time Old      Time New       CPU Old       CPU New
------------------------------------------------------------------------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                           +1.4417         +1.4478             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                           +1.4464         +1.4530             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                           +1.4479         +1.4543             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                           +1.4453         +1.4517             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                           +1.4459         +1.4520             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                           +1.4526         +1.4590             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                           +1.4458         +1.4522             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                           +1.4472         +1.4535             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                           +1.4463         +1.4527             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>_mean                      +1.4466         +1.4529             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>_median                    +1.4460         +1.4523             1             2             1             2
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>_stddev                    +1.0078         +0.9839             0             0             0             0
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                       +1.7715         +1.7727            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                       +1.7592         +1.7606            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                       +1.7677         +1.7691            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                       +1.7631         +1.7645            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                       +1.7730         +1.7740            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                       +1.7631         +1.7643            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                       +1.7686         +1.7700            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                       +1.7661         +1.7677            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                       +1.7694         +1.7707            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>_pvalue                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>_mean                  +1.7668         +1.7682            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>_median                +1.7659         +1.7671            18            49            18            49
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>_stddev                +0.7236         +0.7219             0             0             0             0
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                              +1.8530         +1.8544            18            52            18            52
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                              +1.8726         +1.8744            18            53            18            53
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                              +1.8632         +1.8651            18            52            18            52
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                              +1.8697         +1.8708            18            53            18            53
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                              +1.8673         +1.8692            18            53            18            52
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                              +1.8787         +1.8802            18            53            18            53
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                              +1.8744         +1.8759            18            53            18            53
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                              +1.8833         +1.8850            18            53            18            53
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                              +1.8724         +1.8742            18            53            18            53
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>_mean                         +1.8705         +1.8721            18            53            18            53
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>_median                       +1.8699         +1.8711            18            53            18            53
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>_stddev                       +8.4434         +8.7361             0             0             0             0
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                          +1.8384         +1.8399            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                          +1.8384         +1.8399            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                          +1.8374         +1.8389            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                          +1.8429         +1.8444            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                          +1.8450         +1.8462            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                          +1.8407         +1.8425            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                          +1.8379         +1.8396            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                          +1.8390         +1.8407            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                          +1.8424         +1.8443            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>_mean                     +1.8402         +1.8418            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>_median                   +1.8424         +1.8440            22            62            22            62
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>_stddev                   +2.6896         +2.8512             0             0             0             0
````
## mutex_db
````
$ python3 ../../3rd_party/benchmark/tools/compare.py filters ./micro_benchmark_key_prefix unodb::db unodb::mutex_db --benchmark_repetitions=9
RUNNING: ./micro_benchmark_key_prefix --benchmark_repetitions=9 --benchmark_filter=unodb::db --benchmark_out=/tmp/tmpyl1fy1wp
2021-03-08T05:36:37+01:00
Running ./micro_benchmark_key_prefix
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.35, 0.72, 0.39
----------------------------------------------------------------------------------------------------------------
Benchmark                                                      Time             CPU   Iterations UserCounters...
----------------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<unodb::db>                 0.853 us        0.854 us       820313 items_per_second=24.592M/s
unpredictable_get_shared_length<unodb::db>                 0.853 us        0.855 us       820313 items_per_second=24.5702M/s
unpredictable_get_shared_length<unodb::db>                 0.855 us        0.856 us       820313 items_per_second=24.537M/s
unpredictable_get_shared_length<unodb::db>                 0.830 us        0.831 us       820313 items_per_second=25.2754M/s
unpredictable_get_shared_length<unodb::db>                 0.847 us        0.848 us       820313 items_per_second=24.7502M/s
unpredictable_get_shared_length<unodb::db>                 0.852 us        0.853 us       820313 items_per_second=24.6185M/s
unpredictable_get_shared_length<unodb::db>                 0.842 us        0.843 us       820313 items_per_second=24.9163M/s
unpredictable_get_shared_length<unodb::db>                 0.833 us        0.834 us       820313 items_per_second=25.1817M/s
unpredictable_get_shared_length<unodb::db>                 0.832 us        0.833 us       820313 items_per_second=25.2175M/s
unpredictable_get_shared_length<unodb::db>_mean            0.844 us        0.845 us            9 items_per_second=24.851M/s
unpredictable_get_shared_length<unodb::db>_median          0.847 us        0.848 us            9 items_per_second=24.7502M/s
unpredictable_get_shared_length<unodb::db>_stddev          0.010 us        0.010 us            9 items_per_second=303.483k/s
unpredictable_leaf_key_prefix_split<unodb::db>              18.1 us         18.1 us        38180 items_per_second=13.9559M/s
unpredictable_leaf_key_prefix_split<unodb::db>              18.2 us         18.2 us        38180 items_per_second=13.8598M/s
unpredictable_leaf_key_prefix_split<unodb::db>              18.3 us         18.3 us        38180 items_per_second=13.7712M/s
unpredictable_leaf_key_prefix_split<unodb::db>              18.4 us         18.3 us        38180 items_per_second=13.7533M/s
unpredictable_leaf_key_prefix_split<unodb::db>              18.3 us         18.3 us        38180 items_per_second=13.8055M/s
unpredictable_leaf_key_prefix_split<unodb::db>              18.2 us         18.2 us        38180 items_per_second=13.8374M/s
unpredictable_leaf_key_prefix_split<unodb::db>              18.2 us         18.2 us        38180 items_per_second=13.8575M/s
unpredictable_leaf_key_prefix_split<unodb::db>              18.7 us         18.6 us        38180 items_per_second=13.5237M/s
unpredictable_leaf_key_prefix_split<unodb::db>              18.5 us         18.4 us        38180 items_per_second=13.6604M/s
unpredictable_leaf_key_prefix_split<unodb::db>_mean         18.3 us         18.3 us            9 items_per_second=13.7805M/s
unpredictable_leaf_key_prefix_split<unodb::db>_median       18.3 us         18.3 us            9 items_per_second=13.8055M/s
unpredictable_leaf_key_prefix_split<unodb::db>_stddev      0.172 us        0.169 us            9 items_per_second=126.493k/s
unpredictable_cut_key_prefix<unodb::db>                     18.9 us         18.9 us        37116 items_per_second=13.3367M/s
unpredictable_cut_key_prefix<unodb::db>                     18.8 us         18.8 us        37116 items_per_second=13.4143M/s
unpredictable_cut_key_prefix<unodb::db>                     18.9 us         18.9 us        37116 items_per_second=13.337M/s
unpredictable_cut_key_prefix<unodb::db>                     18.8 us         18.8 us        37116 items_per_second=13.4342M/s
unpredictable_cut_key_prefix<unodb::db>                     19.0 us         19.0 us        37116 items_per_second=13.2881M/s
unpredictable_cut_key_prefix<unodb::db>                     18.8 us         18.7 us        37116 items_per_second=13.4519M/s
unpredictable_cut_key_prefix<unodb::db>                     18.8 us         18.8 us        37116 items_per_second=13.3964M/s
unpredictable_cut_key_prefix<unodb::db>                     18.9 us         18.9 us        37116 items_per_second=13.3256M/s
unpredictable_cut_key_prefix<unodb::db>                     19.0 us         19.0 us        37116 items_per_second=13.284M/s
unpredictable_cut_key_prefix<unodb::db>_mean                18.9 us         18.9 us            9 items_per_second=13.3631M/s
unpredictable_cut_key_prefix<unodb::db>_median              18.9 us         18.9 us            9 items_per_second=13.337M/s
unpredictable_cut_key_prefix<unodb::db>_stddev             0.089 us        0.088 us            9 items_per_second=62.5912k/s
unpredictable_prepend_key_prefix<unodb::db>                 19.5 us         19.4 us        35641 items_per_second=12.9692M/s
unpredictable_prepend_key_prefix<unodb::db>                 19.1 us         19.1 us        35641 items_per_second=13.1978M/s
unpredictable_prepend_key_prefix<unodb::db>                 19.1 us         19.1 us        35641 items_per_second=13.1952M/s
unpredictable_prepend_key_prefix<unodb::db>                 19.3 us         19.2 us        35641 items_per_second=13.1019M/s
unpredictable_prepend_key_prefix<unodb::db>                 19.4 us         19.3 us        35641 items_per_second=13.0292M/s
unpredictable_prepend_key_prefix<unodb::db>                 19.5 us         19.5 us        35641 items_per_second=12.9223M/s
unpredictable_prepend_key_prefix<unodb::db>                 19.6 us         19.6 us        35641 items_per_second=12.8779M/s
unpredictable_prepend_key_prefix<unodb::db>                 19.5 us         19.5 us        35641 items_per_second=12.9196M/s
unpredictable_prepend_key_prefix<unodb::db>                 19.5 us         19.5 us        35641 items_per_second=12.935M/s
unpredictable_prepend_key_prefix<unodb::db>_mean            19.4 us         19.4 us            9 items_per_second=13.0164M/s
unpredictable_prepend_key_prefix<unodb::db>_median          19.5 us         19.4 us            9 items_per_second=12.9692M/s
unpredictable_prepend_key_prefix<unodb::db>_stddev         0.181 us        0.180 us            9 items_per_second=121.765k/s
RUNNING: ./micro_benchmark_key_prefix --benchmark_repetitions=9 --benchmark_filter=unodb::mutex_db --benchmark_out=/tmp/tmph01psdm5
2021-03-08T05:38:17+01:00
Running ./micro_benchmark_key_prefix
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 2.02, 1.13, 0.57
----------------------------------------------------------------------------------------------------------------------
Benchmark                                                            Time             CPU   Iterations UserCounters...
----------------------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<unodb::mutex_db>                  1.11 us         1.11 us       623232 items_per_second=18.8791M/s
unpredictable_get_shared_length<unodb::mutex_db>                  1.12 us         1.12 us       623232 items_per_second=18.7181M/s
unpredictable_get_shared_length<unodb::mutex_db>                  1.12 us         1.12 us       623232 items_per_second=18.7286M/s
unpredictable_get_shared_length<unodb::mutex_db>                  1.11 us         1.11 us       623232 items_per_second=18.8958M/s
unpredictable_get_shared_length<unodb::mutex_db>                  1.08 us         1.09 us       623232 items_per_second=19.3321M/s
unpredictable_get_shared_length<unodb::mutex_db>                  1.10 us         1.10 us       623232 items_per_second=19.075M/s
unpredictable_get_shared_length<unodb::mutex_db>                  1.12 us         1.12 us       623232 items_per_second=18.7158M/s
unpredictable_get_shared_length<unodb::mutex_db>                  1.12 us         1.12 us       623232 items_per_second=18.7086M/s
unpredictable_get_shared_length<unodb::mutex_db>                  1.10 us         1.11 us       623232 items_per_second=18.9894M/s
unpredictable_get_shared_length<unodb::mutex_db>_mean             1.11 us         1.11 us            9 items_per_second=18.8936M/s
unpredictable_get_shared_length<unodb::mutex_db>_median           1.11 us         1.11 us            9 items_per_second=18.8791M/s
unpredictable_get_shared_length<unodb::mutex_db>_stddev          0.012 us        0.012 us            9 items_per_second=211.665k/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>              22.4 us         22.3 us        31721 items_per_second=11.2891M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>              22.1 us         22.1 us        31721 items_per_second=11.4018M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>              22.4 us         22.3 us        31721 items_per_second=11.2858M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>              22.3 us         22.2 us        31721 items_per_second=11.3282M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>              22.2 us         22.1 us        31721 items_per_second=11.3843M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>              22.4 us         22.3 us        31721 items_per_second=11.2846M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>              22.2 us         22.1 us        31721 items_per_second=11.3847M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>              22.4 us         22.3 us        31721 items_per_second=11.2785M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>              22.3 us         22.3 us        31721 items_per_second=11.2962M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>_mean         22.3 us         22.3 us            9 items_per_second=11.3259M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>_median       22.3 us         22.3 us            9 items_per_second=11.2962M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>_stddev      0.100 us        0.099 us            9 items_per_second=50.5303k/s
unpredictable_cut_key_prefix<unodb::mutex_db>                     22.8 us         22.8 us        31124 items_per_second=11.0594M/s
unpredictable_cut_key_prefix<unodb::mutex_db>                     22.7 us         22.7 us        31124 items_per_second=11.1079M/s
unpredictable_cut_key_prefix<unodb::mutex_db>                     22.9 us         22.9 us        31124 items_per_second=11.0067M/s
unpredictable_cut_key_prefix<unodb::mutex_db>                     22.8 us         22.8 us        31124 items_per_second=11.0684M/s
unpredictable_cut_key_prefix<unodb::mutex_db>                     23.0 us         22.9 us        31124 items_per_second=10.9818M/s
unpredictable_cut_key_prefix<unodb::mutex_db>                     23.0 us         23.0 us        31124 items_per_second=10.9796M/s
unpredictable_cut_key_prefix<unodb::mutex_db>                     23.0 us         23.0 us        31124 items_per_second=10.9761M/s
unpredictable_cut_key_prefix<unodb::mutex_db>                     23.0 us         23.0 us        31124 items_per_second=10.9648M/s
unpredictable_cut_key_prefix<unodb::mutex_db>                     22.8 us         22.8 us        31124 items_per_second=11.0536M/s
unpredictable_cut_key_prefix<unodb::mutex_db>_mean                22.9 us         22.9 us            9 items_per_second=11.022M/s
unpredictable_cut_key_prefix<unodb::mutex_db>_median              22.9 us         22.9 us            9 items_per_second=11.0067M/s
unpredictable_cut_key_prefix<unodb::mutex_db>_stddev             0.106 us        0.106 us            9 items_per_second=51.1626k/s
unpredictable_prepend_key_prefix<unodb::mutex_db>                 22.2 us         22.2 us        31348 items_per_second=11.3494M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>                 22.3 us         22.3 us        31348 items_per_second=11.3089M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>                 22.2 us         22.2 us        31348 items_per_second=11.3638M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>                 22.3 us         22.3 us        31348 items_per_second=11.3127M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>                 22.3 us         22.2 us        31348 items_per_second=11.3301M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>                 22.2 us         22.2 us        31348 items_per_second=11.3582M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>                 22.4 us         22.3 us        31348 items_per_second=11.2871M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>                 22.3 us         22.3 us        31348 items_per_second=11.301M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>                 22.4 us         22.3 us        31348 items_per_second=11.2875M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>_mean            22.3 us         22.3 us            9 items_per_second=11.3221M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>_median          22.3 us         22.3 us            9 items_per_second=11.3127M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>_stddev         0.056 us        0.058 us            9 items_per_second=29.5253k/s
Comparing unodb::db to unodb::mutex_db (from ./micro_benchmark_key_prefix)
Benchmark                                                                                     Time             CPU      Time Old      Time New       CPU Old       CPU New
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>                           +0.3005         +0.3026             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>                           +0.3113         +0.3126             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>                           +0.3083         +0.3101             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>                           +0.3355         +0.3376             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>                           +0.2788         +0.2803             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>                           +0.2886         +0.2906             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>                           +0.3289         +0.3313             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>                           +0.3440         +0.3460             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>                           +0.3252         +0.3280             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>_mean                      +0.3133         +0.3153             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>_median                    +0.3095         +0.3110             1             1             1             1
unpredictable_get_shared_length<[unodb::db vs. unodb::mutex_db]>_stddev                    +0.2097         +0.1996             0             0             0             0
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>                       +0.2362         +0.2362            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>                       +0.2156         +0.2156            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>                       +0.2189         +0.2202            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>                       +0.2138         +0.2141            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>                       +0.2126         +0.2127            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>                       +0.2262         +0.2262            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>                       +0.2168         +0.2172            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>                       +0.1988         +0.1991            19            22            19            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>                       +0.2090         +0.2093            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>_pvalue                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>_mean                  +0.2164         +0.2167            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>_median                +0.2221         +0.2221            18            22            18            22
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::mutex_db]>_stddev                -0.4185         -0.4141             0             0             0             0
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>                              +0.2058         +0.2059            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>                              +0.2081         +0.2076            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>                              +0.2116         +0.2117            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>                              +0.2140         +0.2137            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>                              +0.2103         +0.2100            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>                              +0.2256         +0.2252            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>                              +0.2211         +0.2205            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>                              +0.2158         +0.2153            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>                              +0.2021         +0.2018            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>_mean                         +0.2127         +0.2124            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>_median                       +0.2116         +0.2117            19            23            19            23
unpredictable_cut_key_prefix<[unodb::db vs. unodb::mutex_db]>_stddev                       +0.1919         +0.2001             0             0             0             0
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>                          +0.1423         +0.1427            19            22            19            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>                          +0.1674         +0.1670            19            22            19            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>                          +0.1614         +0.1612            19            22            19            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>                          +0.1583         +0.1582            19            22            19            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>                          +0.1500         +0.1500            19            22            19            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>                          +0.1374         +0.1377            20            22            20            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>                          +0.1406         +0.1409            20            22            20            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>                          +0.1428         +0.1432            20            22            20            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>                          +0.1456         +0.1460            20            22            19            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>_mean                     +0.1494         +0.1496            19            22            19            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>_median                   +0.1461         +0.1464            19            22            19            22
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::mutex_db]>_stddev                   -0.6894         -0.6782             0             0             0             0
````