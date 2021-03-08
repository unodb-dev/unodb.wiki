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
## perf stat unodb::db
````
$ perf stat ./micro_benchmark_key_prefix --benchmark_filter=unodb::db
2021-03-08T06:36:22+01:00
Running ./micro_benchmark_key_prefix
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.48, 2.01, 2.09
---------------------------------------------------------------------------------------------------------
Benchmark                                               Time             CPU   Iterations UserCounters...
---------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<unodb::db>          0.859 us        0.861 us       820102 items_per_second=24.3761M/s
unpredictable_leaf_key_prefix_split<unodb::db>       18.2 us         18.1 us        38641 items_per_second=13.9126M/s
unpredictable_cut_key_prefix<unodb::db>              18.9 us         18.8 us        37361 items_per_second=13.3823M/s
unpredictable_prepend_key_prefix<unodb::db>          19.9 us         19.8 us        35661 items_per_second=12.7191M/s

 Performance counter stats for './micro_benchmark_key_prefix --benchmark_filter=unodb::db':

         13,678.21 msec task-clock                #    0.998 CPUs utilized          
             1,417      context-switches          #    0.104 K/sec                  
                 1      cpu-migrations            #    0.000 K/sec                  
               186      page-faults               #    0.014 K/sec                  
    50,230,621,933      cycles                    #    3.672 GHz                      (83.34%)
    12,444,246,202      stalled-cycles-frontend   #   24.77% frontend cycles idle     (83.35%)
     6,488,622,182      stalled-cycles-backend    #   12.92% backend cycles idle      (66.61%)
   106,136,508,273      instructions              #    2.11  insn per cycle         
                                                  #    0.12  stalled cycles per insn  (83.32%)
    20,432,058,951      branches                  # 1493.767 M/sec                    (83.35%)
       134,387,620      branch-misses             #    0.66% of all branches          (83.35%)

      13.711730456 seconds time elapsed

      12.849154000 seconds user
       0.836075000 seconds sys
````
## perf stat unodb::olc_db
````
$ perf stat ./micro_benchmark_key_prefix --benchmark_filter=unodb::olc_db
2021-03-08T06:37:23+01:00
Running ./micro_benchmark_key_prefix
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.44, 1.91, 2.05
-------------------------------------------------------------------------------------------------------------
Benchmark                                                   Time             CPU   Iterations UserCounters...
-------------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<unodb::olc_db>           2.06 us         2.07 us       327679 items_per_second=10.1603M/s
unpredictable_leaf_key_prefix_split<unodb::olc_db>       52.2 us         52.1 us        13215 items_per_second=4.83241M/s
unpredictable_cut_key_prefix<unodb::olc_db>              55.4 us         55.3 us        12671 items_per_second=4.56009M/s
unpredictable_prepend_key_prefix<unodb::olc_db>          67.4 us         67.3 us        10831 items_per_second=3.74323M/s

 Performance counter stats for './micro_benchmark_key_prefix --benchmark_filter=unodb::olc_db':

          8,970.35 msec task-clock                #    0.998 CPUs utilized          
                13      context-switches          #    0.001 K/sec                  
                 0      cpu-migrations            #    0.000 K/sec                  
               199      page-faults               #    0.022 K/sec                  
    32,874,361,922      cycles                    #    3.665 GHz                      (83.34%)
    12,567,474,950      stalled-cycles-frontend   #   38.23% frontend cycles idle     (83.32%)
     6,132,246,455      stalled-cycles-backend    #   18.65% backend cycles idle      (66.65%)
    52,697,510,046      instructions              #    1.60  insn per cycle         
                                                  #    0.24  stalled cycles per insn  (83.32%)
    10,149,593,916      branches                  # 1131.460 M/sec                    (83.33%)
        44,226,247      branch-misses             #    0.44% of all branches          (83.36%)

       8.988090970 seconds time elapsed

       8.690648000 seconds user
       0.280085000 seconds sys

````
## perf stat unodb::mutex_db
````
$ perf stat ./micro_benchmark_key_prefix --benchmark_filter=unodb::mutex_db
2021-03-08T06:39:27+01:00
Running ./micro_benchmark_key_prefix
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.47, 1.76, 1.98
---------------------------------------------------------------------------------------------------------------
Benchmark                                                     Time             CPU   Iterations UserCounters...
---------------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<unodb::mutex_db>           1.15 us         1.15 us       607452 items_per_second=18.2937M/s
unpredictable_leaf_key_prefix_split<unodb::mutex_db>       22.1 us         22.1 us        30893 items_per_second=11.4091M/s
unpredictable_cut_key_prefix<unodb::mutex_db>              23.6 us         23.5 us        29733 items_per_second=10.7187M/s
unpredictable_prepend_key_prefix<unodb::mutex_db>          22.8 us         22.7 us        30972 items_per_second=11.1037M/s

 Performance counter stats for './micro_benchmark_key_prefix --benchmark_filter=unodb::mutex_db':

         13,476.56 msec task-clock                #    0.998 CPUs utilized          
               563      context-switches          #    0.042 K/sec                  
                 1      cpu-migrations            #    0.000 K/sec                  
               188      page-faults               #    0.014 K/sec                  
    48,719,574,197      cycles                    #    3.615 GHz                      (83.34%)
    12,062,233,886      stalled-cycles-frontend   #   24.76% frontend cycles idle     (83.33%)
     6,364,944,820      stalled-cycles-backend    #   13.06% backend cycles idle      (66.65%)
    99,717,021,872      instructions              #    2.05  insn per cycle         
                                                  #    0.12  stalled cycles per insn  (83.33%)
    19,679,856,480      branches                  # 1460.302 M/sec                    (83.33%)
       134,354,714      branch-misses             #    0.68% of all branches          (83.35%)

      13.500866871 seconds time elapsed

      12.867674000 seconds user
       0.611984000 seconds sys
````
# micro_benchmark_node4
## olc_db
````
$ python3 ../../3rd_party/benchmark/tools/compare.py filters ./micro_benchmark_node4 unodb::db unodb::olc_db
RUNNING: ./micro_benchmark_node4 --benchmark_filter=unodb::db --benchmark_out=/tmp/tmphtb73eu7
2021-03-08T05:55:57+01:00
Running ./micro_benchmark_node4
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.43, 1.47, 1.28
-------------------------------------------------------------------------------------------------------------------
Benchmark                                                         Time             CPU   Iterations UserCounters...
-------------------------------------------------------------------------------------------------------------------
full_node4_sequential_insert<unodb::db>/100                    7.60 us         7.61 us        92507 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.1364M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/512                    38.2 us         38.2 us        18247 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=13.3987M/s size=64.626k
full_node4_sequential_insert<unodb::db>/4096                    331 us          331 us         2120 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=12.3593M/s size=516.142k
full_node4_sequential_insert<unodb::db>/32768                  3627 us         3627 us          192 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.03431M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/65535                  8161 us         8161 us           84 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.03003M/s size=8.06248M
full_node4_random_insert<unodb::db>/100                        10.1 us         10.1 us        69919 items_per_second=9.86005M/s
full_node4_random_insert<unodb::db>/512                        50.5 us         50.5 us        13917 items_per_second=10.1427M/s
full_node4_random_insert<unodb::db>/4096                        424 us          424 us         1633 items_per_second=9.66692M/s
full_node4_random_insert<unodb::db>/32768                      4458 us         4458 us          159 items_per_second=7.34986M/s
full_node4_random_insert<unodb::db>/65535                     10020 us        10020 us           70 items_per_second=6.5406M/s
minimal_node4_sequential_insert<unodb::db>/16                  2.32 us         2.32 us       298730 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.88576M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/64                  6.67 us         6.68 us       106196 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.58797M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/255                 25.7 us         25.7 us        27270 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.92109M/s size=40.2031k
minimal_node4_random_insert<unodb::db>/16                      2.38 us         2.38 us       285247 items_per_second=6.72109M/s
minimal_node4_random_insert<unodb::db>/64                      8.04 us         8.05 us        87190 items_per_second=7.95242M/s
minimal_node4_random_insert<unodb::db>/255                     32.2 us         32.2 us        22140 items_per_second=7.91773M/s
node4_full_scan<unodb::db>/100                                 3.04 us         3.04 us       230995 items_per_second=32.9377M/s size=12.7861k
node4_full_scan<unodb::db>/512                                 19.4 us         19.4 us        35360 items_per_second=26.398M/s size=64.626k
node4_full_scan<unodb::db>/4096                                 225 us          225 us         3094 items_per_second=18.1935M/s size=516.142k
node4_full_scan<unodb::db>/32768                               2076 us         2076 us          332 items_per_second=15.7822M/s size=4.03137M
node4_full_scan<unodb::db>/65535                               4428 us         4428 us          161 items_per_second=14.8011M/s size=8.06248M
node4_random_gets<unodb::db>/100                               54.0 us         54.1 us        12941 items_per_second=1.84984M/s size=12.7861k
node4_random_gets<unodb::db>/512                                280 us          281 us         2520 items_per_second=1.82472M/s size=64.626k
node4_random_gets<unodb::db>/4096                              2385 us         2390 us          297 items_per_second=1.71351M/s size=516.142k
node4_random_gets<unodb::db>/32768                            21311 us        21498 us           33 items_per_second=1.52427M/s size=4.03137M
node4_random_gets<unodb::db>/65535                            45460 us        46068 us           15 items_per_second=1.42257M/s size=8.06248M
full_node4_sequential_delete<unodb::db>/100                    6.44 us         6.44 us       108351 items_per_second=15.6929M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/512                    35.7 us         35.7 us        19907 items_per_second=14.3604M/s size=64.626k
full_node4_sequential_delete<unodb::db>/4096                    349 us          349 us         2009 items_per_second=11.7549M/s size=516.142k
full_node4_sequential_delete<unodb::db>/32768                  3095 us         3095 us          225 items_per_second=10.5886M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/65534                  6334 us         6334 us          109 items_per_second=10.3468M/s size=8.06238M
full_node4_random_deletes<unodb::db>/100                       8.57 us         8.56 us        81704 items_per_second=11.6762M/s size=12.7861k
full_node4_random_deletes<unodb::db>/512                       46.3 us         46.3 us        15135 items_per_second=11.0601M/s size=64.626k
full_node4_random_deletes<unodb::db>/4096                       464 us          464 us         1498 items_per_second=8.83167M/s size=516.142k
full_node4_random_deletes<unodb::db>/32768                     5955 us         5955 us          129 items_per_second=5.50263M/s size=4.03137M
full_node4_random_deletes<unodb::db>/65534                    15699 us        15699 us           41 items_per_second=4.17436M/s size=8.06238M
full_node4_to_minimal_sequential_delete<unodb::db>/100         5.79 us         5.78 us       126642 items_per_second=8.82018M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/512         29.2 us         29.2 us        23612 items_per_second=8.79573M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/4096         265 us          265 us         2586 items_per_second=7.72939M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/32768       2330 us         2330 us          301 items_per_second=7.03092M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/65532       5796 us         5796 us          127 items_per_second=5.65345M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/100             6.17 us         6.16 us       113188 items_per_second=16.2282M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/512             31.0 us         30.9 us        22280 items_per_second=16.545M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/4096             297 us          297 us         2318 items_per_second=13.7923M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/32768           3501 us         3501 us          205 items_per_second=9.35868M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/65532          10893 us        10893 us           65 items_per_second=6.01607M/s size=8.06212M
shrink_node16_to_node4_sequentially<unodb::db>/25              4.06 us         4.04 us       174546 items_per_second=6.18333M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/64              9.38 us         9.34 us        75172 items_per_second=6.85589M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/512             71.6 us         71.4 us         9830 items_per_second=7.16873M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/4096             652 us          651 us         1051 items_per_second=6.29134M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/16383           2825 us         2823 us          247 items_per_second=5.80343M/s size=11.5775M
shrink_node16_to_node4_randomly<unodb::db>/25                  3.90 us         3.88 us       178937 items_per_second=6.43934M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/64                  8.37 us         8.32 us        85787 items_per_second=7.69229M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/512                 68.7 us         68.5 us        10140 items_per_second=7.47193M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/4096                 641 us          640 us         1088 items_per_second=6.39962M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/16383               3346 us         3344 us          208 items_per_second=4.89911M/s size=11.5774M
RUNNING: ./micro_benchmark_node4 --benchmark_filter=unodb::olc_db --benchmark_out=/tmp/tmpnjor5h_8
2021-03-08T05:58:03+01:00
Running ./micro_benchmark_node4
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 2.07, 1.72, 1.40
-----------------------------------------------------------------------------------------------------------------------
Benchmark                                                             Time             CPU   Iterations UserCounters...
-----------------------------------------------------------------------------------------------------------------------
full_node4_sequential_insert<unodb::olc_db>/100                    18.7 us         18.7 us        37014 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=5.34502M/s size=14.8125k
full_node4_sequential_insert<unodb::olc_db>/512                    98.3 us         98.4 us         7103 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=5.20506M/s size=74.8125k
full_node4_sequential_insert<unodb::olc_db>/4096                    828 us          828 us          845 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=4.94457M/s size=597.5k
full_node4_sequential_insert<unodb::olc_db>/32768                  7569 us         7569 us           94 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=4.32934M/s size=4.66681M
full_node4_sequential_insert<unodb::olc_db>/65535                 16194 us        16194 us           43 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=4.04681M/s size=9.33331M
full_node4_random_insert<unodb::olc_db>/100                        20.0 us         20.1 us        33714 items_per_second=4.98652M/s
full_node4_random_insert<unodb::olc_db>/512                         106 us          106 us         6813 items_per_second=4.82295M/s
full_node4_random_insert<unodb::olc_db>/4096                        883 us          883 us          793 items_per_second=4.6413M/s
full_node4_random_insert<unodb::olc_db>/32768                      8494 us         8494 us           82 items_per_second=3.8576M/s
full_node4_random_insert<unodb::olc_db>/65535                     18309 us        18309 us           37 items_per_second=3.57943M/s
minimal_node4_sequential_insert<unodb::olc_db>/16                  4.57 us         4.57 us       155035 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=3.50113M/s size=3.125k
minimal_node4_sequential_insert<unodb::olc_db>/64                  15.4 us         15.4 us        45395 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=4.14662M/s size=12.125k
minimal_node4_sequential_insert<unodb::olc_db>/255                 60.6 us         60.6 us        11409 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=4.20643M/s size=47.9375k
minimal_node4_random_insert<unodb::olc_db>/16                      4.44 us         4.44 us       159681 items_per_second=3.60167M/s
minimal_node4_random_insert<unodb::olc_db>/64                      16.3 us         16.3 us        42009 items_per_second=3.92691M/s
minimal_node4_random_insert<unodb::olc_db>/255                     66.9 us         66.9 us        10619 items_per_second=3.81111M/s
node4_full_scan<unodb::olc_db>/100                                 9.50 us         9.50 us        72885 items_per_second=10.5265M/s size=14.8125k
node4_full_scan<unodb::olc_db>/512                                 52.5 us         52.5 us        13460 items_per_second=9.7431M/s size=74.8125k
node4_full_scan<unodb::olc_db>/4096                                 491 us          491 us         1427 items_per_second=8.34277M/s size=597.5k
node4_full_scan<unodb::olc_db>/32768                               4338 us         4338 us          164 items_per_second=7.5539M/s size=4.66681M
node4_full_scan<unodb::olc_db>/65535                               8907 us         8907 us           79 items_per_second=7.35786M/s size=9.33331M
node4_random_gets<unodb::olc_db>/100                               61.8 us         62.0 us        11289 items_per_second=1.61255M/s size=14.8125k
node4_random_gets<unodb::olc_db>/512                                315 us          317 us         2198 items_per_second=1.61758M/s size=74.8125k
node4_random_gets<unodb::olc_db>/4096                              2652 us         2662 us          263 items_per_second=1.53864M/s size=597.5k
node4_random_gets<unodb::olc_db>/32768                            24223 us        24322 us           29 items_per_second=1.34723M/s size=4.66681M
node4_random_gets<unodb::olc_db>/65535                            49909 us        50118 us           14 items_per_second=1.30761M/s size=9.33331M
full_node4_sequential_delete<unodb::olc_db>/100                    20.7 us         20.7 us        34080 items_per_second=4.87236M/s size=14.8125k
full_node4_sequential_delete<unodb::olc_db>/512                     108 us          108 us         6485 items_per_second=4.75822M/s size=74.8125k
full_node4_sequential_delete<unodb::olc_db>/4096                    929 us          929 us          753 items_per_second=4.4116M/s size=597.5k
full_node4_sequential_delete<unodb::olc_db>/32768                  7790 us         7790 us           90 items_per_second=4.20633M/s size=4.66681M
full_node4_sequential_delete<unodb::olc_db>/65534                 15462 us        15462 us           45 items_per_second=4.23852M/s size=9.33319M
full_node4_random_deletes<unodb::olc_db>/100                       21.6 us         21.6 us        32268 items_per_second=4.6292M/s size=14.8125k
full_node4_random_deletes<unodb::olc_db>/512                        113 us          113 us         6191 items_per_second=4.52149M/s size=74.8125k
full_node4_random_deletes<unodb::olc_db>/4096                      1005 us         1005 us          683 items_per_second=4.07469M/s size=597.5k
full_node4_random_deletes<unodb::olc_db>/32768                    10578 us        10578 us           61 items_per_second=3.09765M/s size=4.66681M
full_node4_random_deletes<unodb::olc_db>/65534                    28510 us        28510 us           24 items_per_second=2.29865M/s size=9.33319M
full_node4_to_minimal_sequential_delete<unodb::olc_db>/100         13.1 us         13.1 us        53363 items_per_second=3.90397M/s size=14.8125k
full_node4_to_minimal_sequential_delete<unodb::olc_db>/512         65.0 us         65.0 us        10671 items_per_second=3.95108M/s size=74.8125k
full_node4_to_minimal_sequential_delete<unodb::olc_db>/4096         562 us          562 us         1248 items_per_second=3.64741M/s size=597.5k
full_node4_to_minimal_sequential_delete<unodb::olc_db>/32768       4776 us         4776 us          145 items_per_second=3.43097M/s size=4.66681M
full_node4_to_minimal_sequential_delete<unodb::olc_db>/65532      10612 us        10612 us           65 items_per_second=3.08774M/s size=9.33289M
full_node4_to_minimal_random_delete<unodb::olc_db>/100             13.2 us         13.2 us        52916 items_per_second=7.58648M/s size=14.8125k
full_node4_to_minimal_random_delete<unodb::olc_db>/512             66.9 us         66.9 us        10502 items_per_second=7.65829M/s size=74.8125k
full_node4_to_minimal_random_delete<unodb::olc_db>/4096             598 us          598 us         1163 items_per_second=6.84604M/s size=597.5k
full_node4_to_minimal_random_delete<unodb::olc_db>/32768           6397 us         6397 us          118 items_per_second=5.12234M/s size=4.66681M
full_node4_to_minimal_random_delete<unodb::olc_db>/65532          16881 us        16882 us           42 items_per_second=3.88178M/s size=9.33289M
shrink_node16_to_node4_sequentially<unodb::olc_db>/25              8.90 us         8.87 us        78538 items_per_second=2.81904M/s size=20.6719k
shrink_node16_to_node4_sequentially<unodb::olc_db>/64              22.2 us         22.2 us        31537 items_per_second=2.88812M/s size=52.5k
shrink_node16_to_node4_sequentially<unodb::olc_db>/512              176 us          175 us         4003 items_per_second=2.91739M/s size=418.812k
shrink_node16_to_node4_sequentially<unodb::olc_db>/4096            1496 us         1495 us          471 items_per_second=2.74022M/s size=3.271M
shrink_node16_to_node4_sequentially<unodb::olc_db>/16383           6307 us         6306 us          110 items_per_second=2.59806M/s size=13.0827M
shrink_node16_to_node4_randomly<unodb::olc_db>/25                  9.12 us         9.09 us        76805 items_per_second=2.75032M/s size=20.4844k
shrink_node16_to_node4_randomly<unodb::olc_db>/64                  21.5 us         21.5 us        33174 items_per_second=2.9802M/s size=52.3125k
shrink_node16_to_node4_randomly<unodb::olc_db>/512                  176 us          176 us         3928 items_per_second=2.90485M/s size=418.688k
shrink_node16_to_node4_randomly<unodb::olc_db>/4096                1508 us         1508 us          464 items_per_second=2.71701M/s size=3.27081M
shrink_node16_to_node4_randomly<unodb::olc_db>/16383               7088 us         7086 us          103 items_per_second=2.31208M/s size=13.0825M
Comparing unodb::db to unodb::olc_db (from ./micro_benchmark_node4)
Benchmark                                                                                      Time             CPU      Time Old      Time New       CPU Old       CPU New
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------
full_node4_sequential_insert<[unodb::db vs. unodb::olc_db]>/100                             +1.4594         +1.4577             8            19             8            19
full_node4_sequential_insert<[unodb::db vs. unodb::olc_db]>/512                             +1.5742         +1.5742            38            98            38            98
full_node4_sequential_insert<[unodb::db vs. unodb::olc_db]>/4096                            +1.5000         +1.4996           331           828           331           828
full_node4_sequential_insert<[unodb::db vs. unodb::olc_db]>/32768                           +1.0867         +1.0868          3627          7569          3627          7569
full_node4_sequential_insert<[unodb::db vs. unodb::olc_db]>/65535                           +0.9842         +0.9843          8161         16194          8161         16194
full_node4_random_insert<[unodb::db vs. unodb::olc_db]>/100                                 +0.9787         +0.9773            10            20            10            20
full_node4_random_insert<[unodb::db vs. unodb::olc_db]>/512                                 +1.1029         +1.1030            50           106            50           106
full_node4_random_insert<[unodb::db vs. unodb::olc_db]>/4096                                +1.0827         +1.0828           424           883           424           883
full_node4_random_insert<[unodb::db vs. unodb::olc_db]>/32768                               +0.9053         +0.9053          4458          8494          4458          8494
full_node4_random_insert<[unodb::db vs. unodb::olc_db]>/65535                               +0.8272         +0.8273         10020         18309         10020         18309
minimal_node4_sequential_insert<[unodb::db vs. unodb::olc_db]>/16                           +0.9707         +0.9667             2             5             2             5
minimal_node4_sequential_insert<[unodb::db vs. unodb::olc_db]>/64                           +1.3138         +1.3122             7            15             7            15
minimal_node4_sequential_insert<[unodb::db vs. unodb::olc_db]>/255                          +1.3599         +1.3586            26            61            26            61
minimal_node4_random_insert<[unodb::db vs. unodb::olc_db]>/16                               +0.8674         +0.8661             2             4             2             4
minimal_node4_random_insert<[unodb::db vs. unodb::olc_db]>/64                               +1.0249         +1.0251             8            16             8            16
minimal_node4_random_insert<[unodb::db vs. unodb::olc_db]>/255                              +1.0777         +1.0775            32            67            32            67
node4_full_scan<[unodb::db vs. unodb::olc_db]>/100                                          +2.1291         +2.1290             3             9             3             9
node4_full_scan<[unodb::db vs. unodb::olc_db]>/512                                          +1.7093         +1.7094            19            53            19            53
node4_full_scan<[unodb::db vs. unodb::olc_db]>/4096                                         +1.1808         +1.1807           225           491           225           491
node4_full_scan<[unodb::db vs. unodb::olc_db]>/32768                                        +1.0893         +1.0893          2076          4338          2076          4338
node4_full_scan<[unodb::db vs. unodb::olc_db]>/65535                                        +1.0116         +1.0116          4428          8907          4428          8907
node4_random_gets<[unodb::db vs. unodb::olc_db]>/100                                        +0.1456         +0.1472            54            62            54            62
node4_random_gets<[unodb::db vs. unodb::olc_db]>/512                                        +0.1258         +0.1281           280           315           281           317
node4_random_gets<[unodb::db vs. unodb::olc_db]>/4096                                       +0.1120         +0.1137          2385          2652          2390          2662
node4_random_gets<[unodb::db vs. unodb::olc_db]>/32768                                      +0.1367         +0.1314         21311         24223         21498         24322
node4_random_gets<[unodb::db vs. unodb::olc_db]>/65535                                      +0.0979         +0.0879         45460         49909         46068         50118
full_node4_sequential_delete<[unodb::db vs. unodb::olc_db]>/100                             +2.2194         +2.2208             6            21             6            21
full_node4_sequential_delete<[unodb::db vs. unodb::olc_db]>/512                             +2.0181         +2.0180            36           108            36           108
full_node4_sequential_delete<[unodb::db vs. unodb::olc_db]>/4096                            +1.6645         +1.6645           349           929           349           929
full_node4_sequential_delete<[unodb::db vs. unodb::olc_db]>/32768                           +1.5174         +1.5173          3095          7790          3095          7790
full_node4_sequential_delete<[unodb::db vs. unodb::olc_db]>/65534                           +1.4412         +1.4411          6334         15462          6334         15462
full_node4_random_deletes<[unodb::db vs. unodb::olc_db]>/100                                +1.5208         +1.5223             9            22             9            22
full_node4_random_deletes<[unodb::db vs. unodb::olc_db]>/512                                +1.4460         +1.4461            46           113            46           113
full_node4_random_deletes<[unodb::db vs. unodb::olc_db]>/4096                               +1.1674         +1.1674           464          1005           464          1005
full_node4_random_deletes<[unodb::db vs. unodb::olc_db]>/32768                              +0.7764         +0.7764          5955         10578          5955         10578
full_node4_random_deletes<[unodb::db vs. unodb::olc_db]>/65534                              +0.8160         +0.8160         15699         28510         15699         28510
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::olc_db]>/100                  +1.2565         +1.2593             6            13             6            13
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::olc_db]>/512                  +1.2257         +1.2262            29            65            29            65
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::olc_db]>/4096                 +1.1192         +1.1191           265           562           265           562
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::olc_db]>/32768                +1.0493         +1.0492          2330          4776          2330          4776
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::olc_db]>/65532                +0.8309         +0.8309          5796         10612          5796         10612
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::olc_db]>/100                      +1.1375         +1.1391             6            13             6            13
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::olc_db]>/512                      +1.1601         +1.1604            31            67            31            67
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::olc_db]>/4096                     +1.0145         +1.0146           297           598           297           598
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::olc_db]>/32768                    +0.8271         +0.8270          3501          6397          3501          6397
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::olc_db]>/65532                    +0.5498         +0.5498         10893         16881         10893         16882
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::olc_db]>/25                       +1.1957         +1.1934             4             9             4             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::olc_db]>/64                       +1.3659         +1.3738             9            22             9            22
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::olc_db]>/512                      +1.4533         +1.4572            72           176            71           175
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::olc_db]>/4096                     +1.2953         +1.2959           652          1496           651          1495
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::olc_db]>/16383                    +1.2328         +1.2338          2825          6307          2823          6306
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::olc_db]>/25                           +1.3388         +1.3413             4             9             4             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::olc_db]>/64                           +1.5717         +1.5811             8            22             8            21
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::olc_db]>/512                          +1.5668         +1.5722            69           176            69           176
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::olc_db]>/4096                         +1.3546         +1.3554           641          1508           640          1508
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::olc_db]>/16383                        +1.1182         +1.1189          3346          7088          3344          7086
````
## mutex_db
````
$ python3 ../../3rd_party/benchmark/tools/compare.py filters ./micro_benchmark_node4 unodb::db unodb::mutex_db
RUNNING: ./micro_benchmark_node4 --benchmark_filter=unodb::db --benchmark_out=/tmp/tmp12q4kqto
2021-03-08T06:30:29+01:00
Running ./micro_benchmark_node4
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.81, 2.18, 2.12
-------------------------------------------------------------------------------------------------------------------
Benchmark                                                         Time             CPU   Iterations UserCounters...
-------------------------------------------------------------------------------------------------------------------
full_node4_sequential_insert<unodb::db>/100                    7.64 us         7.65 us        95212 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.0689M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/512                    37.5 us         37.5 us        19060 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=13.6601M/s size=64.626k
full_node4_sequential_insert<unodb::db>/4096                    329 us          329 us         2159 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=12.4473M/s size=516.142k
full_node4_sequential_insert<unodb::db>/32768                  3601 us         3601 us          191 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.09858M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/65535                  8229 us         8228 us           85 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.96442M/s size=8.06248M
full_node4_random_insert<unodb::db>/100                        9.85 us         9.86 us        69449 items_per_second=10.1426M/s
full_node4_random_insert<unodb::db>/512                        50.3 us         50.3 us        13885 items_per_second=10.171M/s
full_node4_random_insert<unodb::db>/4096                        418 us          418 us         1643 items_per_second=9.80942M/s
full_node4_random_insert<unodb::db>/32768                      4375 us         4375 us          161 items_per_second=7.48901M/s
full_node4_random_insert<unodb::db>/65535                      9889 us         9889 us           72 items_per_second=6.62736M/s
minimal_node4_sequential_insert<unodb::db>/16                  2.32 us         2.32 us       301405 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.88372M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/64                  6.58 us         6.59 us       108070 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.70986M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/255                 25.5 us         25.5 us        27956 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.0062M/s size=40.2031k
minimal_node4_random_insert<unodb::db>/16                      2.35 us         2.35 us       294016 items_per_second=6.80916M/s
minimal_node4_random_insert<unodb::db>/64                      7.91 us         7.91 us        88335 items_per_second=8.08701M/s
minimal_node4_random_insert<unodb::db>/255                     31.4 us         31.4 us        22864 items_per_second=8.11618M/s
node4_full_scan<unodb::db>/100                                 2.97 us         2.97 us       231399 items_per_second=33.6954M/s size=12.7861k
node4_full_scan<unodb::db>/512                                 19.5 us         19.5 us        36168 items_per_second=26.2569M/s size=64.626k
node4_full_scan<unodb::db>/4096                                 220 us          220 us         3174 items_per_second=18.5957M/s size=516.142k
node4_full_scan<unodb::db>/32768                               2080 us         2080 us          339 items_per_second=15.7501M/s size=4.03137M
node4_full_scan<unodb::db>/65535                               4407 us         4407 us          161 items_per_second=14.8716M/s size=8.06248M
node4_random_gets<unodb::db>/100                               53.4 us         53.5 us        13347 items_per_second=1.87074M/s size=12.7861k
node4_random_gets<unodb::db>/512                                281 us          282 us         2468 items_per_second=1.81712M/s size=64.626k
node4_random_gets<unodb::db>/4096                              2400 us         2405 us          296 items_per_second=1.7031M/s size=516.142k
node4_random_gets<unodb::db>/32768                            21457 us        21663 us           32 items_per_second=1.51264M/s size=4.03137M
node4_random_gets<unodb::db>/65535                            42807 us        43266 us           16 items_per_second=1.51472M/s size=8.06248M
full_node4_sequential_delete<unodb::db>/100                    6.43 us         6.42 us       111779 items_per_second=15.735M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/512                    34.8 us         34.8 us        19573 items_per_second=14.7336M/s size=64.626k
full_node4_sequential_delete<unodb::db>/4096                    338 us          338 us         2060 items_per_second=12.1077M/s size=516.142k
full_node4_sequential_delete<unodb::db>/32768                  3028 us         3028 us          235 items_per_second=10.8219M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/65534                  6168 us         6169 us          115 items_per_second=10.6241M/s size=8.06238M
full_node4_random_deletes<unodb::db>/100                       8.40 us         8.39 us        83379 items_per_second=11.9135M/s size=12.7861k
full_node4_random_deletes<unodb::db>/512                       45.3 us         45.3 us        15446 items_per_second=11.2971M/s size=64.626k
full_node4_random_deletes<unodb::db>/4096                       459 us          459 us         1539 items_per_second=8.91856M/s size=516.142k
full_node4_random_deletes<unodb::db>/32768                     5791 us         5791 us          135 items_per_second=5.65801M/s size=4.03137M
full_node4_random_deletes<unodb::db>/65534                    16912 us        16912 us           41 items_per_second=3.87501M/s size=8.06238M
full_node4_to_minimal_sequential_delete<unodb::db>/100         5.61 us         5.61 us       124589 items_per_second=9.09182M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/512         28.4 us         28.4 us        23856 items_per_second=9.05815M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/4096         267 us          267 us         2616 items_per_second=7.66942M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/32768       2312 us         2312 us          296 items_per_second=7.08675M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/65532       5497 us         5498 us          127 items_per_second=5.96029M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/100             6.20 us         6.20 us       116724 items_per_second=16.1195M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/512             31.2 us         31.2 us        22399 items_per_second=16.3895M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/4096             292 us          292 us         2333 items_per_second=14.0366M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/32768           3360 us         3360 us          209 items_per_second=9.75278M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/65532          11059 us        11059 us           63 items_per_second=5.92548M/s size=8.06212M
shrink_node16_to_node4_sequentially<unodb::db>/25              3.76 us         3.75 us       187339 items_per_second=6.67462M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/64              8.59 us         8.55 us        82672 items_per_second=7.48808M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/512             66.3 us         66.2 us        10409 items_per_second=7.73696M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/4096             603 us          602 us         1144 items_per_second=6.8021M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/16383           2577 us         2574 us          273 items_per_second=6.36434M/s size=11.5775M
shrink_node16_to_node4_randomly<unodb::db>/25                  3.91 us         3.90 us       178885 items_per_second=6.41321M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/64                  8.35 us         8.30 us        85907 items_per_second=7.70693M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/512                 69.5 us         69.3 us        10244 items_per_second=7.38995M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/4096                 650 us          649 us         1070 items_per_second=6.30957M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/16383               3274 us         3272 us          210 items_per_second=5.00662M/s size=11.5774M
RUNNING: ./micro_benchmark_node4 --benchmark_filter=unodb::mutex_db --benchmark_out=/tmp/tmp1p4_vc4s
2021-03-08T06:32:35+01:00
Running ./micro_benchmark_node4
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 2.27, 2.24, 2.15
-------------------------------------------------------------------------------------------------------------------------
Benchmark                                                               Time             CPU   Iterations UserCounters...
-------------------------------------------------------------------------------------------------------------------------
full_node4_sequential_insert<unodb::mutex_db>/100                    9.40 us         9.41 us        72447 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=10.6238M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/512                    46.5 us         46.5 us        15088 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.0002M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/4096                    408 us          408 us         1730 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=10.0291M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/32768                  4320 us         4320 us          162 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=7.58455M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/65535                  9714 us         9714 us           73 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=6.74648M/s size=8.06248M
full_node4_random_insert<unodb::mutex_db>/100                        11.3 us         11.3 us        60079 items_per_second=8.81863M/s
full_node4_random_insert<unodb::mutex_db>/512                        57.1 us         57.1 us        11904 items_per_second=8.96739M/s
full_node4_random_insert<unodb::mutex_db>/4096                        478 us          478 us         1430 items_per_second=8.56836M/s
full_node4_random_insert<unodb::mutex_db>/32768                      4746 us         4746 us          144 items_per_second=6.90451M/s
full_node4_random_insert<unodb::mutex_db>/65535                     10904 us        10904 us           62 items_per_second=6.01006M/s
minimal_node4_sequential_insert<unodb::mutex_db>/16                  2.61 us         2.62 us       275414 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.11141M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/64                  7.64 us         7.65 us        91192 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.36785M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/255                 28.9 us         28.9 us        24345 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=8.81838M/s size=40.2031k
minimal_node4_random_insert<unodb::mutex_db>/16                      2.61 us         2.62 us       262417 items_per_second=6.11326M/s
minimal_node4_random_insert<unodb::mutex_db>/64                      8.99 us         9.00 us        77967 items_per_second=7.11435M/s
minimal_node4_random_insert<unodb::mutex_db>/255                     34.7 us         34.7 us        20055 items_per_second=7.33947M/s
node4_full_scan<unodb::mutex_db>/100                                 4.02 us         4.02 us       175276 items_per_second=24.8469M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/512                                 24.6 us         24.6 us        28061 items_per_second=20.7932M/s size=64.626k
node4_full_scan<unodb::mutex_db>/4096                                 265 us          265 us         2672 items_per_second=15.4379M/s size=516.142k
node4_full_scan<unodb::mutex_db>/32768                               2449 us         2449 us          285 items_per_second=13.382M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/65535                               5135 us         5135 us          136 items_per_second=12.7613M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/100                               56.3 us         56.4 us        12387 items_per_second=1.77437M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/512                                294 us          294 us         2376 items_per_second=1.74233M/s size=64.626k
node4_random_gets<unodb::mutex_db>/4096                              2411 us         2412 us          293 items_per_second=1.69815M/s size=516.142k
node4_random_gets<unodb::mutex_db>/32768                            21927 us        22021 us           32 items_per_second=1.488M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/65535                            46540 us        46854 us           15 items_per_second=1.3987M/s size=8.06248M
full_node4_sequential_delete<unodb::mutex_db>/100                    7.89 us         7.89 us        88982 items_per_second=12.8031M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/512                    43.4 us         43.4 us        16140 items_per_second=11.8095M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/4096                    401 us          401 us         1727 items_per_second=10.2247M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/32768                  3593 us         3593 us          205 items_per_second=9.12027M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/65534                  7335 us         7335 us           95 items_per_second=8.93444M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/100                       9.90 us         9.89 us        70704 items_per_second=10.1062M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/512                       53.0 us         53.0 us        13183 items_per_second=9.66542M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/4096                       510 us          510 us         1391 items_per_second=8.0339M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/32768                     6429 us         6429 us          108 items_per_second=5.09695M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/65534                    17399 us        17399 us           39 items_per_second=3.76659M/s size=8.06238M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100         6.74 us         6.74 us       103802 items_per_second=7.56948M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512         32.7 us         32.7 us        21193 items_per_second=7.86234M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096         293 us          293 us         2396 items_per_second=6.99931M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768       2740 us         2740 us          260 items_per_second=5.97944M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532       6363 us         6363 us          107 items_per_second=5.14924M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/100             6.92 us         6.92 us       101206 items_per_second=14.4579M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512             34.6 us         34.6 us        20121 items_per_second=14.8087M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096             319 us          319 us         2180 items_per_second=12.8451M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768           3777 us         3777 us          185 items_per_second=8.67465M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532          11212 us        11213 us           60 items_per_second=5.84435M/s size=8.06212M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25              4.45 us         4.44 us       155426 items_per_second=5.62738M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64              9.54 us         9.51 us        73170 items_per_second=6.7332M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512             74.1 us         73.9 us         9418 items_per_second=6.93154M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096             674 us          673 us         1054 items_per_second=6.08219M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383           2936 us         2933 us          243 items_per_second=5.58493M/s size=11.5775M
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                  4.29 us         4.26 us       165613 items_per_second=5.86519M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                  9.14 us         9.10 us        78210 items_per_second=7.0333M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                 76.9 us         76.7 us         9317 items_per_second=6.67475M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                 702 us          702 us          996 items_per_second=5.83555M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383               3586 us         3584 us          198 items_per_second=4.57125M/s size=11.5774M
Comparing unodb::db to unodb::mutex_db (from ./micro_benchmark_node4)
Benchmark                                                                                        Time             CPU      Time Old      Time New       CPU Old       CPU New
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                             +0.2306         +0.2302             8             9             8             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                             +0.2416         +0.2418            37            47            37            47
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                            +0.2410         +0.2411           329           408           329           408
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                           +0.1996         +0.1996          3601          4320          3601          4320
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                           +0.1805         +0.1805          8229          9714          8228          9714
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                 +0.1504         +0.1501            10            11            10            11
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                 +0.1341         +0.1342            50            57            50            57
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                +0.1448         +0.1448           418           478           418           478
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                               +0.0847         +0.0847          4375          4746          4375          4746
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                               +0.1027         +0.1027          9889         10904          9889         10904
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                           +0.1254         +0.1264             2             3             2             3
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                           +0.1608         +0.1604             7             8             7             8
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                          +0.1347         +0.1347            25            29            25            29
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                               +0.1132         +0.1138             2             3             2             3
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                               +0.1369         +0.1367             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                              +0.1056         +0.1058            31            35            31            35
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                          +0.3561         +0.3561             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                          +0.2628         +0.2628            19            25            19            25
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                         +0.2045         +0.2046           220           265           220           265
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                        +0.1770         +0.1770          2080          2449          2080          2449
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                        +0.1654         +0.1654          4407          5135          4407          5135
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                        +0.0553         +0.0543            53            56            53            56
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                        +0.0441         +0.0429           281           294           282           294
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.0047         +0.0029          2400          2411          2405          2412
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.0219         +0.0166         21457         21927         21663         22021
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.0872         +0.0829         42807         46540         43266         46854
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.2281         +0.2290             6             8             6             8
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.2474         +0.2476            35            43            35            43
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1842         +0.1842           338           401           338           401
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.1866         +0.1866          3028          3593          3028          3593
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                           +0.1891         +0.1891          6168          7335          6169          7335
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                +0.1780         +0.1788             8            10             8            10
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                +0.1687         +0.1688            45            53            45            53
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1101         +0.1101           459           510           459           510
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                              +0.1101         +0.1101          5791          6429          5791          6429
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                              +0.0288         +0.0288         16912         17399         16912         17399
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                  +0.2003         +0.2011             6             7             6             7
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                  +0.1521         +0.1521            28            33            28            33
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                 +0.0957         +0.0957           267           293           267           293
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                +0.1852         +0.1852          2312          2740          2312          2740
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                +0.1575         +0.1575          5497          6363          5498          6363
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                      +0.1150         +0.1149             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                      +0.1066         +0.1067            31            35            31            35
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                     +0.0928         +0.0928           292           319           292           319
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                    +0.1243         +0.1243          3360          3777          3360          3777
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                    +0.0139         +0.0139         11059         11212         11059         11213
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                       +0.1841         +0.1861             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                       +0.1106         +0.1121             9            10             9            10
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                      +0.1163         +0.1162            66            74            66            74
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                     +0.1181         +0.1184           603           674           602           673
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                    +0.1394         +0.1396          2577          2936          2574          2933
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                           +0.0947         +0.0934             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                           +0.0952         +0.0958             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                          +0.1063         +0.1071            70            77            69            77
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                         +0.0810         +0.0812           650           702           649           702
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                        +0.0952         +0.0952          3274          3586          3272          3584
````
## perf stat unodb::db
````
 Performance counter stats for './micro_benchmark_node4 --benchmark_filter=unodb::db':

        127,946.90 msec task-clock                #    1.000 CPUs utilized          
               349      context-switches          #    0.003 K/sec                  
                 5      cpu-migrations            #    0.000 K/sec                  
         1,701,088      page-faults               #    0.013 M/sec                  
   465,823,938,629      cycles                    #    3.641 GHz                      (83.33%)
   168,082,842,731      stalled-cycles-frontend   #   36.08% frontend cycles idle     (83.33%)
    90,666,407,109      stalled-cycles-backend    #   19.46% backend cycles idle      (66.67%)
   875,174,230,754      instructions              #    1.88  insn per cycle         
                                                  #    0.19  stalled cycles per insn  (83.33%)
   161,632,972,708      branches                  # 1263.282 M/sec                    (83.33%)
     1,039,109,815      branch-misses             #    0.64% of all branches          (83.33%)

     127.968321302 seconds time elapsed

     119.581106000 seconds user
       8.368077000 seconds sys
````
## perf stat unodb::mutex_db
````
 Performance counter stats for './micro_benchmark_node4 --benchmark_filter=unodb::mutex_db':

        127,590.39 msec task-clock                #    1.000 CPUs utilized          
               203      context-switches          #    0.002 K/sec                  
                 2      cpu-migrations            #    0.000 K/sec                  
           803,243      page-faults               #    0.006 M/sec                  
   463,240,290,470      cycles                    #    3.631 GHz                      (83.33%)
   159,402,687,673      stalled-cycles-frontend   #   34.41% frontend cycles idle     (83.33%)
    84,420,427,627      stalled-cycles-backend    #   18.22% backend cycles idle      (66.67%)
   863,675,485,132      instructions              #    1.86  insn per cycle         
                                                  #    0.18  stalled cycles per insn  (83.33%)
   164,574,898,926      branches                  # 1289.869 M/sec                    (83.33%)
       815,152,045      branch-misses             #    0.50% of all branches          (83.33%)

     127.609693967 seconds time elapsed

     120.719646000 seconds user
       6.872207000 seconds sys
````
## perf stat unodb::olc_db
````
Performance counter stats for './micro_benchmark_node4 --benchmark_filter=unodb::olc_db':

        109,643.35 msec task-clock                #    1.000 CPUs utilized          
               131      context-switches          #    0.001 K/sec                  
                 2      cpu-migrations            #    0.000 K/sec                  
           645,092      page-faults               #    0.006 M/sec                  
   400,351,650,635      cycles                    #    3.651 GHz                      (83.33%)
   151,691,014,126      stalled-cycles-frontend   #   37.89% frontend cycles idle     (83.33%)
    80,179,279,823      stalled-cycles-backend    #   20.03% backend cycles idle      (66.67%)
   658,512,465,896      instructions              #    1.64  insn per cycle         
                                                  #    0.23  stalled cycles per insn  (83.33%)
   126,466,223,619      branches                  # 1153.433 M/sec                    (83.34%)
       629,271,565      branch-misses             #    0.50% of all branches          (83.33%)

     109.661502419 seconds time elapsed

     104.568219000 seconds user
       5.076204000 seconds sys
````