[commit](https://github.com/laurynas-biveinis/unodb/commit/fc931c62e068e1a5a24642773abdb04ad08a5e33)

<details>
<summary>micro_benchmark_key_prefix unodb::db unodb::olc_db --benchmark_repetitions=9</summary>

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
</details>

<details>
<summary>perf stat ./micro_benchmark_key_prefix --benchmark_filter=unodb::db</summary>

````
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
</details>

<details>
<summary>perf stat ./micro_benchmark_key_prefix --benchmark_filter=unodb::olc_db</summary>

````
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
</details>

<details>
<summary>micro_benchmark_node4 unodb::db unodb::olc_db --benchmark_repetitions=9</summary>

````
TODO
````
</details>

<details>
<summary>perf stat ./micro_benchmark_node4 --benchmark_filter=unodb::db</summary>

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
</details>

<details>
<summary>perf stat ./micro_benchmark_node4 --benchmark_filter=unodb::olc_db</summary>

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
</details>
