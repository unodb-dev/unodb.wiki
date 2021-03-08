[commit](https://github.com/laurynas-biveinis/unodb/commit/fc931c62e068e1a5a24642773abdb04ad08a5e33)

<details>
<summary>micro_benchmark_key_prefix unodb::db unodb::mutex_db --benchmark_repetitions=9</summary>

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
<summary>perf stat ./micro_benchmark_key_prefix --benchmark_filter=unodb::mutex_db</summary>

````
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
</details>

<details>
<summary>micro_benchmark_node4 unodb::db unodb::mutex_db --benchmark_repetitions=9</summary>

````
$ python3 ../../3rd_party/benchmark/tools/compare.py filters ./micro_benchmark_node4 unodb::db unodb::mutex_db --benchmark_repetitions=9
RUNNING: ./micro_benchmark_node4 --benchmark_repetitions=9 --benchmark_filter=unodb::db --benchmark_out=/tmp/tmp2xxmmqh9
2021-03-08T17:38:27+01:00
Running ./micro_benchmark_node4
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 0.00, 0.00, 0.00
--------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                Time             CPU   Iterations UserCounters...
--------------------------------------------------------------------------------------------------------------------------
full_node4_sequential_insert<unodb::db>/100                           7.31 us         7.32 us        96256 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.6686M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100                           7.29 us         7.30 us        96256 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.6965M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100                           7.21 us         7.22 us        96256 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.8581M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100                           7.16 us         7.17 us        96256 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.956M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100                           7.19 us         7.19 us        96256 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.9027M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100                           7.37 us         7.37 us        96256 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.5638M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100                           7.26 us         7.27 us        96256 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.75M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100                           7.22 us         7.23 us        96256 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.8395M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100                           7.23 us         7.24 us        96256 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.8105M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100_mean                      7.25 us         7.26 us            9 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.7829M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100_median                    7.23 us         7.24 us            9 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=13.8105M/s size=12.7861k
full_node4_sequential_insert<unodb::db>/100_stddev                   0.065 us        0.066 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=124.263k/s size=0
full_node4_sequential_insert<unodb::db>/512                           36.6 us         36.6 us        19003 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=13.9779M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512                           36.6 us         36.7 us        19003 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=13.9676M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512                           36.4 us         36.5 us        19003 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=14.0428M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512                           36.5 us         36.5 us        19003 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=14.0296M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512                           36.7 us         36.7 us        19003 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=13.9442M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512                           36.5 us         36.5 us        19003 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=14.0191M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512                           36.5 us         36.5 us        19003 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=14.0317M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512                           36.4 us         36.4 us        19003 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=14.0615M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512                           36.4 us         36.4 us        19003 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=14.0751M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512_mean                      36.5 us         36.5 us            9 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=14.0166M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512_median                    36.5 us         36.5 us            9 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=14.0296M/s size=64.626k
full_node4_sequential_insert<unodb::db>/512_stddev                   0.116 us        0.115 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=44.244k/s size=0
full_node4_sequential_insert<unodb::db>/4096                           313 us          313 us         2237 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.0738M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096                           313 us          313 us         2237 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.0995M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096                           312 us          312 us         2237 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.1083M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096                           312 us          312 us         2237 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.1077M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096                           313 us          313 us         2237 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.1059M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096                           313 us          313 us         2237 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.0928M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096                           312 us          312 us         2237 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.1117M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096                           312 us          312 us         2237 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.1199M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096                           313 us          313 us         2237 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.0848M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096_mean                      313 us          313 us            9 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.1005M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096_median                    313 us          313 us            9 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=13.1059M/s size=516.142k
full_node4_sequential_insert<unodb::db>/4096_stddev                  0.342 us        0.344 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=14.4164k/s size=0
full_node4_sequential_insert<unodb::db>/32768                         3452 us         3452 us          203 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.49336M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768                         3451 us         3450 us          203 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.4968M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768                         3449 us         3448 us          203 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.5023M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768                         3452 us         3452 us          203 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.49315M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768                         3454 us         3454 us          203 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.48707M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768                         3454 us         3454 us          203 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.48783M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768                         3452 us         3452 us          203 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.49362M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768                         3459 us         3459 us          203 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.47285M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768                         3454 us         3454 us          203 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.48811M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768_mean                    3453 us         3453 us            9 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.49057M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768_median                  3452 us         3452 us            9 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=9.49315M/s size=4.03137M
full_node4_sequential_insert<unodb::db>/32768_stddev                  2.99 us         2.99 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=8.21527k/s size=0
full_node4_sequential_insert<unodb::db>/65535                         7816 us         7815 us           89 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.38538M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535                         7845 us         7845 us           89 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.35425M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535                         7819 us         7819 us           89 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.38193M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535                         7833 us         7833 us           89 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.36683M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535                         7820 us         7820 us           89 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.38083M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535                         7824 us         7823 us           89 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.3769M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535                         7825 us         7825 us           89 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.37509M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535                         7832 us         7832 us           89 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.36809M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535                         7828 us         7828 us           89 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.37198M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535_mean                    7827 us         7827 us            9 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.37348M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535_median                  7825 us         7825 us            9 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=8.37509M/s size=8.06248M
full_node4_sequential_insert<unodb::db>/65535_stddev                  8.83 us         8.92 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=9.53185k/s size=0
full_node4_random_insert<unodb::db>/100                               9.74 us         9.75 us        71804 items_per_second=10.2599M/s
full_node4_random_insert<unodb::db>/100                               9.74 us         9.75 us        71804 items_per_second=10.2612M/s
full_node4_random_insert<unodb::db>/100                               9.75 us         9.76 us        71804 items_per_second=10.2506M/s
full_node4_random_insert<unodb::db>/100                               10.2 us         10.2 us        71804 items_per_second=9.83744M/s
full_node4_random_insert<unodb::db>/100                               10.2 us         10.2 us        71804 items_per_second=9.8338M/s
full_node4_random_insert<unodb::db>/100                               10.2 us         10.2 us        71804 items_per_second=9.80666M/s
full_node4_random_insert<unodb::db>/100                               10.2 us         10.2 us        71804 items_per_second=9.80852M/s
full_node4_random_insert<unodb::db>/100                               10.2 us         10.2 us        71804 items_per_second=9.81343M/s
full_node4_random_insert<unodb::db>/100                               10.2 us         10.2 us        71804 items_per_second=9.82549M/s
full_node4_random_insert<unodb::db>/100_mean                          10.0 us         10.0 us            9 items_per_second=9.96634M/s
full_node4_random_insert<unodb::db>/100_median                        10.2 us         10.2 us            9 items_per_second=9.8338M/s
full_node4_random_insert<unodb::db>/100_stddev                       0.217 us        0.217 us            9 items_per_second=218.447k/s
full_node4_random_insert<unodb::db>/512                               48.4 us         48.4 us        14456 items_per_second=10.582M/s
full_node4_random_insert<unodb::db>/512                               48.3 us         48.3 us        14456 items_per_second=10.6036M/s
full_node4_random_insert<unodb::db>/512                               48.4 us         48.4 us        14456 items_per_second=10.5801M/s
full_node4_random_insert<unodb::db>/512                               48.3 us         48.3 us        14456 items_per_second=10.6091M/s
full_node4_random_insert<unodb::db>/512                               48.2 us         48.2 us        14456 items_per_second=10.6155M/s
full_node4_random_insert<unodb::db>/512                               48.4 us         48.4 us        14456 items_per_second=10.584M/s
full_node4_random_insert<unodb::db>/512                               48.4 us         48.4 us        14456 items_per_second=10.5859M/s
full_node4_random_insert<unodb::db>/512                               48.5 us         48.5 us        14456 items_per_second=10.5653M/s
full_node4_random_insert<unodb::db>/512                               48.4 us         48.4 us        14456 items_per_second=10.5798M/s
full_node4_random_insert<unodb::db>/512_mean                          48.3 us         48.3 us            9 items_per_second=10.5895M/s
full_node4_random_insert<unodb::db>/512_median                        48.4 us         48.4 us            9 items_per_second=10.584M/s
full_node4_random_insert<unodb::db>/512_stddev                       0.075 us        0.074 us            9 items_per_second=16.2926k/s
full_node4_random_insert<unodb::db>/4096                               406 us          406 us         1724 items_per_second=10.0902M/s
full_node4_random_insert<unodb::db>/4096                               407 us          407 us         1724 items_per_second=10.0695M/s
full_node4_random_insert<unodb::db>/4096                               406 us          406 us         1724 items_per_second=10.087M/s
full_node4_random_insert<unodb::db>/4096                               406 us          406 us         1724 items_per_second=10.0808M/s
full_node4_random_insert<unodb::db>/4096                               406 us          406 us         1724 items_per_second=10.0864M/s
full_node4_random_insert<unodb::db>/4096                               406 us          406 us         1724 items_per_second=10.0833M/s
full_node4_random_insert<unodb::db>/4096                               406 us          406 us         1724 items_per_second=10.0917M/s
full_node4_random_insert<unodb::db>/4096                               406 us          406 us         1724 items_per_second=10.0902M/s
full_node4_random_insert<unodb::db>/4096                               406 us          406 us         1724 items_per_second=10.0874M/s
full_node4_random_insert<unodb::db>/4096_mean                          406 us          406 us            9 items_per_second=10.0852M/s
full_node4_random_insert<unodb::db>/4096_median                        406 us          406 us            9 items_per_second=10.087M/s
full_node4_random_insert<unodb::db>/4096_stddev                      0.276 us        0.275 us            9 items_per_second=6.8211k/s
full_node4_random_insert<unodb::db>/32768                             4188 us         4188 us          167 items_per_second=7.82442M/s
full_node4_random_insert<unodb::db>/32768                             4179 us         4179 us          167 items_per_second=7.84119M/s
full_node4_random_insert<unodb::db>/32768                             4198 us         4198 us          167 items_per_second=7.8054M/s
full_node4_random_insert<unodb::db>/32768                             4196 us         4195 us          167 items_per_second=7.81052M/s
full_node4_random_insert<unodb::db>/32768                             4174 us         4174 us          167 items_per_second=7.85125M/s
full_node4_random_insert<unodb::db>/32768                             4178 us         4178 us          167 items_per_second=7.8424M/s
full_node4_random_insert<unodb::db>/32768                             4130 us         4129 us          167 items_per_second=7.93534M/s
full_node4_random_insert<unodb::db>/32768                             4191 us         4190 us          167 items_per_second=7.81981M/s
full_node4_random_insert<unodb::db>/32768                             4188 us         4187 us          167 items_per_second=7.8255M/s
full_node4_random_insert<unodb::db>/32768_mean                        4180 us         4180 us            9 items_per_second=7.83954M/s
full_node4_random_insert<unodb::db>/32768_median                      4188 us         4187 us            9 items_per_second=7.8255M/s
full_node4_random_insert<unodb::db>/32768_stddev                      20.6 us         20.6 us            9 items_per_second=38.9705k/s
full_node4_random_insert<unodb::db>/65535                             9165 us         9164 us           77 items_per_second=7.15105M/s
full_node4_random_insert<unodb::db>/65535                             9150 us         9150 us           77 items_per_second=7.16214M/s
full_node4_random_insert<unodb::db>/65535                             9103 us         9103 us           77 items_per_second=7.19952M/s
full_node4_random_insert<unodb::db>/65535                             9052 us         9052 us           77 items_per_second=7.23988M/s
full_node4_random_insert<unodb::db>/65535                             9123 us         9123 us           77 items_per_second=7.1834M/s
full_node4_random_insert<unodb::db>/65535                             9105 us         9105 us           77 items_per_second=7.19788M/s
full_node4_random_insert<unodb::db>/65535                             9115 us         9114 us           77 items_per_second=7.19028M/s
full_node4_random_insert<unodb::db>/65535                             9139 us         9139 us           77 items_per_second=7.17124M/s
full_node4_random_insert<unodb::db>/65535                             9073 us         9073 us           77 items_per_second=7.22331M/s
full_node4_random_insert<unodb::db>/65535_mean                        9114 us         9114 us            9 items_per_second=7.19097M/s
full_node4_random_insert<unodb::db>/65535_median                      9115 us         9114 us            9 items_per_second=7.19028M/s
full_node4_random_insert<unodb::db>/65535_stddev                      35.9 us         35.9 us            9 items_per_second=28.3519k/s
minimal_node4_sequential_insert<unodb::db>/16                         2.22 us         2.22 us       314994 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.20008M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16                         2.22 us         2.22 us       314994 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.19897M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16                         2.26 us         2.27 us       314994 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.0619M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16                         2.22 us         2.22 us       314994 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.19585M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16                         2.21 us         2.22 us       314994 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.2166M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16                         2.19 us         2.20 us       314994 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.27949M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16                         2.23 us         2.23 us       314994 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.16653M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16                         2.18 us         2.19 us       314994 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.304M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16                         2.22 us         2.22 us       314994 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.20594M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16_mean                    2.22 us         2.22 us            9 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.20326M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16_median                  2.22 us         2.22 us            9 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=7.20008M/s size=2.62598k
minimal_node4_sequential_insert<unodb::db>/16_stddev                 0.022 us        0.021 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=68.5216k/s size=0
minimal_node4_sequential_insert<unodb::db>/64                         6.34 us         6.34 us       110333 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=10.0887M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64                         6.34 us         6.34 us       110333 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=10.0892M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64                         6.34 us         6.34 us       110333 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=10.0909M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64                         6.67 us         6.68 us       110333 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.58191M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64                         6.67 us         6.68 us       110333 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.58116M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64                         6.54 us         6.55 us       110333 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.77532M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64                         6.55 us         6.56 us       110333 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.75886M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64                         6.47 us         6.48 us       110333 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.87446M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64                         6.44 us         6.45 us       110333 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.92322M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64_mean                    6.48 us         6.49 us            9 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.86264M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64_median                  6.47 us         6.48 us            9 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=9.87446M/s size=10.1729k
minimal_node4_sequential_insert<unodb::db>/64_stddev                 0.135 us        0.135 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=204.572k/s size=0
minimal_node4_sequential_insert<unodb::db>/255                        24.5 us         24.5 us        28612 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.4255M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255                        24.5 us         24.5 us        28612 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.4258M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255                        24.4 us         24.5 us        28612 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.4269M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255                        25.1 us         25.1 us        28612 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.1542M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255                        25.1 us         25.1 us        28612 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.1621M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255                        25.0 us         25.0 us        28612 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.2058M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255                        24.9 us         24.9 us        28612 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.2313M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255                        24.8 us         24.8 us        28612 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.2889M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255                        24.8 us         24.8 us        28612 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.2957M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255_mean                   24.8 us         24.8 us            9 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.2907M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255_median                 24.8 us         24.8 us            9 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=10.2889M/s size=40.2031k
minimal_node4_sequential_insert<unodb::db>/255_stddev                0.269 us        0.270 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=112.315k/s size=0
minimal_node4_random_insert<unodb::db>/16                             2.34 us         2.35 us       296352 items_per_second=6.81436M/s
minimal_node4_random_insert<unodb::db>/16                             2.34 us         2.35 us       296352 items_per_second=6.81381M/s
minimal_node4_random_insert<unodb::db>/16                             2.33 us         2.34 us       296352 items_per_second=6.84745M/s
minimal_node4_random_insert<unodb::db>/16                             2.36 us         2.36 us       296352 items_per_second=6.78271M/s
minimal_node4_random_insert<unodb::db>/16                             2.36 us         2.36 us       296352 items_per_second=6.78356M/s
minimal_node4_random_insert<unodb::db>/16                             2.35 us         2.36 us       296352 items_per_second=6.7839M/s
minimal_node4_random_insert<unodb::db>/16                             2.31 us         2.31 us       296352 items_per_second=6.91666M/s
minimal_node4_random_insert<unodb::db>/16                             2.29 us         2.29 us       296352 items_per_second=6.99016M/s
minimal_node4_random_insert<unodb::db>/16                             2.29 us         2.29 us       296352 items_per_second=6.98906M/s
minimal_node4_random_insert<unodb::db>/16_mean                        2.33 us         2.33 us            9 items_per_second=6.85796M/s
minimal_node4_random_insert<unodb::db>/16_median                      2.34 us         2.35 us            9 items_per_second=6.81436M/s
minimal_node4_random_insert<unodb::db>/16_stddev                     0.029 us        0.029 us            9 items_per_second=85.6947k/s
minimal_node4_random_insert<unodb::db>/64                             7.76 us         7.77 us        90265 items_per_second=8.23793M/s
minimal_node4_random_insert<unodb::db>/64                             7.80 us         7.81 us        90265 items_per_second=8.19802M/s
minimal_node4_random_insert<unodb::db>/64                             7.79 us         7.80 us        90265 items_per_second=8.20563M/s
minimal_node4_random_insert<unodb::db>/64                             7.94 us         7.94 us        90265 items_per_second=8.0554M/s
minimal_node4_random_insert<unodb::db>/64                             7.95 us         7.96 us        90265 items_per_second=8.04396M/s
minimal_node4_random_insert<unodb::db>/64                             7.94 us         7.95 us        90265 items_per_second=8.05297M/s
minimal_node4_random_insert<unodb::db>/64                             7.93 us         7.94 us        90265 items_per_second=8.05883M/s
minimal_node4_random_insert<unodb::db>/64                             7.93 us         7.94 us        90265 items_per_second=8.05994M/s
minimal_node4_random_insert<unodb::db>/64                             7.89 us         7.90 us        90265 items_per_second=8.10421M/s
minimal_node4_random_insert<unodb::db>/64_mean                        7.88 us         7.89 us            9 items_per_second=8.11299M/s
minimal_node4_random_insert<unodb::db>/64_median                      7.93 us         7.94 us            9 items_per_second=8.05994M/s
minimal_node4_random_insert<unodb::db>/64_stddev                     0.075 us        0.076 us            9 items_per_second=78.208k/s
minimal_node4_random_insert<unodb::db>/255                            31.1 us         31.1 us        22370 items_per_second=8.19748M/s
minimal_node4_random_insert<unodb::db>/255                            31.1 us         31.1 us        22370 items_per_second=8.192M/s
minimal_node4_random_insert<unodb::db>/255                            31.1 us         31.1 us        22370 items_per_second=8.18749M/s
minimal_node4_random_insert<unodb::db>/255                            31.0 us         31.1 us        22370 items_per_second=8.21236M/s
minimal_node4_random_insert<unodb::db>/255                            31.1 us         31.1 us        22370 items_per_second=8.18853M/s
minimal_node4_random_insert<unodb::db>/255                            31.2 us         31.2 us        22370 items_per_second=8.1796M/s
minimal_node4_random_insert<unodb::db>/255                            31.1 us         31.2 us        22370 items_per_second=8.18448M/s
minimal_node4_random_insert<unodb::db>/255                            31.1 us         31.1 us        22370 items_per_second=8.19231M/s
minimal_node4_random_insert<unodb::db>/255                            31.1 us         31.1 us        22370 items_per_second=8.19573M/s
minimal_node4_random_insert<unodb::db>/255_mean                       31.1 us         31.1 us            9 items_per_second=8.19222M/s
minimal_node4_random_insert<unodb::db>/255_median                     31.1 us         31.1 us            9 items_per_second=8.192M/s
minimal_node4_random_insert<unodb::db>/255_stddev                    0.036 us        0.036 us            9 items_per_second=9.35888k/s
node4_full_scan<unodb::db>/100                                        2.87 us         2.87 us       243290 items_per_second=34.865M/s size=12.7861k
node4_full_scan<unodb::db>/100                                        2.87 us         2.87 us       243290 items_per_second=34.8951M/s size=12.7861k
node4_full_scan<unodb::db>/100                                        2.87 us         2.87 us       243290 items_per_second=34.893M/s size=12.7861k
node4_full_scan<unodb::db>/100                                        2.87 us         2.87 us       243290 items_per_second=34.8934M/s size=12.7861k
node4_full_scan<unodb::db>/100                                        2.87 us         2.87 us       243290 items_per_second=34.8896M/s size=12.7861k
node4_full_scan<unodb::db>/100                                        2.87 us         2.87 us       243290 items_per_second=34.8943M/s size=12.7861k
node4_full_scan<unodb::db>/100                                        2.87 us         2.87 us       243290 items_per_second=34.887M/s size=12.7861k
node4_full_scan<unodb::db>/100                                        2.87 us         2.87 us       243290 items_per_second=34.8389M/s size=12.7861k
node4_full_scan<unodb::db>/100                                        2.87 us         2.87 us       243290 items_per_second=34.8796M/s size=12.7861k
node4_full_scan<unodb::db>/100_mean                                   2.87 us         2.87 us            9 items_per_second=34.8818M/s size=12.7861k
node4_full_scan<unodb::db>/100_median                                 2.87 us         2.87 us            9 items_per_second=34.8896M/s size=12.7861k
node4_full_scan<unodb::db>/100_stddev                                0.002 us        0.002 us            9 items_per_second=18.7415k/s size=0
node4_full_scan<unodb::db>/512                                        18.7 us         18.7 us        37419 items_per_second=27.382M/s size=64.626k
node4_full_scan<unodb::db>/512                                        18.7 us         18.7 us        37419 items_per_second=27.3846M/s size=64.626k
node4_full_scan<unodb::db>/512                                        18.7 us         18.7 us        37419 items_per_second=27.3759M/s size=64.626k
node4_full_scan<unodb::db>/512                                        18.7 us         18.7 us        37419 items_per_second=27.3835M/s size=64.626k
node4_full_scan<unodb::db>/512                                        18.7 us         18.7 us        37419 items_per_second=27.3849M/s size=64.626k
node4_full_scan<unodb::db>/512                                        18.7 us         18.7 us        37419 items_per_second=27.3866M/s size=64.626k
node4_full_scan<unodb::db>/512                                        18.7 us         18.7 us        37419 items_per_second=27.3786M/s size=64.626k
node4_full_scan<unodb::db>/512                                        18.7 us         18.7 us        37419 items_per_second=27.3857M/s size=64.626k
node4_full_scan<unodb::db>/512                                        18.7 us         18.7 us        37419 items_per_second=27.3395M/s size=64.626k
node4_full_scan<unodb::db>/512_mean                                   18.7 us         18.7 us            9 items_per_second=27.3779M/s size=64.626k
node4_full_scan<unodb::db>/512_median                                 18.7 us         18.7 us            9 items_per_second=27.3835M/s size=64.626k
node4_full_scan<unodb::db>/512_stddev                                0.010 us        0.010 us            9 items_per_second=14.8079k/s size=0
node4_full_scan<unodb::db>/4096                                        213 us          213 us         3286 items_per_second=19.2417M/s size=516.142k
node4_full_scan<unodb::db>/4096                                        213 us          213 us         3286 items_per_second=19.239M/s size=516.142k
node4_full_scan<unodb::db>/4096                                        213 us          213 us         3286 items_per_second=19.2417M/s size=516.142k
node4_full_scan<unodb::db>/4096                                        213 us          213 us         3286 items_per_second=19.2423M/s size=516.142k
node4_full_scan<unodb::db>/4096                                        213 us          213 us         3286 items_per_second=19.2369M/s size=516.142k
node4_full_scan<unodb::db>/4096                                        213 us          213 us         3286 items_per_second=19.2413M/s size=516.142k
node4_full_scan<unodb::db>/4096                                        213 us          213 us         3286 items_per_second=19.2372M/s size=516.142k
node4_full_scan<unodb::db>/4096                                        213 us          213 us         3286 items_per_second=19.2129M/s size=516.142k
node4_full_scan<unodb::db>/4096                                        213 us          213 us         3286 items_per_second=19.2293M/s size=516.142k
node4_full_scan<unodb::db>/4096_mean                                   213 us          213 us            9 items_per_second=19.2358M/s size=516.142k
node4_full_scan<unodb::db>/4096_median                                 213 us          213 us            9 items_per_second=19.239M/s size=516.142k
node4_full_scan<unodb::db>/4096_stddev                               0.105 us        0.105 us            9 items_per_second=9.51514k/s size=0
node4_full_scan<unodb::db>/32768                                      1967 us         1967 us          356 items_per_second=16.6577M/s size=4.03137M
node4_full_scan<unodb::db>/32768                                      1971 us         1971 us          356 items_per_second=16.6233M/s size=4.03137M
node4_full_scan<unodb::db>/32768                                      1968 us         1968 us          356 items_per_second=16.6545M/s size=4.03137M
node4_full_scan<unodb::db>/32768                                      1967 us         1967 us          356 items_per_second=16.6574M/s size=4.03137M
node4_full_scan<unodb::db>/32768                                      1967 us         1967 us          356 items_per_second=16.6567M/s size=4.03137M
node4_full_scan<unodb::db>/32768                                      1968 us         1968 us          356 items_per_second=16.6489M/s size=4.03137M
node4_full_scan<unodb::db>/32768                                      1968 us         1968 us          356 items_per_second=16.6536M/s size=4.03137M
node4_full_scan<unodb::db>/32768                                      1968 us         1968 us          356 items_per_second=16.6473M/s size=4.03137M
node4_full_scan<unodb::db>/32768                                      1970 us         1970 us          356 items_per_second=16.6335M/s size=4.03137M
node4_full_scan<unodb::db>/32768_mean                                 1968 us         1968 us            9 items_per_second=16.6481M/s size=4.03137M
node4_full_scan<unodb::db>/32768_median                               1968 us         1968 us            9 items_per_second=16.6536M/s size=4.03137M
node4_full_scan<unodb::db>/32768_stddev                               1.42 us         1.42 us            9 items_per_second=12.0219k/s size=0
node4_full_scan<unodb::db>/65535                                      4139 us         4139 us          169 items_per_second=15.8337M/s size=8.06248M
node4_full_scan<unodb::db>/65535                                      4138 us         4138 us          169 items_per_second=15.8386M/s size=8.06248M
node4_full_scan<unodb::db>/65535                                      4139 us         4139 us          169 items_per_second=15.8332M/s size=8.06248M
node4_full_scan<unodb::db>/65535                                      4141 us         4141 us          169 items_per_second=15.8271M/s size=8.06248M
node4_full_scan<unodb::db>/65535                                      4140 us         4141 us          169 items_per_second=15.8277M/s size=8.06248M
node4_full_scan<unodb::db>/65535                                      4141 us         4141 us          169 items_per_second=15.824M/s size=8.06248M
node4_full_scan<unodb::db>/65535                                      4148 us         4148 us          169 items_per_second=15.8002M/s size=8.06248M
node4_full_scan<unodb::db>/65535                                      4143 us         4143 us          169 items_per_second=15.8195M/s size=8.06248M
node4_full_scan<unodb::db>/65535                                      4143 us         4143 us          169 items_per_second=15.8165M/s size=8.06248M
node4_full_scan<unodb::db>/65535_mean                                 4141 us         4141 us            9 items_per_second=15.8245M/s size=8.06248M
node4_full_scan<unodb::db>/65535_median                               4141 us         4141 us            9 items_per_second=15.8271M/s size=8.06248M
node4_full_scan<unodb::db>/65535_stddev                               3.03 us         3.00 us            9 items_per_second=11.4718k/s size=0
node4_random_gets<unodb::db>/100                                      51.5 us         51.6 us        13573 items_per_second=1.93885M/s size=12.7861k
node4_random_gets<unodb::db>/100                                      51.5 us         51.6 us        13573 items_per_second=1.9386M/s size=12.7861k
node4_random_gets<unodb::db>/100                                      51.6 us         51.6 us        13573 items_per_second=1.93693M/s size=12.7861k
node4_random_gets<unodb::db>/100                                      51.6 us         51.6 us        13573 items_per_second=1.9374M/s size=12.7861k
node4_random_gets<unodb::db>/100                                      51.5 us         51.6 us        13573 items_per_second=1.93842M/s size=12.7861k
node4_random_gets<unodb::db>/100                                      51.5 us         51.6 us        13573 items_per_second=1.93891M/s size=12.7861k
node4_random_gets<unodb::db>/100                                      51.5 us         51.6 us        13573 items_per_second=1.93894M/s size=12.7861k
node4_random_gets<unodb::db>/100                                      51.5 us         51.6 us        13573 items_per_second=1.93889M/s size=12.7861k
node4_random_gets<unodb::db>/100                                      51.5 us         51.6 us        13573 items_per_second=1.93859M/s size=12.7861k
node4_random_gets<unodb::db>/100_mean                                 51.5 us         51.6 us            9 items_per_second=1.93839M/s size=12.7861k
node4_random_gets<unodb::db>/100_median                               51.5 us         51.6 us            9 items_per_second=1.9386M/s size=12.7861k
node4_random_gets<unodb::db>/100_stddev                              0.017 us        0.019 us            9 items_per_second=728.369/s size=0
node4_random_gets<unodb::db>/512                                       270 us          270 us         2594 items_per_second=1.89452M/s size=64.626k
node4_random_gets<unodb::db>/512                                       270 us          270 us         2594 items_per_second=1.89794M/s size=64.626k
node4_random_gets<unodb::db>/512                                       270 us          270 us         2594 items_per_second=1.89775M/s size=64.626k
node4_random_gets<unodb::db>/512                                       270 us          270 us         2594 items_per_second=1.89571M/s size=64.626k
node4_random_gets<unodb::db>/512                                       270 us          270 us         2594 items_per_second=1.89671M/s size=64.626k
node4_random_gets<unodb::db>/512                                       269 us          270 us         2594 items_per_second=1.89859M/s size=64.626k
node4_random_gets<unodb::db>/512                                       269 us          270 us         2594 items_per_second=1.89832M/s size=64.626k
node4_random_gets<unodb::db>/512                                       270 us          270 us         2594 items_per_second=1.8958M/s size=64.626k
node4_random_gets<unodb::db>/512                                       269 us          270 us         2594 items_per_second=1.89794M/s size=64.626k
node4_random_gets<unodb::db>/512_mean                                  270 us          270 us            9 items_per_second=1.89703M/s size=64.626k
node4_random_gets<unodb::db>/512_median                                270 us          270 us            9 items_per_second=1.89775M/s size=64.626k
node4_random_gets<unodb::db>/512_stddev                              0.199 us        0.201 us            9 items_per_second=1.4109k/s size=0
node4_random_gets<unodb::db>/4096                                     2279 us         2282 us          307 items_per_second=1.79525M/s size=516.142k
node4_random_gets<unodb::db>/4096                                     2281 us         2284 us          307 items_per_second=1.79368M/s size=516.142k
node4_random_gets<unodb::db>/4096                                     2283 us         2286 us          307 items_per_second=1.79178M/s size=516.142k
node4_random_gets<unodb::db>/4096                                     2280 us         2283 us          307 items_per_second=1.79433M/s size=516.142k
node4_random_gets<unodb::db>/4096                                     2280 us         2282 us          307 items_per_second=1.79462M/s size=516.142k
node4_random_gets<unodb::db>/4096                                     2281 us         2283 us          307 items_per_second=1.79392M/s size=516.142k
node4_random_gets<unodb::db>/4096                                     2280 us         2282 us          307 items_per_second=1.79453M/s size=516.142k
node4_random_gets<unodb::db>/4096                                     2282 us         2284 us          307 items_per_second=1.79332M/s size=516.142k
node4_random_gets<unodb::db>/4096                                     2279 us         2281 us          307 items_per_second=1.79561M/s size=516.142k
node4_random_gets<unodb::db>/4096_mean                                2281 us         2283 us            9 items_per_second=1.79412M/s size=516.142k
node4_random_gets<unodb::db>/4096_median                              2280 us         2283 us            9 items_per_second=1.79433M/s size=516.142k
node4_random_gets<unodb::db>/4096_stddev                              1.34 us         1.45 us            9 items_per_second=1.1353k/s size=0
node4_random_gets<unodb::db>/32768                                   19282 us        19318 us           36 items_per_second=1.69623M/s size=4.03137M
node4_random_gets<unodb::db>/32768                                   19251 us        19285 us           36 items_per_second=1.69915M/s size=4.03137M
node4_random_gets<unodb::db>/32768                                   19245 us        19280 us           36 items_per_second=1.69963M/s size=4.03137M
node4_random_gets<unodb::db>/32768                                   19258 us        19292 us           36 items_per_second=1.69853M/s size=4.03137M
node4_random_gets<unodb::db>/32768                                   19323 us        19363 us           36 items_per_second=1.69233M/s size=4.03137M
node4_random_gets<unodb::db>/32768                                   19248 us        19281 us           36 items_per_second=1.69951M/s size=4.03137M
node4_random_gets<unodb::db>/32768                                   19243 us        19276 us           36 items_per_second=1.69998M/s size=4.03137M
node4_random_gets<unodb::db>/32768                                   19240 us        19273 us           36 items_per_second=1.70016M/s size=4.03137M
node4_random_gets<unodb::db>/32768                                   19175 us        19216 us           36 items_per_second=1.70527M/s size=4.03137M
node4_random_gets<unodb::db>/32768_mean                              19251 us        19287 us            9 items_per_second=1.69898M/s size=4.03137M
node4_random_gets<unodb::db>/32768_median                            19248 us        19281 us            9 items_per_second=1.69951M/s size=4.03137M
node4_random_gets<unodb::db>/32768_stddev                             39.1 us         39.1 us            9 items_per_second=3.44188k/s size=0
node4_random_gets<unodb::db>/65535                                   39772 us        39974 us           18 items_per_second=1.63943M/s size=8.06248M
node4_random_gets<unodb::db>/65535                                   39747 us        39947 us           18 items_per_second=1.64053M/s size=8.06248M
node4_random_gets<unodb::db>/65535                                   39874 us        40089 us           18 items_per_second=1.63475M/s size=8.06248M
node4_random_gets<unodb::db>/65535                                   39773 us        39972 us           18 items_per_second=1.63953M/s size=8.06248M
node4_random_gets<unodb::db>/65535                                   39774 us        39970 us           18 items_per_second=1.63959M/s size=8.06248M
node4_random_gets<unodb::db>/65535                                   39759 us        39961 us           18 items_per_second=1.63998M/s size=8.06248M
node4_random_gets<unodb::db>/65535                                   40002 us        40227 us           18 items_per_second=1.62912M/s size=8.06248M
node4_random_gets<unodb::db>/65535                                   39747 us        39957 us           18 items_per_second=1.64014M/s size=8.06248M
node4_random_gets<unodb::db>/65535                                   39752 us        39974 us           18 items_per_second=1.63942M/s size=8.06248M
node4_random_gets<unodb::db>/65535_mean                              39800 us        40008 us            9 items_per_second=1.63805M/s size=8.06248M
node4_random_gets<unodb::db>/65535_median                            39772 us        39972 us            9 items_per_second=1.63953M/s size=8.06248M
node4_random_gets<unodb::db>/65535_stddev                             85.2 us         92.3 us            9 items_per_second=3.76306k/s size=0
full_node4_sequential_delete<unodb::db>/100                           6.16 us         6.15 us       113756 items_per_second=16.4169M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100                           6.16 us         6.15 us       113756 items_per_second=16.4155M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100                           6.16 us         6.15 us       113756 items_per_second=16.4199M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100                           6.13 us         6.12 us       113756 items_per_second=16.5133M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100                           6.13 us         6.11 us       113756 items_per_second=16.5241M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100                           6.15 us         6.13 us       113756 items_per_second=16.4651M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100                           6.15 us         6.13 us       113756 items_per_second=16.4742M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100                           6.15 us         6.14 us       113756 items_per_second=16.4583M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100                           6.15 us         6.13 us       113756 items_per_second=16.4746M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100_mean                      6.15 us         6.14 us            9 items_per_second=16.4624M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100_median                    6.15 us         6.13 us            9 items_per_second=16.4651M/s size=12.7861k
full_node4_sequential_delete<unodb::db>/100_stddev                   0.014 us        0.015 us            9 items_per_second=39.9911k/s size=0
full_node4_sequential_delete<unodb::db>/512                           34.2 us         34.2 us        20471 items_per_second=15.0037M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512                           34.2 us         34.2 us        20471 items_per_second=14.9816M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512                           34.2 us         34.2 us        20471 items_per_second=15.0042M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512                           34.2 us         34.2 us        20471 items_per_second=14.9843M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512                           34.2 us         34.2 us        20471 items_per_second=15.0027M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512                           34.2 us         34.2 us        20471 items_per_second=15.0125M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512                           34.2 us         34.2 us        20471 items_per_second=15.0197M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512                           34.2 us         34.2 us        20471 items_per_second=15.0131M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512                           34.4 us         34.4 us        20471 items_per_second=14.9184M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512_mean                      34.2 us         34.2 us            9 items_per_second=14.9934M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512_median                    34.2 us         34.2 us            9 items_per_second=15.0037M/s size=64.626k
full_node4_sequential_delete<unodb::db>/512_stddev                   0.070 us        0.071 us            9 items_per_second=30.8117k/s size=0
full_node4_sequential_delete<unodb::db>/4096                           332 us          332 us         2109 items_per_second=12.3521M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096                           331 us          331 us         2109 items_per_second=12.375M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096                           331 us          331 us         2109 items_per_second=12.3649M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096                           331 us          331 us         2109 items_per_second=12.3886M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096                           331 us          331 us         2109 items_per_second=12.3756M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096                           331 us          331 us         2109 items_per_second=12.3833M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096                           331 us          331 us         2109 items_per_second=12.3857M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096                           331 us          331 us         2109 items_per_second=12.3842M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096                           331 us          331 us         2109 items_per_second=12.3818M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096_mean                      331 us          331 us            9 items_per_second=12.3768M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096_median                    331 us          331 us            9 items_per_second=12.3818M/s size=516.142k
full_node4_sequential_delete<unodb::db>/4096_stddev                  0.315 us        0.313 us            9 items_per_second=11.7082k/s size=0
full_node4_sequential_delete<unodb::db>/32768                         2905 us         2905 us          241 items_per_second=11.2795M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768                         2901 us         2902 us          241 items_per_second=11.2935M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768                         2904 us         2905 us          241 items_per_second=11.2818M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768                         2903 us         2903 us          241 items_per_second=11.2872M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768                         2901 us         2902 us          241 items_per_second=11.2935M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768                         2896 us         2897 us          241 items_per_second=11.3133M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768                         2902 us         2902 us          241 items_per_second=11.2917M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768                         2907 us         2907 us          241 items_per_second=11.2732M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768                         2898 us         2898 us          241 items_per_second=11.3065M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768_mean                    2902 us         2902 us            9 items_per_second=11.2911M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768_median                  2902 us         2902 us            9 items_per_second=11.2917M/s size=4.03137M
full_node4_sequential_delete<unodb::db>/32768_stddev                  3.29 us         3.27 us            9 items_per_second=12.7299k/s size=0
full_node4_sequential_delete<unodb::db>/65534                         6024 us         6025 us          116 items_per_second=10.8777M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534                         6027 us         6027 us          116 items_per_second=10.8738M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534                         6022 us         6022 us          116 items_per_second=10.883M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534                         6035 us         6035 us          116 items_per_second=10.8586M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534                         6031 us         6031 us          116 items_per_second=10.8667M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534                         6018 us         6018 us          116 items_per_second=10.8894M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534                         6017 us         6017 us          116 items_per_second=10.891M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534                         6021 us         6021 us          116 items_per_second=10.8852M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534                         6022 us         6022 us          116 items_per_second=10.883M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534_mean                    6024 us         6024 us            9 items_per_second=10.8787M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534_median                  6022 us         6022 us            9 items_per_second=10.883M/s size=8.06238M
full_node4_sequential_delete<unodb::db>/65534_stddev                  5.91 us         5.94 us            9 items_per_second=10.7152k/s size=0
full_node4_random_deletes<unodb::db>/100                              8.13 us         8.12 us        86221 items_per_second=12.3133M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100                              8.14 us         8.13 us        86221 items_per_second=12.3014M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100                              8.14 us         8.13 us        86221 items_per_second=12.307M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100                              8.15 us         8.14 us        86221 items_per_second=12.2917M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100                              8.13 us         8.13 us        86221 items_per_second=12.3076M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100                              8.12 us         8.11 us        86221 items_per_second=12.332M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100                              8.12 us         8.11 us        86221 items_per_second=12.3261M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100                              8.12 us         8.11 us        86221 items_per_second=12.3271M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100                              8.12 us         8.11 us        86221 items_per_second=12.3275M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100_mean                         8.13 us         8.12 us            9 items_per_second=12.3149M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100_median                       8.13 us         8.12 us            9 items_per_second=12.3133M/s size=12.7861k
full_node4_random_deletes<unodb::db>/100_stddev                      0.010 us        0.009 us            9 items_per_second=13.9788k/s size=0
full_node4_random_deletes<unodb::db>/512                              44.0 us         44.0 us        15920 items_per_second=11.6403M/s size=64.626k
full_node4_random_deletes<unodb::db>/512                              44.0 us         44.0 us        15920 items_per_second=11.6465M/s size=64.626k
full_node4_random_deletes<unodb::db>/512                              44.0 us         44.0 us        15920 items_per_second=11.6474M/s size=64.626k
full_node4_random_deletes<unodb::db>/512                              44.0 us         44.0 us        15920 items_per_second=11.6481M/s size=64.626k
full_node4_random_deletes<unodb::db>/512                              43.9 us         43.9 us        15920 items_per_second=11.6518M/s size=64.626k
full_node4_random_deletes<unodb::db>/512                              44.1 us         44.1 us        15920 items_per_second=11.6217M/s size=64.626k
full_node4_random_deletes<unodb::db>/512                              44.0 us         44.0 us        15920 items_per_second=11.6354M/s size=64.626k
full_node4_random_deletes<unodb::db>/512                              44.0 us         44.0 us        15920 items_per_second=11.6371M/s size=64.626k
full_node4_random_deletes<unodb::db>/512                              44.0 us         44.0 us        15920 items_per_second=11.6329M/s size=64.626k
full_node4_random_deletes<unodb::db>/512_mean                         44.0 us         44.0 us            9 items_per_second=11.6401M/s size=64.626k
full_node4_random_deletes<unodb::db>/512_median                       44.0 us         44.0 us            9 items_per_second=11.6403M/s size=64.626k
full_node4_random_deletes<unodb::db>/512_stddev                      0.036 us        0.036 us            9 items_per_second=9.46802k/s size=0
full_node4_random_deletes<unodb::db>/4096                              445 us          445 us         1572 items_per_second=9.20862M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096                              444 us          444 us         1572 items_per_second=9.2211M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096                              445 us          445 us         1572 items_per_second=9.21475M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096                              444 us          444 us         1572 items_per_second=9.22085M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096                              446 us          446 us         1572 items_per_second=9.19126M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096                              444 us          444 us         1572 items_per_second=9.21984M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096                              445 us          445 us         1572 items_per_second=9.2097M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096                              444 us          444 us         1572 items_per_second=9.21539M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096                              445 us          445 us         1572 items_per_second=9.20713M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096_mean                         445 us          445 us            9 items_per_second=9.21207M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096_median                       445 us          445 us            9 items_per_second=9.21475M/s size=516.142k
full_node4_random_deletes<unodb::db>/4096_stddev                     0.457 us        0.456 us            9 items_per_second=9.43675k/s size=0
full_node4_random_deletes<unodb::db>/32768                            4982 us         4982 us          141 items_per_second=6.57789M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768                            4977 us         4977 us          141 items_per_second=6.58338M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768                            4998 us         4998 us          141 items_per_second=6.55592M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768                            4989 us         4989 us          141 items_per_second=6.568M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768                            5002 us         5002 us          141 items_per_second=6.55043M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768                            4990 us         4990 us          141 items_per_second=6.56663M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768                            4993 us         4993 us          141 items_per_second=6.5632M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768                            4997 us         4997 us          141 items_per_second=6.55723M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768                            5021 us         5021 us          141 items_per_second=6.52653M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768_mean                       4994 us         4994 us            9 items_per_second=6.56102M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768_median                     4993 us         4993 us            9 items_per_second=6.5632M/s size=4.03137M
full_node4_random_deletes<unodb::db>/32768_stddev                     12.7 us         12.7 us            9 items_per_second=16.6278k/s size=0
full_node4_random_deletes<unodb::db>/65534                           14062 us        14061 us           50 items_per_second=4.66056M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534                           14077 us        14077 us           50 items_per_second=4.65532M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534                           14061 us        14061 us           50 items_per_second=4.66058M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534                           14059 us        14059 us           50 items_per_second=4.66123M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534                           14063 us        14063 us           50 items_per_second=4.65998M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534                           14113 us        14113 us           50 items_per_second=4.64361M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534                           14115 us        14115 us           50 items_per_second=4.64293M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534                           14072 us        14072 us           50 items_per_second=4.65708M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534                           14070 us        14070 us           50 items_per_second=4.65777M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534_mean                      14077 us        14077 us            9 items_per_second=4.65545M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534_median                    14070 us        14070 us            9 items_per_second=4.65777M/s size=8.06238M
full_node4_random_deletes<unodb::db>/65534_stddev                     21.8 us         21.7 us            9 items_per_second=7.16962k/s size=0
full_node4_to_minimal_sequential_delete<unodb::db>/100                5.58 us         5.57 us       125507 items_per_second=9.14955M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100                5.58 us         5.58 us       125507 items_per_second=9.13864M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100                5.58 us         5.58 us       125507 items_per_second=9.1463M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100                5.57 us         5.57 us       125507 items_per_second=9.16188M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100                5.58 us         5.57 us       125507 items_per_second=9.15142M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100                5.57 us         5.57 us       125507 items_per_second=9.15986M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100                5.57 us         5.57 us       125507 items_per_second=9.15703M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100                5.60 us         5.59 us       125507 items_per_second=9.11745M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100                5.58 us         5.57 us       125507 items_per_second=9.14952M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100_mean           5.58 us         5.58 us            9 items_per_second=9.14796M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100_median         5.58 us         5.57 us            9 items_per_second=9.14955M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::db>/100_stddev        0.008 us        0.008 us            9 items_per_second=13.486k/s size=0
full_node4_to_minimal_sequential_delete<unodb::db>/512                27.9 us         27.9 us        25095 items_per_second=9.20896M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512                27.9 us         27.9 us        25095 items_per_second=9.2025M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512                27.9 us         27.9 us        25095 items_per_second=9.21188M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512                28.0 us         28.0 us        25095 items_per_second=9.18486M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512                28.0 us         28.0 us        25095 items_per_second=9.17285M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512                27.9 us         27.9 us        25095 items_per_second=9.20284M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512                27.9 us         27.9 us        25095 items_per_second=9.20807M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512                27.9 us         27.9 us        25095 items_per_second=9.19736M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512                27.9 us         27.9 us        25095 items_per_second=9.20155M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512_mean           27.9 us         27.9 us            9 items_per_second=9.19899M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512_median         27.9 us         27.9 us            9 items_per_second=9.2025M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::db>/512_stddev        0.038 us        0.038 us            9 items_per_second=12.5865k/s size=0
full_node4_to_minimal_sequential_delete<unodb::db>/4096                254 us          254 us         2761 items_per_second=8.07542M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096                253 us          253 us         2761 items_per_second=8.08309M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096                254 us          254 us         2761 items_per_second=8.05762M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096                254 us          254 us         2761 items_per_second=8.05677M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096                254 us          254 us         2761 items_per_second=8.05765M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096                254 us          254 us         2761 items_per_second=8.05699M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096                254 us          254 us         2761 items_per_second=8.05525M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096                255 us          255 us         2761 items_per_second=8.04795M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096                255 us          255 us         2761 items_per_second=8.04776M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096_mean           254 us          254 us            9 items_per_second=8.05983M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096_median         254 us          254 us            9 items_per_second=8.05699M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::db>/4096_stddev       0.376 us        0.373 us            9 items_per_second=11.8284k/s size=0
full_node4_to_minimal_sequential_delete<unodb::db>/32768              2258 us         2258 us          311 items_per_second=7.25601M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768              2255 us         2256 us          311 items_per_second=7.26416M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768              2253 us         2253 us          311 items_per_second=7.27181M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768              2254 us         2254 us          311 items_per_second=7.26938M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768              2260 us         2260 us          311 items_per_second=7.24977M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768              2252 us         2252 us          311 items_per_second=7.27455M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768              2253 us         2253 us          311 items_per_second=7.27281M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768              2254 us         2254 us          311 items_per_second=7.2702M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768              2258 us         2258 us          311 items_per_second=7.25562M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768_mean         2255 us         2255 us            9 items_per_second=7.26492M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768_median       2254 us         2254 us            9 items_per_second=7.26938M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::db>/32768_stddev       2.77 us         2.79 us            9 items_per_second=8.98608k/s size=0
full_node4_to_minimal_sequential_delete<unodb::db>/65532              5396 us         5397 us          130 items_per_second=6.07175M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532              5404 us         5404 us          130 items_per_second=6.06401M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532              5402 us         5402 us          130 items_per_second=6.06531M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532              5475 us         5475 us          130 items_per_second=5.98504M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532              5485 us         5485 us          130 items_per_second=5.97421M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532              5414 us         5414 us          130 items_per_second=6.05231M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532              5402 us         5402 us          130 items_per_second=6.06611M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532              5414 us         5414 us          130 items_per_second=6.05192M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532              5478 us         5478 us          130 items_per_second=5.98132M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532_mean         5430 us         5430 us            9 items_per_second=6.03466M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532_median       5414 us         5414 us            9 items_per_second=6.05231M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::db>/65532_stddev       37.4 us         37.4 us            9 items_per_second=41.4359k/s size=0
full_node4_to_minimal_random_delete<unodb::db>/100                    5.98 us         5.98 us       117237 items_per_second=16.7324M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100                    5.99 us         5.98 us       117237 items_per_second=16.7252M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100                    5.99 us         5.98 us       117237 items_per_second=16.7268M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100                    6.00 us         5.99 us       117237 items_per_second=16.6998M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100                    6.00 us         5.99 us       117237 items_per_second=16.6895M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100                    5.98 us         5.98 us       117237 items_per_second=16.7347M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100                    5.98 us         5.98 us       117237 items_per_second=16.7319M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100                    5.99 us         5.98 us       117237 items_per_second=16.7234M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100                    5.98 us         5.97 us       117237 items_per_second=16.7495M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100_mean               5.99 us         5.98 us            9 items_per_second=16.7237M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100_median             5.99 us         5.98 us            9 items_per_second=16.7268M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::db>/100_stddev            0.006 us        0.007 us            9 items_per_second=18.3197k/s size=0
full_node4_to_minimal_random_delete<unodb::db>/512                    30.1 us         30.1 us        23286 items_per_second=17.0316M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512                    30.1 us         30.1 us        23286 items_per_second=17.0076M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512                    30.1 us         30.1 us        23286 items_per_second=17.0355M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512                    30.1 us         30.1 us        23286 items_per_second=16.9938M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512                    30.1 us         30.1 us        23286 items_per_second=16.9935M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512                    30.1 us         30.1 us        23286 items_per_second=17.0114M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512                    30.1 us         30.1 us        23286 items_per_second=17.009M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512                    30.1 us         30.1 us        23286 items_per_second=17.0034M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512                    30.1 us         30.1 us        23286 items_per_second=17.0248M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512_mean               30.1 us         30.1 us            9 items_per_second=17.0123M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512_median             30.1 us         30.1 us            9 items_per_second=17.009M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::db>/512_stddev            0.027 us        0.027 us            9 items_per_second=15.2877k/s size=0
full_node4_to_minimal_random_delete<unodb::db>/4096                    284 us          284 us         2459 items_per_second=14.4151M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096                    284 us          283 us         2459 items_per_second=14.4481M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096                    284 us          284 us         2459 items_per_second=14.427M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096                    284 us          284 us         2459 items_per_second=14.4195M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096                    284 us          284 us         2459 items_per_second=14.436M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096                    283 us          283 us         2459 items_per_second=14.4536M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096                    284 us          284 us         2459 items_per_second=14.4253M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096                    284 us          284 us         2459 items_per_second=14.4476M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096                    284 us          284 us         2459 items_per_second=14.4415M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096_mean               284 us          284 us            9 items_per_second=14.4349M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096_median             284 us          284 us            9 items_per_second=14.436M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::db>/4096_stddev           0.272 us        0.270 us            9 items_per_second=13.7589k/s size=0
full_node4_to_minimal_random_delete<unodb::db>/32768                  2965 us         2965 us          236 items_per_second=11.0522M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768                  2966 us         2966 us          236 items_per_second=11.0492M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768                  2967 us         2967 us          236 items_per_second=11.0429M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768                  2975 us         2975 us          236 items_per_second=11.0131M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768                  2979 us         2979 us          236 items_per_second=11.0002M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768                  2976 us         2976 us          236 items_per_second=11.0104M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768                  2977 us         2977 us          236 items_per_second=11.0083M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768                  2983 us         2983 us          236 items_per_second=10.9855M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768                  2982 us         2982 us          236 items_per_second=10.9891M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768_mean             2974 us         2974 us            9 items_per_second=11.0168M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768_median           2976 us         2976 us            9 items_per_second=11.0104M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::db>/32768_stddev           6.83 us         6.84 us            9 items_per_second=25.3537k/s size=0
full_node4_to_minimal_random_delete<unodb::db>/65532                  8812 us         8812 us           80 items_per_second=7.43656M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532                  8798 us         8799 us           80 items_per_second=7.44781M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532                  8777 us         8777 us           80 items_per_second=7.4661M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532                  8756 us         8756 us           80 items_per_second=7.48395M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532                  8830 us         8830 us           80 items_per_second=7.42147M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532                  8758 us         8758 us           80 items_per_second=7.4825M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532                  8801 us         8802 us           80 items_per_second=7.4454M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532                  8766 us         8767 us           80 items_per_second=7.4752M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532                  8759 us         8759 us           80 items_per_second=7.48139M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532_mean             8784 us         8784 us            9 items_per_second=7.46004M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532_median           8777 us         8777 us            9 items_per_second=7.4661M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::db>/65532_stddev           27.1 us         27.0 us            9 items_per_second=22.9168k/s size=0
shrink_node16_to_node4_sequentially<unodb::db>/25                     3.59 us         3.57 us       195880 items_per_second=7.00001M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25                     3.60 us         3.57 us       195880 items_per_second=6.99431M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25                     3.60 us         3.57 us       195880 items_per_second=6.99624M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25                     3.59 us         3.57 us       195880 items_per_second=7.01117M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25                     3.59 us         3.57 us       195880 items_per_second=7.00931M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25                     3.59 us         3.57 us       195880 items_per_second=6.9996M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25                     3.60 us         3.57 us       195880 items_per_second=6.99412M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25                     3.60 us         3.57 us       195880 items_per_second=6.99726M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25                     3.61 us         3.58 us       195880 items_per_second=6.97681M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25_mean                3.60 us         3.57 us            9 items_per_second=6.99765M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25_median              3.60 us         3.57 us            9 items_per_second=6.99726M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::db>/25_stddev             0.005 us        0.005 us            9 items_per_second=9.92542k/s size=0
shrink_node16_to_node4_sequentially<unodb::db>/64                     8.48 us         8.43 us        82958 items_per_second=7.58862M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64                     8.49 us         8.44 us        82958 items_per_second=7.5847M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64                     8.48 us         8.43 us        82958 items_per_second=7.59298M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64                     8.52 us         8.47 us        82958 items_per_second=7.55627M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64                     8.51 us         8.46 us        82958 items_per_second=7.56636M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64                     8.56 us         8.52 us        82958 items_per_second=7.51544M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64                     8.56 us         8.51 us        82958 items_per_second=7.52152M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64                     8.56 us         8.51 us        82958 items_per_second=7.52214M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64                     8.53 us         8.48 us        82958 items_per_second=7.5502M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64_mean                8.52 us         8.47 us            9 items_per_second=7.55536M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64_median              8.52 us         8.47 us            9 items_per_second=7.55627M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::db>/64_stddev             0.033 us        0.034 us            9 items_per_second=30.3603k/s size=0
shrink_node16_to_node4_sequentially<unodb::db>/512                    63.1 us         62.9 us        11130 items_per_second=8.1352M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512                    63.0 us         62.9 us        11130 items_per_second=8.14601M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512                    63.0 us         62.9 us        11130 items_per_second=8.14023M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512                    63.1 us         62.9 us        11130 items_per_second=8.13496M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512                    63.0 us         62.9 us        11130 items_per_second=8.13896M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512                    63.1 us         62.9 us        11130 items_per_second=8.13722M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512                    63.1 us         62.9 us        11130 items_per_second=8.13927M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512                    63.0 us         62.9 us        11130 items_per_second=8.14214M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512                    63.1 us         62.9 us        11130 items_per_second=8.13799M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512_mean               63.0 us         62.9 us            9 items_per_second=8.13911M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512_median             63.1 us         62.9 us            9 items_per_second=8.13896M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::db>/512_stddev            0.032 us        0.027 us            9 items_per_second=3.45237k/s size=0
shrink_node16_to_node4_sequentially<unodb::db>/4096                    576 us          576 us         1217 items_per_second=7.11594M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096                    576 us          575 us         1217 items_per_second=7.12024M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096                    576 us          576 us         1217 items_per_second=7.11521M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096                    576 us          576 us         1217 items_per_second=7.11689M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096                    576 us          575 us         1217 items_per_second=7.12059M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096                    576 us          575 us         1217 items_per_second=7.11778M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096                    576 us          575 us         1217 items_per_second=7.11871M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096                    576 us          575 us         1217 items_per_second=7.11876M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096                    576 us          576 us         1217 items_per_second=7.11508M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096_mean               576 us          575 us            9 items_per_second=7.11769M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096_median             576 us          575 us            9 items_per_second=7.11778M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::db>/4096_stddev           0.171 us        0.166 us            9 items_per_second=2.05368k/s size=0
shrink_node16_to_node4_sequentially<unodb::db>/16383                  2427 us         2424 us          289 items_per_second=6.75856M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383                  2426 us         2424 us          289 items_per_second=6.75971M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383                  2425 us         2423 us          289 items_per_second=6.76204M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383                  2425 us         2423 us          289 items_per_second=6.76207M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383                  2429 us         2427 us          289 items_per_second=6.75144M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383                  2433 us         2431 us          289 items_per_second=6.73959M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383                  2436 us         2433 us          289 items_per_second=6.73336M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383                  2435 us         2433 us          289 items_per_second=6.73464M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383                  2435 us         2433 us          289 items_per_second=6.7344M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383_mean             2430 us         2428 us            9 items_per_second=6.74842M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383_median           2429 us         2427 us            9 items_per_second=6.75144M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::db>/16383_stddev           4.56 us         4.59 us            9 items_per_second=12.7593k/s size=0
shrink_node16_to_node4_randomly<unodb::db>/25                         3.85 us         3.82 us       183239 items_per_second=6.54252M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25                         3.84 us         3.82 us       183239 items_per_second=6.54905M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25                         3.85 us         3.82 us       183239 items_per_second=6.54703M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25                         3.84 us         3.81 us       183239 items_per_second=6.55955M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25                         3.84 us         3.81 us       183239 items_per_second=6.55741M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25                         3.84 us         3.81 us       183239 items_per_second=6.55636M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25                         3.84 us         3.81 us       183239 items_per_second=6.55807M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25                         3.84 us         3.81 us       183239 items_per_second=6.5566M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25                         3.83 us         3.81 us       183239 items_per_second=6.56887M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25_mean                    3.84 us         3.81 us            9 items_per_second=6.55505M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25_median                  3.84 us         3.81 us            9 items_per_second=6.5566M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::db>/25_stddev                 0.005 us        0.005 us            9 items_per_second=7.80636k/s size=0
shrink_node16_to_node4_randomly<unodb::db>/64                         8.21 us         8.16 us        86193 items_per_second=7.84011M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64                         8.20 us         8.16 us        86193 items_per_second=7.84165M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64                         8.20 us         8.16 us        86193 items_per_second=7.84642M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64                         8.20 us         8.16 us        86193 items_per_second=7.84497M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64                         8.19 us         8.15 us        86193 items_per_second=7.8547M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64                         8.17 us         8.12 us        86193 items_per_second=7.87899M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64                         8.17 us         8.12 us        86193 items_per_second=7.87772M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64                         8.16 us         8.12 us        86193 items_per_second=7.88066M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64                         8.17 us         8.12 us        86193 items_per_second=7.87716M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64_mean                    8.18 us         8.14 us            9 items_per_second=7.86027M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64_median                  8.19 us         8.15 us            9 items_per_second=7.8547M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::db>/64_stddev                 0.018 us        0.019 us            9 items_per_second=17.9095k/s size=0
shrink_node16_to_node4_randomly<unodb::db>/512                        68.5 us         68.3 us        10246 items_per_second=7.49246M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512                        68.5 us         68.3 us        10246 items_per_second=7.49344M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512                        68.5 us         68.3 us        10246 items_per_second=7.49477M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512                        68.5 us         68.4 us        10246 items_per_second=7.48773M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512                        68.5 us         68.3 us        10246 items_per_second=7.4927M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512                        68.5 us         68.3 us        10246 items_per_second=7.49518M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512                        68.6 us         68.4 us        10246 items_per_second=7.48736M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512                        68.5 us         68.3 us        10246 items_per_second=7.49151M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512                        68.5 us         68.3 us        10246 items_per_second=7.49792M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512_mean                   68.5 us         68.3 us            9 items_per_second=7.49256M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512_median                 68.5 us         68.3 us            9 items_per_second=7.4927M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::db>/512_stddev                0.032 us        0.031 us            9 items_per_second=3.40485k/s size=0
shrink_node16_to_node4_randomly<unodb::db>/4096                        641 us          641 us         1092 items_per_second=6.3922M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096                        641 us          641 us         1092 items_per_second=6.38905M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096                        639 us          638 us         1092 items_per_second=6.41677M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096                        636 us          636 us         1092 items_per_second=6.43939M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096                        636 us          636 us         1092 items_per_second=6.44251M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096                        634 us          634 us         1092 items_per_second=6.4649M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096                        634 us          634 us         1092 items_per_second=6.46112M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096                        634 us          634 us         1092 items_per_second=6.4612M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096                        635 us          635 us         1092 items_per_second=6.45089M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096_mean                   637 us          636 us            9 items_per_second=6.43534M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096_median                 636 us          636 us            9 items_per_second=6.44251M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::db>/4096_stddev                2.90 us         2.91 us            9 items_per_second=29.2949k/s size=0
shrink_node16_to_node4_randomly<unodb::db>/16383                      3061 us         3059 us          228 items_per_second=5.35539M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383                      3064 us         3061 us          228 items_per_second=5.35182M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383                      3062 us         3059 us          228 items_per_second=5.35549M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383                      3067 us         3065 us          228 items_per_second=5.34601M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383                      3067 us         3064 us          228 items_per_second=5.34612M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383                      3067 us         3065 us          228 items_per_second=5.34589M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383                      3065 us         3063 us          228 items_per_second=5.34915M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383                      3065 us         3063 us          228 items_per_second=5.34914M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383                      3076 us         3073 us          228 items_per_second=5.3309M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383_mean                 3066 us         3064 us            9 items_per_second=5.34777M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383_median               3065 us         3063 us            9 items_per_second=5.34914M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::db>/16383_stddev               4.26 us         4.22 us            9 items_per_second=7.34823k/s size=0
RUNNING: ./micro_benchmark_node4 --benchmark_repetitions=9 --benchmark_filter=unodb::mutex_db --benchmark_out=/tmp/tmpvxc8edyx
2021-03-08T17:53:23+01:00
Running ./micro_benchmark_node4
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.00, 0.98, 0.67
--------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                      Time             CPU   Iterations UserCounters...
--------------------------------------------------------------------------------------------------------------------------------
full_node4_sequential_insert<unodb::mutex_db>/100                           8.73 us         8.74 us        79634 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.4436M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100                           8.75 us         8.76 us        79634 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.4139M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100                           8.84 us         8.84 us        79634 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.3096M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100                           8.78 us         8.80 us        79634 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.3697M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100                           8.75 us         8.76 us        79634 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.4172M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100                           8.82 us         8.83 us        79634 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.3271M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100                           8.79 us         8.80 us        79634 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.3662M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100                           8.78 us         8.79 us        79634 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.3806M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100                           8.73 us         8.74 us        79634 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.4352M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100_mean                      8.77 us         8.78 us            9 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.3848M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100_median                    8.78 us         8.79 us            9 +4=35 16=0 16^=0 256=0 4=35 48=0 48^=0 4^=0 KPfS=10 L=101 items_per_second=11.3806M/s size=12.7861k
full_node4_sequential_insert<unodb::mutex_db>/100_stddev                   0.037 us        0.036 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=46.7406k/s size=0
full_node4_sequential_insert<unodb::mutex_db>/512                           43.3 us         43.3 us        16180 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.834M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512                           43.4 us         43.4 us        16180 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8045M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512                           43.1 us         43.1 us        16180 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8874M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512                           43.3 us         43.3 us        16180 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8332M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512                           43.2 us         43.2 us        16180 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8526M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512                           43.3 us         43.4 us        16180 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8081M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512                           43.2 us         43.2 us        16180 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8587M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512                           43.1 us         43.1 us        16180 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8772M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512                           43.0 us         43.1 us        16180 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8899M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512_mean                      43.2 us         43.2 us            9 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8495M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512_median                    43.2 us         43.2 us            9 +4=171 16=0 16^=0 256=0 4=171 48=0 48^=0 4^=0 KPfS=43 L=513 items_per_second=11.8526M/s size=64.626k
full_node4_sequential_insert<unodb::mutex_db>/512_stddev                   0.117 us        0.117 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=31.961k/s size=0
full_node4_sequential_insert<unodb::mutex_db>/4096                           368 us          368 us         1902 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.1188M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096                           368 us          368 us         1902 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.124M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096                           368 us          368 us         1902 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.1342M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096                           368 us          368 us         1902 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.1319M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096                           368 us          368 us         1902 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.1369M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096                           368 us          368 us         1902 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.1297M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096                           368 us          368 us         1902 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.1359M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096                           368 us          368 us         1902 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.134M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096                           367 us          367 us         1902 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.1459M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096_mean                      368 us          368 us            9 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.1324M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096_median                    368 us          368 us            9 +4=1.366k 16=0 16^=0 256=0 4=1.366k 48=0 48^=0 4^=0 KPfS=342 L=4.097k items_per_second=11.134M/s size=516.142k
full_node4_sequential_insert<unodb::mutex_db>/4096_stddev                  0.256 us        0.256 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=7.7579k/s size=0
full_node4_sequential_insert<unodb::mutex_db>/32768                         3934 us         3934 us          178 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.3302M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768                         3932 us         3932 us          178 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.33367M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768                         3935 us         3935 us          178 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.32653M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768                         3942 us         3942 us          178 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.31262M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768                         3939 us         3939 us          178 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.31841M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768                         3938 us         3938 us          178 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.32078M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768                         3946 us         3946 us          178 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.30323M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768                         3939 us         3939 us          178 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.31842M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768                         3937 us         3937 us          178 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.32325M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768_mean                    3938 us         3938 us            9 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.32079M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768_median                  3938 us         3938 us            9 +4=10.923k 16=0 16^=0 256=0 4=10.923k 48=0 48^=0 4^=0 KPfS=2.731k L=32.769k items_per_second=8.32078M/s size=4.03137M
full_node4_sequential_insert<unodb::mutex_db>/32768_stddev                  4.36 us         4.36 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=9.21785k/s size=0
full_node4_sequential_insert<unodb::mutex_db>/65535                         8826 us         8826 us           79 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.42517M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535                         8844 us         8843 us           79 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.41057M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535                         8819 us         8818 us           79 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.43172M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535                         8820 us         8820 us           79 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.43025M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535                         8853 us         8853 us           79 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.40262M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535                         8837 us         8837 us           79 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.41622M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535                         8824 us         8824 us           79 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.42719M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535                         8834 us         8833 us           79 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.41908M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535                         8831 us         8831 us           79 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.42127M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535_mean                    8832 us         8832 us            9 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.42046M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535_median                  8831 us         8831 us            9 +4=21.845k 16=0 16^=0 256=0 4=21.845k 48=0 48^=0 4^=0 KPfS=5.461k L=65.536k items_per_second=7.42127M/s size=8.06248M
full_node4_sequential_insert<unodb::mutex_db>/65535_stddev                  11.3 us         11.4 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=9.53079k/s size=0
full_node4_random_insert<unodb::mutex_db>/100                               11.0 us         11.0 us        63781 items_per_second=9.11169M/s
full_node4_random_insert<unodb::mutex_db>/100                               11.0 us         11.0 us        63781 items_per_second=9.09524M/s
full_node4_random_insert<unodb::mutex_db>/100                               11.0 us         11.0 us        63781 items_per_second=9.11452M/s
full_node4_random_insert<unodb::mutex_db>/100                               11.7 us         11.7 us        63781 items_per_second=8.57341M/s
full_node4_random_insert<unodb::mutex_db>/100                               11.7 us         11.7 us        63781 items_per_second=8.57374M/s
full_node4_random_insert<unodb::mutex_db>/100                               11.6 us         11.6 us        63781 items_per_second=8.60356M/s
full_node4_random_insert<unodb::mutex_db>/100                               11.6 us         11.6 us        63781 items_per_second=8.61694M/s
full_node4_random_insert<unodb::mutex_db>/100                               11.6 us         11.6 us        63781 items_per_second=8.62753M/s
full_node4_random_insert<unodb::mutex_db>/100                               11.5 us         11.6 us        63781 items_per_second=8.6531M/s
full_node4_random_insert<unodb::mutex_db>/100_mean                          11.4 us         11.4 us            9 items_per_second=8.77441M/s
full_node4_random_insert<unodb::mutex_db>/100_median                        11.6 us         11.6 us            9 items_per_second=8.62753M/s
full_node4_random_insert<unodb::mutex_db>/100_stddev                       0.318 us        0.320 us            9 items_per_second=250.825k/s
full_node4_random_insert<unodb::mutex_db>/512                               55.0 us         55.1 us        12703 items_per_second=9.29972M/s
full_node4_random_insert<unodb::mutex_db>/512                               55.1 us         55.1 us        12703 items_per_second=9.28451M/s
full_node4_random_insert<unodb::mutex_db>/512                               55.1 us         55.1 us        12703 items_per_second=9.29384M/s
full_node4_random_insert<unodb::mutex_db>/512                               55.1 us         55.1 us        12703 items_per_second=9.29392M/s
full_node4_random_insert<unodb::mutex_db>/512                               55.1 us         55.2 us        12703 items_per_second=9.28374M/s
full_node4_random_insert<unodb::mutex_db>/512                               55.1 us         55.1 us        12703 items_per_second=9.29597M/s
full_node4_random_insert<unodb::mutex_db>/512                               55.1 us         55.1 us        12703 items_per_second=9.28678M/s
full_node4_random_insert<unodb::mutex_db>/512                               55.0 us         55.0 us        12703 items_per_second=9.30442M/s
full_node4_random_insert<unodb::mutex_db>/512                               55.0 us         55.0 us        12703 items_per_second=9.30159M/s
full_node4_random_insert<unodb::mutex_db>/512_mean                          55.1 us         55.1 us            9 items_per_second=9.29383M/s
full_node4_random_insert<unodb::mutex_db>/512_median                        55.1 us         55.1 us            9 items_per_second=9.29392M/s
full_node4_random_insert<unodb::mutex_db>/512_stddev                       0.045 us        0.044 us            9 items_per_second=7.5k/s
full_node4_random_insert<unodb::mutex_db>/4096                               458 us          458 us         1530 items_per_second=8.93964M/s
full_node4_random_insert<unodb::mutex_db>/4096                               459 us          459 us         1530 items_per_second=8.92052M/s
full_node4_random_insert<unodb::mutex_db>/4096                               458 us          458 us         1530 items_per_second=8.94543M/s
full_node4_random_insert<unodb::mutex_db>/4096                               458 us          458 us         1530 items_per_second=8.94451M/s
full_node4_random_insert<unodb::mutex_db>/4096                               458 us          458 us         1530 items_per_second=8.94549M/s
full_node4_random_insert<unodb::mutex_db>/4096                               458 us          458 us         1530 items_per_second=8.94569M/s
full_node4_random_insert<unodb::mutex_db>/4096                               459 us          459 us         1530 items_per_second=8.93065M/s
full_node4_random_insert<unodb::mutex_db>/4096                               458 us          458 us         1530 items_per_second=8.94543M/s
full_node4_random_insert<unodb::mutex_db>/4096                               458 us          458 us         1530 items_per_second=8.94662M/s
full_node4_random_insert<unodb::mutex_db>/4096_mean                          458 us          458 us            9 items_per_second=8.94044M/s
full_node4_random_insert<unodb::mutex_db>/4096_median                        458 us          458 us            9 items_per_second=8.94543M/s
full_node4_random_insert<unodb::mutex_db>/4096_stddev                      0.462 us        0.463 us            9 items_per_second=9.02081k/s
full_node4_random_insert<unodb::mutex_db>/32768                             4598 us         4598 us          151 items_per_second=7.12618M/s
full_node4_random_insert<unodb::mutex_db>/32768                             4644 us         4644 us          151 items_per_second=7.05569M/s
full_node4_random_insert<unodb::mutex_db>/32768                             4627 us         4627 us          151 items_per_second=7.08256M/s
full_node4_random_insert<unodb::mutex_db>/32768                             4612 us         4612 us          151 items_per_second=7.10438M/s
full_node4_random_insert<unodb::mutex_db>/32768                             4628 us         4628 us          151 items_per_second=7.08062M/s
full_node4_random_insert<unodb::mutex_db>/32768                             4616 us         4616 us          151 items_per_second=7.09949M/s
full_node4_random_insert<unodb::mutex_db>/32768                             4614 us         4614 us          151 items_per_second=7.10162M/s
full_node4_random_insert<unodb::mutex_db>/32768                             4624 us         4624 us          151 items_per_second=7.08694M/s
full_node4_random_insert<unodb::mutex_db>/32768                             4648 us         4648 us          151 items_per_second=7.04966M/s
full_node4_random_insert<unodb::mutex_db>/32768_mean                        4624 us         4623 us            9 items_per_second=7.08746M/s
full_node4_random_insert<unodb::mutex_db>/32768_median                      4624 us         4624 us            9 items_per_second=7.08694M/s
full_node4_random_insert<unodb::mutex_db>/32768_stddev                      15.7 us         15.7 us            9 items_per_second=24.0816k/s
full_node4_random_insert<unodb::mutex_db>/65535                            10108 us        10108 us           68 items_per_second=6.48368M/s
full_node4_random_insert<unodb::mutex_db>/65535                            10143 us        10142 us           68 items_per_second=6.46159M/s
full_node4_random_insert<unodb::mutex_db>/65535                            10172 us        10172 us           68 items_per_second=6.44265M/s
full_node4_random_insert<unodb::mutex_db>/65535                            10090 us        10090 us           68 items_per_second=6.49532M/s
full_node4_random_insert<unodb::mutex_db>/65535                            10136 us        10136 us           68 items_per_second=6.46563M/s
full_node4_random_insert<unodb::mutex_db>/65535                            10091 us        10091 us           68 items_per_second=6.49446M/s
full_node4_random_insert<unodb::mutex_db>/65535                            10078 us        10078 us           68 items_per_second=6.50302M/s
full_node4_random_insert<unodb::mutex_db>/65535                            10143 us        10143 us           68 items_per_second=6.46132M/s
full_node4_random_insert<unodb::mutex_db>/65535                            10166 us        10165 us           68 items_per_second=6.44686M/s
full_node4_random_insert<unodb::mutex_db>/65535_mean                       10125 us        10125 us            9 items_per_second=6.47273M/s
full_node4_random_insert<unodb::mutex_db>/65535_median                     10136 us        10136 us            9 items_per_second=6.46563M/s
full_node4_random_insert<unodb::mutex_db>/65535_stddev                      34.5 us         34.5 us            9 items_per_second=22.0765k/s
minimal_node4_sequential_insert<unodb::mutex_db>/16                         2.46 us         2.47 us       284090 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.48533M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16                         2.46 us         2.46 us       284090 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.50008M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16                         2.43 us         2.44 us       284090 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.56923M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16                         2.46 us         2.46 us       284090 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.49998M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16                         2.44 us         2.44 us       284090 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.54752M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16                         2.46 us         2.46 us       284090 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.50097M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16                         2.43 us         2.43 us       284090 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.57645M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16                         2.41 us         2.41 us       284090 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.63095M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16                         2.46 us         2.47 us       284090 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.485M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16_mean                    2.44 us         2.45 us            9 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.53283M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16_median                  2.46 us         2.46 us            9 +4=16 16=0 16^=0 256=0 4=16 48=0 48^=0 4^=0 KPfS=8 L=17 items_per_second=6.50097M/s size=2.62598k
minimal_node4_sequential_insert<unodb::mutex_db>/16_stddev                 0.019 us        0.019 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=50.9661k/s size=0
minimal_node4_sequential_insert<unodb::mutex_db>/64                         7.27 us         7.28 us        95931 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.79674M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64                         7.27 us         7.28 us        95931 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.79429M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64                         7.27 us         7.28 us        95931 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.78772M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64                         7.60 us         7.61 us        95931 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.40617M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64                         7.47 us         7.48 us        95931 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.55786M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64                         7.49 us         7.50 us        95931 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.53059M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64                         7.40 us         7.41 us        95931 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.63551M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64                         7.36 us         7.37 us        95931 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.68402M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64                         7.31 us         7.32 us        95931 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.74159M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64_mean                    7.38 us         7.39 us            9 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.65939M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64_median                  7.36 us         7.37 us            9 +4=64 16=0 16^=0 256=0 4=64 48=0 48^=0 4^=0 KPfS=32 L=65 items_per_second=8.68402M/s size=10.1729k
minimal_node4_sequential_insert<unodb::mutex_db>/64_stddev                 0.118 us        0.119 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=138.059k/s size=0
minimal_node4_sequential_insert<unodb::mutex_db>/255                        27.7 us         27.7 us        25307 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.21616M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255                        27.6 us         27.6 us        25307 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.22934M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255                        27.6 us         27.6 us        25307 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.22724M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255                        28.2 us         28.2 us        25307 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.03195M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255                        28.2 us         28.2 us        25307 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.05531M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255                        28.0 us         28.0 us        25307 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.11103M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255                        28.0 us         28.0 us        25307 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.11123M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255                        27.9 us         28.0 us        25307 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.12032M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255                        27.8 us         27.8 us        25307 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.15821M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255_mean                   27.9 us         27.9 us            9 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.14009M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255_median                 27.9 us         28.0 us            9 +4=255 16=0 16^=0 256=0 4=255 48=0 48^=0 4^=0 KPfS=127 L=256 items_per_second=9.12032M/s size=40.2031k
minimal_node4_sequential_insert<unodb::mutex_db>/255_stddev                0.222 us        0.223 us            9 +4=0 16=0 16^=0 256=0 4=0 48=0 48^=0 4^=0 KPfS=0 L=0 items_per_second=72.9927k/s size=0
minimal_node4_random_insert<unodb::mutex_db>/16                             2.51 us         2.51 us       277087 items_per_second=6.36518M/s
minimal_node4_random_insert<unodb::mutex_db>/16                             2.51 us         2.51 us       277087 items_per_second=6.36283M/s
minimal_node4_random_insert<unodb::mutex_db>/16                             2.50 us         2.51 us       277087 items_per_second=6.38376M/s
minimal_node4_random_insert<unodb::mutex_db>/16                             2.50 us         2.50 us       277087 items_per_second=6.3887M/s
minimal_node4_random_insert<unodb::mutex_db>/16                             2.50 us         2.51 us       277087 items_per_second=6.38381M/s
minimal_node4_random_insert<unodb::mutex_db>/16                             2.52 us         2.52 us       277087 items_per_second=6.34362M/s
minimal_node4_random_insert<unodb::mutex_db>/16                             2.49 us         2.49 us       277087 items_per_second=6.41388M/s
minimal_node4_random_insert<unodb::mutex_db>/16                             2.46 us         2.46 us       277087 items_per_second=6.49888M/s
minimal_node4_random_insert<unodb::mutex_db>/16                             2.45 us         2.45 us       277087 items_per_second=6.53251M/s
minimal_node4_random_insert<unodb::mutex_db>/16_mean                        2.49 us         2.50 us            9 items_per_second=6.40813M/s
minimal_node4_random_insert<unodb::mutex_db>/16_median                      2.50 us         2.51 us            9 items_per_second=6.38381M/s
minimal_node4_random_insert<unodb::mutex_db>/16_stddev                     0.025 us        0.025 us            9 items_per_second=64.575k/s
minimal_node4_random_insert<unodb::mutex_db>/64                             8.54 us         8.55 us        81809 items_per_second=7.48861M/s
minimal_node4_random_insert<unodb::mutex_db>/64                             8.56 us         8.57 us        81809 items_per_second=7.47125M/s
minimal_node4_random_insert<unodb::mutex_db>/64                             8.56 us         8.57 us        81809 items_per_second=7.46924M/s
minimal_node4_random_insert<unodb::mutex_db>/64                             8.71 us         8.71 us        81809 items_per_second=7.34574M/s
minimal_node4_random_insert<unodb::mutex_db>/64                             8.69 us         8.69 us        81809 items_per_second=7.36138M/s
minimal_node4_random_insert<unodb::mutex_db>/64                             8.69 us         8.69 us        81809 items_per_second=7.36251M/s
minimal_node4_random_insert<unodb::mutex_db>/64                             8.69 us         8.70 us        81809 items_per_second=7.36023M/s
minimal_node4_random_insert<unodb::mutex_db>/64                             8.69 us         8.69 us        81809 items_per_second=7.36058M/s
minimal_node4_random_insert<unodb::mutex_db>/64                             8.66 us         8.67 us        81809 items_per_second=7.38402M/s
minimal_node4_random_insert<unodb::mutex_db>/64_mean                        8.64 us         8.65 us            9 items_per_second=7.4004M/s
minimal_node4_random_insert<unodb::mutex_db>/64_median                      8.69 us         8.69 us            9 items_per_second=7.36251M/s
minimal_node4_random_insert<unodb::mutex_db>/64_stddev                     0.068 us        0.068 us            9 items_per_second=58.043k/s
minimal_node4_random_insert<unodb::mutex_db>/255                            34.1 us         34.1 us        20520 items_per_second=7.47597M/s
minimal_node4_random_insert<unodb::mutex_db>/255                            34.1 us         34.1 us        20520 items_per_second=7.47602M/s
minimal_node4_random_insert<unodb::mutex_db>/255                            34.1 us         34.1 us        20520 items_per_second=7.47531M/s
minimal_node4_random_insert<unodb::mutex_db>/255                            34.1 us         34.1 us        20520 items_per_second=7.47191M/s
minimal_node4_random_insert<unodb::mutex_db>/255                            34.2 us         34.2 us        20520 items_per_second=7.4637M/s
minimal_node4_random_insert<unodb::mutex_db>/255                            34.1 us         34.1 us        20520 items_per_second=7.47883M/s
minimal_node4_random_insert<unodb::mutex_db>/255                            34.1 us         34.1 us        20520 items_per_second=7.47786M/s
minimal_node4_random_insert<unodb::mutex_db>/255                            34.1 us         34.1 us        20520 items_per_second=7.47867M/s
minimal_node4_random_insert<unodb::mutex_db>/255                            34.1 us         34.1 us        20520 items_per_second=7.48255M/s
minimal_node4_random_insert<unodb::mutex_db>/255_mean                       34.1 us         34.1 us            9 items_per_second=7.47565M/s
minimal_node4_random_insert<unodb::mutex_db>/255_median                     34.1 us         34.1 us            9 items_per_second=7.47602M/s
minimal_node4_random_insert<unodb::mutex_db>/255_stddev                    0.024 us        0.024 us            9 items_per_second=5.34812k/s
node4_full_scan<unodb::mutex_db>/100                                        3.88 us         3.88 us       180723 items_per_second=25.8052M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100                                        3.87 us         3.87 us       180723 items_per_second=25.8125M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100                                        3.87 us         3.87 us       180723 items_per_second=25.8128M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100                                        3.87 us         3.87 us       180723 items_per_second=25.8132M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100                                        3.87 us         3.87 us       180723 items_per_second=25.8091M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100                                        3.87 us         3.87 us       180723 items_per_second=25.8201M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100                                        3.88 us         3.88 us       180723 items_per_second=25.7919M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100                                        3.88 us         3.88 us       180723 items_per_second=25.7948M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100                                        3.87 us         3.87 us       180723 items_per_second=25.8228M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100_mean                                   3.87 us         3.87 us            9 items_per_second=25.8091M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100_median                                 3.87 us         3.87 us            9 items_per_second=25.8125M/s size=12.7861k
node4_full_scan<unodb::mutex_db>/100_stddev                                0.002 us        0.002 us            9 items_per_second=10.411k/s size=0
node4_full_scan<unodb::mutex_db>/512                                        23.9 us         23.9 us        29281 items_per_second=21.3871M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512                                        23.9 us         23.9 us        29281 items_per_second=21.4174M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512                                        23.9 us         23.9 us        29281 items_per_second=21.4103M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512                                        23.9 us         23.9 us        29281 items_per_second=21.4152M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512                                        23.9 us         23.9 us        29281 items_per_second=21.4228M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512                                        23.9 us         23.9 us        29281 items_per_second=21.4108M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512                                        23.9 us         23.9 us        29281 items_per_second=21.4148M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512                                        23.9 us         23.9 us        29281 items_per_second=21.3816M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512                                        23.9 us         23.9 us        29281 items_per_second=21.3873M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512_mean                                   23.9 us         23.9 us            9 items_per_second=21.4053M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512_median                                 23.9 us         23.9 us            9 items_per_second=21.4108M/s size=64.626k
node4_full_scan<unodb::mutex_db>/512_stddev                                0.017 us        0.017 us            9 items_per_second=15.4513k/s size=0
node4_full_scan<unodb::mutex_db>/4096                                        255 us          255 us         2740 items_per_second=16.0739M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096                                        255 us          255 us         2740 items_per_second=16.0855M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096                                        255 us          255 us         2740 items_per_second=16.0759M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096                                        255 us          255 us         2740 items_per_second=16.0838M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096                                        255 us          255 us         2740 items_per_second=16.0877M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096                                        255 us          255 us         2740 items_per_second=16.0759M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096                                        255 us          255 us         2740 items_per_second=16.0869M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096                                        255 us          255 us         2740 items_per_second=16.0811M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096                                        255 us          255 us         2740 items_per_second=16.054M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096_mean                                   255 us          255 us            9 items_per_second=16.0783M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096_median                                 255 us          255 us            9 items_per_second=16.0811M/s size=516.142k
node4_full_scan<unodb::mutex_db>/4096_stddev                               0.166 us        0.166 us            9 items_per_second=10.4443k/s size=0
node4_full_scan<unodb::mutex_db>/32768                                      2304 us         2304 us          304 items_per_second=14.2243M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768                                      2302 us         2302 us          304 items_per_second=14.2335M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768                                      2303 us         2303 us          304 items_per_second=14.2274M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768                                      2303 us         2303 us          304 items_per_second=14.2303M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768                                      2303 us         2303 us          304 items_per_second=14.2313M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768                                      2305 us         2305 us          304 items_per_second=14.2168M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768                                      2306 us         2306 us          304 items_per_second=14.211M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768                                      2308 us         2308 us          304 items_per_second=14.198M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768                                      2303 us         2303 us          304 items_per_second=14.2266M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768_mean                                 2304 us         2304 us            9 items_per_second=14.2221M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768_median                               2303 us         2303 us            9 items_per_second=14.2266M/s size=4.03137M
node4_full_scan<unodb::mutex_db>/32768_stddev                               1.87 us         1.87 us            9 items_per_second=11.5377k/s size=0
node4_full_scan<unodb::mutex_db>/65535                                      4815 us         4815 us          145 items_per_second=13.6118M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535                                      4819 us         4819 us          145 items_per_second=13.6004M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535                                      4823 us         4823 us          145 items_per_second=13.5875M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535                                      4828 us         4828 us          145 items_per_second=13.5731M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535                                      4827 us         4827 us          145 items_per_second=13.5755M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535                                      4821 us         4821 us          145 items_per_second=13.5947M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535                                      4834 us         4834 us          145 items_per_second=13.5573M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535                                      4826 us         4827 us          145 items_per_second=13.578M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535                                      4831 us         4831 us          145 items_per_second=13.5654M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535_mean                                 4825 us         4825 us            9 items_per_second=13.5826M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535_median                               4826 us         4827 us            9 items_per_second=13.578M/s size=8.06248M
node4_full_scan<unodb::mutex_db>/65535_stddev                               6.19 us         6.20 us            9 items_per_second=17.4517k/s size=0
node4_random_gets<unodb::mutex_db>/100                                      52.0 us         52.1 us        13425 items_per_second=1.91961M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100                                      52.1 us         52.1 us        13425 items_per_second=1.91866M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100                                      52.1 us         52.2 us        13425 items_per_second=1.91616M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100                                      52.1 us         52.1 us        13425 items_per_second=1.91849M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100                                      52.1 us         52.1 us        13425 items_per_second=1.91797M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100                                      52.1 us         52.2 us        13425 items_per_second=1.91687M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100                                      52.1 us         52.2 us        13425 items_per_second=1.9167M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100                                      52.3 us         52.3 us        13425 items_per_second=1.91164M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100                                      52.1 us         52.2 us        13425 items_per_second=1.91721M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100_mean                                 52.1 us         52.2 us            9 items_per_second=1.91703M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100_median                               52.1 us         52.2 us            9 items_per_second=1.91721M/s size=12.7861k
node4_random_gets<unodb::mutex_db>/100_stddev                              0.063 us        0.063 us            9 items_per_second=2.30001k/s size=0
node4_random_gets<unodb::mutex_db>/512                                       272 us          272 us         2566 items_per_second=1.87945M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512                                       272 us          272 us         2566 items_per_second=1.8806M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512                                       272 us          273 us         2566 items_per_second=1.87737M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512                                       272 us          273 us         2566 items_per_second=1.87819M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512                                       272 us          273 us         2566 items_per_second=1.87751M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512                                       273 us          273 us         2566 items_per_second=1.87605M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512                                       272 us          273 us         2566 items_per_second=1.87723M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512                                       272 us          273 us         2566 items_per_second=1.87789M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512                                       272 us          273 us         2566 items_per_second=1.87864M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512_mean                                  272 us          273 us            9 items_per_second=1.8781M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512_median                                272 us          273 us            9 items_per_second=1.87789M/s size=64.626k
node4_random_gets<unodb::mutex_db>/512_stddev                              0.225 us        0.194 us            9 items_per_second=1.33649k/s size=0
node4_random_gets<unodb::mutex_db>/4096                                     2304 us         2306 us          304 items_per_second=1.77646M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096                                     2312 us         2313 us          304 items_per_second=1.77057M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096                                     2313 us         2315 us          304 items_per_second=1.76898M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096                                     2315 us         2317 us          304 items_per_second=1.76772M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096                                     2312 us         2314 us          304 items_per_second=1.77014M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096                                     2310 us         2311 us          304 items_per_second=1.77222M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096                                     2312 us         2314 us          304 items_per_second=1.77012M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096                                     2310 us         2312 us          304 items_per_second=1.77176M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096                                     2313 us         2315 us          304 items_per_second=1.76943M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096_mean                                2311 us         2313 us            9 items_per_second=1.77082M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096_median                              2312 us         2314 us            9 items_per_second=1.77014M/s size=516.142k
node4_random_gets<unodb::mutex_db>/4096_stddev                              3.30 us         3.28 us            9 items_per_second=2.51589k/s size=0
node4_random_gets<unodb::mutex_db>/32768                                   19487 us        19507 us           36 items_per_second=1.67979M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768                                   19448 us        19465 us           36 items_per_second=1.6834M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768                                   19482 us        19503 us           36 items_per_second=1.68015M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768                                   19463 us        19484 us           36 items_per_second=1.6818M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768                                   19451 us        19468 us           36 items_per_second=1.68317M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768                                   19456 us        19473 us           36 items_per_second=1.68277M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768                                   19488 us        19507 us           36 items_per_second=1.67983M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768                                   19452 us        19472 us           36 items_per_second=1.6828M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768                                   19541 us        19567 us           36 items_per_second=1.67464M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768_mean                              19474 us        19494 us            9 items_per_second=1.68093M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768_median                            19463 us        19484 us            9 items_per_second=1.6818M/s size=4.03137M
node4_random_gets<unodb::mutex_db>/32768_stddev                             29.6 us         32.2 us            9 items_per_second=2.77246k/s size=0
node4_random_gets<unodb::mutex_db>/65535                                   40720 us        40849 us           17 items_per_second=1.60434M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535                                   40920 us        41046 us           17 items_per_second=1.59661M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535                                   40870 us        40995 us           17 items_per_second=1.59862M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535                                   40839 us        40967 us           17 items_per_second=1.59971M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535                                   40810 us        40937 us           17 items_per_second=1.60086M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535                                   40875 us        41004 us           17 items_per_second=1.59827M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535                                   40940 us        41073 us           17 items_per_second=1.59557M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535                                   40777 us        40900 us           17 items_per_second=1.60233M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535                                   40752 us        40872 us           17 items_per_second=1.60343M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535_mean                              40834 us        40960 us            9 items_per_second=1.59997M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535_median                            40839 us        40967 us            9 items_per_second=1.59971M/s size=8.06248M
node4_random_gets<unodb::mutex_db>/65535_stddev                             75.0 us         77.2 us            9 items_per_second=3.01719k/s size=0
full_node4_sequential_delete<unodb::mutex_db>/100                           7.47 us         7.47 us        93614 items_per_second=13.5193M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100                           7.47 us         7.47 us        93614 items_per_second=13.5169M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100                           7.47 us         7.47 us        93614 items_per_second=13.5245M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100                           7.48 us         7.48 us        93614 items_per_second=13.5057M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100                           7.47 us         7.47 us        93614 items_per_second=13.5151M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100                           7.47 us         7.47 us        93614 items_per_second=13.5216M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100                           7.47 us         7.47 us        93614 items_per_second=13.5218M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100                           7.45 us         7.46 us        93614 items_per_second=13.5421M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100                           7.53 us         7.53 us        93614 items_per_second=13.409M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100_mean                      7.47 us         7.48 us            9 items_per_second=13.5084M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100_median                    7.47 us         7.47 us            9 items_per_second=13.5193M/s size=12.7861k
full_node4_sequential_delete<unodb::mutex_db>/100_stddev                   0.023 us        0.021 us            9 items_per_second=38.5296k/s size=0
full_node4_sequential_delete<unodb::mutex_db>/512                           40.8 us         40.8 us        17143 items_per_second=12.5819M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512                           40.8 us         40.8 us        17143 items_per_second=12.584M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512                           40.7 us         40.7 us        17143 items_per_second=12.5957M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512                           40.8 us         40.8 us        17143 items_per_second=12.5591M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512                           40.8 us         40.8 us        17143 items_per_second=12.5593M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512                           40.8 us         40.8 us        17143 items_per_second=12.5845M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512                           40.8 us         40.8 us        17143 items_per_second=12.5738M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512                           40.7 us         40.7 us        17143 items_per_second=12.6008M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512                           40.7 us         40.7 us        17143 items_per_second=12.6113M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512_mean                      40.8 us         40.8 us            9 items_per_second=12.5834M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512_median                    40.8 us         40.8 us            9 items_per_second=12.584M/s size=64.626k
full_node4_sequential_delete<unodb::mutex_db>/512_stddev                   0.057 us        0.057 us            9 items_per_second=17.6761k/s size=0
full_node4_sequential_delete<unodb::mutex_db>/4096                           385 us          385 us         1820 items_per_second=10.6547M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096                           385 us          385 us         1820 items_per_second=10.6472M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096                           385 us          385 us         1820 items_per_second=10.6364M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096                           385 us          385 us         1820 items_per_second=10.643M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096                           385 us          385 us         1820 items_per_second=10.6516M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096                           385 us          385 us         1820 items_per_second=10.6487M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096                           384 us          384 us         1820 items_per_second=10.6643M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096                           384 us          384 us         1820 items_per_second=10.6651M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096                           385 us          385 us         1820 items_per_second=10.6367M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096_mean                      385 us          385 us            9 items_per_second=10.6497M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096_median                    385 us          385 us            9 items_per_second=10.6487M/s size=516.142k
full_node4_sequential_delete<unodb::mutex_db>/4096_stddev                  0.375 us        0.379 us            9 items_per_second=10.4835k/s size=0
full_node4_sequential_delete<unodb::mutex_db>/32768                         3339 us         3339 us          210 items_per_second=9.81487M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768                         3335 us         3335 us          210 items_per_second=9.82688M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768                         3333 us         3333 us          210 items_per_second=9.83294M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768                         3356 us         3357 us          210 items_per_second=9.76264M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768                         3357 us         3357 us          210 items_per_second=9.76044M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768                         3359 us         3359 us          210 items_per_second=9.75542M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768                         3356 us         3356 us          210 items_per_second=9.76325M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768                         3357 us         3357 us          210 items_per_second=9.76035M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768                         3359 us         3359 us          210 items_per_second=9.75629M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768_mean                    3350 us         3350 us            9 items_per_second=9.78145M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768_median                  3356 us         3357 us            9 items_per_second=9.76264M/s size=4.03137M
full_node4_sequential_delete<unodb::mutex_db>/32768_stddev                  11.3 us         11.3 us            9 items_per_second=33.0045k/s size=0
full_node4_sequential_delete<unodb::mutex_db>/65534                         6885 us         6885 us          102 items_per_second=9.51855M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534                         6885 us         6885 us          102 items_per_second=9.51898M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534                         6884 us         6884 us          102 items_per_second=9.52021M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534                         6932 us         6933 us          102 items_per_second=9.45321M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534                         6930 us         6930 us          102 items_per_second=9.4563M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534                         6925 us         6925 us          102 items_per_second=9.46293M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534                         6918 us         6918 us          102 items_per_second=9.473M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534                         6927 us         6927 us          102 items_per_second=9.46062M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534                         6923 us         6923 us          102 items_per_second=9.46595M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534_mean                    6912 us         6912 us            9 items_per_second=9.48108M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534_median                  6923 us         6923 us            9 items_per_second=9.46595M/s size=8.06238M
full_node4_sequential_delete<unodb::mutex_db>/65534_stddev                  21.1 us         21.2 us            9 items_per_second=29.1642k/s size=0
full_node4_random_deletes<unodb::mutex_db>/100                              9.36 us         9.36 us        74757 items_per_second=10.6879M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100                              9.37 us         9.37 us        74757 items_per_second=10.6776M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100                              9.36 us         9.34 us        74757 items_per_second=10.7034M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100                              9.37 us         9.37 us        74757 items_per_second=10.6751M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100                              9.37 us         9.36 us        74757 items_per_second=10.6857M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100                              9.36 us         9.35 us        74757 items_per_second=10.6956M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100                              9.35 us         9.34 us        74757 items_per_second=10.7025M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100                              9.36 us         9.35 us        74757 items_per_second=10.6973M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100                              9.35 us         9.34 us        74757 items_per_second=10.7053M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100_mean                         9.36 us         9.35 us            9 items_per_second=10.6923M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100_median                       9.36 us         9.35 us            9 items_per_second=10.6956M/s size=12.7861k
full_node4_random_deletes<unodb::mutex_db>/100_stddev                      0.008 us        0.010 us            9 items_per_second=11.2043k/s size=0
full_node4_random_deletes<unodb::mutex_db>/512                              50.6 us         50.6 us        13852 items_per_second=10.1274M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512                              50.6 us         50.5 us        13852 items_per_second=10.1287M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512                              50.5 us         50.5 us        13852 items_per_second=10.1302M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512                              50.6 us         50.6 us        13852 items_per_second=10.1207M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512                              50.6 us         50.6 us        13852 items_per_second=10.1253M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512                              50.5 us         50.5 us        13852 items_per_second=10.1306M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512                              50.5 us         50.5 us        13852 items_per_second=10.1315M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512                              50.6 us         50.6 us        13852 items_per_second=10.1268M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512                              50.7 us         50.6 us        13852 items_per_second=10.1088M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512_mean                         50.6 us         50.6 us            9 items_per_second=10.1255M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512_median                       50.6 us         50.6 us            9 items_per_second=10.1274M/s size=64.626k
full_node4_random_deletes<unodb::mutex_db>/512_stddev                      0.036 us        0.035 us            9 items_per_second=7.08068k/s size=0
full_node4_random_deletes<unodb::mutex_db>/4096                              492 us          492 us         1419 items_per_second=8.32594M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096                              492 us          492 us         1419 items_per_second=8.31857M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096                              492 us          492 us         1419 items_per_second=8.32026M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096                              492 us          492 us         1419 items_per_second=8.32303M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096                              492 us          492 us         1419 items_per_second=8.32694M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096                              493 us          493 us         1419 items_per_second=8.31532M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096                              493 us          493 us         1419 items_per_second=8.30777M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096                              493 us          493 us         1419 items_per_second=8.30672M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096                              493 us          493 us         1419 items_per_second=8.30208M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096_mean                         493 us          493 us            9 items_per_second=8.31629M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096_median                       492 us          492 us            9 items_per_second=8.31857M/s size=516.142k
full_node4_random_deletes<unodb::mutex_db>/4096_stddev                     0.529 us        0.530 us            9 items_per_second=8.9428k/s size=0
full_node4_random_deletes<unodb::mutex_db>/32768                            5451 us         5451 us          128 items_per_second=6.01112M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768                            5457 us         5457 us          128 items_per_second=6.00468M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768                            5447 us         5447 us          128 items_per_second=6.01541M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768                            5449 us         5449 us          128 items_per_second=6.01353M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768                            5462 us         5462 us          128 items_per_second=5.99888M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768                            5425 us         5425 us          128 items_per_second=6.04016M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768                            5429 us         5430 us          128 items_per_second=6.03516M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768                            5450 us         5450 us          128 items_per_second=6.01288M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768                            5440 us         5440 us          128 items_per_second=6.02383M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768_mean                       5446 us         5446 us            9 items_per_second=6.01729M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768_median                     5449 us         5449 us            9 items_per_second=6.01353M/s size=4.03137M
full_node4_random_deletes<unodb::mutex_db>/32768_stddev                     12.2 us         12.2 us            9 items_per_second=13.5014k/s size=0
full_node4_random_deletes<unodb::mutex_db>/65534                           14973 us        14973 us           47 items_per_second=4.37687M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534                           15087 us        15087 us           47 items_per_second=4.34368M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534                           15025 us        15024 us           47 items_per_second=4.36184M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534                           15010 us        15010 us           47 items_per_second=4.36597M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534                           14991 us        14991 us           47 items_per_second=4.3715M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534                           15148 us        15148 us           47 items_per_second=4.32615M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534                           15099 us        15098 us           47 items_per_second=4.34043M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534                           15041 us        15040 us           47 items_per_second=4.35724M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534                           15005 us        15005 us           47 items_per_second=4.36748M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534_mean                      15042 us        15042 us            9 items_per_second=4.3568M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534_median                    15025 us        15024 us            9 items_per_second=4.36184M/s size=8.06238M
full_node4_random_deletes<unodb::mutex_db>/65534_stddev                     57.6 us         57.7 us            9 items_per_second=16.6667k/s size=0
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100                6.19 us         6.18 us       113459 items_per_second=8.25055M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100                6.19 us         6.18 us       113459 items_per_second=8.25188M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100                6.18 us         6.18 us       113459 items_per_second=8.25906M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100                6.20 us         6.20 us       113459 items_per_second=8.22821M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100                6.20 us         6.20 us       113459 items_per_second=8.22479M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100                6.21 us         6.20 us       113459 items_per_second=8.22295M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100                6.16 us         6.16 us       113459 items_per_second=8.28544M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100                6.25 us         6.24 us       113459 items_per_second=8.16913M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100                6.24 us         6.24 us       113459 items_per_second=8.17891M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100_mean           6.20 us         6.20 us            9 items_per_second=8.2301M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100_median         6.20 us         6.20 us            9 items_per_second=8.22821M/s size=12.7861k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/100_stddev        0.027 us        0.028 us            9 items_per_second=37.4421k/s size=0
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512                31.1 us         31.1 us        22469 items_per_second=8.26754M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512                31.1 us         31.1 us        22469 items_per_second=8.26648M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512                31.1 us         31.1 us        22469 items_per_second=8.25982M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512                31.1 us         31.1 us        22469 items_per_second=8.26931M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512                31.1 us         31.1 us        22469 items_per_second=8.25197M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512                31.1 us         31.1 us        22469 items_per_second=8.27178M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512                31.1 us         31.1 us        22469 items_per_second=8.25674M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512                31.1 us         31.1 us        22469 items_per_second=8.26107M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512                31.1 us         31.1 us        22469 items_per_second=8.26069M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512_mean           31.1 us         31.1 us            9 items_per_second=8.26282M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512_median         31.1 us         31.1 us            9 items_per_second=8.26107M/s size=64.626k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/512_stddev        0.024 us        0.024 us            9 items_per_second=6.41697k/s size=0
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096                281 us          281 us         2493 items_per_second=7.29126M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096                281 us          281 us         2493 items_per_second=7.29695M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096                281 us          281 us         2493 items_per_second=7.29744M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096                281 us          281 us         2493 items_per_second=7.29874M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096                281 us          281 us         2493 items_per_second=7.29972M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096                281 us          281 us         2493 items_per_second=7.29482M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096                281 us          281 us         2493 items_per_second=7.30124M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096                281 us          281 us         2493 items_per_second=7.29262M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096                281 us          281 us         2493 items_per_second=7.29286M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096_mean           281 us          281 us            9 items_per_second=7.29618M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096_median         281 us          281 us            9 items_per_second=7.29695M/s size=516.142k
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/4096_stddev       0.134 us        0.134 us            9 items_per_second=3.4745k/s size=0
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768              2440 us         2440 us          287 items_per_second=6.71497M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768              2438 us         2438 us          287 items_per_second=6.71937M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768              2435 us         2435 us          287 items_per_second=6.72865M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768              2437 us         2437 us          287 items_per_second=6.72374M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768              2434 us         2434 us          287 items_per_second=6.73037M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768              2431 us         2431 us          287 items_per_second=6.74065M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768              2433 us         2433 us          287 items_per_second=6.73439M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768              2430 us         2431 us          287 items_per_second=6.7414M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768              2430 us         2430 us          287 items_per_second=6.74306M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768_mean         2434 us         2434 us            9 items_per_second=6.73073M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768_median       2434 us         2434 us            9 items_per_second=6.73037M/s size=4.03137M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/32768_stddev       3.65 us         3.64 us            9 items_per_second=10.0529k/s size=0
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532              5889 us         5889 us          119 items_per_second=5.56426M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532              5893 us         5893 us          119 items_per_second=5.56018M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532              5898 us         5899 us          119 items_per_second=5.55492M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532              5952 us         5952 us          119 items_per_second=5.50514M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532              5948 us         5947 us          119 items_per_second=5.50958M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532              5845 us         5846 us          119 items_per_second=5.60549M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532              5956 us         5956 us          119 items_per_second=5.5014M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532              5826 us         5826 us          119 items_per_second=5.62382M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532              5938 us         5938 us          119 items_per_second=5.51797M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532_mean         5905 us         5905 us            9 items_per_second=5.5492M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532_median       5898 us         5899 us            9 items_per_second=5.55492M/s size=8.06212M
full_node4_to_minimal_sequential_delete<unodb::mutex_db>/65532_stddev       47.4 us         47.3 us            9 items_per_second=44.5649k/s size=0
full_node4_to_minimal_random_delete<unodb::mutex_db>/100                    6.67 us         6.66 us       104877 items_per_second=15.0051M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100                    6.67 us         6.67 us       104877 items_per_second=15.0002M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100                    6.67 us         6.66 us       104877 items_per_second=15.0135M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100                    6.66 us         6.66 us       104877 items_per_second=15.0244M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100                    6.66 us         6.65 us       104877 items_per_second=15.0274M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100                    6.65 us         6.65 us       104877 items_per_second=15.0484M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100                    6.66 us         6.65 us       104877 items_per_second=15.0335M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100                    6.65 us         6.65 us       104877 items_per_second=15.0438M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100                    6.65 us         6.64 us       104877 items_per_second=15.0525M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100_mean               6.66 us         6.65 us            9 items_per_second=15.0276M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100_median             6.66 us         6.65 us            9 items_per_second=15.0274M/s size=12.7861k
full_node4_to_minimal_random_delete<unodb::mutex_db>/100_stddev            0.008 us        0.008 us            9 items_per_second=18.7656k/s size=0
full_node4_to_minimal_random_delete<unodb::mutex_db>/512                    33.2 us         33.2 us        21119 items_per_second=15.4413M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512                    33.2 us         33.2 us        21119 items_per_second=15.4149M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512                    33.2 us         33.2 us        21119 items_per_second=15.442M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512                    33.2 us         33.2 us        21119 items_per_second=15.4345M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512                    33.2 us         33.2 us        21119 items_per_second=15.4357M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512                    33.2 us         33.2 us        21119 items_per_second=15.442M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512                    33.1 us         33.1 us        21119 items_per_second=15.4472M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512                    33.2 us         33.2 us        21119 items_per_second=15.4293M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512                    33.1 us         33.1 us        21119 items_per_second=15.4456M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512_mean               33.2 us         33.2 us            9 items_per_second=15.4369M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512_median             33.2 us         33.2 us            9 items_per_second=15.4413M/s size=64.626k
full_node4_to_minimal_random_delete<unodb::mutex_db>/512_stddev            0.022 us        0.022 us            9 items_per_second=10.0224k/s size=0
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096                    310 us          310 us         2267 items_per_second=13.2307M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096                    309 us          309 us         2267 items_per_second=13.2628M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096                    309 us          309 us         2267 items_per_second=13.2348M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096                    309 us          309 us         2267 items_per_second=13.2602M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096                    309 us          309 us         2267 items_per_second=13.2605M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096                    309 us          309 us         2267 items_per_second=13.2762M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096                    309 us          309 us         2267 items_per_second=13.2588M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096                    309 us          309 us         2267 items_per_second=13.266M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096                    309 us          309 us         2267 items_per_second=13.2751M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096_mean               309 us          309 us            9 items_per_second=13.2583M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096_median             309 us          309 us            9 items_per_second=13.2605M/s size=516.142k
full_node4_to_minimal_random_delete<unodb::mutex_db>/4096_stddev           0.368 us        0.369 us            9 items_per_second=15.8201k/s size=0
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768                  3184 us         3184 us          220 items_per_second=10.2901M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768                  3175 us         3175 us          220 items_per_second=10.3194M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768                  3175 us         3175 us          220 items_per_second=10.3204M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768                  3191 us         3191 us          220 items_per_second=10.2677M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768                  3184 us         3184 us          220 items_per_second=10.2905M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768                  3176 us         3176 us          220 items_per_second=10.3181M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768                  3177 us         3177 us          220 items_per_second=10.3141M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768                  3186 us         3186 us          220 items_per_second=10.2863M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768                  3181 us         3181 us          220 items_per_second=10.3022M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768_mean             3181 us         3181 us            9 items_per_second=10.301M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768_median           3181 us         3181 us            9 items_per_second=10.3022M/s size=4.03137M
full_node4_to_minimal_random_delete<unodb::mutex_db>/32768_stddev           5.71 us         5.71 us            9 items_per_second=18.4835k/s size=0
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532                  9305 us         9305 us           75 items_per_second=7.04263M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532                  9297 us         9298 us           75 items_per_second=7.04834M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532                  9301 us         9302 us           75 items_per_second=7.04506M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532                  9300 us         9300 us           75 items_per_second=7.04639M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532                  9301 us         9301 us           75 items_per_second=7.0456M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532                  9326 us         9327 us           75 items_per_second=7.02643M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532                  9317 us         9317 us           75 items_per_second=7.03355M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532                  9304 us         9305 us           75 items_per_second=7.04293M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532                  9318 us         9318 us           75 items_per_second=7.03259M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532_mean             9308 us         9308 us            9 items_per_second=7.04039M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532_median           9304 us         9305 us            9 items_per_second=7.04293M/s size=8.06212M
full_node4_to_minimal_random_delete<unodb::mutex_db>/65532_stddev           10.1 us         10.1 us            9 items_per_second=7.6011k/s size=0
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25                     4.24 us         4.24 us       165111 items_per_second=5.90139M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25                     4.25 us         4.24 us       165111 items_per_second=5.89356M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25                     4.24 us         4.23 us       165111 items_per_second=5.90321M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25                     4.25 us         4.24 us       165111 items_per_second=5.89427M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25                     4.24 us         4.23 us       165111 items_per_second=5.90393M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25                     4.25 us         4.24 us       165111 items_per_second=5.89158M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25                     4.24 us         4.23 us       165111 items_per_second=5.90917M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25                     4.25 us         4.24 us       165111 items_per_second=5.89611M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25                     4.24 us         4.23 us       165111 items_per_second=5.90537M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25_mean                4.25 us         4.24 us            9 items_per_second=5.89984M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25_median              4.24 us         4.24 us            9 items_per_second=5.90139M/s size=18.2793k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/25_stddev             0.005 us        0.004 us            9 items_per_second=6.13217k/s size=0
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64                     9.07 us         9.02 us        77561 items_per_second=7.09258M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64                     9.06 us         9.02 us        77561 items_per_second=7.09694M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64                     9.06 us         9.02 us        77561 items_per_second=7.09917M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64                     9.06 us         9.01 us        77561 items_per_second=7.10101M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64                     9.06 us         9.02 us        77561 items_per_second=7.09914M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64                     9.07 us         9.03 us        77561 items_per_second=7.08357M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64                     9.06 us         9.02 us        77561 items_per_second=7.09338M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64                     9.07 us         9.03 us        77561 items_per_second=7.08617M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64                     9.08 us         9.05 us        77561 items_per_second=7.07439M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64_mean                9.06 us         9.02 us            9 items_per_second=7.09182M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64_median              9.06 us         9.02 us            9 items_per_second=7.09338M/s size=46.4541k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/64_stddev             0.009 us        0.011 us            9 items_per_second=8.83921k/s size=0
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512                    70.7 us         70.5 us         9934 items_per_second=7.25855M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512                    70.6 us         70.5 us         9934 items_per_second=7.26165M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512                    70.6 us         70.5 us         9934 items_per_second=7.26282M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512                    70.6 us         70.5 us         9934 items_per_second=7.26078M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512                    70.6 us         70.5 us         9934 items_per_second=7.25968M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512                    70.6 us         70.4 us         9934 items_per_second=7.26822M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512                    70.6 us         70.5 us         9934 items_per_second=7.26096M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512                    70.5 us         70.4 us         9934 items_per_second=7.27134M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512                    70.6 us         70.5 us         9934 items_per_second=7.26745M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512_mean               70.6 us         70.5 us            9 items_per_second=7.26349M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512_median             70.6 us         70.5 us            9 items_per_second=7.26165M/s size=370.626k
shrink_node16_to_node4_sequentially<unodb::mutex_db>/512_stddev            0.043 us        0.043 us            9 items_per_second=4.41806k/s size=0
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096                    647 us          646 us         1085 items_per_second=6.33811M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096                    646 us          646 us         1085 items_per_second=6.34347M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096                    646 us          645 us         1085 items_per_second=6.3459M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096                    645 us          644 us         1085 items_per_second=6.35666M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096                    644 us          644 us         1085 items_per_second=6.36255M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096                    644 us          644 us         1085 items_per_second=6.3613M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096                    645 us          645 us         1085 items_per_second=6.35472M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096                    644 us          644 us         1085 items_per_second=6.36053M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096                    644 us          643 us         1085 items_per_second=6.3665M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096_mean               645 us          645 us            9 items_per_second=6.35442M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096_median             645 us          644 us            9 items_per_second=6.35666M/s size=2.89467M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/4096_stddev           0.990 us        0.990 us            9 items_per_second=9.74846k/s size=0
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383                  2743 us         2741 us          256 items_per_second=5.97669M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383                  2741 us         2739 us          256 items_per_second=5.98166M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383                  2737 us         2735 us          256 items_per_second=5.9905M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383                  2740 us         2738 us          256 items_per_second=5.9846M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383                  2741 us         2738 us          256 items_per_second=5.9834M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383                  2741 us         2738 us          256 items_per_second=5.98382M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383                  2741 us         2739 us          256 items_per_second=5.98218M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383                  2733 us         2731 us          256 items_per_second=5.9992M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383                  2734 us         2731 us          256 items_per_second=5.9979M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383_mean             2739 us         2737 us            9 items_per_second=5.98666M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383_median           2741 us         2738 us            9 items_per_second=5.98382M/s size=11.5775M
shrink_node16_to_node4_sequentially<unodb::mutex_db>/16383_stddev           3.47 us         3.48 us            9 items_per_second=7.62875k/s size=0
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                         4.04 us         4.02 us       174375 items_per_second=6.22399M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                         4.03 us         4.01 us       174375 items_per_second=6.23262M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                         4.04 us         4.01 us       174375 items_per_second=6.23033M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                         4.00 us         3.98 us       174375 items_per_second=6.27651M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                         4.00 us         3.98 us       174375 items_per_second=6.2757M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                         4.02 us         3.99 us       174375 items_per_second=6.25908M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                         4.02 us         4.00 us       174375 items_per_second=6.25563M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                         4.01 us         3.99 us       174375 items_per_second=6.26368M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25                         4.01 us         3.99 us       174375 items_per_second=6.26995M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25_mean                    4.02 us         4.00 us            9 items_per_second=6.25417M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25_median                  4.02 us         3.99 us            9 items_per_second=6.25908M/s size=18.1221k
shrink_node16_to_node4_randomly<unodb::mutex_db>/25_stddev                 0.015 us        0.013 us            9 items_per_second=20.2233k/s size=0
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                         8.70 us         8.65 us        80962 items_per_second=7.39594M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                         8.69 us         8.65 us        80962 items_per_second=7.39961M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                         8.70 us         8.66 us        80962 items_per_second=7.38945M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                         8.69 us         8.65 us        80962 items_per_second=7.39881M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                         8.69 us         8.65 us        80962 items_per_second=7.39845M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                         8.68 us         8.64 us        80962 items_per_second=7.40597M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                         8.68 us         8.64 us        80962 items_per_second=7.40362M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                         8.67 us         8.63 us        80962 items_per_second=7.4161M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64                         8.67 us         8.63 us        80962 items_per_second=7.41956M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64_mean                    8.69 us         8.65 us            9 items_per_second=7.40306M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64_median                  8.69 us         8.65 us            9 items_per_second=7.39961M/s size=46.2969k
shrink_node16_to_node4_randomly<unodb::mutex_db>/64_stddev                 0.012 us        0.011 us            9 items_per_second=9.60564k/s size=0
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                        73.4 us         73.2 us         9565 items_per_second=6.9934M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                        73.4 us         73.2 us         9565 items_per_second=6.99297M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                        73.5 us         73.3 us         9565 items_per_second=6.98661M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                        73.4 us         73.3 us         9565 items_per_second=6.98936M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                        73.4 us         73.3 us         9565 items_per_second=6.98778M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                        73.5 us         73.3 us         9565 items_per_second=6.98198M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                        73.5 us         73.3 us         9565 items_per_second=6.98152M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                        73.6 us         73.5 us         9565 items_per_second=6.96904M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512                        73.5 us         73.3 us         9565 items_per_second=6.9815M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512_mean                   73.5 us         73.3 us            9 items_per_second=6.98491M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512_median                 73.5 us         73.3 us            9 items_per_second=6.98661M/s size=370.516k
shrink_node16_to_node4_randomly<unodb::mutex_db>/512_stddev                0.079 us        0.079 us            9 items_per_second=7.51184k/s size=0
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                        664 us          664 us         1054 items_per_second=6.1701M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                        664 us          664 us         1054 items_per_second=6.17037M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                        665 us          664 us         1054 items_per_second=6.16496M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                        664 us          664 us         1054 items_per_second=6.1732M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                        664 us          664 us         1054 items_per_second=6.17185M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                        664 us          664 us         1054 items_per_second=6.17145M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                        665 us          664 us         1054 items_per_second=6.16643M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                        665 us          665 us         1054 items_per_second=6.16222M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096                        664 us          663 us         1054 items_per_second=6.1741M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096_mean                   664 us          664 us            9 items_per_second=6.16941M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096_median                 664 us          664 us            9 items_per_second=6.17037M/s size=2.89452M
shrink_node16_to_node4_randomly<unodb::mutex_db>/4096_stddev               0.433 us        0.431 us            9 items_per_second=4.00388k/s size=0
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383                      3222 us         3220 us          217 items_per_second=5.08815M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383                      3228 us         3226 us          217 items_per_second=5.07854M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383                      3223 us         3221 us          217 items_per_second=5.08685M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383                      3223 us         3221 us          217 items_per_second=5.08654M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383                      3222 us         3219 us          217 items_per_second=5.08883M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383                      3219 us         3216 us          217 items_per_second=5.09392M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383                      3217 us         3214 us          217 items_per_second=5.09719M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383                      3224 us         3221 us          217 items_per_second=5.08564M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383                      3232 us         3229 us          217 items_per_second=5.07346M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383_mean                 3223 us         3221 us            9 items_per_second=5.08657M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383_median               3223 us         3221 us            9 items_per_second=5.08685M/s size=11.5774M
shrink_node16_to_node4_randomly<unodb::mutex_db>/16383_stddev               4.51 us         4.55 us            9 items_per_second=7.17408k/s size=0
Comparing unodb::db to unodb::mutex_db (from ./micro_benchmark_node4)
Benchmark                                                                                               Time             CPU      Time Old      Time New       CPU Old       CPU New
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                                    +0.1943         +0.1944             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2004         +0.2000             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2254         +0.2253             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2263         +0.2275             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2172         +0.2177             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                                    +0.1968         +0.1975             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2097         +0.2097             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2155         +0.2161             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2070         +0.2077             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100_pvalue                              0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100_mean                               +0.2102         +0.2106             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100_median                             +0.2130         +0.2135             7             9             7             9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/100_stddev                             -0.4370         -0.4498             0             0             0             0
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1811         +0.1812            37            43            37            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1832         +0.1832            37            43            37            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1813         +0.1813            36            43            36            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1857         +0.1856            36            43            36            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1764         +0.1765            37            43            37            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1873         +0.1872            37            43            37            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1830         +0.1832            36            43            36            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1837         +0.1839            36            43            36            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1838         +0.1838            36            43            36            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512_pvalue                              0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512_mean                               +0.1828         +0.1829            37            43            37            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512_median                             +0.1836         +0.1837            36            43            36            43
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/512_stddev                             +0.0066         +0.0099             0             0             0             0
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1758         +0.1758           313           368           313           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1776         +0.1776           313           368           313           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1773         +0.1773           312           368           312           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1775         +0.1775           312           368           312           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1768         +0.1768           313           368           313           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1764         +0.1764           313           368           313           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1775         +0.1774           312           368           312           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1784         +0.1784           312           368           312           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1740         +0.1740           313           367           313           367
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                             0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096_mean                              +0.1768         +0.1768           313           368           313           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096_median                            +0.1771         +0.1771           313           368           313           368
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/4096_stddev                            -0.2531         -0.2552             0             0             0             0
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1396         +0.1396          3452          3934          3452          3934
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1395         +0.1396          3451          3932          3450          3932
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1412         +0.1412          3449          3935          3448          3935
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1420         +0.1420          3452          3942          3452          3942
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1405         +0.1405          3454          3939          3454          3939
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1402         +0.1403          3454          3938          3454          3938
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1433         +0.1434          3452          3946          3452          3946
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1387         +0.1388          3459          3939          3459          3939
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1399         +0.1400          3454          3937          3454          3937
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768_mean                             +0.1406         +0.1406          3453          3938          3453          3938
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768_median                           +0.1409         +0.1409          3452          3938          3452          3938
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/32768_stddev                           +0.4576         +0.4594             3             4             3             4
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                                  +0.1293         +0.1293          7816          8826          7815          8826
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                                  +0.1274         +0.1273          7845          8844          7845          8843
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                                  +0.1278         +0.1279          7819          8819          7819          8818
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                                  +0.1261         +0.1261          7833          8820          7833          8820
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                                  +0.1321         +0.1321          7820          8853          7820          8853
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                                  +0.1296         +0.1295          7824          8837          7823          8837
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                                  +0.1277         +0.1276          7825          8824          7825          8824
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                                  +0.1280         +0.1279          7832          8834          7832          8833
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535                                  +0.1282         +0.1281          7828          8831          7828          8831
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535_mean                             +0.1285         +0.1284          7827          8832          7827          8832
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535_median                           +0.1286         +0.1285          7825          8831          7825          8831
full_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/65535_stddev                           +0.2819         +0.2731             9            11             9            11
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                        +0.1265         +0.1260            10            11            10            11
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                        +0.1286         +0.1282            10            11            10            11
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                        +0.1250         +0.1247            10            11            10            11
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                        +0.1473         +0.1474            10            12            10            12
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                        +0.1467         +0.1470            10            12            10            12
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                        +0.1399         +0.1398            10            12            10            12
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                        +0.1383         +0.1383            10            12            10            12
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                        +0.1374         +0.1375            10            12            10            12
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100                                        +0.1356         +0.1355            10            12            10            12
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100_pvalue                                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100_mean                                   +0.1363         +0.1362            10            11            10            11
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100_median                                 +0.1397         +0.1398            10            12            10            12
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/100_stddev                                 +0.4664         +0.4763             0             0             0             0
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1379         +0.1379            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1421         +0.1421            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1385         +0.1384            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1416         +0.1415            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1436         +0.1434            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1386         +0.1386            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1399         +0.1399            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1355         +0.1355            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1375         +0.1374            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512_mean                                   +0.1395         +0.1394            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512_median                                 +0.1388         +0.1388            48            55            48            55
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/512_stddev                                 -0.4031         -0.4020             0             0             0             0
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1286         +0.1287           406           458           406           458
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1287         +0.1288           407           459           407           459
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1276         +0.1276           406           458           406           458
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1270         +0.1270           406           458           406           458
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1275         +0.1275           406           458           406           458
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1271         +0.1272           406           458           406           458
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1300         +0.1300           406           459           406           459
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1279         +0.1280           406           458           406           458
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1275         +0.1275           406           458           406           458
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096_mean                                  +0.1280         +0.1280           406           458           406           458
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096_median                                +0.1276         +0.1276           406           458           406           458
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/4096_stddev                                +0.6741         +0.6836             0             0             0             0
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.0980         +0.0980          4188          4598          4188          4598
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.1113         +0.1113          4179          4644          4179          4644
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.1020         +0.1021          4198          4627          4198          4627
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.0994         +0.0994          4196          4612          4195          4612
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.1088         +0.1088          4174          4628          4174          4628
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.1046         +0.1046          4178          4616          4178          4616
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.1174         +0.1174          4130          4614          4129          4614
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.1034         +0.1034          4191          4624          4190          4624
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768                                      +0.1100         +0.1101          4188          4648          4187          4648
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                                0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768_mean                                 +0.1061         +0.1061          4180          4624          4180          4623
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768_median                               +0.1042         +0.1042          4188          4624          4187          4624
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/32768_stddev                               -0.2360         -0.2372            21            16            21            16
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.1029         +0.1029          9165         10108          9164         10108
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.1084         +0.1084          9150         10143          9150         10142
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.1175         +0.1175          9103         10172          9103         10172
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.1146         +0.1146          9052         10090          9052         10090
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.1110         +0.1110          9123         10136          9123         10136
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.1083         +0.1083          9105         10091          9105         10091
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.1057         +0.1057          9115         10078          9114         10078
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.1099         +0.1099          9139         10143          9139         10143
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535                                      +0.1204         +0.1204          9073         10166          9073         10165
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535_pvalue                                0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535_mean                                 +0.1110         +0.1110          9114         10125          9114         10125
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535_median                               +0.1121         +0.1121          9115         10136          9114         10136
full_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/65535_stddev                               -0.0385         -0.0379            36            34            36            35
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                                  +0.1105         +0.1102             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                                  +0.1077         +0.1075             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                                  +0.0749         +0.0750             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                                  +0.1062         +0.1071             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                                  +0.1008         +0.1022             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                                  +0.1204         +0.1198             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                                  +0.0907         +0.0897             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                                  +0.1032         +0.1015             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16                                  +0.1115         +0.1112             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16_mean                             +0.1028         +0.1026             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16_median                           +0.1073         +0.1075             2             2             2             2
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/16_stddev                           -0.1195         -0.1056             0             0             0             0
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                                  +0.1467         +0.1469             6             7             6             7
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                                  +0.1468         +0.1472             6             7             6             7
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                                  +0.1481         +0.1483             6             7             6             7
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                                  +0.1397         +0.1399             7             8             7             8
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                                  +0.1193         +0.1196             7             7             7             7
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                                  +0.1461         +0.1459             7             7             7             8
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                                  +0.1296         +0.1301             7             7             7             7
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                                  +0.1365         +0.1371             6             7             6             7
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64                                  +0.1357         +0.1352             6             7             6             7
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64_mean                             +0.1386         +0.1388             6             7             6             7
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64_median                           +0.1365         +0.1371             6             7             6             7
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/64_stddev                           -0.1197         -0.1199             0             0             0             0
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                                 +0.1313         +0.1312            24            28            24            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                                 +0.1296         +0.1296            24            28            24            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                                 +0.1299         +0.1300            24            28            24            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                                 +0.1242         +0.1243            25            28            25            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                                 +0.1223         +0.1222            25            28            25            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                                 +0.1202         +0.1202            25            28            25            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                                 +0.1229         +0.1229            25            28            25            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                                 +0.1281         +0.1281            25            28            25            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255                                 +0.1243         +0.1242            25            28            25            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255_mean                            +0.1258         +0.1258            25            28            25            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255_median                          +0.1281         +0.1281            25            28            25            28
minimal_node4_sequential_insert<[unodb::db vs. unodb::mutex_db]>/255_stddev                          -0.1744         -0.1744             0             0             0             0
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                                      +0.0711         +0.0706             2             3             2             3
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                                      +0.0715         +0.0709             2             3             2             3
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                                      +0.0732         +0.0726             2             3             2             3
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                                      +0.0623         +0.0617             2             3             2             3
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                                      +0.0631         +0.0626             2             3             2             3
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                                      +0.0700         +0.0694             2             3             2             3
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                                      +0.0790         +0.0784             2             2             2             2
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                                      +0.0761         +0.0756             2             2             2             2
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16                                      +0.0704         +0.0699             2             2             2             2
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16_pvalue                                0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16_mean                                 +0.0707         +0.0701             2             2             2             2
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16_median                               +0.0680         +0.0674             2             3             2             3
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/16_stddev                               -0.1379         -0.1387             0             0             0             0
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                                      +0.1003         +0.1001             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                                      +0.0976         +0.0973             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                                      +0.0990         +0.0986             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                                      +0.0971         +0.0966             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                                      +0.0933         +0.0927             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                                      +0.0943         +0.0938             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                                      +0.0954         +0.0949             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                                      +0.0955         +0.0950             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64                                      +0.0980         +0.0975             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64_pvalue                                0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64_mean                                 +0.0967         +0.0963             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64_median                               +0.0952         +0.0947             8             9             8             9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/64_stddev                               -0.0956         -0.1072             0             0             0             0
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                                     +0.0966         +0.0965            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                                     +0.0959         +0.0958            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                                     +0.0954         +0.0953            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                                     +0.0992         +0.0991            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                                     +0.0972         +0.0971            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                                     +0.0938         +0.0937            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                                     +0.0946         +0.0945            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                                     +0.0955         +0.0954            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255                                     +0.0954         +0.0953            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255_pvalue                               0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255_mean                                +0.0960         +0.0959            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255_median                              +0.0959         +0.0958            31            34            31            34
minimal_node4_random_insert<[unodb::db vs. unodb::mutex_db]>/255_stddev                              -0.3117         -0.3125             0             0             0             0
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                                 +0.3511         +0.3511             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                                 +0.3519         +0.3519             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                                 +0.3518         +0.3518             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                                 +0.3518         +0.3518             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                                 +0.3518         +0.3518             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                                 +0.3515         +0.3514             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                                 +0.3526         +0.3526             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                                 +0.3506         +0.3506             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100                                                 +0.3507         +0.3507             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100_pvalue                                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100_mean                                            +0.3515         +0.3515             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100_median                                          +0.3517         +0.3517             3             4             3             4
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/100_stddev                                          +0.0098         +0.0141             0             0             0             0
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                                 +0.2803         +0.2803            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                                 +0.2786         +0.2786            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                                 +0.2786         +0.2786            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                                 +0.2787         +0.2787            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                                 +0.2783         +0.2783            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                                 +0.2791         +0.2791            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                                 +0.2785         +0.2785            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                                 +0.2808         +0.2808            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                                 +0.2783         +0.2783            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512_mean                                            +0.2790         +0.2790            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512_median                                          +0.2789         +0.2790            19            24            19            24
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/512_stddev                                          +0.7014         +0.7057             0             0             0             0
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                                +0.1971         +0.1971           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                                +0.1961         +0.1961           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                                +0.1969         +0.1969           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                                +0.1964         +0.1964           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                                +0.1957         +0.1957           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                                +0.1969         +0.1969           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                                +0.1958         +0.1958           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                                +0.1948         +0.1948           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                                +0.1978         +0.1978           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_mean                                           +0.1964         +0.1964           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_median                                         +0.1964         +0.1964           213           255           213           255
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_stddev                                         +0.5785         +0.5712             0             0             0             0
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                               +0.1711         +0.1711          1967          2304          1967          2304
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                               +0.1679         +0.1679          1971          2302          1971          2302
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                               +0.1706         +0.1706          1968          2303          1968          2303
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                               +0.1706         +0.1706          1967          2303          1967          2303
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                               +0.1704         +0.1704          1967          2303          1967          2303
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                               +0.1711         +0.1711          1968          2305          1968          2305
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                               +0.1719         +0.1719          1968          2306          1968          2306
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                               +0.1725         +0.1725          1968          2308          1968          2308
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                               +0.1692         +0.1692          1970          2303          1970          2303
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_mean                                          +0.1706         +0.1706          1968          2304          1968          2304
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_median                                        +0.1706         +0.1706          1968          2303          1968          2303
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_stddev                                        +0.3188         +0.3151             1             2             1             2
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                               +0.1633         +0.1632          4139          4815          4139          4815
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                               +0.1646         +0.1646          4138          4819          4138          4819
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                               +0.1653         +0.1653          4139          4823          4139          4823
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                               +0.1660         +0.1661          4141          4828          4141          4828
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                               +0.1659         +0.1659          4140          4827          4141          4827
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                               +0.1640         +0.1640          4141          4821          4141          4821
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                               +0.1654         +0.1654          4148          4834          4148          4834
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                               +0.1651         +0.1651          4143          4826          4143          4827
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535                                               +0.1660         +0.1659          4143          4831          4143          4831
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535_pvalue                                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535_mean                                          +0.1651         +0.1651          4141          4825          4141          4825
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535_median                                        +0.1656         +0.1656          4141          4826          4141          4827
node4_full_scan<[unodb::db vs. unodb::mutex_db]>/65535_stddev                                        +1.0438         +1.0630             3             6             3             6
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                               +0.0100         +0.0100            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                               +0.0105         +0.0104            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                               +0.0109         +0.0108            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                               +0.0098         +0.0099            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                               +0.0106         +0.0107            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                               +0.0114         +0.0115            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                               +0.0114         +0.0116            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                               +0.0143         +0.0143            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100                                               +0.0111         +0.0112            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100_pvalue                                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100_mean                                          +0.0111         +0.0111            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100_median                                        +0.0112         +0.0112            52            52            52            52
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/100_stddev                                        +2.5944         +2.2324             0             0             0             0
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                               +0.0075         +0.0080           270           272           270           272
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                               +0.0083         +0.0092           270           272           270           272
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                               +0.0101         +0.0109           270           272           270           273
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                               +0.0088         +0.0093           270           272           270           273
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                               +0.0098         +0.0102           270           272           270           273
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                               +0.0117         +0.0120           269           273           270           273
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                               +0.0113         +0.0112           269           272           270           273
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                               +0.0096         +0.0095           270           272           270           273
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                               +0.0104         +0.0103           269           272           270           273
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512_mean                                          +0.0097         +0.0101           270           272           270           273
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512_median                                        +0.0099         +0.0106           270           272           270           273
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/512_stddev                                        +0.1297         -0.0342             0             0             0             0
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                              +0.0108         +0.0106          2279          2304          2282          2306
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                              +0.0134         +0.0131          2281          2312          2284          2313
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                              +0.0132         +0.0129          2283          2313          2286          2315
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                              +0.0153         +0.0151          2280          2315          2283          2317
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                              +0.0141         +0.0138          2280          2312          2282          2314
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                              +0.0125         +0.0122          2281          2310          2283          2311
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                              +0.0139         +0.0138          2280          2312          2282          2314
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                              +0.0124         +0.0122          2282          2310          2284          2312
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                              +0.0150         +0.0148          2279          2313          2281          2315
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_mean                                         +0.0134         +0.0132          2281          2311          2283          2313
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_median                                       +0.0139         +0.0137          2280          2312          2283          2314
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_stddev                                       +1.4704         +1.2701             1             3             1             3
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                             +0.0107         +0.0098         19282         19487         19318         19507
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                             +0.0102         +0.0094         19251         19448         19285         19465
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                             +0.0123         +0.0116         19245         19482         19280         19503
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                             +0.0107         +0.0099         19258         19463         19292         19484
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                             +0.0066         +0.0054         19323         19451         19363         19468
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                             +0.0108         +0.0099         19248         19456         19281         19473
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                             +0.0127         +0.0120         19243         19488         19276         19507
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                             +0.0110         +0.0103         19240         19452         19273         19472
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                                             +0.0191         +0.0183         19175         19541         19216         19567
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_mean                                        +0.0116         +0.0107         19251         19474         19287         19494
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_median                                      +0.0112         +0.0105         19248         19463         19281         19484
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_stddev                                      -0.2416         -0.1757            39            30            39            32
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                             +0.0238         +0.0219         39772         40720         39974         40849
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                             +0.0295         +0.0275         39747         40920         39947         41046
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                             +0.0250         +0.0226         39874         40870         40089         40995
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                             +0.0268         +0.0249         39773         40839         39972         40967
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                             +0.0261         +0.0242         39774         40810         39970         40937
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                             +0.0281         +0.0261         39759         40875         39961         41004
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                             +0.0234         +0.0210         40002         40940         40227         41073
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                             +0.0259         +0.0236         39747         40777         39957         40900
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535                                             +0.0252         +0.0225         39752         40752         39974         40872
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535_pvalue                                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535_mean                                        +0.0260         +0.0238         39800         40834         40008         40960
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535_median                                      +0.0268         +0.0249         39772         40839         39972         40967
node4_random_gets<[unodb::db vs. unodb::mutex_db]>/65535_stddev                                      -0.1197         -0.1628            85            75            92            77
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2118         +0.2143             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2119         +0.2144             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2116         +0.2141             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2199         +0.2227             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2197         +0.2226             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2147         +0.2177             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2149         +0.2183             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2115         +0.2153             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                                    +0.2254         +0.2286             6             8             6             8
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100_pvalue                              0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100_mean                               +0.2157         +0.2187             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100_median                             +0.2147         +0.2179             6             7             6             7
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100_stddev                             +0.6605         +0.4399             0             0             0             0
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1920         +0.1925            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1901         +0.1905            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1908         +0.1912            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1925         +0.1931            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1940         +0.1945            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1924         +0.1929            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1941         +0.1945            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1909         +0.1914            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                                    +0.1825         +0.1829            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_pvalue                              0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_mean                               +0.1910         +0.1915            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_median                             +0.1919         +0.1923            34            41            34            41
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_stddev                             -0.1824         -0.1883             0             0             0             0
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1592         +0.1593           332           385           332           385
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1622         +0.1623           331           385           331           385
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1624         +0.1625           331           385           331           385
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1639         +0.1640           331           385           331           385
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1617         +0.1618           331           385           331           385
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1628         +0.1629           331           385           331           385
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1614         +0.1614           331           384           331           384
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1611         +0.1612           331           384           331           384
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                                   +0.1640         +0.1641           331           385           331           385
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                             0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_mean                              +0.1621         +0.1622           331           385           331           385
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_median                            +0.1627         +0.1628           331           385           331           385
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_stddev                            +0.1890         +0.2079             0             0             0             0
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1492         +0.1492          2905          3339          2905          3339
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1493         +0.1492          2901          3335          2902          3335
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1474         +0.1473          2904          3333          2905          3333
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1562         +0.1562          2903          3356          2903          3357
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1571         +0.1571          2901          3357          2902          3357
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1597         +0.1597          2896          3359          2897          3359
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1566         +0.1566          2902          3356          2902          3356
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1550         +0.1550          2907          3357          2907          3357
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                                  +0.1589         +0.1589          2898          3359          2898          3359
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_mean                             +0.1544         +0.1544          2902          3350          2902          3350
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_median                           +0.1566         +0.1566          2902          3356          2902          3357
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_stddev                           +2.4283         +2.4481             3            11             3            11
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                                  +0.1428         +0.1428          6024          6885          6025          6885
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                                  +0.1423         +0.1423          6027          6885          6027          6885
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                                  +0.1432         +0.1431          6022          6884          6022          6884
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                                  +0.1486         +0.1487          6035          6932          6035          6933
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                                  +0.1491         +0.1492          6031          6930          6031          6930
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                                  +0.1507         +0.1507          6018          6925          6018          6925
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                                  +0.1496         +0.1497          6017          6918          6017          6918
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                                  +0.1505         +0.1506          6021          6927          6021          6927
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534                                  +0.1497         +0.1497          6022          6923          6022          6923
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534_mean                             +0.1474         +0.1474          6024          6912          6024          6912
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534_median                           +0.1497         +0.1497          6022          6923          6022          6923
full_node4_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65534_stddev                           +2.5737         +2.5749             6            21             6            21
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                       +0.1518         +0.1521             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                       +0.1518         +0.1521             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                       +0.1498         +0.1498             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                       +0.1509         +0.1514             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                       +0.1514         +0.1518             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                       +0.1529         +0.1530             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                       +0.1517         +0.1517             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                       +0.1525         +0.1524             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100                                       +0.1516         +0.1515             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100_pvalue                                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100_mean                                  +0.1516         +0.1518             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100_median                                +0.1511         +0.1512             8             9             8             9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/100_stddev                                -0.1393         +0.0633             0             0             0             0
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                       +0.1494         +0.1494            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                       +0.1498         +0.1499            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                       +0.1497         +0.1498            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                       +0.1509         +0.1509            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                       +0.1507         +0.1508            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                       +0.1472         +0.1472            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                       +0.1484         +0.1484            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                       +0.1490         +0.1491            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512                                       +0.1508         +0.1508            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512_mean                                  +0.1495         +0.1496            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512_median                                +0.1494         +0.1494            44            51            44            51
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/512_stddev                                -0.0098         -0.0111             0             0             0             0
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                                      +0.1060         +0.1060           445           492           445           492
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                                      +0.1085         +0.1085           444           492           444           492
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                                      +0.1075         +0.1075           445           492           445           492
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                                      +0.1078         +0.1079           444           492           444           492
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                                      +0.1038         +0.1038           446           492           446           492
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                                      +0.1087         +0.1088           444           493           444           493
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                                      +0.1085         +0.1086           445           493           445           493
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                                      +0.1094         +0.1094           444           493           444           493
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096                                      +0.1090         +0.1090           445           493           445           493
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                                0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096_mean                                 +0.1077         +0.1077           445           493           445           493
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096_median                               +0.1077         +0.1077           445           492           445           492
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/4096_stddev                               +0.1582         +0.1619             0             1             0             1
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                                     +0.0943         +0.0943          4982          5451          4982          5451
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                                     +0.0964         +0.0964          4977          5457          4977          5457
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                                     +0.0899         +0.0899          4998          5447          4998          5447
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                                     +0.0922         +0.0922          4989          5449          4989          5449
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                                     +0.0919         +0.0919          5002          5462          5002          5462
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                                     +0.0872         +0.0872          4990          5425          4990          5425
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                                     +0.0875         +0.0875          4993          5429          4993          5430
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                                     +0.0905         +0.0905          4997          5450          4997          5450
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768                                     +0.0835         +0.0835          5021          5440          5021          5440
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                               0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768_mean                                +0.0904         +0.0904          4994          5446          4994          5446
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768_median                              +0.0914         +0.0914          4993          5449          4993          5449
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/32768_stddev                              -0.0365         -0.0374            13            12            13            12
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                                     +0.0648         +0.0648         14062         14973         14061         14973
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                                     +0.0718         +0.0717         14077         15087         14077         15087
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                                     +0.0685         +0.0685         14061         15025         14061         15024
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                                     +0.0676         +0.0676         14059         15010         14059         15010
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                                     +0.0660         +0.0660         14063         14991         14063         14991
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                                     +0.0734         +0.0734         14113         15148         14113         15148
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                                     +0.0697         +0.0697         14115         15099         14115         15098
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                                     +0.0689         +0.0688         14072         15041         14072         15040
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534                                     +0.0664         +0.0665         14070         15005         14070         15005
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534_pvalue                               0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534_mean                                +0.0686         +0.0686         14077         15042         14077         15042
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534_median                              +0.0678         +0.0678         14070         15025         14070         15024
full_node4_random_deletes<[unodb::db vs. unodb::mutex_db]>/65534_stddev                              +1.6420         +1.6561            22            58            22            58
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                         +0.1098         +0.1090             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                         +0.1085         +0.1075             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                         +0.1070         +0.1074             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                         +0.1134         +0.1135             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                         +0.1126         +0.1127             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                         +0.1147         +0.1139             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                         +0.1060         +0.1052             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                         +0.1164         +0.1161             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100                         +0.1189         +0.1187             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100_pvalue                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100_mean                    +0.1119         +0.1115             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100_median                  +0.1122         +0.1120             6             6             6             6
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/100_stddev                  +2.3413         +2.4297             0             0             0             0
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                         +0.1138         +0.1139            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                         +0.1131         +0.1132            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                         +0.1152         +0.1153            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                         +0.1105         +0.1107            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                         +0.1114         +0.1116            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                         +0.1123         +0.1126            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                         +0.1149         +0.1152            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                         +0.1131         +0.1133            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                         +0.1136         +0.1139            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_pvalue                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_mean                    +0.1131         +0.1133            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_median                  +0.1137         +0.1140            28            31            28            31
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_stddev                  -0.3784         -0.3689             0             0             0             0
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1075         +0.1075           254           281           254           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1077         +0.1077           253           281           253           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1041         +0.1042           254           281           254           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1038         +0.1039           254           281           254           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1038         +0.1038           254           281           254           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1044         +0.1045           254           281           254           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1032         +0.1033           254           281           254           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1035         +0.1036           255           281           255           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1034         +0.1035           255           281           255           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_mean                   +0.1046         +0.1047           254           281           254           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_median                 +0.1041         +0.1042           254           281           254           281
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_stddev                 -0.6450         -0.6410             0             0             0             0
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                       +0.0806         +0.0806          2258          2440          2258          2440
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                       +0.0811         +0.0811          2255          2438          2256          2438
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                       +0.0808         +0.0807          2253          2435          2253          2435
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                       +0.0812         +0.0812          2254          2437          2254          2437
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                       +0.0772         +0.0772          2260          2434          2260          2434
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                       +0.0792         +0.0792          2252          2431          2252          2431
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                       +0.0799         +0.0800          2253          2433          2253          2433
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                       +0.0784         +0.0784          2254          2430          2254          2431
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                       +0.0760         +0.0760          2258          2430          2258          2430
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_mean                  +0.0794         +0.0794          2255          2434          2255          2434
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_median                +0.0801         +0.0801          2254          2434          2254          2434
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_stddev                +0.3171         +0.3029             3             4             3             4
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                       +0.0913         +0.0912          5396          5889          5397          5889
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                       +0.0906         +0.0906          5404          5893          5404          5893
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                       +0.0918         +0.0919          5402          5898          5402          5899
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                       +0.0872         +0.0872          5475          5952          5475          5952
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                       +0.0845         +0.0843          5485          5948          5485          5947
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                       +0.0797         +0.0797          5414          5845          5414          5846
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                       +0.1026         +0.1026          5402          5956          5402          5956
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                       +0.0761         +0.0761          5414          5826          5414          5826
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532                       +0.0839         +0.0840          5478          5938          5478          5938
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532_pvalue                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532_mean                  +0.0875         +0.0875          5430          5905          5430          5905
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532_median                +0.0895         +0.0895          5414          5898          5414          5899
full_node4_to_minimal_sequential_delete<[unodb::db vs. unodb::mutex_db]>/65532_stddev                +0.2649         +0.2622            37            47            37            47
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.1151         +0.1151             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.1151         +0.1150             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.1141         +0.1141             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.1116         +0.1115             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.1105         +0.1106             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.1118         +0.1121             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.1128         +0.1130             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.1114         +0.1116             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100                             +0.1125         +0.1127             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100_mean                        +0.1128         +0.1129             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100_median                      +0.1132         +0.1131             6             7             6             7
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/100_stddev                      +0.3136         +0.2678             0             0             0             0
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.1029         +0.1030            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.1032         +0.1033            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.1031         +0.1032            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.1008         +0.1010            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.1007         +0.1009            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.1014         +0.1016            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.1009         +0.1011            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.1018         +0.1020            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512                             +0.1020         +0.1022            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512_mean                        +0.1019         +0.1021            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512_median                      +0.1014         +0.1015            30            33            30            33
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/512_stddev                      -0.1866         -0.2030             0             0             0             0
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0895         +0.0895           284           310           284           310
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0893         +0.0894           284           309           283           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0900         +0.0901           284           309           284           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0874         +0.0874           284           309           284           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0886         +0.0886           284           309           284           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0887         +0.0887           283           309           283           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0879         +0.0880           284           309           284           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0890         +0.0891           284           309           284           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0878         +0.0879           284           309           284           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_mean                       +0.0887         +0.0887           284           309           284           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_median                     +0.0886         +0.0886           284           309           284           309
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_stddev                     +0.3535         +0.3640             0             0             0             0
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.0741         +0.0741          2965          3184          2965          3184
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.0707         +0.0707          2966          3175          2966          3175
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.0700         +0.0700          2967          3175          2967          3175
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.0726         +0.0726          2975          3191          2975          3191
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.0690         +0.0690          2979          3184          2979          3184
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.0671         +0.0671          2976          3176          2976          3176
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.0673         +0.0673          2977          3177          2977          3177
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.0680         +0.0680          2983          3186          2983          3186
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                           +0.0667         +0.0667          2982          3181          2982          3181
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_mean                      +0.0695         +0.0695          2974          3181          2974          3181
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_median                    +0.0687         +0.0687          2976          3181          2976          3181
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_stddev                    -0.1641         -0.1649             7             6             7             6
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                           +0.0559         +0.0559          8812          9305          8812          9305
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                           +0.0567         +0.0567          8798          9297          8799          9298
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                           +0.0597         +0.0598          8777          9301          8777          9302
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                           +0.0621         +0.0621          8756          9300          8756          9300
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                           +0.0533         +0.0533          8830          9301          8830          9301
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                           +0.0649         +0.0649          8758          9326          8758          9327
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                           +0.0585         +0.0586          8801          9317          8802          9317
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                           +0.0614         +0.0614          8766          9304          8767          9305
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532                           +0.0638         +0.0638          8759          9318          8759          9318
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532_mean                      +0.0596         +0.0596          8784          9308          8784          9308
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532_median                    +0.0601         +0.0601          8777          9304          8777          9305
full_node4_to_minimal_random_delete<[unodb::db vs. unodb::mutex_db]>/65532_stddev                    -0.6283         -0.6278            27            10            27            10
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                              +0.1812         +0.1862             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                              +0.1820         +0.1868             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                              +0.1801         +0.1852             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                              +0.1846         +0.1895             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                              +0.1828         +0.1872             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                              +0.1829         +0.1881             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                              +0.1784         +0.1836             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                              +0.1819         +0.1868             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25                              +0.1763         +0.1814             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25_mean                         +0.1811         +0.1861             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25_median                       +0.1804         +0.1857             4             4             4             4
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/25_stddev                       -0.1645         -0.1317             0             0             0             0
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                              +0.0687         +0.0699             8             9             8             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                              +0.0675         +0.0687             8             9             8             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                              +0.0684         +0.0696             8             9             8             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                              +0.0630         +0.0641             9             9             8             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                              +0.0645         +0.0658             9             9             8             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                              +0.0594         +0.0610             9             9             9             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                              +0.0585         +0.0604             9             9             9             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                              +0.0599         +0.0615             9             9             9             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64                              +0.0650         +0.0673             9             9             8             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64_mean                         +0.0639         +0.0653             9             9             8             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64_median                       +0.0635         +0.0653             9             9             8             9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/64_stddev                       -0.7361         -0.6694             0             0             0             0
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                             +0.1204         +0.1208            63            71            63            71
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                             +0.1215         +0.1218            63            71            63            71
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                             +0.1204         +0.1208            63            71            63            70
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                             +0.1200         +0.1204            63            71            63            71
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                             +0.1207         +0.1211            63            71            63            71
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                             +0.1188         +0.1196            63            71            63            70
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                             +0.1201         +0.1210            63            71            63            71
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                             +0.1189         +0.1198            63            71            63            70
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512                             +0.1190         +0.1198            63            71            63            70
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512_mean                        +0.1200         +0.1206            63            71            63            70
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512_median                      +0.1199         +0.1208            63            71            63            71
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/512_stddev                      +0.3269         +0.6067             0             0             0             0
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1227         +0.1227           576           647           576           646
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1224         +0.1225           576           646           575           646
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1211         +0.1212           576           646           576           645
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1195         +0.1196           576           645           576           644
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1190         +0.1191           576           644           575           644
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1188         +0.1189           576           644           575           644
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1201         +0.1202           576           645           575           645
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1191         +0.1192           576           644           575           644
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1175         +0.1176           576           644           576           643
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_mean                       +0.1200         +0.1201           576           645           575           645
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_median                     +0.1196         +0.1197           576           645           575           644
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_stddev                     +4.7860         +4.9600             0             1             0             1
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                           +0.1306         +0.1308          2427          2743          2424          2741
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                           +0.1298         +0.1301          2426          2741          2424          2739
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                           +0.1286         +0.1288          2425          2737          2423          2735
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                           +0.1298         +0.1299          2425          2740          2423          2738
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                           +0.1282         +0.1284          2429          2741          2427          2738
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                           +0.1262         +0.1263          2433          2741          2431          2738
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                           +0.1254         +0.1256          2436          2741          2433          2739
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                           +0.1224         +0.1226          2435          2733          2433          2731
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                           +0.1227         +0.1228          2435          2734          2433          2731
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_mean                      +0.1271         +0.1272          2430          2739          2428          2737
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_median                    +0.1282         +0.1283          2429          2741          2427          2738
shrink_node16_to_node4_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_stddev                    -0.2396         -0.2410             5             3             5             3
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                                  +0.0504         +0.0512             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                                  +0.0496         +0.0508             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                                  +0.0496         +0.0508             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                                  +0.0429         +0.0451             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                                  +0.0425         +0.0449             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                                  +0.0462         +0.0475             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                                  +0.0470         +0.0483             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                                  +0.0441         +0.0468             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25                                  +0.0462         +0.0477             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25_mean                             +0.0465         +0.0481             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25_median                           +0.0457         +0.0475             4             4             4             4
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/25_stddev                           +2.0455         +1.8495             0             0             0             0
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0599         +0.0601             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0599         +0.0597             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0617         +0.0618             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0599         +0.0603             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0613         +0.0617             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0631         +0.0639             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0634         +0.0640             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0622         +0.0626             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0610         +0.0617             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64_mean                             +0.0614         +0.0618             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64_median                           +0.0612         +0.0615             8             9             8             9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/64_stddev                           -0.3197         -0.3956             0             0             0             0
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0714         +0.0714            68            73            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0716         +0.0716            68            73            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0728         +0.0727            68            73            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0713         +0.0713            69            73            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0723         +0.0723            68            73            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0734         +0.0735            68            74            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0724         +0.0725            69            74            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0749         +0.0750            69            74            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0740         +0.0740            68            74            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512_mean                            +0.0727         +0.0727            69            73            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512_median                          +0.0725         +0.0724            68            73            68            73
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/512_stddev                          +1.4759         +1.5406             0             0             0             0
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0359         +0.0360           641           664           641           664
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0354         +0.0354           641           664           641           664
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0408         +0.0408           639           665           638           664
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0430         +0.0431           636           664           636           664
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0438         +0.0439           636           664           636           664
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0474         +0.0475           634           664           634           664
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0477         +0.0478           634           665           634           664
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0484         +0.0485           634           665           634           665
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0447         +0.0448           635           664           635           663
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096_mean                           +0.0430         +0.0431           637           664           636           664
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096_median                         +0.0440         +0.0441           636           664           636           664
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/4096_stddev                         -0.8509         -0.8516             3             0             3             0
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                               +0.0526         +0.0525          3061          3222          3059          3220
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                               +0.0538         +0.0538          3064          3228          3061          3226
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                               +0.0528         +0.0528          3062          3223          3059          3221
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                               +0.0510         +0.0510          3067          3223          3065          3221
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                               +0.0506         +0.0506          3067          3222          3064          3219
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                               +0.0494         +0.0495          3067          3219          3065          3216
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                               +0.0495         +0.0494          3065          3217          3063          3214
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                               +0.0518         +0.0518          3065          3224          3063          3221
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383                               +0.0507         +0.0507          3076          3232          3073          3229
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383_mean                          +0.0513         +0.0514          3066          3223          3064          3221
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383_median                        +0.0516         +0.0516          3065          3223          3063          3221
shrink_node16_to_node4_randomly<[unodb::db vs. unodb::mutex_db]>/16383_stddev                        +0.0586         +0.0779             4             5             4             5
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
<summary>perf stat ./micro_benchmark_node4 --benchmark_filter=unodb::mutex_db</summary>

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
</details>

<details>
<summary>micro_benchmark_node16 unodb::db unodb::mutex_db --benchmark_repetitions=9</summary>

````
$ python3 ../../3rd_party/benchmark/tools/compare.py filters ./micro_benchmark_node16 unodb::db unodb::mutex_db --benchmark_repetitions=9
RUNNING: ./micro_benchmark_node16 --benchmark_repetitions=9 --benchmark_filter=unodb::db --benchmark_out=/tmp/tmpt7str70j
2021-03-08T18:14:44+01:00
Running ./micro_benchmark_node16
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 0.16, 0.30, 0.60
-----------------------------------------------------------------------------------------------------------------------
Benchmark                                                             Time             CPU   Iterations UserCounters...
-----------------------------------------------------------------------------------------------------------------------
grow_node4_to_node16_sequentially<unodb::db>/20                    3.30 us         3.29 us       212532 items_per_second=6.07223M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20                    3.30 us         3.29 us       212532 items_per_second=6.07464M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20                    3.28 us         3.27 us       212532 items_per_second=6.123M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20                    3.28 us         3.27 us       212532 items_per_second=6.1118M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20                    3.27 us         3.26 us       212532 items_per_second=6.12877M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20                    3.32 us         3.31 us       212532 items_per_second=6.04094M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20                    3.32 us         3.31 us       212532 items_per_second=6.05136M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20                    3.29 us         3.28 us       212532 items_per_second=6.09817M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20                    3.28 us         3.28 us       212532 items_per_second=6.10352M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20_mean               3.29 us         3.28 us            9 items_per_second=6.08938M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20_median             3.29 us         3.28 us            9 items_per_second=6.09817M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::db>/20_stddev            0.017 us        0.017 us            9 items_per_second=31.1545k/s size=0
grow_node4_to_node16_sequentially<unodb::db>/64                    8.94 us         8.90 us        78681 items_per_second=7.19462M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64                    8.95 us         8.90 us        78681 items_per_second=7.19036M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64                    8.93 us         8.90 us        78681 items_per_second=7.19479M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64                    8.91 us         8.87 us        78681 items_per_second=7.2152M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64                    8.89 us         8.85 us        78681 items_per_second=7.22798M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64                    8.92 us         8.88 us        78681 items_per_second=7.20561M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64                    8.92 us         8.88 us        78681 items_per_second=7.20446M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64                    8.91 us         8.87 us        78681 items_per_second=7.21315M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64                    8.89 us         8.85 us        78681 items_per_second=7.23135M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64_mean               8.92 us         8.88 us            9 items_per_second=7.20861M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64_median             8.92 us         8.88 us            9 items_per_second=7.20561M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::db>/64_stddev            0.020 us        0.018 us            9 items_per_second=14.5864k/s size=0
grow_node4_to_node16_sequentially<unodb::db>/512                   68.3 us         68.1 us        10281 items_per_second=7.51623M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512                   68.3 us         68.1 us        10281 items_per_second=7.51344M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512                   68.2 us         68.1 us        10281 items_per_second=7.51828M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512                   68.3 us         68.1 us        10281 items_per_second=7.51493M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512                   68.4 us         68.3 us        10281 items_per_second=7.50139M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512                   68.1 us         68.0 us        10281 items_per_second=7.53052M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512                   68.2 us         68.1 us        10281 items_per_second=7.52174M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512                   68.2 us         68.1 us        10281 items_per_second=7.52173M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512                   68.3 us         68.1 us        10281 items_per_second=7.51619M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512_mean              68.2 us         68.1 us            9 items_per_second=7.51716M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512_median            68.3 us         68.1 us            9 items_per_second=7.51623M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::db>/512_stddev           0.071 us        0.071 us            9 items_per_second=7.83176k/s size=0
grow_node4_to_node16_sequentially<unodb::db>/4096                   600 us          600 us         1168 items_per_second=6.82565M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096                   600 us          600 us         1168 items_per_second=6.8288M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096                   600 us          600 us         1168 items_per_second=6.82846M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096                   600 us          599 us         1168 items_per_second=6.83258M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096                   600 us          599 us         1168 items_per_second=6.83294M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096                   599 us          599 us         1168 items_per_second=6.83504M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096                   600 us          600 us         1168 items_per_second=6.82987M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096                   600 us          599 us         1168 items_per_second=6.83412M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096                   600 us          599 us         1168 items_per_second=6.8345M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096_mean              600 us          600 us            9 items_per_second=6.83133M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096_median            600 us          599 us            9 items_per_second=6.83258M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::db>/4096_stddev          0.287 us        0.286 us            9 items_per_second=3.25542k/s size=0
grow_node4_to_node16_sequentially<unodb::db>/16383                 3210 us         3207 us          219 items_per_second=5.10797M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383                 3213 us         3211 us          219 items_per_second=5.10154M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383                 3218 us         3216 us          219 items_per_second=5.09475M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383                 3217 us         3215 us          219 items_per_second=5.09633M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383                 3214 us         3212 us          219 items_per_second=5.1009M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383                 3215 us         3213 us          219 items_per_second=5.09861M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383                 3213 us         3211 us          219 items_per_second=5.10256M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383                 3211 us         3209 us          219 items_per_second=5.1056M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383                 3213 us         3211 us          219 items_per_second=5.10294M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383_mean            3214 us         3212 us            9 items_per_second=5.10124M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383_median          3213 us         3211 us            9 items_per_second=5.10154M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::db>/16383_stddev          2.71 us         2.66 us            9 items_per_second=4.219k/s size=0
grow_node4_to_node16_randomly<unodb::db>/20                        3.58 us         3.57 us       196174 items_per_second=5.60546M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20                        3.59 us         3.57 us       196174 items_per_second=5.59895M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20                        3.59 us         3.57 us       196174 items_per_second=5.5988M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20                        3.53 us         3.52 us       196174 items_per_second=5.68626M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20                        3.53 us         3.52 us       196174 items_per_second=5.68498M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20                        3.56 us         3.54 us       196174 items_per_second=5.64611M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20                        3.55 us         3.54 us       196174 items_per_second=5.65615M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20                        3.54 us         3.53 us       196174 items_per_second=5.66947M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20                        3.54 us         3.52 us       196174 items_per_second=5.68035M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20_mean                   3.56 us         3.54 us            9 items_per_second=5.64739M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20_median                 3.55 us         3.54 us            9 items_per_second=5.65615M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::db>/20_stddev                0.023 us        0.023 us            9 items_per_second=37.1519k/s size=0
grow_node4_to_node16_randomly<unodb::db>/64                        8.74 us         8.70 us        80532 items_per_second=7.35652M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64                        8.75 us         8.71 us        80532 items_per_second=7.34715M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64                        8.74 us         8.70 us        80532 items_per_second=7.35268M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64                        8.75 us         8.71 us        80532 items_per_second=7.34599M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64                        8.76 us         8.72 us        80532 items_per_second=7.34217M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64                        8.75 us         8.71 us        80532 items_per_second=7.34775M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64                        8.75 us         8.72 us        80532 items_per_second=7.34119M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64                        8.75 us         8.71 us        80532 items_per_second=7.34658M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64                        8.75 us         8.71 us        80532 items_per_second=7.34742M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64_mean                   8.75 us         8.71 us            9 items_per_second=7.34749M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64_median                 8.75 us         8.71 us            9 items_per_second=7.34715M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::db>/64_stddev                0.005 us        0.006 us            9 items_per_second=4.73926k/s size=0
grow_node4_to_node16_randomly<unodb::db>/512                       72.1 us         72.0 us         9709 items_per_second=7.11444M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512                       72.1 us         72.0 us         9709 items_per_second=7.11214M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512                       72.1 us         71.9 us         9709 items_per_second=7.11718M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512                       72.1 us         72.0 us         9709 items_per_second=7.11529M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512                       72.1 us         71.9 us         9709 items_per_second=7.12008M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512                       72.1 us         71.9 us         9709 items_per_second=7.11763M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512                       72.1 us         72.0 us         9709 items_per_second=7.11383M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512                       72.1 us         71.9 us         9709 items_per_second=7.12181M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512                       72.0 us         71.9 us         9709 items_per_second=7.12297M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512_mean                  72.1 us         71.9 us            9 items_per_second=7.11726M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512_median                72.1 us         71.9 us            9 items_per_second=7.11718M/s size=370.516k
grow_node4_to_node16_randomly<unodb::db>/512_stddev               0.038 us        0.038 us            9 items_per_second=3.7273k/s size=0
grow_node4_to_node16_randomly<unodb::db>/4096                       650 us          650 us         1078 items_per_second=6.30607M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096                       651 us          650 us         1078 items_per_second=6.29826M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096                       650 us          650 us         1078 items_per_second=6.30204M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096                       650 us          650 us         1078 items_per_second=6.30365M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096                       650 us          650 us         1078 items_per_second=6.30454M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096                       650 us          650 us         1078 items_per_second=6.30475M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096                       651 us          650 us         1078 items_per_second=6.29805M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096                       651 us          650 us         1078 items_per_second=6.29844M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096                       650 us          650 us         1078 items_per_second=6.30069M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096_mean                  650 us          650 us            9 items_per_second=6.30183M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096_median                650 us          650 us            9 items_per_second=6.30204M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::db>/4096_stddev              0.324 us        0.320 us            9 items_per_second=3.10289k/s size=0
grow_node4_to_node16_randomly<unodb::db>/16383                     3412 us         3410 us          204 items_per_second=4.80504M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383                     3419 us         3416 us          204 items_per_second=4.79547M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383                     3395 us         3393 us          204 items_per_second=4.82869M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383                     3432 us         3430 us          204 items_per_second=4.77632M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383                     3433 us         3431 us          204 items_per_second=4.77519M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383                     3409 us         3407 us          204 items_per_second=4.80881M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383                     3417 us         3415 us          204 items_per_second=4.79738M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383                     3463 us         3461 us          204 items_per_second=4.73329M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383                     3403 us         3401 us          204 items_per_second=4.81758M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383_mean                3420 us         3418 us            9 items_per_second=4.79308M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383_median              3417 us         3415 us            9 items_per_second=4.79738M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::db>/16383_stddev              20.4 us         20.4 us            9 items_per_second=28.4128k/s size=0
node16_sequential_add<unodb::db>/10                                9.10 us         9.09 us        76919 items_per_second=13.3043M/s size=22.2549k
node16_sequential_add<unodb::db>/10                                9.09 us         9.09 us        76919 items_per_second=13.3061M/s size=22.2549k
node16_sequential_add<unodb::db>/10                                9.10 us         9.10 us        76919 items_per_second=13.2962M/s size=22.2549k
node16_sequential_add<unodb::db>/10                                9.13 us         9.13 us        76919 items_per_second=13.259M/s size=22.2549k
node16_sequential_add<unodb::db>/10                                9.12 us         9.12 us        76919 items_per_second=13.2685M/s size=22.2549k
node16_sequential_add<unodb::db>/10                                9.17 us         9.17 us        76919 items_per_second=13.1887M/s size=22.2549k
node16_sequential_add<unodb::db>/10                                9.19 us         9.19 us        76919 items_per_second=13.1635M/s size=22.2549k
node16_sequential_add<unodb::db>/10                                9.16 us         9.16 us        76919 items_per_second=13.2054M/s size=22.2549k
node16_sequential_add<unodb::db>/10                                9.13 us         9.14 us        76919 items_per_second=13.2421M/s size=22.2549k
node16_sequential_add<unodb::db>/10_mean                           9.13 us         9.13 us            9 items_per_second=13.2482M/s size=22.2549k
node16_sequential_add<unodb::db>/10_median                         9.13 us         9.13 us            9 items_per_second=13.259M/s size=22.2549k
node16_sequential_add<unodb::db>/10_stddev                        0.033 us        0.036 us            9 items_per_second=52.3401k/s size=0
node16_sequential_add<unodb::db>/64                                62.7 us         62.7 us        11182 items_per_second=13.3429M/s size=149.457k
node16_sequential_add<unodb::db>/64                                62.7 us         62.6 us        11182 items_per_second=13.3445M/s size=149.457k
node16_sequential_add<unodb::db>/64                                62.8 us         62.8 us        11182 items_per_second=13.3192M/s size=149.457k
node16_sequential_add<unodb::db>/64                                62.7 us         62.6 us        11182 items_per_second=13.3484M/s size=149.457k
node16_sequential_add<unodb::db>/64                                62.7 us         62.6 us        11182 items_per_second=13.3503M/s size=149.457k
node16_sequential_add<unodb::db>/64                                62.8 us         62.7 us        11182 items_per_second=13.3277M/s size=149.457k
node16_sequential_add<unodb::db>/64                                62.8 us         62.7 us        11182 items_per_second=13.3264M/s size=149.457k
node16_sequential_add<unodb::db>/64                                62.7 us         62.7 us        11182 items_per_second=13.3334M/s size=149.457k
node16_sequential_add<unodb::db>/64                                62.7 us         62.7 us        11182 items_per_second=13.331M/s size=149.457k
node16_sequential_add<unodb::db>/64_mean                           62.7 us         62.7 us            9 items_per_second=13.336M/s size=149.457k
node16_sequential_add<unodb::db>/64_median                         62.7 us         62.7 us            9 items_per_second=13.3334M/s size=149.457k
node16_sequential_add<unodb::db>/64_stddev                        0.050 us        0.051 us            9 items_per_second=10.9118k/s size=0
node16_sequential_add<unodb::db>/512                                548 us          548 us         1277 items_per_second=12.3209M/s size=1.17603M
node16_sequential_add<unodb::db>/512                                549 us          549 us         1277 items_per_second=12.3107M/s size=1.17603M
node16_sequential_add<unodb::db>/512                                548 us          548 us         1277 items_per_second=12.3183M/s size=1.17603M
node16_sequential_add<unodb::db>/512                                549 us          549 us         1277 items_per_second=12.3091M/s size=1.17603M
node16_sequential_add<unodb::db>/512                                548 us          548 us         1277 items_per_second=12.3233M/s size=1.17603M
node16_sequential_add<unodb::db>/512                                548 us          548 us         1277 items_per_second=12.3248M/s size=1.17603M
node16_sequential_add<unodb::db>/512                                548 us          548 us         1277 items_per_second=12.3203M/s size=1.17603M
node16_sequential_add<unodb::db>/512                                548 us          548 us         1277 items_per_second=12.3197M/s size=1.17603M
node16_sequential_add<unodb::db>/512                                549 us          549 us         1277 items_per_second=12.3131M/s size=1.17603M
node16_sequential_add<unodb::db>/512_mean                           548 us          548 us            9 items_per_second=12.3178M/s size=1.17603M
node16_sequential_add<unodb::db>/512_median                         548 us          548 us            9 items_per_second=12.3197M/s size=1.17603M
node16_sequential_add<unodb::db>/512_stddev                       0.249 us        0.247 us            9 items_per_second=5.55565k/s size=0
node16_sequential_add<unodb::db>/4096                              5288 us         5287 us          132 items_per_second=10.226M/s size=9.41214M
node16_sequential_add<unodb::db>/4096                              5290 us         5289 us          132 items_per_second=10.2222M/s size=9.41214M
node16_sequential_add<unodb::db>/4096                              5290 us         5289 us          132 items_per_second=10.2231M/s size=9.41214M
node16_sequential_add<unodb::db>/4096                              5291 us         5290 us          132 items_per_second=10.2201M/s size=9.41214M
node16_sequential_add<unodb::db>/4096                              5296 us         5295 us          132 items_per_second=10.2115M/s size=9.41214M
node16_sequential_add<unodb::db>/4096                              5290 us         5289 us          132 items_per_second=10.2216M/s size=9.41214M
node16_sequential_add<unodb::db>/4096                              5291 us         5289 us          132 items_per_second=10.2214M/s size=9.41214M
node16_sequential_add<unodb::db>/4096                              5293 us         5291 us          132 items_per_second=10.2176M/s size=9.41214M
node16_sequential_add<unodb::db>/4096                              5296 us         5295 us          132 items_per_second=10.2109M/s size=9.41214M
node16_sequential_add<unodb::db>/4096_mean                         5292 us         5290 us            9 items_per_second=10.2194M/s size=9.41214M
node16_sequential_add<unodb::db>/4096_median                       5291 us         5289 us            9 items_per_second=10.2214M/s size=9.41214M
node16_sequential_add<unodb::db>/4096_stddev                       2.70 us         2.67 us            9 items_per_second=5.16048k/s size=0
node16_sequential_add<unodb::db>/16383                            32229 us        32228 us           22 items_per_second=6.71001M/s size=37.6469M
node16_sequential_add<unodb::db>/16383                            32242 us        32240 us           22 items_per_second=6.70742M/s size=37.6469M
node16_sequential_add<unodb::db>/16383                            32236 us        32234 us           22 items_per_second=6.70875M/s size=37.6469M
node16_sequential_add<unodb::db>/16383                            32224 us        32222 us           22 items_per_second=6.71125M/s size=37.6469M
node16_sequential_add<unodb::db>/16383                            32213 us        32212 us           22 items_per_second=6.7134M/s size=37.6469M
node16_sequential_add<unodb::db>/16383                            32170 us        32169 us           22 items_per_second=6.72225M/s size=37.6469M
node16_sequential_add<unodb::db>/16383                            32174 us        32171 us           22 items_per_second=6.72185M/s size=37.6469M
node16_sequential_add<unodb::db>/16383                            32170 us        32169 us           22 items_per_second=6.72233M/s size=37.6469M
node16_sequential_add<unodb::db>/16383                            32187 us        32185 us           22 items_per_second=6.71896M/s size=37.6469M
node16_sequential_add<unodb::db>/16383_mean                       32205 us        32203 us            9 items_per_second=6.71513M/s size=37.6469M
node16_sequential_add<unodb::db>/16383_median                     32213 us        32212 us            9 items_per_second=6.7134M/s size=37.6469M
node16_sequential_add<unodb::db>/16383_stddev                      29.9 us         29.7 us            9 items_per_second=6.19408k/s size=0
node16_random_add<unodb::db>/10                                    10.1 us         10.1 us        69266 items_per_second=11.9895M/s size=22.2549k
node16_random_add<unodb::db>/10                                    10.1 us         10.1 us        69266 items_per_second=12.0039M/s size=22.2549k
node16_random_add<unodb::db>/10                                    10.1 us         10.1 us        69266 items_per_second=11.9979M/s size=22.2549k
node16_random_add<unodb::db>/10                                    10.0 us         10.0 us        69266 items_per_second=12.0615M/s size=22.2549k
node16_random_add<unodb::db>/10                                    10.0 us         10.0 us        69266 items_per_second=12.075M/s size=22.2549k
node16_random_add<unodb::db>/10                                    10.1 us         10.0 us        69266 items_per_second=12.0409M/s size=22.2549k
node16_random_add<unodb::db>/10                                    10.1 us         10.0 us        69266 items_per_second=12.0438M/s size=22.2549k
node16_random_add<unodb::db>/10                                    10.0 us         10.0 us        69266 items_per_second=12.0596M/s size=22.2549k
node16_random_add<unodb::db>/10                                    10.1 us         10.1 us        69266 items_per_second=12.0392M/s size=22.2549k
node16_random_add<unodb::db>/10_mean                               10.1 us         10.1 us            9 items_per_second=12.0346M/s size=22.2549k
node16_random_add<unodb::db>/10_median                             10.1 us         10.0 us            9 items_per_second=12.0409M/s size=22.2549k
node16_random_add<unodb::db>/10_stddev                            0.026 us        0.026 us            9 items_per_second=30.5131k/s size=0
node16_random_add<unodb::db>/64                                    66.1 us         66.1 us        10594 items_per_second=12.651M/s size=149.457k
node16_random_add<unodb::db>/64                                    66.1 us         66.1 us        10594 items_per_second=12.6493M/s size=149.457k
node16_random_add<unodb::db>/64                                    66.2 us         66.2 us        10594 items_per_second=12.631M/s size=149.457k
node16_random_add<unodb::db>/64                                    66.1 us         66.0 us        10594 items_per_second=12.6654M/s size=149.457k
node16_random_add<unodb::db>/64                                    66.0 us         66.0 us        10594 items_per_second=12.669M/s size=149.457k
node16_random_add<unodb::db>/64                                    66.1 us         66.0 us        10594 items_per_second=12.6574M/s size=149.457k
node16_random_add<unodb::db>/64                                    66.1 us         66.0 us        10594 items_per_second=12.6606M/s size=149.457k
node16_random_add<unodb::db>/64                                    66.1 us         66.0 us        10594 items_per_second=12.6652M/s size=149.457k
node16_random_add<unodb::db>/64                                    66.2 us         66.1 us        10594 items_per_second=12.6439M/s size=149.457k
node16_random_add<unodb::db>/64_mean                               66.1 us         66.1 us            9 items_per_second=12.6548M/s size=149.457k
node16_random_add<unodb::db>/64_median                             66.1 us         66.0 us            9 items_per_second=12.6574M/s size=149.457k
node16_random_add<unodb::db>/64_stddev                            0.064 us        0.064 us            9 items_per_second=12.2036k/s size=0
node16_random_add<unodb::db>/512                                    577 us          577 us         1213 items_per_second=11.7076M/s size=1.17603M
node16_random_add<unodb::db>/512                                    577 us          577 us         1213 items_per_second=11.7005M/s size=1.17603M
node16_random_add<unodb::db>/512                                    577 us          577 us         1213 items_per_second=11.7077M/s size=1.17603M
node16_random_add<unodb::db>/512                                    578 us          577 us         1213 items_per_second=11.6978M/s size=1.17603M
node16_random_add<unodb::db>/512                                    577 us          577 us         1213 items_per_second=11.7091M/s size=1.17603M
node16_random_add<unodb::db>/512                                    577 us          577 us         1213 items_per_second=11.7106M/s size=1.17603M
node16_random_add<unodb::db>/512                                    577 us          577 us         1213 items_per_second=11.7064M/s size=1.17603M
node16_random_add<unodb::db>/512                                    577 us          577 us         1213 items_per_second=11.7103M/s size=1.17603M
node16_random_add<unodb::db>/512                                    577 us          577 us         1213 items_per_second=11.7006M/s size=1.17603M
node16_random_add<unodb::db>/512_mean                               577 us          577 us            9 items_per_second=11.7056M/s size=1.17603M
node16_random_add<unodb::db>/512_median                             577 us          577 us            9 items_per_second=11.7076M/s size=1.17603M
node16_random_add<unodb::db>/512_stddev                           0.235 us        0.234 us            9 items_per_second=4.75285k/s size=0
node16_random_add<unodb::db>/4096                                  6533 us         6531 us          107 items_per_second=8.27765M/s size=9.41214M
node16_random_add<unodb::db>/4096                                  6538 us         6537 us          107 items_per_second=8.2711M/s size=9.41214M
node16_random_add<unodb::db>/4096                                  6529 us         6528 us          107 items_per_second=8.28222M/s size=9.41214M
node16_random_add<unodb::db>/4096                                  6531 us         6529 us          107 items_per_second=8.28016M/s size=9.41214M
node16_random_add<unodb::db>/4096                                  6538 us         6536 us          107 items_per_second=8.27135M/s size=9.41214M
node16_random_add<unodb::db>/4096                                  6541 us         6540 us          107 items_per_second=8.26698M/s size=9.41214M
node16_random_add<unodb::db>/4096                                  6537 us         6536 us          107 items_per_second=8.27237M/s size=9.41214M
node16_random_add<unodb::db>/4096                                  6532 us         6530 us          107 items_per_second=8.27893M/s size=9.41214M
node16_random_add<unodb::db>/4096                                  6537 us         6536 us          107 items_per_second=8.27205M/s size=9.41214M
node16_random_add<unodb::db>/4096_mean                             6535 us         6534 us            9 items_per_second=8.27476M/s size=9.41214M
node16_random_add<unodb::db>/4096_median                           6537 us         6536 us            9 items_per_second=8.27237M/s size=9.41214M
node16_random_add<unodb::db>/4096_stddev                           3.96 us         4.04 us            9 items_per_second=5.11296k/s size=0
node16_random_add<unodb::db>/16383                                35292 us        35290 us           19 items_per_second=6.12785M/s size=37.6469M
node16_random_add<unodb::db>/16383                                36180 us        36177 us           19 items_per_second=5.97747M/s size=37.6469M
node16_random_add<unodb::db>/16383                                35506 us        35504 us           19 items_per_second=6.09086M/s size=37.6469M
node16_random_add<unodb::db>/16383                                36058 us        36057 us           19 items_per_second=5.99748M/s size=37.6469M
node16_random_add<unodb::db>/16383                                35209 us        35207 us           19 items_per_second=6.14216M/s size=37.6469M
node16_random_add<unodb::db>/16383                                36694 us        36691 us           19 items_per_second=5.89379M/s size=37.6469M
node16_random_add<unodb::db>/16383                                36227 us        36223 us           19 items_per_second=5.96991M/s size=37.6469M
node16_random_add<unodb::db>/16383                                35692 us        35689 us           19 items_per_second=6.05923M/s size=37.6469M
node16_random_add<unodb::db>/16383                                36605 us        36603 us           19 items_per_second=5.90788M/s size=37.6469M
node16_random_add<unodb::db>/16383_mean                           35940 us        35938 us            9 items_per_second=6.01852M/s size=37.6469M
node16_random_add<unodb::db>/16383_median                         36058 us        36057 us            9 items_per_second=5.99748M/s size=37.6469M
node16_random_add<unodb::db>/16383_stddev                           544 us          544 us            9 items_per_second=91.1176k/s size=0
minimal_node16_tree_full_scan<unodb::db>/10                        1.81 us         1.81 us       386883 items_per_second=27.6171M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10                        1.81 us         1.81 us       386883 items_per_second=27.6048M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10                        1.81 us         1.81 us       386883 items_per_second=27.6465M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10                        1.81 us         1.81 us       386883 items_per_second=27.654M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10                        1.81 us         1.81 us       386883 items_per_second=27.6586M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10                        1.81 us         1.81 us       386883 items_per_second=27.5939M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10                        1.81 us         1.81 us       386883 items_per_second=27.6626M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10                        1.81 us         1.81 us       386883 items_per_second=27.6694M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10                        1.81 us         1.81 us       386883 items_per_second=27.6689M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10_mean                   1.81 us         1.81 us            9 items_per_second=27.6418M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10_median                 1.81 us         1.81 us            9 items_per_second=27.654M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::db>/10_stddev                0.002 us        0.002 us            9 items_per_second=28.8274k/s size=0
minimal_node16_tree_full_scan<unodb::db>/64                        14.0 us         14.0 us        49846 items_per_second=22.7966M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64                        14.0 us         14.0 us        49846 items_per_second=22.792M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64                        14.0 us         14.0 us        49846 items_per_second=22.7931M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64                        14.1 us         14.1 us        49846 items_per_second=22.7614M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64                        14.1 us         14.1 us        49846 items_per_second=22.7452M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64                        14.0 us         14.0 us        49846 items_per_second=22.8055M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64                        14.0 us         14.0 us        49846 items_per_second=22.8247M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64                        14.0 us         14.0 us        49846 items_per_second=22.8132M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64                        14.0 us         14.0 us        49846 items_per_second=22.8294M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64_mean                   14.0 us         14.0 us            9 items_per_second=22.7957M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64_median                 14.0 us         14.0 us            9 items_per_second=22.7966M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::db>/64_stddev                0.017 us        0.017 us            9 items_per_second=27.6706k/s size=0
minimal_node16_tree_full_scan<unodb::db>/512                        132 us          132 us         5297 items_per_second=19.371M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512                        132 us          132 us         5297 items_per_second=19.3729M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512                        132 us          132 us         5297 items_per_second=19.3706M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512                        132 us          132 us         5297 items_per_second=19.3674M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512                        132 us          132 us         5297 items_per_second=19.3697M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512                        132 us          132 us         5297 items_per_second=19.3778M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512                        132 us          132 us         5297 items_per_second=19.3802M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512                        132 us          132 us         5297 items_per_second=19.3538M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512                        132 us          132 us         5297 items_per_second=19.3636M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512_mean                   132 us          132 us            9 items_per_second=19.3697M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512_median                 132 us          132 us            9 items_per_second=19.3706M/s size=382.438k
minimal_node16_tree_full_scan<unodb::db>/512_stddev               0.053 us        0.053 us            9 items_per_second=7.77857k/s size=0
minimal_node16_tree_full_scan<unodb::db>/4096                      1369 us         1369 us          511 items_per_second=14.9649M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096                      1370 us         1370 us          511 items_per_second=14.9489M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096                      1369 us         1369 us          511 items_per_second=14.9581M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096                      1368 us         1368 us          511 items_per_second=14.9656M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096                      1370 us         1370 us          511 items_per_second=14.9537M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096                      1369 us         1369 us          511 items_per_second=14.9599M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096                      1368 us         1368 us          511 items_per_second=14.9664M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096                      1370 us         1370 us          511 items_per_second=14.9507M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096                      1370 us         1370 us          511 items_per_second=14.9524M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096_mean                 1369 us         1369 us            9 items_per_second=14.9578M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096_median               1369 us         1369 us            9 items_per_second=14.9581M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::db>/4096_stddev              0.619 us        0.619 us            9 items_per_second=6.76037k/s size=0
minimal_node16_tree_full_scan<unodb::db>/16383                     6651 us         6651 us          106 items_per_second=12.3168M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383                     6629 us         6629 us          106 items_per_second=12.3578M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383                     6625 us         6625 us          106 items_per_second=12.3653M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383                     6625 us         6625 us          106 items_per_second=12.3646M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383                     6625 us         6625 us          106 items_per_second=12.3653M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383                     6624 us         6624 us          106 items_per_second=12.3666M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383                     6637 us         6637 us          106 items_per_second=12.3421M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383                     6626 us         6626 us          106 items_per_second=12.3627M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383                     6625 us         6625 us          106 items_per_second=12.3651M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383_mean                6629 us         6629 us            9 items_per_second=12.3562M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383_median              6625 us         6625 us            9 items_per_second=12.3646M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::db>/16383_stddev              8.92 us         8.96 us            9 items_per_second=16.6618k/s size=0
minimal_node16_tree_random_gets<unodb::db>/10                     0.515 us        0.517 us      1354770 items_per_second=1.93562M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10                     0.516 us        0.517 us      1354770 items_per_second=1.93322M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10                     0.516 us        0.518 us      1354770 items_per_second=1.93208M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10                     0.516 us        0.518 us      1354770 items_per_second=1.93155M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10                     0.516 us        0.517 us      1354770 items_per_second=1.93312M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10                     0.515 us        0.517 us      1354770 items_per_second=1.93548M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10                     0.513 us        0.514 us      1354770 items_per_second=1.94458M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10                     0.511 us        0.512 us      1354770 items_per_second=1.95349M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10                     0.511 us        0.513 us      1354770 items_per_second=1.95119M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10_mean                0.514 us        0.516 us            9 items_per_second=1.93893M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10_median              0.515 us        0.517 us            9 items_per_second=1.93548M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::db>/10_stddev              0.002 us        0.002 us            9 items_per_second=8.55023k/s size=0
minimal_node16_tree_random_gets<unodb::db>/64                     0.523 us        0.525 us      1331677 items_per_second=1.90387M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64                     0.524 us        0.526 us      1331677 items_per_second=1.90279M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64                     0.523 us        0.525 us      1331677 items_per_second=1.9055M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64                     0.524 us        0.525 us      1331677 items_per_second=1.90434M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64                     0.524 us        0.525 us      1331677 items_per_second=1.9042M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64                     0.524 us        0.525 us      1331677 items_per_second=1.90447M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64                     0.523 us        0.525 us      1331677 items_per_second=1.90455M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64                     0.524 us        0.526 us      1331677 items_per_second=1.9019M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64                     0.524 us        0.525 us      1331677 items_per_second=1.90307M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64_mean                0.524 us        0.525 us            9 items_per_second=1.90385M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64_median              0.524 us        0.525 us            9 items_per_second=1.9042M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::db>/64_stddev              0.000 us        0.000 us            9 items_per_second=1090.75/s size=0
minimal_node16_tree_random_gets<unodb::db>/512                    0.537 us        0.539 us      1298950 items_per_second=1.8553M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512                    0.538 us        0.539 us      1298950 items_per_second=1.8544M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512                    0.537 us        0.539 us      1298950 items_per_second=1.85634M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512                    0.538 us        0.539 us      1298950 items_per_second=1.85448M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512                    0.537 us        0.538 us      1298950 items_per_second=1.85791M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512                    0.537 us        0.539 us      1298950 items_per_second=1.85639M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512                    0.537 us        0.539 us      1298950 items_per_second=1.85584M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512                    0.538 us        0.539 us      1298950 items_per_second=1.85446M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512                    0.538 us        0.539 us      1298950 items_per_second=1.85465M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512_mean               0.537 us        0.539 us            9 items_per_second=1.85553M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512_median             0.537 us        0.539 us            9 items_per_second=1.8553M/s size=382.438k
minimal_node16_tree_random_gets<unodb::db>/512_stddev             0.000 us        0.000 us            9 items_per_second=1.19997k/s size=0
minimal_node16_tree_random_gets<unodb::db>/4096                   0.576 us        0.578 us      1209157 items_per_second=1.72871M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096                   0.576 us        0.578 us      1209157 items_per_second=1.73009M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096                   0.576 us        0.578 us      1209157 items_per_second=1.72938M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096                   0.577 us        0.579 us      1209157 items_per_second=1.72626M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096                   0.577 us        0.579 us      1209157 items_per_second=1.72704M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096                   0.576 us        0.578 us      1209157 items_per_second=1.729M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096                   0.576 us        0.578 us      1209157 items_per_second=1.72899M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096                   0.577 us        0.579 us      1209157 items_per_second=1.72714M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096                   0.576 us        0.578 us      1209157 items_per_second=1.72865M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096_mean              0.577 us        0.579 us            9 items_per_second=1.72836M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096_median            0.576 us        0.578 us            9 items_per_second=1.72871M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::db>/4096_stddev            0.000 us        0.000 us            9 items_per_second=1.25982k/s size=0
minimal_node16_tree_random_gets<unodb::db>/16383                  0.637 us        0.644 us      1074601 items_per_second=1.55258M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383                  0.637 us        0.644 us      1074601 items_per_second=1.55203M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383                  0.636 us        0.644 us      1074601 items_per_second=1.55291M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383                  0.639 us        0.647 us      1074601 items_per_second=1.54678M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383                  0.637 us        0.644 us      1074601 items_per_second=1.55249M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383                  0.637 us        0.644 us      1074601 items_per_second=1.55185M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383                  0.641 us        0.649 us      1074601 items_per_second=1.53998M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383                  0.641 us        0.649 us      1074601 items_per_second=1.54083M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383                  0.641 us        0.649 us      1074601 items_per_second=1.54001M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383_mean             0.638 us        0.646 us            9 items_per_second=1.54772M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383_median           0.637 us        0.644 us            9 items_per_second=1.55185M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::db>/16383_stddev           0.002 us        0.002 us            9 items_per_second=5.8797k/s size=0
full_node16_tree_full_scan<unodb::db>/64                          0.886 us        0.886 us       786578 items_per_second=72.2302M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64                          0.887 us        0.887 us       786578 items_per_second=72.1701M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64                          0.886 us        0.886 us       786578 items_per_second=72.2042M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64                          0.886 us        0.886 us       786578 items_per_second=72.2187M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64                          0.886 us        0.886 us       786578 items_per_second=72.2515M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64                          0.887 us        0.887 us       786578 items_per_second=72.1612M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64                          0.887 us        0.887 us       786578 items_per_second=72.1619M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64                          0.888 us        0.888 us       786578 items_per_second=72.0664M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64                          0.886 us        0.886 us       786578 items_per_second=72.2149M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64_mean                     0.887 us        0.887 us            9 items_per_second=72.1866M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64_median                   0.886 us        0.886 us            9 items_per_second=72.2042M/s size=7.9541k
full_node16_tree_full_scan<unodb::db>/64_stddev                   0.001 us        0.001 us            9 items_per_second=55.0321k/s size=0
full_node16_tree_full_scan<unodb::db>/512                          10.7 us         10.7 us        65339 items_per_second=47.7999M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512                          10.7 us         10.7 us        65339 items_per_second=47.7948M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512                          10.7 us         10.7 us        65339 items_per_second=47.7286M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512                          10.7 us         10.7 us        65339 items_per_second=47.7486M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512                          10.7 us         10.7 us        65339 items_per_second=47.6949M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512                          10.7 us         10.7 us        65339 items_per_second=47.7332M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512                          10.7 us         10.7 us        65339 items_per_second=47.7022M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512                          10.7 us         10.7 us        65339 items_per_second=47.7781M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512                          10.7 us         10.7 us        65339 items_per_second=47.7032M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512_mean                     10.7 us         10.7 us            9 items_per_second=47.7426M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512_median                   10.7 us         10.7 us            9 items_per_second=47.7332M/s size=61.9697k
full_node16_tree_full_scan<unodb::db>/512_stddev                  0.009 us        0.009 us            9 items_per_second=40.3905k/s size=0
full_node16_tree_full_scan<unodb::db>/4096                          117 us          117 us         5996 items_per_second=35.0496M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096                          117 us          117 us         5996 items_per_second=35.0577M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096                          117 us          117 us         5996 items_per_second=35.0898M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096                          117 us          117 us         5996 items_per_second=35.0612M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096                          117 us          117 us         5996 items_per_second=35.0511M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096                          117 us          117 us         5996 items_per_second=35.0726M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096                          117 us          117 us         5996 items_per_second=35.0927M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096                          117 us          117 us         5996 items_per_second=35.1009M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096                          117 us          117 us         5996 items_per_second=35.1047M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096_mean                     117 us          117 us            9 items_per_second=35.0756M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096_median                   117 us          117 us            9 items_per_second=35.0726M/s size=494.813k
full_node16_tree_full_scan<unodb::db>/4096_stddev                 0.073 us        0.073 us            9 items_per_second=21.7869k/s size=0
full_node16_tree_full_scan<unodb::db>/32768                         945 us          945 us          740 items_per_second=34.683M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768                         945 us          945 us          740 items_per_second=34.6775M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768                         945 us          945 us          740 items_per_second=34.6832M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768                         945 us          945 us          740 items_per_second=34.677M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768                         945 us          945 us          740 items_per_second=34.6818M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768                         947 us          947 us          740 items_per_second=34.6197M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768                         945 us          945 us          740 items_per_second=34.6811M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768                         945 us          945 us          740 items_per_second=34.6827M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768                         947 us          947 us          740 items_per_second=34.5873M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768_mean                    945 us          945 us            9 items_per_second=34.6637M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768_median                  945 us          945 us            9 items_per_second=34.6811M/s size=3.86476M
full_node16_tree_full_scan<unodb::db>/32768_stddev                0.961 us        0.960 us            9 items_per_second=35.1421k/s size=0
full_node16_tree_full_scan<unodb::db>/246000                       9860 us         9860 us           71 items_per_second=24.9498M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000                       9855 us         9855 us           71 items_per_second=24.9617M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000                       9856 us         9856 us           71 items_per_second=24.9594M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000                       9886 us         9886 us           71 items_per_second=24.8828M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000                       9857 us         9857 us           71 items_per_second=24.9579M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000                       9856 us         9856 us           71 items_per_second=24.9595M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000                       9861 us         9861 us           71 items_per_second=24.9468M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000                       9879 us         9879 us           71 items_per_second=24.9012M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000                       9854 us         9855 us           71 items_per_second=24.9631M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000_mean                  9863 us         9863 us            9 items_per_second=24.9425M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000_median                9857 us         9857 us            9 items_per_second=24.9579M/s size=29.0128M
full_node16_tree_full_scan<unodb::db>/246000_stddev                11.7 us         11.7 us            9 items_per_second=29.4817k/s size=0
full_node16_tree_random_gets<unodb::db>/64                         31.4 us         31.5 us        22232 items_per_second=2.03187M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64                         31.4 us         31.5 us        22232 items_per_second=2.03382M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64                         31.4 us         31.5 us        22232 items_per_second=2.03231M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64                         31.4 us         31.5 us        22232 items_per_second=2.03381M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64                         31.4 us         31.5 us        22232 items_per_second=2.03253M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64                         31.4 us         31.5 us        22232 items_per_second=2.03313M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64                         31.4 us         31.5 us        22232 items_per_second=2.03258M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64                         31.4 us         31.5 us        22232 items_per_second=2.03277M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64                         31.4 us         31.5 us        22232 items_per_second=2.03345M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64_mean                    31.4 us         31.5 us            9 items_per_second=2.03292M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64_median                  31.4 us         31.5 us            9 items_per_second=2.03277M/s size=7.9541k
full_node16_tree_random_gets<unodb::db>/64_stddev                 0.010 us        0.011 us            9 items_per_second=680.514/s size=0
full_node16_tree_random_gets<unodb::db>/512                         258 us          258 us         2710 items_per_second=1.98247M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512                         258 us          259 us         2710 items_per_second=1.97829M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512                         258 us          259 us         2710 items_per_second=1.98025M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512                         258 us          259 us         2710 items_per_second=1.98035M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512                         258 us          259 us         2710 items_per_second=1.97909M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512                         258 us          258 us         2710 items_per_second=1.9819M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512                         258 us          258 us         2710 items_per_second=1.98299M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512                         258 us          258 us         2710 items_per_second=1.9807M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512                         258 us          258 us         2710 items_per_second=1.98089M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512_mean                    258 us          258 us            9 items_per_second=1.98077M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512_median                  258 us          258 us            9 items_per_second=1.9807M/s size=61.9697k
full_node16_tree_random_gets<unodb::db>/512_stddev                0.201 us        0.198 us            9 items_per_second=1.52056k/s size=0
full_node16_tree_random_gets<unodb::db>/4096                       2124 us         2130 us          327 items_per_second=1.92275M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096                       2124 us         2130 us          327 items_per_second=1.92285M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096                       2124 us         2130 us          327 items_per_second=1.92296M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096                       2126 us         2132 us          327 items_per_second=1.92135M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096                       2125 us         2131 us          327 items_per_second=1.92244M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096                       2125 us         2130 us          327 items_per_second=1.92267M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096                       2124 us         2130 us          327 items_per_second=1.92275M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096                       2125 us         2131 us          327 items_per_second=1.92234M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096                       2125 us         2130 us          327 items_per_second=1.9227M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096_mean                  2125 us         2131 us            9 items_per_second=1.92253M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096_median                2125 us         2130 us            9 items_per_second=1.9227M/s size=494.813k
full_node16_tree_random_gets<unodb::db>/4096_stddev               0.473 us        0.537 us            9 items_per_second=484.548/s size=0
full_node16_tree_random_gets<unodb::db>/24600                     13063 us        13098 us           54 items_per_second=1.87818M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600                     13053 us        13085 us           54 items_per_second=1.88005M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600                     13053 us        13086 us           54 items_per_second=1.87988M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600                     13042 us        13074 us           54 items_per_second=1.88164M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600                     13053 us        13085 us           54 items_per_second=1.87998M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600                     13050 us        13082 us           54 items_per_second=1.88047M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600                     13049 us        13081 us           54 items_per_second=1.88055M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600                     13049 us        13080 us           54 items_per_second=1.88079M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600                     13039 us        13070 us           54 items_per_second=1.88223M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600_mean                13050 us        13082 us            9 items_per_second=1.88042M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600_median              13050 us        13082 us            9 items_per_second=1.88047M/s size=2.90157M
full_node16_tree_random_gets<unodb::db>/24600_stddev               7.02 us         7.99 us            9 items_per_second=1.14815k/s size=0
full_node16_tree_sequential_delete<unodb::db>/64                   3.38 us         3.37 us       206841 items_per_second=13.0374M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64                   3.37 us         3.37 us       206841 items_per_second=13.0553M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64                   3.38 us         3.38 us       206841 items_per_second=13.0262M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64                   3.41 us         3.40 us       206841 items_per_second=12.9326M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64                   3.41 us         3.40 us       206841 items_per_second=12.9313M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64                   3.42 us         3.42 us       206841 items_per_second=12.8649M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64                   3.42 us         3.42 us       206841 items_per_second=12.8663M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64                   3.40 us         3.40 us       206841 items_per_second=12.9299M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64                   3.42 us         3.42 us       206841 items_per_second=12.8499M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64_mean              3.40 us         3.40 us            9 items_per_second=12.9438M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64_median            3.41 us         3.40 us            9 items_per_second=12.9313M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::db>/64_stddev           0.021 us        0.021 us            9 items_per_second=78.6702k/s size=0
full_node16_tree_sequential_delete<unodb::db>/512                  7.96 us         7.91 us        88516 items_per_second=13.8991M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512                  7.95 us         7.91 us        88516 items_per_second=13.9128M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512                  7.95 us         7.91 us        88516 items_per_second=13.9118M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512                  8.06 us         8.01 us        88516 items_per_second=13.7337M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512                  8.06 us         8.01 us        88516 items_per_second=13.7402M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512                  7.99 us         7.95 us        88516 items_per_second=13.8365M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512                  8.00 us         7.96 us        88516 items_per_second=13.8255M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512                  8.00 us         7.96 us        88516 items_per_second=13.8273M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512                  8.00 us         7.96 us        88516 items_per_second=13.8253M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512_mean             8.00 us         7.95 us            9 items_per_second=13.8347M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512_median           8.00 us         7.96 us            9 items_per_second=13.8273M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::db>/512_stddev          0.039 us        0.038 us            9 items_per_second=66.655k/s size=0
full_node16_tree_sequential_delete<unodb::db>/4096                 21.2 us         21.0 us        33291 items_per_second=13.0891M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096                 21.2 us         21.0 us        33291 items_per_second=13.0807M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096                 21.2 us         21.1 us        33291 items_per_second=13.0597M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096                 21.3 us         21.1 us        33291 items_per_second=13.0196M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096                 21.2 us         21.1 us        33291 items_per_second=13.029M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096                 21.1 us         20.9 us        33291 items_per_second=13.1451M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096                 21.1 us         20.9 us        33291 items_per_second=13.1429M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096                 21.2 us         21.0 us        33291 items_per_second=13.0871M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096                 21.2 us         21.0 us        33291 items_per_second=13.0752M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096_mean            21.2 us         21.0 us            9 items_per_second=13.0809M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096_median          21.2 us         21.0 us            9 items_per_second=13.0807M/s size=494.813k
full_node16_tree_sequential_delete<unodb::db>/4096_stddev         0.060 us        0.070 us            9 items_per_second=43.2907k/s size=0
full_node16_tree_sequential_delete<unodb::db>/32768                 102 us          102 us         6887 items_per_second=13.5333M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768                 102 us          101 us         6887 items_per_second=13.5468M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768                 102 us          102 us         6887 items_per_second=13.503M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768                 102 us          101 us         6887 items_per_second=13.5562M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768                 102 us          101 us         6887 items_per_second=13.5576M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768                 102 us          102 us         6887 items_per_second=13.5378M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768                 102 us          102 us         6887 items_per_second=13.5353M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768                 102 us          101 us         6887 items_per_second=13.5632M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768                 102 us          101 us         6887 items_per_second=13.5602M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768_mean            102 us          102 us            9 items_per_second=13.5437M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768_median          102 us          101 us            9 items_per_second=13.5468M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::db>/32768_stddev        0.138 us        0.142 us            9 items_per_second=18.9769k/s size=0
full_node16_tree_sequential_delete<unodb::db>/246000                521 us          520 us         1350 items_per_second=10.5859M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000                521 us          520 us         1350 items_per_second=10.5865M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000                520 us          518 us         1350 items_per_second=10.6212M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000                517 us          515 us         1350 items_per_second=10.6724M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000                517 us          515 us         1350 items_per_second=10.6697M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000                519 us          517 us         1350 items_per_second=10.6462M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000                518 us          516 us         1350 items_per_second=10.6551M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000                515 us          513 us         1350 items_per_second=10.7168M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000                515 us          513 us         1350 items_per_second=10.7168M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000_mean           518 us          516 us            9 items_per_second=10.6523M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000_median         518 us          516 us            9 items_per_second=10.6551M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::db>/246000_stddev        2.36 us         2.35 us            9 items_per_second=48.4474k/s size=0
full_node16_tree_random_delete<unodb::db>/64                       3.28 us         3.27 us       213758 items_per_second=13.4362M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64                       3.28 us         3.27 us       213758 items_per_second=13.4395M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64                       3.28 us         3.27 us       213758 items_per_second=13.4524M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64                       3.26 us         3.26 us       213758 items_per_second=13.5118M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64                       3.26 us         3.26 us       213758 items_per_second=13.501M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64                       3.28 us         3.27 us       213758 items_per_second=13.4454M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64                       3.28 us         3.28 us       213758 items_per_second=13.4338M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64                       3.29 us         3.28 us       213758 items_per_second=13.4028M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64                       3.28 us         3.27 us       213758 items_per_second=13.4401M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64_mean                  3.28 us         3.27 us            9 items_per_second=13.4514M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64_median                3.28 us         3.27 us            9 items_per_second=13.4401M/s size=7.9541k
full_node16_tree_random_delete<unodb::db>/64_stddev               0.009 us        0.008 us            9 items_per_second=34.1016k/s size=0
full_node16_tree_random_delete<unodb::db>/512                      7.85 us         7.80 us        89743 items_per_second=14.1078M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512                      7.84 us         7.79 us        89743 items_per_second=14.1134M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512                      7.85 us         7.80 us        89743 items_per_second=14.0978M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512                      7.86 us         7.81 us        89743 items_per_second=14.0853M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512                      7.86 us         7.81 us        89743 items_per_second=14.0872M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512                      7.85 us         7.80 us        89743 items_per_second=14.0942M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512                      7.85 us         7.80 us        89743 items_per_second=14.0959M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512                      7.85 us         7.80 us        89743 items_per_second=14.0992M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512                      7.85 us         7.80 us        89743 items_per_second=14.1027M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512_mean                 7.85 us         7.80 us            9 items_per_second=14.0982M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512_median               7.85 us         7.80 us            9 items_per_second=14.0978M/s size=61.9697k
full_node16_tree_random_delete<unodb::db>/512_stddev              0.006 us        0.005 us            9 items_per_second=9.05257k/s size=0
full_node16_tree_random_delete<unodb::db>/4096                     21.0 us         20.8 us        33702 items_per_second=13.2396M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096                     21.0 us         20.8 us        33702 items_per_second=13.2439M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096                     21.0 us         20.8 us        33702 items_per_second=13.2303M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096                     21.0 us         20.8 us        33702 items_per_second=13.2446M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096                     21.0 us         20.8 us        33702 items_per_second=13.2466M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096                     21.0 us         20.8 us        33702 items_per_second=13.2484M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096                     21.0 us         20.8 us        33702 items_per_second=13.239M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096                     21.0 us         20.8 us        33702 items_per_second=13.2276M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096                     21.0 us         20.8 us        33702 items_per_second=13.2359M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096_mean                21.0 us         20.8 us            9 items_per_second=13.2395M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096_median              21.0 us         20.8 us            9 items_per_second=13.2396M/s size=494.813k
full_node16_tree_random_delete<unodb::db>/4096_stddev             0.013 us        0.011 us            9 items_per_second=7.19221k/s size=0
full_node16_tree_random_delete<unodb::db>/32768                     108 us          107 us         6515 items_per_second=12.7955M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768                     108 us          107 us         6515 items_per_second=12.8014M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768                     108 us          107 us         6515 items_per_second=12.8137M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768                     108 us          107 us         6515 items_per_second=12.7919M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768                     108 us          108 us         6515 items_per_second=12.7798M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768                     108 us          107 us         6515 items_per_second=12.8184M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768                     108 us          107 us         6515 items_per_second=12.8327M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768                     108 us          107 us         6515 items_per_second=12.8272M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768                     108 us          107 us         6515 items_per_second=12.8278M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768_mean                108 us          107 us            9 items_per_second=12.8098M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768_median              108 us          107 us            9 items_per_second=12.8137M/s size=3.86476M
full_node16_tree_random_delete<unodb::db>/32768_stddev            0.158 us        0.155 us            9 items_per_second=18.5021k/s size=0
full_node16_tree_random_delete<unodb::db>/246000                    956 us          953 us          738 items_per_second=5.77195M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000                    950 us          947 us          738 items_per_second=5.80919M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000                    945 us          941 us          738 items_per_second=5.8425M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000                    942 us          938 us          738 items_per_second=5.86138M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000                    954 us          950 us          738 items_per_second=5.78795M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000                    947 us          943 us          738 items_per_second=5.83025M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000                    944 us          941 us          738 items_per_second=5.84708M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000                    949 us          946 us          738 items_per_second=5.81656M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000                    955 us          952 us          738 items_per_second=5.77903M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000_mean               949 us          946 us            9 items_per_second=5.81621M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000_median             949 us          946 us            9 items_per_second=5.81656M/s size=29.0128M
full_node16_tree_random_delete<unodb::db>/246000_stddev            5.17 us         5.17 us            9 items_per_second=31.7616k/s size=0
shrink_node48_to_node16_sequentially<unodb::db>/4                  1.35 us         1.34 us       521547 items_per_second=2.97821M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4                  1.35 us         1.34 us       521547 items_per_second=2.97871M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4                  1.35 us         1.34 us       521547 items_per_second=2.97708M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4                  1.35 us         1.34 us       521547 items_per_second=2.98865M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4                  1.35 us         1.34 us       521547 items_per_second=2.9837M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4                  1.34 us         1.34 us       521547 items_per_second=2.9923M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4                  1.35 us         1.34 us       521547 items_per_second=2.9829M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4                  1.35 us         1.34 us       521547 items_per_second=2.9835M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4                  1.35 us         1.34 us       521547 items_per_second=2.98062M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4_mean             1.35 us         1.34 us            9 items_per_second=2.98285M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4_median           1.35 us         1.34 us            9 items_per_second=2.9829M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::db>/4_stddev          0.003 us        0.002 us            9 items_per_second=5.01364k/s size=0
shrink_node48_to_node16_sequentially<unodb::db>/8                  1.74 us         1.72 us       407617 items_per_second=4.654M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8                  1.74 us         1.72 us       407617 items_per_second=4.66228M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8                  1.74 us         1.72 us       407617 items_per_second=4.66005M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8                  1.75 us         1.72 us       407617 items_per_second=4.64618M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8                  1.75 us         1.72 us       407617 items_per_second=4.6482M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8                  1.75 us         1.72 us       407617 items_per_second=4.65353M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8                  1.74 us         1.72 us       407617 items_per_second=4.66172M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8                  1.74 us         1.72 us       407617 items_per_second=4.66368M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8                  1.74 us         1.72 us       407617 items_per_second=4.6571M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8_mean             1.74 us         1.72 us            9 items_per_second=4.6563M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8_median           1.74 us         1.72 us            9 items_per_second=4.6571M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::db>/8_stddev          0.004 us        0.002 us            9 items_per_second=6.27565k/s size=0
shrink_node48_to_node16_sequentially<unodb::db>/64                 7.90 us         7.85 us        89302 items_per_second=8.15273M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64                 7.89 us         7.84 us        89302 items_per_second=8.15945M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64                 7.88 us         7.84 us        89302 items_per_second=8.16564M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64                 7.86 us         7.81 us        89302 items_per_second=8.18974M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64                 7.85 us         7.81 us        89302 items_per_second=8.19861M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64                 7.91 us         7.85 us        89302 items_per_second=8.15538M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64                 7.88 us         7.82 us        89302 items_per_second=8.18167M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64                 7.88 us         7.81 us        89302 items_per_second=8.18965M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64                 7.87 us         7.82 us        89302 items_per_second=8.18669M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64_mean            7.88 us         7.83 us            9 items_per_second=8.17551M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64_median          7.88 us         7.82 us            9 items_per_second=8.18167M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::db>/64_stddev         0.018 us        0.017 us            9 items_per_second=17.2415k/s size=0
shrink_node48_to_node16_sequentially<unodb::db>/512                63.9 us         63.6 us        11015 items_per_second=8.04921M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512                63.8 us         63.6 us        11015 items_per_second=8.05579M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512                63.8 us         63.6 us        11015 items_per_second=8.05267M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512                63.7 us         63.4 us        11015 items_per_second=8.07562M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512                63.6 us         63.4 us        11015 items_per_second=8.07908M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512                63.0 us         62.7 us        11015 items_per_second=8.16597M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512                63.0 us         62.8 us        11015 items_per_second=8.15346M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512                63.0 us         62.7 us        11015 items_per_second=8.16129M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512                62.9 us         62.6 us        11015 items_per_second=8.17604M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512_mean           63.4 us         63.2 us            9 items_per_second=8.10768M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512_median         63.6 us         63.4 us            9 items_per_second=8.07908M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::db>/512_stddev        0.429 us        0.426 us            9 items_per_second=54.7994k/s size=0
shrink_node48_to_node16_sequentially<unodb::db>/4096                545 us          542 us         1292 items_per_second=7.55714M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096                545 us          541 us         1292 items_per_second=7.56613M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096                544 us          541 us         1292 items_per_second=7.56938M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096                545 us          542 us         1292 items_per_second=7.55372M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096                545 us          542 us         1292 items_per_second=7.56102M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096                545 us          542 us         1292 items_per_second=7.56306M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096                544 us          541 us         1292 items_per_second=7.56809M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096                544 us          541 us         1292 items_per_second=7.57411M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096                544 us          541 us         1292 items_per_second=7.56843M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096_mean           545 us          541 us            9 items_per_second=7.56456M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096_median         545 us          541 us            9 items_per_second=7.56613M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::db>/4096_stddev       0.489 us        0.461 us            9 items_per_second=6.43917k/s size=0
shrink_node48_to_node16_sequentially<unodb::db>/16383              2928 us         2926 us          239 items_per_second=5.59923M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383              2925 us         2923 us          239 items_per_second=5.60542M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383              2921 us         2919 us          239 items_per_second=5.61345M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383              2924 us         2922 us          239 items_per_second=5.60773M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383              2922 us         2920 us          239 items_per_second=5.61117M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383              2921 us         2918 us          239 items_per_second=5.61354M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383              2925 us         2923 us          239 items_per_second=5.60542M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383              2925 us         2923 us          239 items_per_second=5.60561M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383              2925 us         2923 us          239 items_per_second=5.60534M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383_mean         2924 us         2922 us            9 items_per_second=5.60743M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383_median       2925 us         2923 us            9 items_per_second=5.60561M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::db>/16383_stddev       2.41 us         2.41 us            9 items_per_second=4.61872k/s size=0
shrink_node48_to_node16_randomly<unodb::db>/4                      1.41 us         1.40 us       498340 items_per_second=2.84742M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4                      1.42 us         1.41 us       498340 items_per_second=2.83112M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4                      1.43 us         1.42 us       498340 items_per_second=2.81973M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4                      1.42 us         1.42 us       498340 items_per_second=2.82612M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4                      1.43 us         1.42 us       498340 items_per_second=2.82611M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4                      1.43 us         1.41 us       498340 items_per_second=2.82972M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4                      1.42 us         1.41 us       498340 items_per_second=2.83053M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4                      1.43 us         1.42 us       498340 items_per_second=2.82535M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4                      1.42 us         1.41 us       498340 items_per_second=2.83297M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4_mean                 1.42 us         1.41 us            9 items_per_second=2.8299M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4_median               1.42 us         1.41 us            9 items_per_second=2.82972M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::db>/4_stddev              0.004 us        0.004 us            9 items_per_second=7.67391k/s size=0
shrink_node48_to_node16_randomly<unodb::db>/8                      1.85 us         1.82 us       383557 items_per_second=4.38691M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8                      1.84 us         1.82 us       383557 items_per_second=4.39018M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8                      1.84 us         1.82 us       383557 items_per_second=4.3877M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8                      1.84 us         1.82 us       383557 items_per_second=4.39021M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8                      1.84 us         1.82 us       383557 items_per_second=4.38787M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8                      1.84 us         1.82 us       383557 items_per_second=4.401M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8                      1.84 us         1.82 us       383557 items_per_second=4.40422M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8                      1.84 us         1.82 us       383557 items_per_second=4.40294M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8                      1.84 us         1.81 us       383557 items_per_second=4.41383M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8_mean                 1.84 us         1.82 us            9 items_per_second=4.3961M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8_median               1.84 us         1.82 us            9 items_per_second=4.39021M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::db>/8_stddev              0.004 us        0.004 us            9 items_per_second=9.64105k/s size=0
shrink_node48_to_node16_randomly<unodb::db>/64                     8.58 us         8.52 us        82229 items_per_second=7.51103M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64                     8.59 us         8.53 us        82229 items_per_second=7.50218M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64                     8.58 us         8.52 us        82229 items_per_second=7.51348M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64                     8.59 us         8.52 us        82229 items_per_second=7.50837M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64                     8.60 us         8.53 us        82229 items_per_second=7.50463M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64                     8.57 us         8.51 us        82229 items_per_second=7.52152M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64                     8.58 us         8.52 us        82229 items_per_second=7.51583M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64                     8.58 us         8.51 us        82229 items_per_second=7.51828M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64                     8.57 us         8.51 us        82229 items_per_second=7.52131M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64_mean                8.58 us         8.52 us            9 items_per_second=7.51296M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64_median              8.58 us         8.52 us            9 items_per_second=7.51348M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::db>/64_stddev             0.008 us        0.008 us            9 items_per_second=6.98456k/s size=0
shrink_node48_to_node16_randomly<unodb::db>/512                    66.7 us         66.5 us        10529 items_per_second=7.70497M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512                    66.7 us         66.5 us        10529 items_per_second=7.70103M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512                    66.7 us         66.5 us        10529 items_per_second=7.70003M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512                    66.7 us         66.5 us        10529 items_per_second=7.70336M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512                    66.8 us         66.6 us        10529 items_per_second=7.69106M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512                    66.7 us         66.4 us        10529 items_per_second=7.70561M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512                    66.7 us         66.5 us        10529 items_per_second=7.701M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512                    66.7 us         66.5 us        10529 items_per_second=7.6961M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512                    66.8 us         66.6 us        10529 items_per_second=7.69066M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512_mean               66.7 us         66.5 us            9 items_per_second=7.69931M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512_median             66.7 us         66.5 us            9 items_per_second=7.701M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::db>/512_stddev            0.048 us        0.048 us            9 items_per_second=5.56233k/s size=0
shrink_node48_to_node16_randomly<unodb::db>/4096                    567 us          563 us         1240 items_per_second=7.27216M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096                    566 us          563 us         1240 items_per_second=7.27377M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096                    567 us          563 us         1240 items_per_second=7.26938M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096                    566 us          562 us         1240 items_per_second=7.2842M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096                    565 us          562 us         1240 items_per_second=7.28577M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096                    565 us          562 us         1240 items_per_second=7.28555M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096                    566 us          563 us         1240 items_per_second=7.2791M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096                    566 us          563 us         1240 items_per_second=7.27656M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096                    565 us          562 us         1240 items_per_second=7.28518M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096_mean               566 us          563 us            9 items_per_second=7.27907M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096_median             566 us          563 us            9 items_per_second=7.2791M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::db>/4096_stddev           0.515 us        0.494 us            9 items_per_second=6.3896k/s size=0
shrink_node48_to_node16_randomly<unodb::db>/16383                  3624 us         3622 us          193 items_per_second=4.52292M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383                  3625 us         3623 us          193 items_per_second=4.52207M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383                  3627 us         3625 us          193 items_per_second=4.51913M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383                  3626 us         3624 us          193 items_per_second=4.52106M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383                  3624 us         3622 us          193 items_per_second=4.52302M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383                  3628 us         3626 us          193 items_per_second=4.51768M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383                  3628 us         3626 us          193 items_per_second=4.51805M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383                  3621 us         3619 us          193 items_per_second=4.52681M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383                  3624 us         3622 us          193 items_per_second=4.52312M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383_mean             3625 us         3623 us            9 items_per_second=4.52154M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383_median           3625 us         3623 us            9 items_per_second=4.52207M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::db>/16383_stddev           2.32 us         2.33 us            9 items_per_second=2.91069k/s size=0
RUNNING: ./micro_benchmark_node16 --benchmark_repetitions=9 --benchmark_filter=unodb::mutex_db --benchmark_out=/tmp/tmpk0jadq9h
2021-03-08T19:01:19+01:00
Running ./micro_benchmark_node16
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.00, 1.00, 1.00
-----------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                   Time             CPU   Iterations UserCounters...
-----------------------------------------------------------------------------------------------------------------------------
grow_node4_to_node16_sequentially<unodb::mutex_db>/20                    3.61 us         3.60 us       194309 items_per_second=5.55005M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20                    3.61 us         3.60 us       194309 items_per_second=5.55041M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20                    3.57 us         3.57 us       194309 items_per_second=5.59725M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20                    3.56 us         3.56 us       194309 items_per_second=5.61974M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20                    3.55 us         3.55 us       194309 items_per_second=5.63058M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20                    3.61 us         3.61 us       194309 items_per_second=5.5446M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20                    3.60 us         3.60 us       194309 items_per_second=5.55985M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20                    3.59 us         3.59 us       194309 items_per_second=5.57328M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20                    3.58 us         3.58 us       194309 items_per_second=5.59326M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20_mean               3.59 us         3.58 us            9 items_per_second=5.57989M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20_median             3.59 us         3.59 us            9 items_per_second=5.57328M/s size=14.6455k
grow_node4_to_node16_sequentially<unodb::mutex_db>/20_stddev            0.022 us        0.020 us            9 items_per_second=31.7963k/s size=0
grow_node4_to_node16_sequentially<unodb::mutex_db>/64                    9.95 us         9.91 us        70611 items_per_second=6.45803M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64                    9.95 us         9.91 us        70611 items_per_second=6.45989M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64                    9.92 us         9.89 us        70611 items_per_second=6.47322M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64                    9.88 us         9.83 us        70611 items_per_second=6.50828M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64                    9.88 us         9.84 us        70611 items_per_second=6.50111M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64                    9.87 us         9.84 us        70611 items_per_second=6.5068M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64                    9.84 us         9.81 us        70611 items_per_second=6.52316M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64                    9.82 us         9.78 us        70611 items_per_second=6.54259M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64                    9.80 us         9.76 us        70611 items_per_second=6.55711M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64_mean               9.88 us         9.84 us            9 items_per_second=6.50336M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64_median             9.88 us         9.84 us            9 items_per_second=6.5068M/s size=46.4541k
grow_node4_to_node16_sequentially<unodb::mutex_db>/64_stddev            0.054 us        0.053 us            9 items_per_second=34.847k/s size=0
grow_node4_to_node16_sequentially<unodb::mutex_db>/512                   75.1 us         74.9 us         9334 items_per_second=6.83256M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512                   75.2 us         75.0 us         9334 items_per_second=6.82553M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512                   75.1 us         74.9 us         9334 items_per_second=6.83571M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512                   75.1 us         74.9 us         9334 items_per_second=6.83141M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512                   75.1 us         74.9 us         9334 items_per_second=6.83156M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512                   75.1 us         74.9 us         9334 items_per_second=6.8342M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512                   75.1 us         74.9 us         9334 items_per_second=6.83409M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512                   75.1 us         74.9 us         9334 items_per_second=6.83419M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512                   75.1 us         75.0 us         9334 items_per_second=6.82945M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512_mean              75.1 us         74.9 us            9 items_per_second=6.83208M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512_median            75.1 us         74.9 us            9 items_per_second=6.83256M/s size=370.626k
grow_node4_to_node16_sequentially<unodb::mutex_db>/512_stddev           0.035 us        0.034 us            9 items_per_second=3.09945k/s size=0
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096                   685 us          685 us         1022 items_per_second=5.97834M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096                   686 us          686 us         1022 items_per_second=5.97468M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096                   685 us          685 us         1022 items_per_second=5.98241M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096                   687 us          687 us         1022 items_per_second=5.962M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096                   684 us          684 us         1022 items_per_second=5.98805M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096                   685 us          684 us         1022 items_per_second=5.98593M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096                   684 us          684 us         1022 items_per_second=5.98641M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096                   684 us          684 us         1022 items_per_second=5.98805M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096                   685 us          684 us         1022 items_per_second=5.98619M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096_mean              685 us          685 us            9 items_per_second=5.98134M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096_median            685 us          684 us            9 items_per_second=5.98593M/s size=2.89467M
grow_node4_to_node16_sequentially<unodb::mutex_db>/4096_stddev          0.988 us        0.984 us            9 items_per_second=8.57949k/s size=0
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383                 3452 us         3450 us          203 items_per_second=4.74874M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383                 3458 us         3456 us          203 items_per_second=4.74036M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383                 3454 us         3452 us          203 items_per_second=4.74609M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383                 3457 us         3454 us          203 items_per_second=4.74265M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383                 3454 us         3451 us          203 items_per_second=4.74666M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383                 3458 us         3456 us          203 items_per_second=4.74024M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383                 3455 us         3452 us          203 items_per_second=4.74527M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383                 3452 us         3450 us          203 items_per_second=4.74937M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383                 3453 us         3451 us          203 items_per_second=4.74762M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383_mean            3455 us         3453 us            9 items_per_second=4.74522M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383_median          3454 us         3452 us            9 items_per_second=4.74609M/s size=11.5775M
grow_node4_to_node16_sequentially<unodb::mutex_db>/16383_stddev          2.47 us         2.48 us            9 items_per_second=3.41256k/s size=0
grow_node4_to_node16_randomly<unodb::mutex_db>/20                        3.91 us         3.90 us       179840 items_per_second=5.12887M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20                        3.90 us         3.90 us       179840 items_per_second=5.13413M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20                        3.91 us         3.90 us       179840 items_per_second=5.12934M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20                        3.89 us         3.88 us       179840 items_per_second=5.15222M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20                        3.89 us         3.88 us       179840 items_per_second=5.15186M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20                        3.90 us         3.90 us       179840 items_per_second=5.13433M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20                        3.89 us         3.89 us       179840 items_per_second=5.14532M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20                        3.90 us         3.89 us       179840 items_per_second=5.14162M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20                        3.89 us         3.88 us       179840 items_per_second=5.14996M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20_mean                   3.90 us         3.89 us            9 items_per_second=5.14085M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20_median                 3.90 us         3.89 us            9 items_per_second=5.14162M/s size=14.4883k
grow_node4_to_node16_randomly<unodb::mutex_db>/20_stddev                0.008 us        0.007 us            9 items_per_second=9.47231k/s size=0
grow_node4_to_node16_randomly<unodb::mutex_db>/64                        9.78 us         9.73 us        71750 items_per_second=6.5797M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64                        9.81 us         9.76 us        71750 items_per_second=6.55544M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64                        9.80 us         9.76 us        71750 items_per_second=6.55894M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64                        9.81 us         9.76 us        71750 items_per_second=6.55785M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64                        9.81 us         9.76 us        71750 items_per_second=6.55987M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64                        9.80 us         9.75 us        71750 items_per_second=6.56436M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64                        9.80 us         9.75 us        71750 items_per_second=6.56336M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64                        9.79 us         9.74 us        71750 items_per_second=6.57211M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64                        9.79 us         9.74 us        71750 items_per_second=6.56946M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64_mean                   9.80 us         9.75 us            9 items_per_second=6.56457M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64_median                 9.80 us         9.75 us            9 items_per_second=6.56336M/s size=46.2969k
grow_node4_to_node16_randomly<unodb::mutex_db>/64_stddev                0.011 us        0.012 us            9 items_per_second=7.85544k/s size=0
grow_node4_to_node16_randomly<unodb::mutex_db>/512                       80.2 us         80.1 us         8718 items_per_second=6.39431M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512                       80.4 us         80.2 us         8718 items_per_second=6.38441M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512                       80.3 us         80.1 us         8718 items_per_second=6.3897M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512                       80.3 us         80.1 us         8718 items_per_second=6.38997M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512                       80.4 us         80.2 us         8718 items_per_second=6.38429M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512                       80.3 us         80.1 us         8718 items_per_second=6.38845M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512                       80.3 us         80.1 us         8718 items_per_second=6.39043M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512                       80.2 us         80.0 us         8718 items_per_second=6.39642M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512                       80.3 us         80.1 us         8718 items_per_second=6.38892M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512_mean                  80.3 us         80.1 us            9 items_per_second=6.38966M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512_median                80.3 us         80.1 us            9 items_per_second=6.3897M/s size=370.516k
grow_node4_to_node16_randomly<unodb::mutex_db>/512_stddev               0.050 us        0.050 us            9 items_per_second=3.97518k/s size=0
grow_node4_to_node16_randomly<unodb::mutex_db>/4096                       731 us          730 us          958 items_per_second=5.60907M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096                       732 us          732 us          958 items_per_second=5.5985M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096                       731 us          731 us          958 items_per_second=5.60576M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096                       731 us          730 us          958 items_per_second=5.60816M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096                       731 us          731 us          958 items_per_second=5.60586M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096                       730 us          730 us          958 items_per_second=5.6099M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096                       731 us          731 us          958 items_per_second=5.60574M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096                       731 us          730 us          958 items_per_second=5.60827M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096                       731 us          730 us          958 items_per_second=5.60875M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096_mean                  731 us          731 us            9 items_per_second=5.60667M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096_median                731 us          730 us            9 items_per_second=5.60816M/s size=2.89452M
grow_node4_to_node16_randomly<unodb::mutex_db>/4096_stddev              0.451 us        0.448 us            9 items_per_second=3.43584k/s size=0
grow_node4_to_node16_randomly<unodb::mutex_db>/16383                     3729 us         3726 us          190 items_per_second=4.39658M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383                     3686 us         3684 us          190 items_per_second=4.44736M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383                     3704 us         3701 us          190 items_per_second=4.42616M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383                     3699 us         3697 us          190 items_per_second=4.4317M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383                     3723 us         3721 us          190 items_per_second=4.40325M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383                     3706 us         3704 us          190 items_per_second=4.4236M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383                     3700 us         3697 us          190 items_per_second=4.43111M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383                     3688 us         3686 us          190 items_per_second=4.44478M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383                     3671 us         3668 us          190 items_per_second=4.46587M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383_mean                3701 us         3698 us            9 items_per_second=4.43005M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383_median              3700 us         3697 us            9 items_per_second=4.43111M/s size=11.5774M
grow_node4_to_node16_randomly<unodb::mutex_db>/16383_stddev              17.9 us         18.0 us            9 items_per_second=21.5019k/s size=0
node16_sequential_add<unodb::mutex_db>/10                                11.1 us         11.1 us        62653 items_per_second=10.8616M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10                                11.1 us         11.1 us        62653 items_per_second=10.8655M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10                                11.1 us         11.1 us        62653 items_per_second=10.8663M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10                                11.1 us         11.1 us        62653 items_per_second=10.8647M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10                                11.1 us         11.1 us        62653 items_per_second=10.873M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10                                11.0 us         11.0 us        62653 items_per_second=10.9618M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10                                11.1 us         11.1 us        62653 items_per_second=10.9391M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10                                11.1 us         11.1 us        62653 items_per_second=10.9431M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10                                11.0 us         11.0 us        62653 items_per_second=10.9754M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10_mean                           11.1 us         11.1 us            9 items_per_second=10.9056M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10_median                         11.1 us         11.1 us            9 items_per_second=10.873M/s size=22.2549k
node16_sequential_add<unodb::mutex_db>/10_stddev                        0.048 us        0.049 us            9 items_per_second=47.9405k/s size=0
node16_sequential_add<unodb::mutex_db>/64                                75.7 us         75.7 us         9245 items_per_second=11.0428M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64                                75.8 us         75.7 us         9245 items_per_second=11.04M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64                                76.0 us         76.0 us         9245 items_per_second=11.0031M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64                                75.7 us         75.7 us         9245 items_per_second=11.0482M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64                                75.8 us         75.8 us         9245 items_per_second=11.032M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64                                75.7 us         75.7 us         9245 items_per_second=11.0465M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64                                75.8 us         75.7 us         9245 items_per_second=11.0411M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64                                75.7 us         75.6 us         9245 items_per_second=11.0516M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64                                75.7 us         75.7 us         9245 items_per_second=11.0432M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64_mean                           75.8 us         75.7 us            9 items_per_second=11.0387M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64_median                         75.7 us         75.7 us            9 items_per_second=11.0428M/s size=149.457k
node16_sequential_add<unodb::mutex_db>/64_stddev                        0.099 us        0.099 us            9 items_per_second=14.4629k/s size=0
node16_sequential_add<unodb::mutex_db>/512                                663 us          663 us         1054 items_per_second=10.1864M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512                                662 us          662 us         1054 items_per_second=10.208M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512                                662 us          662 us         1054 items_per_second=10.1973M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512                                663 us          663 us         1054 items_per_second=10.1875M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512                                662 us          662 us         1054 items_per_second=10.202M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512                                662 us          661 us         1054 items_per_second=10.2112M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512                                662 us          662 us         1054 items_per_second=10.2069M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512                                662 us          662 us         1054 items_per_second=10.2023M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512                                661 us          661 us         1054 items_per_second=10.2123M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512_mean                           662 us          662 us            9 items_per_second=10.2015M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512_median                         662 us          662 us            9 items_per_second=10.2023M/s size=1.17603M
node16_sequential_add<unodb::mutex_db>/512_stddev                       0.613 us        0.617 us            9 items_per_second=9.50121k/s size=0
node16_sequential_add<unodb::mutex_db>/4096                              6313 us         6312 us          111 items_per_second=8.56503M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096                              6313 us         6312 us          111 items_per_second=8.56512M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096                              6315 us         6314 us          111 items_per_second=8.56249M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096                              6332 us         6332 us          111 items_per_second=8.53875M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096                              6319 us         6318 us          111 items_per_second=8.55682M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096                              6318 us         6317 us          111 items_per_second=8.55857M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096                              6334 us         6333 us          111 items_per_second=8.53748M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096                              6315 us         6315 us          111 items_per_second=8.56187M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096                              6319 us         6319 us          111 items_per_second=8.55651M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096_mean                         6320 us         6319 us            9 items_per_second=8.55585M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096_median                       6318 us         6317 us            9 items_per_second=8.55857M/s size=9.41214M
node16_sequential_add<unodb::mutex_db>/4096_stddev                       7.81 us         7.80 us            9 items_per_second=10.5432k/s size=0
node16_sequential_add<unodb::mutex_db>/16383                            35338 us        35336 us           20 items_per_second=6.11988M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383                            35332 us        35329 us           20 items_per_second=6.12093M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383                            35325 us        35322 us           20 items_per_second=6.12213M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383                            35321 us        35319 us           20 items_per_second=6.12282M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383                            35309 us        35307 us           20 items_per_second=6.12482M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383                            35262 us        35259 us           20 items_per_second=6.13313M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383                            35256 us        35254 us           20 items_per_second=6.13411M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383                            35246 us        35244 us           20 items_per_second=6.13579M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383                            35300 us        35298 us           20 items_per_second=6.1264M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383_mean                       35299 us        35296 us            9 items_per_second=6.12667M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383_median                     35309 us        35307 us            9 items_per_second=6.12482M/s size=37.6469M
node16_sequential_add<unodb::mutex_db>/16383_stddev                      35.1 us         35.2 us            9 items_per_second=6.10745k/s size=0
node16_random_add<unodb::mutex_db>/10                                    11.9 us         11.9 us        58950 items_per_second=10.1635M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10                                    11.9 us         11.9 us        58950 items_per_second=10.1738M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10                                    11.9 us         11.9 us        58950 items_per_second=10.1679M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10                                    11.8 us         11.8 us        58950 items_per_second=10.2296M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10                                    11.8 us         11.8 us        58950 items_per_second=10.2422M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10                                    11.9 us         11.9 us        58950 items_per_second=10.1778M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10                                    11.9 us         11.9 us        58950 items_per_second=10.1928M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10                                    11.9 us         11.9 us        58950 items_per_second=10.2037M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10                                    11.9 us         11.9 us        58950 items_per_second=10.2027M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10_mean                               11.9 us         11.9 us            9 items_per_second=10.1949M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10_median                             11.9 us         11.9 us            9 items_per_second=10.1928M/s size=22.2549k
node16_random_add<unodb::mutex_db>/10_stddev                            0.032 us        0.032 us            9 items_per_second=27.4612k/s size=0
node16_random_add<unodb::mutex_db>/64                                    78.0 us         77.9 us         8950 items_per_second=10.7301M/s size=149.457k
node16_random_add<unodb::mutex_db>/64                                    77.9 us         77.9 us         8950 items_per_second=10.7367M/s size=149.457k
node16_random_add<unodb::mutex_db>/64                                    77.9 us         77.9 us         8950 items_per_second=10.7371M/s size=149.457k
node16_random_add<unodb::mutex_db>/64                                    78.0 us         78.0 us         8950 items_per_second=10.7222M/s size=149.457k
node16_random_add<unodb::mutex_db>/64                                    77.9 us         77.9 us         8950 items_per_second=10.7314M/s size=149.457k
node16_random_add<unodb::mutex_db>/64                                    77.9 us         77.9 us         8950 items_per_second=10.7374M/s size=149.457k
node16_random_add<unodb::mutex_db>/64                                    78.0 us         78.0 us         8950 items_per_second=10.7199M/s size=149.457k
node16_random_add<unodb::mutex_db>/64                                    77.9 us         77.8 us         8950 items_per_second=10.7399M/s size=149.457k
node16_random_add<unodb::mutex_db>/64                                    78.0 us         77.9 us         8950 items_per_second=10.7279M/s size=149.457k
node16_random_add<unodb::mutex_db>/64_mean                               77.9 us         77.9 us            9 items_per_second=10.7314M/s size=149.457k
node16_random_add<unodb::mutex_db>/64_median                             77.9 us         77.9 us            9 items_per_second=10.7314M/s size=149.457k
node16_random_add<unodb::mutex_db>/64_stddev                            0.052 us        0.051 us            9 items_per_second=7.07896k/s size=0
node16_random_add<unodb::mutex_db>/512                                    689 us          689 us         1015 items_per_second=9.7997M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512                                    689 us          689 us         1015 items_per_second=9.79874M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512                                    690 us          689 us         1015 items_per_second=9.79717M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512                                    690 us          690 us         1015 items_per_second=9.78595M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512                                    690 us          689 us         1015 items_per_second=9.79708M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512                                    689 us          689 us         1015 items_per_second=9.79966M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512                                    690 us          690 us         1015 items_per_second=9.78694M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512                                    690 us          689 us         1015 items_per_second=9.79689M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512                                    691 us          691 us         1015 items_per_second=9.77973M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512_mean                               690 us          690 us            9 items_per_second=9.79354M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512_median                             690 us          689 us            9 items_per_second=9.79708M/s size=1.17603M
node16_random_add<unodb::mutex_db>/512_stddev                           0.515 us        0.517 us            9 items_per_second=7.34064k/s size=0
node16_random_add<unodb::mutex_db>/4096                                  7586 us         7585 us           93 items_per_second=7.12752M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096                                  7616 us         7615 us           93 items_per_second=7.10019M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096                                  7563 us         7562 us           93 items_per_second=7.14952M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096                                  7611 us         7610 us           93 items_per_second=7.10451M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096                                  7585 us         7584 us           93 items_per_second=7.12888M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096                                  7601 us         7600 us           93 items_per_second=7.1138M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096                                  7599 us         7598 us           93 items_per_second=7.11566M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096                                  7580 us         7579 us           93 items_per_second=7.13396M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096                                  7572 us         7571 us           93 items_per_second=7.14119M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096_mean                             7590 us         7589 us            9 items_per_second=7.12392M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096_median                           7586 us         7585 us            9 items_per_second=7.12752M/s size=9.41214M
node16_random_add<unodb::mutex_db>/4096_stddev                           17.8 us         17.7 us            9 items_per_second=16.5931k/s size=0
node16_random_add<unodb::mutex_db>/16383                                40027 us        40026 us           18 items_per_second=5.4027M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383                                39855 us        39854 us           18 items_per_second=5.42606M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383                                39524 us        39524 us           18 items_per_second=5.4714M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383                                39822 us        39821 us           18 items_per_second=5.43054M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383                                39829 us        39828 us           18 items_per_second=5.42958M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383                                39861 us        39858 us           18 items_per_second=5.42544M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383                                39373 us        39372 us           18 items_per_second=5.49248M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383                                39240 us        39238 us           18 items_per_second=5.5112M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383                                40116 us        40114 us           18 items_per_second=5.39086M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383_mean                           39739 us        39737 us            9 items_per_second=5.44225M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383_median                         39829 us        39828 us            9 items_per_second=5.42958M/s size=37.6469M
node16_random_add<unodb::mutex_db>/16383_stddev                           295 us          295 us            9 items_per_second=40.5824k/s size=0
minimal_node16_tree_full_scan<unodb::mutex_db>/10                        2.35 us         2.35 us       298113 items_per_second=21.3123M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10                        2.35 us         2.35 us       298113 items_per_second=21.3074M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10                        2.35 us         2.35 us       298113 items_per_second=21.2881M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10                        2.35 us         2.35 us       298113 items_per_second=21.3207M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10                        2.34 us         2.34 us       298113 items_per_second=21.3232M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10                        2.35 us         2.35 us       298113 items_per_second=21.2825M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10                        2.35 us         2.35 us       298113 items_per_second=21.2971M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10                        2.35 us         2.35 us       298113 items_per_second=21.3023M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10                        2.35 us         2.35 us       298113 items_per_second=21.3179M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10_mean                   2.35 us         2.35 us            9 items_per_second=21.3057M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10_median                 2.35 us         2.35 us            9 items_per_second=21.3074M/s size=7.43945k
minimal_node16_tree_full_scan<unodb::mutex_db>/10_stddev                0.002 us        0.002 us            9 items_per_second=14.4226k/s size=0
minimal_node16_tree_full_scan<unodb::mutex_db>/64                        17.6 us         17.6 us        39743 items_per_second=18.1768M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64                        17.7 us         17.7 us        39743 items_per_second=18.1261M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64                        17.6 us         17.6 us        39743 items_per_second=18.1752M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64                        17.6 us         17.6 us        39743 items_per_second=18.2007M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64                        17.6 us         17.6 us        39743 items_per_second=18.209M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64                        17.6 us         17.6 us        39743 items_per_second=18.1778M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64                        17.6 us         17.6 us        39743 items_per_second=18.2012M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64                        17.6 us         17.6 us        39743 items_per_second=18.1765M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64                        17.6 us         17.6 us        39743 items_per_second=18.1924M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64_mean                   17.6 us         17.6 us            9 items_per_second=18.1817M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64_median                 17.6 us         17.6 us            9 items_per_second=18.1778M/s size=47.6406k
minimal_node16_tree_full_scan<unodb::mutex_db>/64_stddev                0.024 us        0.024 us            9 items_per_second=24.4804k/s size=0
minimal_node16_tree_full_scan<unodb::mutex_db>/512                        161 us          161 us         4358 items_per_second=15.9437M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512                        160 us          160 us         4358 items_per_second=15.9762M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512                        161 us          161 us         4358 items_per_second=15.9398M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512                        160 us          160 us         4358 items_per_second=15.9856M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512                        160 us          160 us         4358 items_per_second=15.9806M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512                        160 us          160 us         4358 items_per_second=15.983M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512                        160 us          160 us         4358 items_per_second=15.9532M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512                        160 us          160 us         4358 items_per_second=15.9588M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512                        160 us          160 us         4358 items_per_second=15.982M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512_mean                   160 us          160 us            9 items_per_second=15.967M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512_median                 160 us          160 us            9 items_per_second=15.9762M/s size=382.438k
minimal_node16_tree_full_scan<unodb::mutex_db>/512_stddev               0.182 us        0.182 us            9 items_per_second=18.1623k/s size=0
minimal_node16_tree_full_scan<unodb::mutex_db>/4096                      1587 us         1587 us          442 items_per_second=12.9079M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096                      1582 us         1582 us          442 items_per_second=12.9418M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096                      1583 us         1583 us          442 items_per_second=12.9377M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096                      1583 us         1583 us          442 items_per_second=12.939M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096                      1583 us         1583 us          442 items_per_second=12.9396M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096                      1582 us         1582 us          442 items_per_second=12.9431M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096                      1583 us         1583 us          442 items_per_second=12.9369M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096                      1589 us         1589 us          442 items_per_second=12.8912M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096                      1584 us         1584 us          442 items_per_second=12.9272M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096_mean                 1584 us         1584 us            9 items_per_second=12.9294M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096_median               1583 us         1583 us            9 items_per_second=12.9377M/s size=2.98816M
minimal_node16_tree_full_scan<unodb::mutex_db>/4096_stddev               2.21 us         2.21 us            9 items_per_second=17.9902k/s size=0
minimal_node16_tree_full_scan<unodb::mutex_db>/16383                     7511 us         7511 us           93 items_per_second=10.9055M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383                     7512 us         7511 us           93 items_per_second=10.9053M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383                     7509 us         7509 us           93 items_per_second=10.909M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383                     7509 us         7509 us           93 items_per_second=10.9083M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383                     7510 us         7510 us           93 items_per_second=10.9069M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383                     7513 us         7513 us           93 items_per_second=10.9029M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383                     7519 us         7519 us           93 items_per_second=10.8945M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383                     7527 us         7527 us           93 items_per_second=10.8832M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383                     7518 us         7518 us           93 items_per_second=10.8964M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383_mean                7514 us         7514 us            9 items_per_second=10.9013M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383_median              7512 us         7511 us            9 items_per_second=10.9053M/s size=11.9524M
minimal_node16_tree_full_scan<unodb::mutex_db>/16383_stddev              5.81 us         5.85 us            9 items_per_second=8.47699k/s size=0
minimal_node16_tree_random_gets<unodb::mutex_db>/10                     0.524 us        0.526 us      1331153 items_per_second=1.90113M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10                     0.525 us        0.526 us      1331153 items_per_second=1.90015M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10                     0.525 us        0.526 us      1331153 items_per_second=1.90012M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10                     0.524 us        0.526 us      1331153 items_per_second=1.90134M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10                     0.525 us        0.527 us      1331153 items_per_second=1.89842M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10                     0.525 us        0.527 us      1331153 items_per_second=1.89843M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10                     0.525 us        0.527 us      1331153 items_per_second=1.89835M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10                     0.525 us        0.527 us      1331153 items_per_second=1.89841M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10                     0.524 us        0.526 us      1331153 items_per_second=1.90023M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10_mean                0.525 us        0.526 us            9 items_per_second=1.89962M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10_median              0.525 us        0.526 us            9 items_per_second=1.90012M/s size=7.43945k
minimal_node16_tree_random_gets<unodb::mutex_db>/10_stddev              0.000 us        0.000 us            9 items_per_second=1.22644k/s size=0
minimal_node16_tree_random_gets<unodb::mutex_db>/64                     0.538 us        0.539 us      1300064 items_per_second=1.85426M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64                     0.537 us        0.538 us      1300064 items_per_second=1.8576M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64                     0.537 us        0.538 us      1300064 items_per_second=1.85797M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64                     0.537 us        0.538 us      1300064 items_per_second=1.85797M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64                     0.538 us        0.539 us      1300064 items_per_second=1.85439M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64                     0.537 us        0.539 us      1300064 items_per_second=1.85674M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64                     0.537 us        0.539 us      1300064 items_per_second=1.8557M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64                     0.538 us        0.539 us      1300064 items_per_second=1.85486M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64                     0.537 us        0.539 us      1300064 items_per_second=1.8558M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64_mean                0.537 us        0.539 us            9 items_per_second=1.85614M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64_median              0.537 us        0.539 us            9 items_per_second=1.8558M/s size=47.6406k
minimal_node16_tree_random_gets<unodb::mutex_db>/64_stddev              0.000 us        0.000 us            9 items_per_second=1.4902k/s size=0
minimal_node16_tree_random_gets<unodb::mutex_db>/512                    0.552 us        0.553 us      1267693 items_per_second=1.80828M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512                    0.552 us        0.553 us      1267693 items_per_second=1.80722M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512                    0.551 us        0.552 us      1267693 items_per_second=1.81024M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512                    0.551 us        0.552 us      1267693 items_per_second=1.81118M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512                    0.551 us        0.553 us      1267693 items_per_second=1.80947M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512                    0.551 us        0.552 us      1267693 items_per_second=1.81064M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512                    0.552 us        0.553 us      1267693 items_per_second=1.80731M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512                    0.552 us        0.553 us      1267693 items_per_second=1.80817M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512                    0.551 us        0.552 us      1267693 items_per_second=1.81054M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512_mean               0.551 us        0.553 us            9 items_per_second=1.80923M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512_median             0.551 us        0.553 us            9 items_per_second=1.80947M/s size=382.438k
minimal_node16_tree_random_gets<unodb::mutex_db>/512_stddev             0.000 us        0.000 us            9 items_per_second=1.51404k/s size=0
minimal_node16_tree_random_gets<unodb::mutex_db>/4096                   0.591 us        0.592 us      1172406 items_per_second=1.68886M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096                   0.593 us        0.594 us      1172406 items_per_second=1.68317M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096                   0.591 us        0.592 us      1172406 items_per_second=1.68779M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096                   0.591 us        0.592 us      1172406 items_per_second=1.68806M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096                   0.592 us        0.594 us      1172406 items_per_second=1.68463M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096                   0.591 us        0.593 us      1172406 items_per_second=1.6873M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096                   0.590 us        0.592 us      1172406 items_per_second=1.68901M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096                   0.591 us        0.593 us      1172406 items_per_second=1.6864M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096                   0.591 us        0.592 us      1172406 items_per_second=1.6886M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096_mean              0.591 us        0.593 us            9 items_per_second=1.68709M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096_median            0.591 us        0.592 us            9 items_per_second=1.68779M/s size=2.98816M
minimal_node16_tree_random_gets<unodb::mutex_db>/4096_stddev            0.001 us        0.001 us            9 items_per_second=2.01606k/s size=0
minimal_node16_tree_random_gets<unodb::mutex_db>/16383                  0.655 us        0.660 us      1055607 items_per_second=1.51531M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383                  0.654 us        0.659 us      1055607 items_per_second=1.5177M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383                  0.653 us        0.658 us      1055607 items_per_second=1.51954M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383                  0.651 us        0.656 us      1055607 items_per_second=1.52406M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383                  0.654 us        0.659 us      1055607 items_per_second=1.5175M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383                  0.652 us        0.657 us      1055607 items_per_second=1.52285M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383                  0.651 us        0.656 us      1055607 items_per_second=1.5238M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383                  0.653 us        0.658 us      1055607 items_per_second=1.52044M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383                  0.653 us        0.658 us      1055607 items_per_second=1.51982M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383_mean             0.653 us        0.658 us            9 items_per_second=1.52011M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383_median           0.653 us        0.658 us            9 items_per_second=1.51982M/s size=11.9524M
minimal_node16_tree_random_gets<unodb::mutex_db>/16383_stddev           0.001 us        0.001 us            9 items_per_second=3.02142k/s size=0
full_node16_tree_full_scan<unodb::mutex_db>/64                           2.24 us         2.24 us       312796 items_per_second=28.6165M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64                           2.24 us         2.24 us       312796 items_per_second=28.6122M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64                           2.24 us         2.24 us       312796 items_per_second=28.6222M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64                           2.24 us         2.24 us       312796 items_per_second=28.5527M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64                           2.24 us         2.24 us       312796 items_per_second=28.5595M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64                           2.24 us         2.24 us       312796 items_per_second=28.5604M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64                           2.25 us         2.25 us       312796 items_per_second=28.4797M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64                           2.24 us         2.24 us       312796 items_per_second=28.5238M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64                           2.24 us         2.24 us       312796 items_per_second=28.5497M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64_mean                      2.24 us         2.24 us            9 items_per_second=28.5641M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64_median                    2.24 us         2.24 us            9 items_per_second=28.5595M/s size=7.9541k
full_node16_tree_full_scan<unodb::mutex_db>/64_stddev                   0.004 us        0.004 us            9 items_per_second=46.8368k/s size=0
full_node16_tree_full_scan<unodb::mutex_db>/512                          17.3 us         17.3 us        40500 items_per_second=29.6301M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512                          17.2 us         17.2 us        40500 items_per_second=29.7039M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512                          17.2 us         17.2 us        40500 items_per_second=29.7049M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512                          17.3 us         17.3 us        40500 items_per_second=29.656M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512                          17.3 us         17.3 us        40500 items_per_second=29.5586M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512                          17.3 us         17.3 us        40500 items_per_second=29.6377M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512                          17.3 us         17.3 us        40500 items_per_second=29.6783M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512                          17.3 us         17.3 us        40500 items_per_second=29.625M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512                          17.2 us         17.2 us        40500 items_per_second=29.6953M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512_mean                     17.3 us         17.3 us            9 items_per_second=29.6544M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512_median                   17.3 us         17.3 us            9 items_per_second=29.656M/s size=61.9697k
full_node16_tree_full_scan<unodb::mutex_db>/512_stddev                  0.028 us        0.028 us            9 items_per_second=47.6462k/s size=0
full_node16_tree_full_scan<unodb::mutex_db>/4096                          159 us          159 us         4402 items_per_second=25.7639M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096                          159 us          159 us         4402 items_per_second=25.7628M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096                          159 us          159 us         4402 items_per_second=25.7317M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096                          159 us          159 us         4402 items_per_second=25.7455M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096                          159 us          159 us         4402 items_per_second=25.7738M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096                          159 us          159 us         4402 items_per_second=25.7553M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096                          159 us          159 us         4402 items_per_second=25.7586M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096                          159 us          159 us         4402 items_per_second=25.7553M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096                          159 us          159 us         4402 items_per_second=25.7122M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096_mean                     159 us          159 us            9 items_per_second=25.751M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096_median                   159 us          159 us            9 items_per_second=25.7553M/s size=494.813k
full_node16_tree_full_scan<unodb::mutex_db>/4096_stddev                 0.116 us        0.116 us            9 items_per_second=18.8065k/s size=0
full_node16_tree_full_scan<unodb::mutex_db>/32768                        1269 us         1269 us          552 items_per_second=25.8276M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768                        1269 us         1269 us          552 items_per_second=25.8311M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768                        1269 us         1269 us          552 items_per_second=25.8312M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768                        1268 us         1268 us          552 items_per_second=25.8338M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768                        1268 us         1268 us          552 items_per_second=25.8331M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768                        1268 us         1268 us          552 items_per_second=25.8355M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768                        1269 us         1269 us          552 items_per_second=25.8253M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768                        1271 us         1271 us          552 items_per_second=25.78M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768                        1268 us         1268 us          552 items_per_second=25.8344M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768_mean                   1269 us         1269 us            9 items_per_second=25.8258M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768_median                 1269 us         1269 us            9 items_per_second=25.8312M/s size=3.86476M
full_node16_tree_full_scan<unodb::mutex_db>/32768_stddev                0.858 us        0.859 us            9 items_per_second=17.4644k/s size=0
full_node16_tree_full_scan<unodb::mutex_db>/246000                      12355 us        12355 us           57 items_per_second=19.9117M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000                      12352 us        12352 us           57 items_per_second=19.9163M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000                      12352 us        12352 us           57 items_per_second=19.9151M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000                      12350 us        12350 us           57 items_per_second=19.9184M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000                      12354 us        12354 us           57 items_per_second=19.9126M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000                      12372 us        12373 us           57 items_per_second=19.8828M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000                      12367 us        12367 us           57 items_per_second=19.8923M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000                      12384 us        12384 us           57 items_per_second=19.8648M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000                      12367 us        12367 us           57 items_per_second=19.8915M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000_mean                 12361 us        12361 us            9 items_per_second=19.9006M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000_median               12355 us        12355 us            9 items_per_second=19.9117M/s size=29.0128M
full_node16_tree_full_scan<unodb::mutex_db>/246000_stddev                11.6 us         11.6 us            9 items_per_second=18.699k/s size=0
full_node16_tree_random_gets<unodb::mutex_db>/64                         32.5 us         32.6 us        21498 items_per_second=1.96517M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64                         32.6 us         32.6 us        21498 items_per_second=1.96245M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64                         32.5 us         32.6 us        21498 items_per_second=1.96431M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64                         32.5 us         32.6 us        21498 items_per_second=1.96449M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64                         32.6 us         32.6 us        21498 items_per_second=1.96355M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64                         32.6 us         32.6 us        21498 items_per_second=1.96045M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64                         32.5 us         32.6 us        21498 items_per_second=1.96411M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64                         32.6 us         32.6 us        21498 items_per_second=1.96261M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64                         32.6 us         32.6 us        21498 items_per_second=1.9622M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64_mean                    32.6 us         32.6 us            9 items_per_second=1.96326M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64_median                  32.6 us         32.6 us            9 items_per_second=1.96355M/s size=7.9541k
full_node16_tree_random_gets<unodb::mutex_db>/64_stddev                 0.026 us        0.024 us            9 items_per_second=1.46435k/s size=0
full_node16_tree_random_gets<unodb::mutex_db>/512                         265 us          266 us         2633 items_per_second=1.92772M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512                         265 us          266 us         2633 items_per_second=1.92831M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512                         265 us          266 us         2633 items_per_second=1.92819M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512                         265 us          266 us         2633 items_per_second=1.92681M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512                         265 us          266 us         2633 items_per_second=1.92653M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512                         266 us          266 us         2633 items_per_second=1.92531M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512                         265 us          266 us         2633 items_per_second=1.92668M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512                         265 us          266 us         2633 items_per_second=1.92719M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512                         265 us          266 us         2633 items_per_second=1.92671M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512_mean                    265 us          266 us            9 items_per_second=1.92705M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512_median                  265 us          266 us            9 items_per_second=1.92681M/s size=61.9697k
full_node16_tree_random_gets<unodb::mutex_db>/512_stddev                0.145 us        0.129 us            9 items_per_second=932.972/s size=0
full_node16_tree_random_gets<unodb::mutex_db>/4096                       2185 us         2188 us          320 items_per_second=1.87223M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096                       2188 us         2191 us          320 items_per_second=1.86983M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096                       2192 us         2194 us          320 items_per_second=1.86663M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096                       2187 us         2189 us          320 items_per_second=1.87138M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096                       2187 us         2189 us          320 items_per_second=1.87136M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096                       2190 us         2192 us          320 items_per_second=1.8685M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096                       2186 us         2189 us          320 items_per_second=1.87142M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096                       2186 us         2188 us          320 items_per_second=1.87168M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096                       2186 us         2189 us          320 items_per_second=1.87159M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096_mean                  2187 us         2190 us            9 items_per_second=1.87051M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096_median                2187 us         2189 us            9 items_per_second=1.87138M/s size=494.813k
full_node16_tree_random_gets<unodb::mutex_db>/4096_stddev                2.21 us         2.17 us            9 items_per_second=1.84749k/s size=0
full_node16_tree_random_gets<unodb::mutex_db>/24600                     13434 us        13448 us           52 items_per_second=1.82924M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600                     13414 us        13434 us           52 items_per_second=1.83117M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600                     13422 us        13439 us           52 items_per_second=1.83054M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600                     13432 us        13449 us           52 items_per_second=1.82908M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600                     13427 us        13445 us           52 items_per_second=1.82963M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600                     13423 us        13440 us           52 items_per_second=1.83039M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600                     13421 us        13438 us           52 items_per_second=1.83057M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600                     13471 us        13487 us           52 items_per_second=1.82396M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600                     13457 us        13476 us           52 items_per_second=1.82541M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600_mean                13434 us        13451 us            9 items_per_second=1.82889M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600_median              13427 us        13445 us            9 items_per_second=1.82963M/s size=2.90157M
full_node16_tree_random_gets<unodb::mutex_db>/24600_stddev               18.5 us         18.4 us            9 items_per_second=2.50127k/s size=0
full_node16_tree_sequential_delete<unodb::mutex_db>/64                   3.98 us         3.98 us       175966 items_per_second=11.0417M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64                   3.98 us         3.98 us       175966 items_per_second=11.049M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64                   3.98 us         3.99 us       175966 items_per_second=11.0408M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64                   3.98 us         3.98 us       175966 items_per_second=11.0441M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64                   3.98 us         3.99 us       175966 items_per_second=11.041M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64                   3.98 us         3.98 us       175966 items_per_second=11.0579M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64                   3.97 us         3.97 us       175966 items_per_second=11.0757M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64                   3.97 us         3.97 us       175966 items_per_second=11.0932M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64                   3.98 us         3.98 us       175966 items_per_second=11.046M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64_mean              3.98 us         3.98 us            9 items_per_second=11.0544M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64_median            3.98 us         3.98 us            9 items_per_second=11.046M/s size=7.9541k
full_node16_tree_sequential_delete<unodb::mutex_db>/64_stddev           0.006 us        0.007 us            9 items_per_second=18.385k/s size=0
full_node16_tree_sequential_delete<unodb::mutex_db>/512                  9.37 us         9.32 us        74925 items_per_second=11.8021M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512                  9.36 us         9.31 us        74925 items_per_second=11.8098M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512                  9.37 us         9.31 us        74925 items_per_second=11.8092M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512                  9.44 us         9.39 us        74925 items_per_second=11.7114M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512                  9.43 us         9.38 us        74925 items_per_second=11.7309M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512                  9.35 us         9.30 us        74925 items_per_second=11.8249M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512                  9.34 us         9.30 us        74925 items_per_second=11.8309M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512                  9.34 us         9.30 us        74925 items_per_second=11.8311M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512                  9.35 us         9.30 us        74925 items_per_second=11.8273M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512_mean             9.37 us         9.32 us            9 items_per_second=11.7975M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512_median           9.36 us         9.31 us            9 items_per_second=11.8098M/s size=61.9697k
full_node16_tree_sequential_delete<unodb::mutex_db>/512_stddev          0.038 us        0.036 us            9 items_per_second=44.7876k/s size=0
full_node16_tree_sequential_delete<unodb::mutex_db>/4096                 24.9 us         24.7 us        28375 items_per_second=11.1488M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096                 24.8 us         24.7 us        28375 items_per_second=11.1549M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096                 24.9 us         24.7 us        28375 items_per_second=11.1305M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096                 24.9 us         24.7 us        28375 items_per_second=11.1533M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096                 24.8 us         24.6 us        28375 items_per_second=11.1676M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096                 24.9 us         24.7 us        28375 items_per_second=11.1554M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096                 24.8 us         24.6 us        28375 items_per_second=11.1569M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096                 25.0 us         24.8 us        28375 items_per_second=11.1063M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096                 24.8 us         24.6 us        28375 items_per_second=11.1601M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096_mean            24.9 us         24.7 us            9 items_per_second=11.1482M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096_median          24.9 us         24.7 us            9 items_per_second=11.1549M/s size=494.813k
full_node16_tree_sequential_delete<unodb::mutex_db>/4096_stddev         0.043 us        0.041 us            9 items_per_second=18.6652k/s size=0
full_node16_tree_sequential_delete<unodb::mutex_db>/32768                 120 us          120 us         5856 items_per_second=11.4809M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768                 120 us          120 us         5856 items_per_second=11.492M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768                 120 us          119 us         5856 items_per_second=11.5119M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768                 120 us          120 us         5856 items_per_second=11.4946M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768                 120 us          120 us         5856 items_per_second=11.4953M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768                 120 us          120 us         5856 items_per_second=11.4983M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768                 120 us          120 us         5856 items_per_second=11.5057M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768                 120 us          119 us         5856 items_per_second=11.5094M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768                 120 us          120 us         5856 items_per_second=11.5025M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768_mean            120 us          120 us            9 items_per_second=11.499M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768_median          120 us          120 us            9 items_per_second=11.4983M/s size=3.86476M
full_node16_tree_sequential_delete<unodb::mutex_db>/32768_stddev        0.095 us        0.100 us            9 items_per_second=9.62559k/s size=0
full_node16_tree_sequential_delete<unodb::mutex_db>/246000                595 us          591 us         1183 items_per_second=9.30432M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000                595 us          591 us         1183 items_per_second=9.30214M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000                595 us          591 us         1183 items_per_second=9.30001M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000                598 us          595 us         1183 items_per_second=9.24792M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000                598 us          595 us         1183 items_per_second=9.24458M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000                590 us          586 us         1183 items_per_second=9.38351M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000                592 us          588 us         1183 items_per_second=9.34981M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000                598 us          594 us         1183 items_per_second=9.2541M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000                596 us          592 us         1183 items_per_second=9.29024M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000_mean           595 us          592 us            9 items_per_second=9.2974M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000_median         595 us          591 us            9 items_per_second=9.30001M/s size=29.0128M
full_node16_tree_sequential_delete<unodb::mutex_db>/246000_stddev        2.94 us         2.96 us            9 items_per_second=46.6418k/s size=0
full_node16_tree_random_delete<unodb::mutex_db>/64                       3.97 us         3.97 us       176304 items_per_second=11.0919M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64                       3.93 us         3.93 us       176304 items_per_second=11.2013M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64                       3.97 us         3.97 us       176304 items_per_second=11.0827M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64                       3.97 us         3.96 us       176304 items_per_second=11.0993M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64                       3.97 us         3.96 us       176304 items_per_second=11.1004M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64                       3.98 us         3.98 us       176304 items_per_second=11.0502M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64                       3.97 us         3.97 us       176304 items_per_second=11.0838M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64                       3.98 us         3.98 us       176304 items_per_second=11.0549M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64                       3.99 us         3.99 us       176304 items_per_second=11.0403M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64_mean                  3.97 us         3.97 us            9 items_per_second=11.0894M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64_median                3.97 us         3.97 us            9 items_per_second=11.0838M/s size=7.9541k
full_node16_tree_random_delete<unodb::mutex_db>/64_stddev               0.018 us        0.017 us            9 items_per_second=47.3952k/s size=0
full_node16_tree_random_delete<unodb::mutex_db>/512                      9.35 us         9.30 us        75169 items_per_second=11.8342M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512                      9.35 us         9.30 us        75169 items_per_second=11.8331M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512                      9.36 us         9.31 us        75169 items_per_second=11.8188M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512                      9.36 us         9.30 us        75169 items_per_second=11.8246M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512                      9.36 us         9.30 us        75169 items_per_second=11.8262M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512                      9.36 us         9.30 us        75169 items_per_second=11.8231M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512                      9.38 us         9.32 us        75169 items_per_second=11.8063M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512                      9.37 us         9.31 us        75169 items_per_second=11.8142M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512                      9.35 us         9.29 us        75169 items_per_second=11.8407M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512_mean                 9.36 us         9.30 us            9 items_per_second=11.8246M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512_median               9.36 us         9.30 us            9 items_per_second=11.8246M/s size=61.9697k
full_node16_tree_random_delete<unodb::mutex_db>/512_stddev              0.009 us        0.008 us            9 items_per_second=10.634k/s size=0
full_node16_tree_random_delete<unodb::mutex_db>/4096                     25.0 us         24.7 us        28320 items_per_second=11.118M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096                     25.0 us         24.7 us        28320 items_per_second=11.1162M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096                     24.9 us         24.7 us        28320 items_per_second=11.128M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096                     25.0 us         24.7 us        28320 items_per_second=11.1149M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096                     25.0 us         24.7 us        28320 items_per_second=11.1114M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096                     25.0 us         24.7 us        28320 items_per_second=11.1167M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096                     24.9 us         24.7 us        28320 items_per_second=11.1239M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096                     25.0 us         24.8 us        28320 items_per_second=11.1008M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096                     24.9 us         24.7 us        28320 items_per_second=11.1261M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096_mean                25.0 us         24.7 us            9 items_per_second=11.1173M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096_median              25.0 us         24.7 us            9 items_per_second=11.1167M/s size=494.813k
full_node16_tree_random_delete<unodb::mutex_db>/4096_stddev             0.016 us        0.019 us            9 items_per_second=8.31241k/s size=0
full_node16_tree_random_delete<unodb::mutex_db>/32768                     126 us          126 us         5562 items_per_second=10.9252M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768                     126 us          126 us         5562 items_per_second=10.9162M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768                     126 us          126 us         5562 items_per_second=10.9253M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768                     127 us          126 us         5562 items_per_second=10.9018M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768                     127 us          126 us         5562 items_per_second=10.8992M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768                     127 us          126 us         5562 items_per_second=10.8844M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768                     127 us          126 us         5562 items_per_second=10.8907M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768                     126 us          126 us         5562 items_per_second=10.9123M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768                     127 us          126 us         5562 items_per_second=10.9052M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768_mean                127 us          126 us            9 items_per_second=10.9067M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768_median              127 us          126 us            9 items_per_second=10.9052M/s size=3.86476M
full_node16_tree_random_delete<unodb::mutex_db>/32768_stddev            0.166 us        0.166 us            9 items_per_second=14.3463k/s size=0
full_node16_tree_random_delete<unodb::mutex_db>/246000                   1017 us         1014 us          672 items_per_second=5.42338M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000                   1025 us         1022 us          672 items_per_second=5.3828M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000                   1024 us         1021 us          672 items_per_second=5.38892M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000                   1015 us         1011 us          672 items_per_second=5.43748M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000                   1022 us         1018 us          672 items_per_second=5.40102M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000                   1017 us         1014 us          672 items_per_second=5.42515M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000                   1013 us         1010 us          672 items_per_second=5.448M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000                   1016 us         1012 us          672 items_per_second=5.43293M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000                   1020 us         1017 us          672 items_per_second=5.40892M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000_mean              1019 us         1015 us            9 items_per_second=5.41651M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000_median            1017 us         1014 us            9 items_per_second=5.42338M/s size=29.0128M
full_node16_tree_random_delete<unodb::mutex_db>/246000_stddev            4.21 us         4.20 us            9 items_per_second=22.4116k/s size=0
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4                  1.44 us         1.43 us       489557 items_per_second=2.79547M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4                  1.44 us         1.43 us       489557 items_per_second=2.79355M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4                  1.44 us         1.43 us       489557 items_per_second=2.79549M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4                  1.44 us         1.43 us       489557 items_per_second=2.79394M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4                  1.44 us         1.43 us       489557 items_per_second=2.79314M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4                  1.44 us         1.43 us       489557 items_per_second=2.78942M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4                  1.44 us         1.43 us       489557 items_per_second=2.79042M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4                  1.44 us         1.43 us       489557 items_per_second=2.78807M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4                  1.44 us         1.43 us       489557 items_per_second=2.79186M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4_mean             1.44 us         1.43 us            9 items_per_second=2.79237M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4_median           1.44 us         1.43 us            9 items_per_second=2.79314M/s size=10.333k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4_stddev          0.001 us        0.001 us            9 items_per_second=2.62432k/s size=0
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8                  1.90 us         1.87 us       374279 items_per_second=4.26715M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8                  1.89 us         1.87 us       374279 items_per_second=4.26884M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8                  1.89 us         1.87 us       374279 items_per_second=4.2693M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8                  1.90 us         1.88 us       374279 items_per_second=4.25243M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8                  1.90 us         1.88 us       374279 items_per_second=4.26124M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8                  1.90 us         1.88 us       374279 items_per_second=4.2543M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8                  1.90 us         1.88 us       374279 items_per_second=4.25004M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8                  1.90 us         1.88 us       374279 items_per_second=4.25246M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8                  1.89 us         1.87 us       374279 items_per_second=4.27769M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8_mean             1.90 us         1.88 us            9 items_per_second=4.26149M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8_median           1.90 us         1.88 us            9 items_per_second=4.26124M/s size=20.3994k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/8_stddev          0.005 us        0.004 us            9 items_per_second=9.72163k/s size=0
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64                 8.84 us         8.77 us        79779 items_per_second=7.3007M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64                 8.84 us         8.76 us        79779 items_per_second=7.30312M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64                 8.85 us         8.77 us        79779 items_per_second=7.30106M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64                 8.87 us         8.78 us        79779 items_per_second=7.28652M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64                 8.87 us         8.78 us        79779 items_per_second=7.29019M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64                 8.84 us         8.76 us        79779 items_per_second=7.30819M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64                 8.82 us         8.75 us        79779 items_per_second=7.31633M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64                 8.82 us         8.75 us        79779 items_per_second=7.31773M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64                 8.83 us         8.74 us        79779 items_per_second=7.31901M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64_mean            8.84 us         8.76 us            9 items_per_second=7.30476M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64_median          8.84 us         8.76 us            9 items_per_second=7.30312M/s size=161.954k
shrink_node48_to_node16_sequentially<unodb::mutex_db>/64_stddev         0.018 us        0.014 us            9 items_per_second=11.6977k/s size=0
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512                69.2 us         69.0 us        10146 items_per_second=7.42225M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512                69.2 us         69.0 us        10146 items_per_second=7.42173M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512                69.2 us         69.0 us        10146 items_per_second=7.41899M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512                69.0 us         68.8 us        10146 items_per_second=7.44548M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512                69.0 us         68.8 us        10146 items_per_second=7.44542M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512                69.0 us         68.8 us        10146 items_per_second=7.43841M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512                69.0 us         68.8 us        10146 items_per_second=7.44144M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512                69.1 us         68.9 us        10146 items_per_second=7.43495M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512                68.9 us         68.7 us        10146 items_per_second=7.45082M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512_mean           69.0 us         68.9 us            9 items_per_second=7.4355M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512_median         69.0 us         68.8 us            9 items_per_second=7.43841M/s size=1.26364M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/512_stddev        0.110 us        0.109 us            9 items_per_second=11.804k/s size=0
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096                599 us          596 us         1174 items_per_second=6.87169M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096                599 us          596 us         1174 items_per_second=6.87016M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096                600 us          597 us         1174 items_per_second=6.86517M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096                598 us          595 us         1174 items_per_second=6.88558M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096                597 us          594 us         1174 items_per_second=6.89472M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096                597 us          594 us         1174 items_per_second=6.89355M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096                597 us          594 us         1174 items_per_second=6.89517M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096                597 us          594 us         1174 items_per_second=6.8938M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096                597 us          594 us         1174 items_per_second=6.89321M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096_mean           598 us          595 us            9 items_per_second=6.88478M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096_median         597 us          594 us            9 items_per_second=6.89321M/s size=10.1082M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/4096_stddev        1.06 us         1.06 us            9 items_per_second=12.2796k/s size=0
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383              3132 us         3130 us          223 items_per_second=5.23444M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383              3133 us         3130 us          223 items_per_second=5.23392M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383              3135 us         3132 us          223 items_per_second=5.23019M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383              3128 us         3126 us          223 items_per_second=5.24121M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383              3128 us         3126 us          223 items_per_second=5.2415M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383              3131 us         3129 us          223 items_per_second=5.23666M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383              3127 us         3124 us          223 items_per_second=5.24358M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383              3123 us         3121 us          223 items_per_second=5.2499M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383              3124 us         3122 us          223 items_per_second=5.2478M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383_mean         3129 us         3127 us            9 items_per_second=5.23991M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383_median       3128 us         3126 us            9 items_per_second=5.24121M/s size=40.4299M
shrink_node48_to_node16_sequentially<unodb::mutex_db>/16383_stddev       3.97 us         3.95 us            9 items_per_second=6.61927k/s size=0
shrink_node48_to_node16_randomly<unodb::mutex_db>/4                      1.50 us         1.49 us       470157 items_per_second=2.68719M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4                      1.50 us         1.49 us       470157 items_per_second=2.68488M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4                      1.50 us         1.49 us       470157 items_per_second=2.68759M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4                      1.50 us         1.49 us       470157 items_per_second=2.68835M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4                      1.50 us         1.49 us       470157 items_per_second=2.68806M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4                      1.49 us         1.49 us       470157 items_per_second=2.69215M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4                      1.49 us         1.49 us       470157 items_per_second=2.68871M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4                      1.50 us         1.49 us       470157 items_per_second=2.68884M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4                      1.50 us         1.49 us       470157 items_per_second=2.68974M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4_mean                 1.50 us         1.49 us            9 items_per_second=2.68839M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4_median               1.50 us         1.49 us            9 items_per_second=2.68835M/s size=10.1133k
shrink_node48_to_node16_randomly<unodb::mutex_db>/4_stddev              0.001 us        0.001 us            9 items_per_second=1.96178k/s size=0
shrink_node48_to_node16_randomly<unodb::mutex_db>/8                      2.03 us         2.00 us       349371 items_per_second=3.99149M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8                      2.03 us         2.00 us       349371 items_per_second=3.99288M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8                      2.03 us         2.00 us       349371 items_per_second=3.99297M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8                      2.03 us         2.00 us       349371 items_per_second=3.9927M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8                      2.03 us         2.01 us       349371 items_per_second=3.98655M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8                      2.03 us         2.00 us       349371 items_per_second=3.99459M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8                      2.03 us         2.00 us       349371 items_per_second=3.99792M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8                      2.03 us         2.00 us       349371 items_per_second=3.99754M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8                      2.03 us         2.00 us       349371 items_per_second=3.99153M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8_mean                 2.03 us         2.00 us            9 items_per_second=3.99313M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8_median               2.03 us         2.00 us            9 items_per_second=3.99288M/s size=20.2891k
shrink_node48_to_node16_randomly<unodb::mutex_db>/8_stddev              0.002 us        0.002 us            9 items_per_second=3.41525k/s size=0
shrink_node48_to_node16_randomly<unodb::mutex_db>/64                     9.39 us         9.31 us        75078 items_per_second=6.8743M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64                     9.40 us         9.32 us        75078 items_per_second=6.86962M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64                     9.39 us         9.31 us        75078 items_per_second=6.87099M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64                     9.39 us         9.30 us        75078 items_per_second=6.8822M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64                     9.39 us         9.30 us        75078 items_per_second=6.88058M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64                     9.38 us         9.30 us        75078 items_per_second=6.88419M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64                     9.38 us         9.30 us        75078 items_per_second=6.88314M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64                     9.37 us         9.29 us        75078 items_per_second=6.88827M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64                     9.36 us         9.28 us        75078 items_per_second=6.89721M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64_mean                9.38 us         9.30 us            9 items_per_second=6.88117M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64_median              9.39 us         9.30 us            9 items_per_second=6.8822M/s size=161.734k
shrink_node48_to_node16_randomly<unodb::mutex_db>/64_stddev             0.011 us        0.012 us            9 items_per_second=8.70563k/s size=0
shrink_node48_to_node16_randomly<unodb::mutex_db>/512                    73.1 us         72.7 us         9621 items_per_second=7.04001M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512                    73.1 us         72.8 us         9621 items_per_second=7.03492M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512                    73.1 us         72.7 us         9621 items_per_second=7.03899M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512                    73.3 us         72.9 us         9621 items_per_second=7.02567M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512                    73.3 us         72.9 us         9621 items_per_second=7.01968M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512                    73.5 us         73.1 us         9621 items_per_second=7.0007M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512                    73.5 us         73.1 us         9621 items_per_second=7.00339M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512                    73.5 us         73.1 us         9621 items_per_second=7.00453M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512                    73.5 us         73.1 us         9621 items_per_second=7.00314M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512_mean               73.3 us         72.9 us            9 items_per_second=7.019M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512_median             73.3 us         72.9 us            9 items_per_second=7.01968M/s size=1.26353M
shrink_node48_to_node16_randomly<unodb::mutex_db>/512_stddev            0.183 us        0.171 us            9 items_per_second=16.5042k/s size=0
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096                    623 us          620 us         1130 items_per_second=6.60565M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096                    623 us          620 us         1130 items_per_second=6.60513M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096                    624 us          620 us         1130 items_per_second=6.60196M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096                    623 us          620 us         1130 items_per_second=6.60476M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096                    624 us          620 us         1130 items_per_second=6.60191M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096                    625 us          622 us         1130 items_per_second=6.58976M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096                    624 us          621 us         1130 items_per_second=6.59473M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096                    625 us          621 us         1130 items_per_second=6.5929M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096                    624 us          621 us         1130 items_per_second=6.59835M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096_mean               624 us          621 us            9 items_per_second=6.59946M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096_median             624 us          620 us            9 items_per_second=6.60191M/s size=10.1081M
shrink_node48_to_node16_randomly<unodb::mutex_db>/4096_stddev           0.574 us        0.548 us            9 items_per_second=5.82536k/s size=0
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383                  3827 us         3824 us          183 items_per_second=4.28398M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383                  3825 us         3823 us          183 items_per_second=4.28577M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383                  3822 us         3820 us          183 items_per_second=4.28844M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383                  3818 us         3816 us          183 items_per_second=4.29309M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383                  3818 us         3816 us          183 items_per_second=4.29365M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383                  3822 us         3820 us          183 items_per_second=4.28819M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383                  3825 us         3823 us          183 items_per_second=4.28517M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383                  3820 us         3818 us          183 items_per_second=4.29125M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383                  3820 us         3818 us          183 items_per_second=4.29079M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383_mean             3822 us         3820 us            9 items_per_second=4.28893M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383_median           3822 us         3820 us            9 items_per_second=4.28844M/s size=40.4298M
shrink_node48_to_node16_randomly<unodb::mutex_db>/16383_stddev           3.16 us         3.12 us            9 items_per_second=3.49766k/s size=0
Comparing unodb::db to unodb::mutex_db (from ./micro_benchmark_node16)
Benchmark                                                                                            Time             CPU      Time Old      Time New       CPU Old       CPU New
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20                             +0.0945         +0.0941             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20                             +0.0945         +0.0944             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20                             +0.0914         +0.0939             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20                             +0.0846         +0.0876             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20                             +0.0869         +0.0885             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20                             +0.0875         +0.0895             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20                             +0.0857         +0.0884             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20                             +0.0929         +0.0942             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20                             +0.0904         +0.0912             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20_mean                        +0.0898         +0.0913             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20_median                      +0.0929         +0.0942             3             4             3             4
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/20_stddev                      +0.2568         +0.2113             0             0             0             0
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                             +0.1128         +0.1141             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                             +0.1116         +0.1131             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                             +0.1110         +0.1115             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                             +0.1087         +0.1086             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                             +0.1115         +0.1118             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                             +0.1062         +0.1074             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                             +0.1032         +0.1044             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                             +0.1018         +0.1025             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                             +0.1017         +0.1028             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64_mean                        +0.1076         +0.1085             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64_median                      +0.1070         +0.1074             9            10             9            10
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64_stddev                      +1.6545         +1.9363             0             0             0             0
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                            +0.1001         +0.1001            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                            +0.1008         +0.1008            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                            +0.0999         +0.0999            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                            +0.1001         +0.1001            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                            +0.0981         +0.0980            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                            +0.1020         +0.1019            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                            +0.1006         +0.1006            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                            +0.1006         +0.1006            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                            +0.1006         +0.1006            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512_mean                       +0.1003         +0.1003            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512_median                     +0.1001         +0.1001            68            75            68            75
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512_stddev                     -0.5103         -0.5209             0             0             0             0
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                           +0.1418         +0.1417           600           685           600           685
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                           +0.1430         +0.1430           600           686           600           686
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                           +0.1414         +0.1414           600           685           600           685
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                           +0.1460         +0.1460           600           687           599           687
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                           +0.1411         +0.1411           600           684           599           684
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                           +0.1419         +0.1419           599           685           599           684
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                           +0.1409         +0.1409           600           684           600           684
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                           +0.1413         +0.1413           600           684           599           684
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                           +0.1417         +0.1417           600           685           599           684
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_mean                      +0.1421         +0.1421           600           685           600           685
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_median                    +0.1415         +0.1414           600           685           599           684
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_stddev                    +2.4406         +2.4435             0             1             0             1
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                          +0.0756         +0.0756          3210          3452          3207          3450
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                          +0.0762         +0.0762          3213          3458          3211          3456
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                          +0.0734         +0.0735          3218          3454          3216          3452
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                          +0.0745         +0.0746          3217          3457          3215          3454
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                          +0.0746         +0.0746          3214          3454          3212          3451
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                          +0.0756         +0.0756          3215          3458          3213          3456
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                          +0.0753         +0.0753          3213          3455          3211          3452
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                          +0.0751         +0.0750          3211          3452          3209          3450
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                          +0.0749         +0.0748          3213          3453          3211          3451
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_mean                     +0.0750         +0.0750          3214          3455          3212          3453
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_median                   +0.0749         +0.0749          3213          3454          3211          3452
grow_node4_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_stddev                   -0.0870         -0.0650             3             2             3             2
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20                                 +0.0908         +0.0929             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20                                 +0.0887         +0.0905             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20                                 +0.0895         +0.0915             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20                                 +0.1008         +0.1037             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20                                 +0.1005         +0.1035             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20                                 +0.0977         +0.0997             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20                                 +0.0964         +0.0993             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20                                 +0.0995         +0.1027             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20                                 +0.1001         +0.1030             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20_mean                            +0.0960         +0.0985             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20_median                          +0.0969         +0.1001             4             4             4             4
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/20_stddev                          -0.6519         -0.6930             0             0             0             0
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                                 +0.1185         +0.1181             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                                 +0.1209         +0.1208             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                                 +0.1213         +0.1210             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                                 +0.1207         +0.1202             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                                 +0.1198         +0.1193             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                                 +0.1201         +0.1193             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                                 +0.1194         +0.1185             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                                 +0.1187         +0.1178             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                                 +0.1193         +0.1184             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64_mean                            +0.1199         +0.1193             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64_median                          +0.1202         +0.1194             9            10             9            10
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64_stddev                          +1.1175         +1.0755             0             0             0             0
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                                +0.1124         +0.1126            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                                +0.1138         +0.1140            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                                +0.1136         +0.1139            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                                +0.1132         +0.1135            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                                +0.1150         +0.1152            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                                +0.1138         +0.1141            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                                +0.1129         +0.1132            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                                +0.1131         +0.1134            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                                +0.1146         +0.1149            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512_mean                           +0.1136         +0.1139            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512_median                         +0.1136         +0.1139            72            80            72            80
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512_stddev                         +0.3156         +0.3232             0             0             0             0
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1242         +0.1243           650           731           650           730
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1250         +0.1250           651           732           650           732
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1242         +0.1242           650           731           650           731
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1240         +0.1240           650           731           650           730
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1246         +0.1246           650           731           650           731
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1238         +0.1239           650           730           650           730
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1235         +0.1235           651           731           650           731
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1230         +0.1231           651           731           650           730
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1233         +0.1234           650           731           650           730
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096_mean                          +0.1240         +0.1240           650           731           650           731
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096_median                        +0.1237         +0.1237           650           731           650           730
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096_stddev                        +0.3901         +0.4001             0             0             0             0
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                              +0.0928         +0.0929          3412          3729          3410          3726
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                              +0.0783         +0.0783          3419          3686          3416          3684
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                              +0.0909         +0.0909          3395          3704          3393          3701
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                              +0.0778         +0.0778          3432          3699          3430          3697
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                              +0.0844         +0.0845          3433          3723          3431          3721
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                              +0.0870         +0.0871          3409          3706          3407          3704
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                              +0.0826         +0.0827          3417          3700          3415          3697
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                              +0.0649         +0.0649          3463          3688          3461          3686
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                              +0.0788         +0.0788          3403          3671          3401          3668
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383_mean                         +0.0819         +0.0819          3420          3701          3418          3698
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383_median                       +0.0826         +0.0827          3417          3700          3415          3697
grow_node4_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383_stddev                       -0.1222         -0.1185            20            18            20            18
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10                                         +0.2243         +0.2249             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10                                         +0.2242         +0.2246             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10                                         +0.2230         +0.2236             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10                                         +0.2192         +0.2204             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10                                         +0.2191         +0.2203             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10                                         +0.2033         +0.2031             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10                                         +0.2036         +0.2033             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10                                         +0.2068         +0.2067             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10                                         +0.2071         +0.2065             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10_pvalue                                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10_mean                                    +0.2145         +0.2148             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10_median                                  +0.2182         +0.2194             9            11             9            11
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/10_stddev                                  +0.4438         +0.3478             0             0             0             0
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.2083         +0.2083            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.2088         +0.2087            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.2105         +0.2105            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.2081         +0.2082            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.2100         +0.2101            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.2067         +0.2065            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.2071         +0.2070            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.2066         +0.2065            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.2073         +0.2072            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_pvalue                                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_mean                                    +0.2081         +0.2081            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_median                                  +0.2075         +0.2074            63            76            63            76
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_stddev                                  +0.9829         +0.9388             0             0             0             0
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.2095         +0.2095           548           663           548           663
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.2059         +0.2060           549           662           549           662
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.2080         +0.2080           548           662           548           662
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.2082         +0.2083           549           663           549           663
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.2079         +0.2079           548           662           548           662
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.2069         +0.2070           548           662           548           661
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.2070         +0.2071           548           662           548           662
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.2075         +0.2075           548           662           548           662
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.2056         +0.2057           549           661           549           661
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_mean                                   +0.2074         +0.2074           548           662           548           662
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_median                                 +0.2075         +0.2075           548           662           548           662
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_stddev                                 +1.4624         +1.4941             0             1             0             1
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1938         +0.1939          5288          6313          5287          6312
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1934         +0.1935          5290          6313          5289          6312
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1939         +0.1939          5290          6315          5289          6314
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1968         +0.1969          5291          6332          5290          6332
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1933         +0.1934          5296          6319          5295          6318
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1943         +0.1943          5290          6318          5289          6317
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1971         +0.1972          5291          6334          5289          6333
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1933         +0.1934          5293          6315          5291          6315
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1933         +0.1933          5296          6319          5295          6319
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096_mean                                  +0.1943         +0.1944          5292          6320          5290          6319
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096_median                                +0.1942         +0.1943          5291          6318          5289          6317
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096_stddev                                +1.8971         +1.9173             3             8             3             8
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383                                      +0.0964         +0.0964         32229         35338         32228         35336
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383                                      +0.0958         +0.0958         32242         35332         32240         35329
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383                                      +0.0958         +0.0958         32236         35325         32234         35322
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383                                      +0.0961         +0.0961         32224         35321         32222         35319
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383                                      +0.0961         +0.0961         32213         35309         32212         35307
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383                                      +0.0961         +0.0961         32170         35262         32169         35259
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383                                      +0.0958         +0.0958         32174         35256         32171         35254
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383                                      +0.0956         +0.0956         32170         35246         32169         35244
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383                                      +0.0967         +0.0967         32187         35300         32185         35298
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                                0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383_mean                                 +0.0961         +0.0961         32205         35299         32203         35296
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383_median                               +0.0961         +0.0961         32213         35309         32212         35307
node16_sequential_add<[unodb::db vs. unodb::mutex_db]>/16383_stddev                               +0.1766         +0.1841            30            35            30            35
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10                                             +0.1780         +0.1797            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10                                             +0.1788         +0.1799            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10                                             +0.1784         +0.1800            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10                                             +0.1778         +0.1791            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10                                             +0.1775         +0.1789            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10                                             +0.1816         +0.1831            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10                                             +0.1803         +0.1816            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10                                             +0.1806         +0.1819            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10                                             +0.1784         +0.1800            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10_pvalue                                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10_mean                                        +0.1790         +0.1805            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10_median                                      +0.1799         +0.1813            10            12            10            12
node16_random_add<[unodb::db vs. unodb::mutex_db]>/10_stddev                                      +0.2236         +0.2514             0             0             0             0
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1787         +0.1790            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1777         +0.1781            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1761         +0.1764            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1810         +0.1812            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1803         +0.1806            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1785         +0.1788            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1808         +0.1810            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1790         +0.1793            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1783         +0.1786            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64_pvalue                                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64_mean                                        +0.1789         +0.1792            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64_median                                      +0.1792         +0.1795            66            78            66            78
node16_random_add<[unodb::db vs. unodb::mutex_db]>/64_stddev                                      -0.1896         -0.1936             0             0             0             0
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1946         +0.1947           577           689           577           689
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1940         +0.1941           577           689           577           689
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1950         +0.1950           577           690           577           689
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1953         +0.1954           578           690           577           690
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1951         +0.1952           577           690           577           689
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1949         +0.1950           577           689           577           689
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1961         +0.1961           577           690           577           690
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1952         +0.1953           577           690           577           689
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1963         +0.1964           577           691           577           691
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512_mean                                       +0.1952         +0.1952           577           690           577           690
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512_median                                     +0.1949         +0.1950           577           690           577           689
node16_random_add<[unodb::db vs. unodb::mutex_db]>/512_stddev                                     +1.1900         +1.2073             0             1             0             1
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.1613         +0.1614          6533          7586          6531          7585
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.1650         +0.1649          6538          7616          6537          7615
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.1584         +0.1584          6529          7563          6528          7562
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.1654         +0.1655          6531          7611          6529          7610
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.1602         +0.1603          6538          7585          6536          7584
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.1621         +0.1621          6541          7601          6540          7600
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.1626         +0.1626          6537          7599          6536          7598
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.1605         +0.1605          6532          7580          6530          7579
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.1583         +0.1584          6537          7572          6536          7571
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096_mean                                      +0.1615         +0.1616          6535          7590          6534          7589
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096_median                                    +0.1606         +0.1606          6537          7586          6536          7585
node16_random_add<[unodb::db vs. unodb::mutex_db]>/4096_stddev                                    +3.4805         +3.3785             4            18             4            18
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383                                          +0.1342         +0.1342         35292         40027         35290         40026
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383                                          +0.1016         +0.1016         36180         39855         36177         39854
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383                                          +0.1132         +0.1132         35506         39524         35504         39524
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383                                          +0.1044         +0.1044         36058         39822         36057         39821
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383                                          +0.1312         +0.1312         35209         39829         35207         39828
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383                                          +0.0863         +0.0863         36694         39861         36691         39858
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383                                          +0.0869         +0.0869         36227         39373         36223         39372
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383                                          +0.0994         +0.0994         35692         39240         35689         39238
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383                                          +0.0959         +0.0959         36605         40116         36603         40114
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383_mean                                     +0.1057         +0.1057         35940         39739         35938         39737
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383_median                                   +0.1046         +0.1046         36058         39829         36057         39828
node16_random_add<[unodb::db vs. unodb::mutex_db]>/16383_stddev                                   -0.4574         -0.4573           544           295           544           295
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10                                 +0.2958         +0.2958             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10                                 +0.2955         +0.2956             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10                                 +0.2987         +0.2987             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10                                 +0.2971         +0.2970             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10                                 +0.2971         +0.2971             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10                                 +0.2966         +0.2966             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10                                 +0.2989         +0.2989             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10                                 +0.2989         +0.2989             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10                                 +0.2979         +0.2979             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10_mean                            +0.2974         +0.2974             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10_median                          +0.2979         +0.2979             2             2             2             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/10_stddev                          -0.1588         -0.1582             0             0             0             0
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2541         +0.2542            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2574         +0.2574            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2541         +0.2541            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2506         +0.2506            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2491         +0.2491            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2546         +0.2546            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2540         +0.2540            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2551         +0.2551            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2549         +0.2549            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_mean                            +0.2538         +0.2538            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_median                          +0.2541         +0.2541            14            18            14            18
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_stddev                          +0.3958         +0.3919             0             0             0             0
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2149         +0.2150           132           161           132           161
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2126         +0.2126           132           160           132           160
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2152         +0.2152           132           161           132           161
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2116         +0.2116           132           160           132           160
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2121         +0.2121           132           160           132           160
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2124         +0.2124           132           160           132           160
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2148         +0.2148           132           160           132           160
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2127         +0.2127           132           160           132           160
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2116         +0.2116           132           160           132           160
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_mean                           +0.2131         +0.2131           132           160           132           160
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_median                         +0.2125         +0.2125           132           160           132           160
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_stddev                         +2.4495         +2.4367             0             0             0             0
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1593         +0.1594          1369          1587          1369          1587
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1551         +0.1551          1370          1582          1370          1582
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1562         +0.1562          1369          1583          1369          1583
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1566         +0.1566          1368          1583          1368          1583
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1557         +0.1557          1370          1583          1370          1583
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1558         +0.1558          1369          1582          1369          1582
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1569         +0.1569          1368          1583          1368          1583
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1598         +0.1598          1370          1589          1370          1589
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.1567         +0.1567          1370          1584          1370          1584
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_mean                          +0.1569         +0.1569          1369          1584          1369          1584
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_median                        +0.1562         +0.1562          1369          1583          1369          1583
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_stddev                        +2.5644         +2.5679             1             2             1             2
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383                              +0.1294         +0.1294          6651          7511          6651          7511
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383                              +0.1332         +0.1332          6629          7512          6629          7511
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383                              +0.1335         +0.1335          6625          7509          6625          7509
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383                              +0.1335         +0.1335          6625          7509          6625          7509
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383                              +0.1337         +0.1337          6625          7510          6625          7510
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383                              +0.1342         +0.1342          6624          7513          6624          7513
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383                              +0.1329         +0.1329          6637          7519          6637          7519
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383                              +0.1359         +0.1359          6626          7527          6626          7527
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383                              +0.1348         +0.1348          6625          7518          6625          7518
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383_mean                         +0.1335         +0.1335          6629          7514          6629          7514
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383_median                       +0.1339         +0.1338          6625          7512          6625          7511
minimal_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/16383_stddev                       -0.3487         -0.3472             9             6             9             6
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10                               +0.0179         +0.0181             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10                               +0.0172         +0.0174             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10                               +0.0168         +0.0168             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10                               +0.0157         +0.0159             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10                               +0.0181         +0.0183             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10                               +0.0188         +0.0195             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10                               +0.0235         +0.0243             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10                               +0.0280         +0.0290             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10                               +0.0259         +0.0268             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10_mean                          +0.0202         +0.0207             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10_median                        +0.0179         +0.0186             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/10_stddev                        -0.8404         -0.8501             0             0             0             0
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0275         +0.0268             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0246         +0.0243             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0259         +0.0256             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0252         +0.0250             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0270         +0.0269             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0259         +0.0257             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0266         +0.0263             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0257         +0.0254             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0258         +0.0255             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_mean                          +0.0260         +0.0257             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_median                        +0.0264         +0.0261             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_stddev                        +0.4149         +0.4370             0             0             0             0
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0267         +0.0260             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0268         +0.0261             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0258         +0.0255             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0245         +0.0239             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0272         +0.0268             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0257         +0.0253             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0273         +0.0269             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0259         +0.0256             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0247         +0.0244             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_mean                         +0.0261         +0.0256             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_median                       +0.0257         +0.0253             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_stddev                       +0.4175         +0.3279             0             0             0             0
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             +0.0247         +0.0236             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             +0.0289         +0.0279             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             +0.0255         +0.0246             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             +0.0235         +0.0226             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             +0.0257         +0.0252             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             +0.0254         +0.0247             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             +0.0243         +0.0237             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             +0.0249         +0.0242             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             +0.0246         +0.0237             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_mean                        +0.0253         +0.0245             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_median                      +0.0251         +0.0242             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_stddev                      +0.6463         +0.6808             0             0             0             0
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383                            +0.0290         +0.0246             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383                            +0.0270         +0.0226             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383                            +0.0263         +0.0220             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383                            +0.0199         +0.0149             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383                            +0.0275         +0.0231             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383                            +0.0235         +0.0190             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383                            +0.0156         +0.0106             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383                            +0.0184         +0.0134             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383                            +0.0181         +0.0133             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383_mean                       +0.0228         +0.0182             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383_median                     +0.0255         +0.0211             1             1             1             1
minimal_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/16383_stddev                     -0.4516         -0.4682             0             0             0             0
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                    +1.5241         +1.5241             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                    +1.5224         +1.5224             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                    +1.5227         +1.5227             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                    +1.5293         +1.5293             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                    +1.5298         +1.5299             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                    +1.5266         +1.5266             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                    +1.5338         +1.5338             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                    +1.5265         +1.5265             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                    +1.5294         +1.5294             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_pvalue                              0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_mean                               +1.5272         +1.5272             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_median                             +1.5282         +1.5282             1             2             1             2
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_stddev                             +4.4295         +4.4337             0             0             0             0
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.6132         +0.6132            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.6091         +0.6090            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.6068         +0.6068            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.6101         +0.6101            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.6136         +0.6136            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.6106         +0.6106            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.6073         +0.6073            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.6128         +0.6128            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.6064         +0.6064            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_pvalue                             0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_mean                              +0.6100         +0.6100            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_median                            +0.6096         +0.6096            11            17            11            17
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_stddev                            +2.0643         +2.0617             0             0             0             0
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.3604         +0.3604           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.3608         +0.3608           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.3637         +0.3637           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.3618         +0.3618           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.3600         +0.3599           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.3618         +0.3618           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.3624         +0.3624           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.3629         +0.3629           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.3653         +0.3653           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_mean                             +0.3621         +0.3621           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_median                           +0.3618         +0.3618           117           159           117           159
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_stddev                           +0.5992         +0.6027             0             0             0             0
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3429         +0.3429           945          1269           945          1269
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3425         +0.3425           945          1269           945          1269
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3427         +0.3427           945          1269           945          1269
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3423         +0.3423           945          1268           945          1268
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3425         +0.3425           945          1268           945          1268
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3400         +0.3400           947          1268           947          1268
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3429         +0.3429           945          1269           945          1269
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3453         +0.3453           945          1271           945          1271
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3388         +0.3388           947          1268           947          1268
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_mean                            +0.3422         +0.3422           945          1269           945          1269
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_median                          +0.3426         +0.3426           945          1269           945          1269
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_stddev                          -0.1073         -0.1047             1             1             1             1
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000                                +0.2530         +0.2530          9860         12355          9860         12355
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000                                +0.2533         +0.2533          9855         12352          9855         12352
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000                                +0.2533         +0.2533          9856         12352          9856         12352
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000                                +0.2492         +0.2492          9886         12350          9886         12350
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000                                +0.2533         +0.2534          9857         12354          9857         12354
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000                                +0.2553         +0.2553          9856         12372          9856         12373
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000                                +0.2541         +0.2541          9861         12367          9861         12367
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000                                +0.2535         +0.2535          9879         12384          9879         12384
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000                                +0.2550         +0.2550          9854         12367          9855         12367
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000_mean                           +0.2533         +0.2534          9863         12361          9863         12361
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000_median                         +0.2534         +0.2534          9857         12355          9857         12355
full_node16_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/246000_stddev                         -0.0091         -0.0044            12            12            12            12
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0355         +0.0339            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0378         +0.0364            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0358         +0.0346            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0365         +0.0353            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0363         +0.0351            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0385         +0.0371            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0361         +0.0349            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0369         +0.0357            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                                  +0.0374         +0.0363            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_mean                             +0.0367         +0.0355            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_median                           +0.0364         +0.0353            31            33            31            33
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_stddev                           +1.4670         +1.3082             0             0             0             0
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0298         +0.0284           258           265           258           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0272         +0.0259           258           265           259           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0284         +0.0270           258           265           259           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0292         +0.0278           258           265           259           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0288         +0.0273           258           265           259           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0309         +0.0294           258           266           258           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0306         +0.0292           258           265           258           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0290         +0.0278           258           265           258           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 +0.0295         +0.0281           258           265           258           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_mean                            +0.0293         +0.0279           258           265           258           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_median                          +0.0293         +0.0280           258           265           258           266
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_stddev                          -0.2797         -0.3517             0             0             0             0
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0285         +0.0270          2124          2185          2130          2188
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0301         +0.0284          2124          2188          2130          2191
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0320         +0.0302          2124          2192          2130          2194
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0286         +0.0267          2126          2187          2132          2189
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0291         +0.0273          2125          2187          2131          2189
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0307         +0.0290          2125          2190          2130          2192
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0292         +0.0274          2124          2186          2130          2189
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0289         +0.0271          2125          2186          2131          2188
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0291         +0.0273          2125          2186          2130          2189
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_mean                           +0.0296         +0.0278          2125          2187          2131          2190
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_median                         +0.0292         +0.0274          2125          2187          2130          2189
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_stddev                         +3.6758         +3.0306             0             2             1             2
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600                               +0.0284         +0.0268         13063         13434         13098         13448
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600                               +0.0277         +0.0267         13053         13414         13085         13434
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600                               +0.0283         +0.0270         13053         13422         13086         13439
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600                               +0.0300         +0.0287         13042         13432         13074         13449
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600                               +0.0287         +0.0275         13053         13427         13085         13445
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600                               +0.0286         +0.0274         13050         13423         13082         13440
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600                               +0.0285         +0.0273         13049         13421         13081         13438
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600                               +0.0323         +0.0312         13049         13471         13080         13487
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600                               +0.0321         +0.0311         13039         13457         13070         13476
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600_mean                          +0.0294         +0.0282         13050         13434         13082         13451
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600_median                        +0.0289         +0.0278         13050         13427         13082         13445
full_node16_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/24600_stddev                        +1.6285         +1.3060             7            18             8            18
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64                            +0.1801         +0.1807             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64                            +0.1809         +0.1816             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64                            +0.1786         +0.1798             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64                            +0.1683         +0.1710             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64                            +0.1688         +0.1712             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64                            +0.1624         +0.1634             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64                            +0.1613         +0.1617             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64                            +0.1648         +0.1656             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64                            +0.1633         +0.1633             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64_mean                       +0.1698         +0.1709             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64_median                     +0.1683         +0.1707             3             4             3             4
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/64_stddev                     -0.7092         -0.6798             0             0             0             0
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.1769         +0.1777             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.1776         +0.1781             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.1776         +0.1781             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.1717         +0.1727             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.1703         +0.1713             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.1703         +0.1701             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.1685         +0.1686             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.1684         +0.1687             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.1687         +0.1689             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_mean                      +0.1722         +0.1727             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_median                    +0.1713         +0.1708             8             9             8             9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_stddev                    -0.0483         -0.0733             0             0             0             0
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1752         +0.1740            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1735         +0.1726            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1733         +0.1733            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1689         +0.1673            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1683         +0.1667            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1786         +0.1784            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1780         +0.1780            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1792         +0.1784            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1731         +0.1716            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_mean                     +0.1742         +0.1734            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_median                   +0.1737         +0.1726            21            25            21            25
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_stddev                   -0.2926         -0.4047             0             0             0             0
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.1800         +0.1788           102           120           102           120
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.1801         +0.1788           102           120           101           120
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.1744         +0.1730           102           120           102           119
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.1806         +0.1794           102           120           101           120
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.1807         +0.1794           102           120           101           120
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.1783         +0.1774           102           120           102           120
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.1773         +0.1764           102           120           102           120
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.1795         +0.1784           102           120           101           119
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.1802         +0.1789           102           120           101           120
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_mean                    +0.1790         +0.1778           102           120           102           120
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_median                  +0.1797         +0.1782           102           120           101           120
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_stddev                  -0.3111         -0.2971             0             0             0             0
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000                        +0.1403         +0.1377           521           595           520           591
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000                        +0.1406         +0.1381           521           595           520           591
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000                        +0.1446         +0.1421           520           595           518           591
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000                        +0.1565         +0.1540           517           598           515           595
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000                        +0.1566         +0.1542           517           598           515           595
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000                        +0.1372         +0.1346           519           590           517           586
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000                        +0.1422         +0.1396           518           592           516           588
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000                        +0.1607         +0.1581           515           598           513           594
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000                        +0.1563         +0.1536           515           596           513           592
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000_pvalue                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000_mean                   +0.1483         +0.1457           518           595           516           592
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000_median                 +0.1482         +0.1457           518           595           516           591
full_node16_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/246000_stddev                 +0.2454         +0.2601             2             3             2             3
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64                                +0.2094         +0.2114             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64                                +0.1971         +0.1998             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64                                +0.2122         +0.2138             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64                                +0.2174         +0.2174             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64                                +0.2163         +0.2163             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64                                +0.2157         +0.2168             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64                                +0.2099         +0.2120             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64                                +0.2106         +0.2124             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64                                +0.2162         +0.2174             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64_mean                           +0.2116         +0.2130             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64_median                         +0.2113         +0.2126             3             4             3             4
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/64_stddev                         +0.9326         +1.0364             0             0             0             0
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.1922         +0.1921             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.1924         +0.1927             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.1921         +0.1928             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.1912         +0.1912             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.1912         +0.1912             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.1925         +0.1921             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.1944         +0.1939             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.1938         +0.1934             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.1915         +0.1910             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_mean                          +0.1924         +0.1923             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_median                        +0.1926         +0.1922             8             9             8             9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_stddev                        +0.5420         +0.6703             0             0             0             0
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1904         +0.1908            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1911         +0.1914            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1886         +0.1889            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1911         +0.1916            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1917         +0.1922            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1914         +0.1918            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1896         +0.1901            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1908         +0.1916            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1889         +0.1896            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_mean                         +0.1904         +0.1909            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_median                       +0.1905         +0.1910            21            25            21            25
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_stddev                       +0.2897         +0.6394             0             0             0             0
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1691         +0.1712           108           126           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1705         +0.1727           108           126           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1709         +0.1728           108           126           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1712         +0.1734           108           127           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1702         +0.1725           108           127           108           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1755         +0.1777           108           127           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1761         +0.1783           108           127           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1732         +0.1755           108           126           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1740         +0.1763           108           127           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_mean                        +0.1723         +0.1745           108           127           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_median                      +0.1731         +0.1750           108           127           107           126
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_stddev                      +0.0535         +0.0693             0             0             0             0
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000                            +0.0640         +0.0643           956          1017           953          1014
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000                            +0.0789         +0.0792           950          1025           947          1022
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000                            +0.0839         +0.0842           945          1024           941          1021
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000                            +0.0776         +0.0780           942          1015           938          1011
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000                            +0.0713         +0.0716           954          1022           950          1018
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000                            +0.0743         +0.0747           947          1017           943          1014
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000                            +0.0728         +0.0733           944          1013           941          1010
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000                            +0.0703         +0.0706           949          1016           946          1012
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000                            +0.0679         +0.0684           955          1020           952          1017
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000_mean                       +0.0734         +0.0738           949          1019           946          1015
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000_median                     +0.0722         +0.0725           949          1017           946          1014
full_node16_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/246000_stddev                     -0.1850         -0.1861             5             4             5             4
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4                           +0.0691         +0.0654             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4                           +0.0696         +0.0663             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4                           +0.0677         +0.0650             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4                           +0.0737         +0.0697             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4                           +0.0726         +0.0682             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4                           +0.0756         +0.0727             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4                           +0.0717         +0.0690             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4                           +0.0706         +0.0701             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4                           +0.0679         +0.0676             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4_mean                      +0.0709         +0.0682             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4_median                    +0.0710         +0.0679             1             1             1             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4_stddev                    -0.7191         -0.4019             0             0             0             0
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8                           +0.0898         +0.0907             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8                           +0.0906         +0.0922             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8                           +0.0895         +0.0915             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8                           +0.0892         +0.0926             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8                           +0.0867         +0.0908             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8                           +0.0899         +0.0938             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8                           +0.0948         +0.0969             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8                           +0.0945         +0.0967             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8                           +0.0863         +0.0887             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8_mean                      +0.0902         +0.0926             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8_median                    +0.0917         +0.0929             2             2             2             2
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/8_stddev                    +0.1308         +0.8474             0             0             0             0
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                          +0.1200         +0.1167             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                          +0.1206         +0.1173             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                          +0.1219         +0.1184             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                          +0.1285         +0.1240             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                          +0.1294         +0.1246             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                          +0.1174         +0.1159             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                          +0.1200         +0.1183             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                          +0.1204         +0.1192             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64                          +0.1214         +0.1186             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64_mean                     +0.1222         +0.1192             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64_median                   +0.1223         +0.1203             8             9             8             9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/64_stddev                   +0.0367         -0.1501             0             0             0             0
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                         +0.0831         +0.0845            64            69            64            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                         +0.0842         +0.0854            64            69            64            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                         +0.0841         +0.0854            64            69            64            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                         +0.0833         +0.0846            64            69            63            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                         +0.0838         +0.0851            64            69            63            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                         +0.0965         +0.0978            63            69            63            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                         +0.0944         +0.0957            63            69            63            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                         +0.0964         +0.0977            63            69            63            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512                         +0.0960         +0.0973            63            69            63            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512_pvalue                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512_mean                    +0.0890         +0.0904            63            69            63            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512_median                  +0.0849         +0.0861            64            69            63            69
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/512_stddev                  -0.7443         -0.7435             0             0             0             0
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                        +0.0992         +0.0997           545           599           542           596
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1009         +0.1013           545           599           541           596
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                        +0.1021         +0.1026           544           600           541           597
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                        +0.0965         +0.0970           545           598           542           595
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                        +0.0963         +0.0966           545           597           542           594
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                        +0.0967         +0.0971           545           597           542           594
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                        +0.0971         +0.0976           544           597           541           594
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                        +0.0983         +0.0987           544           597           541           594
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                        +0.0975         +0.0980           544           597           541           594
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_mean                   +0.0983         +0.0987           545           598           541           595
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_median                 +0.0972         +0.0976           545           597           541           594
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_stddev                 +1.1603         +1.3040             0             1             0             1
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                       +0.0696         +0.0697          2928          3132          2926          3130
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                       +0.0710         +0.0710          2925          3133          2923          3130
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                       +0.0733         +0.0733          2921          3135          2919          3132
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                       +0.0699         +0.0699          2924          3128          2922          3126
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                       +0.0705         +0.0705          2922          3128          2920          3126
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                       +0.0719         +0.0720          2921          3131          2918          3129
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                       +0.0690         +0.0690          2925          3127          2923          3124
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                       +0.0677         +0.0678          2925          3123          2923          3121
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383                       +0.0681         +0.0681          2925          3124          2923          3122
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_mean                  +0.0701         +0.0701          2924          3129          2922          3127
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_median                +0.0695         +0.0695          2925          3128          2923          3126
shrink_node48_to_node16_sequentially<[unodb::db vs. unodb::mutex_db]>/16383_stddev                +0.6504         +0.6409             2             4             2             4
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4                               +0.0568         +0.0596             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4                               +0.0521         +0.0545             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4                               +0.0467         +0.0492             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4                               +0.0514         +0.0512             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4                               +0.0508         +0.0514             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4                               +0.0486         +0.0511             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4                               +0.0499         +0.0527             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4                               +0.0494         +0.0508             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4                               +0.0528         +0.0532             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4_mean                          +0.0509         +0.0526             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4_median                        +0.0500         +0.0526             1             1             1             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4_stddev                        -0.6499         -0.7159             0             0             0             0
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8                               +0.0986         +0.0991             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8                               +0.1015         +0.0995             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8                               +0.1011         +0.0989             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8                               +0.1014         +0.0996             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8                               +0.1018         +0.1007             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8                               +0.1037         +0.1017             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8                               +0.1039         +0.1016             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8                               +0.1023         +0.1014             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8                               +0.1081         +0.1058             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8_mean                          +0.1025         +0.1009             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8_median                        +0.1019         +0.0995             2             2             2             2
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/8_stddev                        -0.5311         -0.5700             0             0             0             0
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                              +0.0941         +0.0926             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                              +0.0939         +0.0921             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                              +0.0952         +0.0935             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                              +0.0926         +0.0910             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                              +0.0925         +0.0907             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                              +0.0945         +0.0926             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                              +0.0932         +0.0919             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                              +0.0925         +0.0915             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64                              +0.0921         +0.0905             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64_mean                         +0.0934         +0.0918             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64_median                       +0.0941         +0.0917             9             9             9             9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/64_stddev                       +0.3239         +0.4849             0             0             0             0
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                             +0.0964         +0.0945            67            73            66            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                             +0.0966         +0.0947            67            73            66            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                             +0.0957         +0.0939            67            73            66            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                             +0.0990         +0.0965            67            73            66            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                             +0.0981         +0.0956            67            73            67            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                             +0.1029         +0.1007            67            74            66            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                             +0.1018         +0.0996            67            74            66            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                             +0.1010         +0.0987            67            73            67            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512                             +0.1004         +0.0982            67            74            67            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512_mean                        +0.0991         +0.0969            67            73            66            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512_median                      +0.0993         +0.0971            67            73            66            73
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/512_stddev                      +2.7809         +2.5678             0             0             0             0
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1002         +0.1009           567           623           563           620
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1005         +0.1012           566           623           563           620
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1003         +0.1011           567           624           563           620
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1022         +0.1029           566           623           562           620
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1028         +0.1036           565           624           562           620
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1051         +0.1056           565           625           562           622
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1032         +0.1038           566           624           563           621
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1031         +0.1037           566           625           563           621
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096                            +0.1035         +0.1041           565           624           562           621
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096_mean                       +0.1023         +0.1030           566           624           563           621
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096_median                     +0.1020         +0.1026           566           624           563           620
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/4096_stddev                     +0.1163         +0.1094             1             1             0             1
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                           +0.0558         +0.0558          3624          3827          3622          3824
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                           +0.0551         +0.0551          3625          3825          3623          3823
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                           +0.0537         +0.0538          3627          3822          3625          3820
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                           +0.0530         +0.0531          3626          3818          3624          3816
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                           +0.0534         +0.0534          3624          3818          3622          3816
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                           +0.0534         +0.0535          3628          3822          3626          3820
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                           +0.0543         +0.0543          3628          3825          3626          3823
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                           +0.0548         +0.0549          3621          3820          3619          3818
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383                           +0.0541         +0.0541          3624          3820          3622          3818
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383_mean                      +0.0542         +0.0542          3625          3822          3623          3820
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383_median                    +0.0544         +0.0545          3625          3822          3623          3820
shrink_node48_to_node16_randomly<[unodb::db vs. unodb::mutex_db]>/16383_stddev                    +0.3651         +0.3358             2             3             2             3
````
</details>

<details>
<summary>micro_benchmark_node48 unodb::db unodb::mutex_db --benchmark_repetitions=9</summary>

````
$ python3 ../../3rd_party/benchmark/tools/compare.py filters ./micro_benchmark_node48 unodb::db unodb::mutex_db --benchmark_repetitions=9
RUNNING: ./micro_benchmark_node48 --benchmark_repetitions=9 --benchmark_filter=unodb::db --benchmark_out=/tmp/tmpnutg0854
2021-03-08T09:53:13+01:00
Running ./micro_benchmark_node48
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 0.00, 0.01, 0.02
-----------------------------------------------------------------------------------------------------------------------
Benchmark                                                             Time             CPU   Iterations UserCounters...
-----------------------------------------------------------------------------------------------------------------------
grow_node16_to_node48_sequentially<unodb::db>/8                    2.02 us         2.01 us       347853 items_per_second=3.97277M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8                    2.02 us         2.01 us       347853 items_per_second=3.97115M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8                    2.01 us         2.01 us       347853 items_per_second=3.98148M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8                    2.02 us         2.02 us       347853 items_per_second=3.96986M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8                    2.02 us         2.02 us       347853 items_per_second=3.96504M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8                    2.02 us         2.02 us       347853 items_per_second=3.95994M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8                    2.02 us         2.02 us       347853 items_per_second=3.96568M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8                    2.02 us         2.02 us       347853 items_per_second=3.96125M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8                    2.02 us         2.02 us       347853 items_per_second=3.95804M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8_mean               2.02 us         2.02 us            9 items_per_second=3.96725M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8_median             2.02 us         2.02 us            9 items_per_second=3.96568M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::db>/8_stddev            0.003 us        0.004 us            9 items_per_second=7.38928k/s size=0
grow_node16_to_node48_sequentially<unodb::db>/64                   9.89 us         9.85 us        71001 items_per_second=6.49467M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64                   9.89 us         9.86 us        71001 items_per_second=6.49271M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64                   9.87 us         9.83 us        71001 items_per_second=6.50826M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64                   9.88 us         9.85 us        71001 items_per_second=6.49833M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64                   9.86 us         9.83 us        71001 items_per_second=6.51007M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64                   9.80 us         9.76 us        71001 items_per_second=6.55999M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64                   9.74 us         9.70 us        71001 items_per_second=6.59786M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64                   9.72 us         9.69 us        71001 items_per_second=6.60684M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64                   9.69 us         9.66 us        71001 items_per_second=6.62684M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64_mean              9.82 us         9.78 us            9 items_per_second=6.54395M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64_median            9.86 us         9.83 us            9 items_per_second=6.51007M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::db>/64_stddev           0.080 us        0.081 us            9 items_per_second=54.2515k/s size=0
grow_node16_to_node48_sequentially<unodb::db>/512                  77.9 us         77.6 us         9016 items_per_second=6.59448M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512                  77.9 us         77.6 us         9016 items_per_second=6.59571M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512                  77.9 us         77.6 us         9016 items_per_second=6.59489M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512                  78.0 us         77.7 us         9016 items_per_second=6.58575M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512                  77.9 us         77.6 us         9016 items_per_second=6.59697M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512                  77.8 us         77.5 us         9016 items_per_second=6.60728M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512                  77.7 us         77.4 us         9016 items_per_second=6.61627M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512                  77.9 us         77.6 us         9016 items_per_second=6.59527M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512                  77.9 us         77.6 us         9016 items_per_second=6.5968M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512_mean             77.9 us         77.6 us            9 items_per_second=6.59816M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512_median           77.9 us         77.6 us            9 items_per_second=6.59571M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::db>/512_stddev          0.110 us        0.102 us            9 items_per_second=8.71079k/s size=0
grow_node16_to_node48_sequentially<unodb::db>/4096                  693 us          690 us         1014 items_per_second=5.93947M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096                  694 us          690 us         1014 items_per_second=5.93323M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096                  693 us          690 us         1014 items_per_second=5.93628M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096                  693 us          690 us         1014 items_per_second=5.93896M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096                  693 us          689 us         1014 items_per_second=5.94257M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096                  694 us          691 us         1014 items_per_second=5.93101M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096                  694 us          691 us         1014 items_per_second=5.92886M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096                  694 us          691 us         1014 items_per_second=5.92969M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096                  695 us          691 us         1014 items_per_second=5.92602M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096_mean             694 us          690 us            9 items_per_second=5.93401M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096_median           694 us          690 us            9 items_per_second=5.93323M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::db>/4096_stddev         0.685 us        0.652 us            9 items_per_second=5.60541k/s size=0
grow_node16_to_node48_sequentially<unodb::db>/8192                 1798 us         1796 us          390 items_per_second=4.56011M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192                 1797 us         1795 us          390 items_per_second=4.56304M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192                 1795 us         1794 us          390 items_per_second=4.56633M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192                 1796 us         1795 us          390 items_per_second=4.56469M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192                 1797 us         1795 us          390 items_per_second=4.56273M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192                 1797 us         1796 us          390 items_per_second=4.56136M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192                 1795 us         1794 us          390 items_per_second=4.56711M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192                 1796 us         1794 us          390 items_per_second=4.56571M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192                 1797 us         1796 us          390 items_per_second=4.56094M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192_mean            1796 us         1795 us            9 items_per_second=4.56356M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192_median          1797 us         1795 us            9 items_per_second=4.56304M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::db>/8192_stddev         0.970 us        0.990 us            9 items_per_second=2.51726k/s size=0
grow_node16_to_node48_randomly<unodb::db>/8                        2.09 us         2.09 us       334043 items_per_second=3.82745M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8                        2.10 us         2.09 us       334043 items_per_second=3.82376M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8                        2.09 us         2.09 us       334043 items_per_second=3.83291M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8                        2.10 us         2.09 us       334043 items_per_second=3.82709M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8                        2.09 us         2.09 us       334043 items_per_second=3.83639M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8                        2.10 us         2.09 us       334043 items_per_second=3.82328M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8                        2.10 us         2.09 us       334043 items_per_second=3.82648M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8                        2.10 us         2.09 us       334043 items_per_second=3.82935M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8                        2.11 us         2.11 us       334043 items_per_second=3.793M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8_mean                   2.10 us         2.09 us            9 items_per_second=3.82441M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8_median                 2.10 us         2.09 us            9 items_per_second=3.82709M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::db>/8_stddev                0.007 us        0.007 us            9 items_per_second=12.4961k/s size=0
grow_node16_to_node48_randomly<unodb::db>/64                       10.2 us         10.1 us        68937 items_per_second=6.30607M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64                       10.3 us         10.2 us        68937 items_per_second=6.25753M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64                       10.2 us         10.2 us        68937 items_per_second=6.30022M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64                       10.2 us         10.2 us        68937 items_per_second=6.29272M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64                       10.2 us         10.2 us        68937 items_per_second=6.29487M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64                       10.2 us         10.1 us        68937 items_per_second=6.30668M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64                       10.2 us         10.2 us        68937 items_per_second=6.29716M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64                       10.2 us         10.1 us        68937 items_per_second=6.31219M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64                       10.2 us         10.1 us        68937 items_per_second=6.30924M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64_mean                  10.2 us         10.2 us            9 items_per_second=6.29741M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64_median                10.2 us         10.2 us            9 items_per_second=6.30022M/s size=161.734k
grow_node16_to_node48_randomly<unodb::db>/64_stddev               0.028 us        0.027 us            9 items_per_second=16.3776k/s size=0
grow_node16_to_node48_randomly<unodb::db>/512                      81.1 us         80.9 us         8663 items_per_second=6.32996M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512                      81.1 us         80.9 us         8663 items_per_second=6.32991M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512                      81.3 us         81.0 us         8663 items_per_second=6.3194M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512                      81.1 us         80.9 us         8663 items_per_second=6.33113M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512                      81.1 us         80.9 us         8663 items_per_second=6.33041M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512                      81.0 us         80.7 us         8663 items_per_second=6.34131M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512                      80.9 us         80.7 us         8663 items_per_second=6.34753M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512                      81.0 us         80.7 us         8663 items_per_second=6.34271M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512                      80.9 us         80.7 us         8663 items_per_second=6.34535M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512_mean                 81.0 us         80.8 us            9 items_per_second=6.3353M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512_median               81.1 us         80.9 us            9 items_per_second=6.33113M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::db>/512_stddev              0.121 us        0.119 us            9 items_per_second=9.31066k/s size=0
grow_node16_to_node48_randomly<unodb::db>/4096                      769 us          766 us          912 items_per_second=5.3507M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096                      768 us          765 us          912 items_per_second=5.35743M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096                      769 us          765 us          912 items_per_second=5.35181M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096                      769 us          766 us          912 items_per_second=5.34953M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096                      768 us          765 us          912 items_per_second=5.35501M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096                      769 us          766 us          912 items_per_second=5.3506M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096                      768 us          765 us          912 items_per_second=5.3572M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096                      769 us          765 us          912 items_per_second=5.35209M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096                      769 us          765 us          912 items_per_second=5.35081M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096_mean                 769 us          765 us            9 items_per_second=5.3528M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096_median               769 us          765 us            9 items_per_second=5.35181M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::db>/4096_stddev             0.423 us        0.426 us            9 items_per_second=2.98085k/s size=0
grow_node16_to_node48_randomly<unodb::db>/8192                     2695 us         2693 us          260 items_per_second=3.04165M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192                     2698 us         2697 us          260 items_per_second=3.03773M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192                     2695 us         2694 us          260 items_per_second=3.04072M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192                     2696 us         2694 us          260 items_per_second=3.04112M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192                     2706 us         2705 us          260 items_per_second=3.02825M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192                     2705 us         2704 us          260 items_per_second=3.03006M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192                     2705 us         2704 us          260 items_per_second=3.02937M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192                     2706 us         2705 us          260 items_per_second=3.02871M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192                     2710 us         2709 us          260 items_per_second=3.02391M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192_mean                2702 us         2701 us            9 items_per_second=3.0335M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192_median              2705 us         2704 us            9 items_per_second=3.03006M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::db>/8192_stddev              5.85 us         6.02 us            9 items_per_second=6.76229k/s size=0
node48_sequential_add<unodb::db>/2                                 5.15 us         5.15 us       135836 items_per_second=12.0406M/s size=12.1895k
node48_sequential_add<unodb::db>/2                                 5.16 us         5.15 us       135836 items_per_second=12.0331M/s size=12.1895k
node48_sequential_add<unodb::db>/2                                 5.15 us         5.15 us       135836 items_per_second=12.0343M/s size=12.1895k
node48_sequential_add<unodb::db>/2                                 5.16 us         5.16 us       135836 items_per_second=12.0175M/s size=12.1895k
node48_sequential_add<unodb::db>/2                                 5.16 us         5.15 us       135836 items_per_second=12.0317M/s size=12.1895k
node48_sequential_add<unodb::db>/2                                 5.16 us         5.16 us       135836 items_per_second=12.0252M/s size=12.1895k
node48_sequential_add<unodb::db>/2                                 5.16 us         5.16 us       135836 items_per_second=12.0252M/s size=12.1895k
node48_sequential_add<unodb::db>/2                                 5.16 us         5.15 us       135836 items_per_second=12.0319M/s size=12.1895k
node48_sequential_add<unodb::db>/2                                 5.15 us         5.15 us       135836 items_per_second=12.0422M/s size=12.1895k
node48_sequential_add<unodb::db>/2_mean                            5.16 us         5.15 us            9 items_per_second=12.0313M/s size=12.1895k
node48_sequential_add<unodb::db>/2_median                          5.16 us         5.15 us            9 items_per_second=12.0319M/s size=12.1895k
node48_sequential_add<unodb::db>/2_stddev                         0.003 us        0.003 us            9 items_per_second=7.76638k/s size=0
node48_sequential_add<unodb::db>/8                                 17.7 us         17.7 us        39339 items_per_second=14.0003M/s size=48.6953k
node48_sequential_add<unodb::db>/8                                 17.7 us         17.7 us        39339 items_per_second=14.016M/s size=48.6953k
node48_sequential_add<unodb::db>/8                                 17.7 us         17.7 us        39339 items_per_second=14.0349M/s size=48.6953k
node48_sequential_add<unodb::db>/8                                 17.6 us         17.6 us        39339 items_per_second=14.0654M/s size=48.6953k
node48_sequential_add<unodb::db>/8                                 17.6 us         17.6 us        39339 items_per_second=14.0616M/s size=48.6953k
node48_sequential_add<unodb::db>/8                                 17.6 us         17.6 us        39339 items_per_second=14.0949M/s size=48.6953k
node48_sequential_add<unodb::db>/8                                 17.6 us         17.6 us        39339 items_per_second=14.0815M/s size=48.6953k
node48_sequential_add<unodb::db>/8                                 17.7 us         17.7 us        39339 items_per_second=14.0109M/s size=48.6953k
node48_sequential_add<unodb::db>/8                                 17.7 us         17.7 us        39339 items_per_second=13.9952M/s size=48.6953k
node48_sequential_add<unodb::db>/8_mean                            17.7 us         17.7 us            9 items_per_second=14.0401M/s size=48.6953k
node48_sequential_add<unodb::db>/8_median                          17.7 us         17.7 us            9 items_per_second=14.0349M/s size=48.6953k
node48_sequential_add<unodb::db>/8_stddev                         0.047 us        0.046 us            9 items_per_second=36.8661k/s size=0
node48_sequential_add<unodb::db>/64                                 149 us          149 us         4700 items_per_second=13.9257M/s size=402.013k
node48_sequential_add<unodb::db>/64                                 149 us          149 us         4700 items_per_second=13.9492M/s size=402.013k
node48_sequential_add<unodb::db>/64                                 149 us          149 us         4700 items_per_second=13.9658M/s size=402.013k
node48_sequential_add<unodb::db>/64                                 149 us          149 us         4700 items_per_second=13.9379M/s size=402.013k
node48_sequential_add<unodb::db>/64                                 149 us          149 us         4700 items_per_second=13.9486M/s size=402.013k
node48_sequential_add<unodb::db>/64                                 149 us          149 us         4700 items_per_second=13.9546M/s size=402.013k
node48_sequential_add<unodb::db>/64                                 149 us          149 us         4700 items_per_second=13.9756M/s size=402.013k
node48_sequential_add<unodb::db>/64                                 149 us          149 us         4700 items_per_second=13.9753M/s size=402.013k
node48_sequential_add<unodb::db>/64                                 149 us          149 us         4700 items_per_second=13.9516M/s size=402.013k
node48_sequential_add<unodb::db>/64_mean                            149 us          149 us            9 items_per_second=13.9538M/s size=402.013k
node48_sequential_add<unodb::db>/64_median                          149 us          149 us            9 items_per_second=13.9516M/s size=402.013k
node48_sequential_add<unodb::db>/64_stddev                        0.176 us        0.176 us            9 items_per_second=16.4857k/s size=0
node48_sequential_add<unodb::db>/512                               1320 us         1320 us          531 items_per_second=12.7307M/s size=3.16333M
node48_sequential_add<unodb::db>/512                               1320 us         1320 us          531 items_per_second=12.7276M/s size=3.16333M
node48_sequential_add<unodb::db>/512                               1320 us         1320 us          531 items_per_second=12.7317M/s size=3.16333M
node48_sequential_add<unodb::db>/512                               1322 us         1322 us          531 items_per_second=12.7135M/s size=3.16333M
node48_sequential_add<unodb::db>/512                               1319 us         1319 us          531 items_per_second=12.7388M/s size=3.16333M
node48_sequential_add<unodb::db>/512                               1318 us         1318 us          531 items_per_second=12.7475M/s size=3.16333M
node48_sequential_add<unodb::db>/512                               1318 us         1318 us          531 items_per_second=12.749M/s size=3.16333M
node48_sequential_add<unodb::db>/512                               1320 us         1319 us          531 items_per_second=12.7348M/s size=3.16333M
node48_sequential_add<unodb::db>/512                               1318 us         1318 us          531 items_per_second=12.749M/s size=3.16333M
node48_sequential_add<unodb::db>/512_mean                          1319 us         1319 us            9 items_per_second=12.7358M/s size=3.16333M
node48_sequential_add<unodb::db>/512_median                        1320 us         1319 us            9 items_per_second=12.7348M/s size=3.16333M
node48_sequential_add<unodb::db>/512_stddev                        1.23 us         1.22 us            9 items_per_second=11.7364k/s size=0
node48_sequential_add<unodb::db>/4096                             15974 us        15973 us           44 items_per_second=8.41519M/s size=25.3126M
node48_sequential_add<unodb::db>/4096                             15974 us        15973 us           44 items_per_second=8.41499M/s size=25.3126M
node48_sequential_add<unodb::db>/4096                             15979 us        15978 us           44 items_per_second=8.41281M/s size=25.3126M
node48_sequential_add<unodb::db>/4096                             15988 us        15986 us           44 items_per_second=8.40836M/s size=25.3126M
node48_sequential_add<unodb::db>/4096                             15982 us        15981 us           44 items_per_second=8.4111M/s size=25.3126M
node48_sequential_add<unodb::db>/4096                             16005 us        16003 us           44 items_per_second=8.39947M/s size=25.3126M
node48_sequential_add<unodb::db>/4096                             15969 us        15968 us           44 items_per_second=8.41806M/s size=25.3126M
node48_sequential_add<unodb::db>/4096                             15971 us        15970 us           44 items_per_second=8.41669M/s size=25.3126M
node48_sequential_add<unodb::db>/4096                             15972 us        15970 us           44 items_per_second=8.41654M/s size=25.3126M
node48_sequential_add<unodb::db>/4096_mean                        15979 us        15978 us            9 items_per_second=8.41258M/s size=25.3126M
node48_sequential_add<unodb::db>/4096_median                      15974 us        15973 us            9 items_per_second=8.41499M/s size=25.3126M
node48_sequential_add<unodb::db>/4096_stddev                       11.2 us         11.0 us            9 items_per_second=5.77996k/s size=0
node48_random_add<unodb::db>/2                                     4.19 us         4.19 us       167072 items_per_second=14.8044M/s size=12.1895k
node48_random_add<unodb::db>/2                                     4.20 us         4.19 us       167072 items_per_second=14.781M/s size=12.1895k
node48_random_add<unodb::db>/2                                     4.20 us         4.19 us       167072 items_per_second=14.782M/s size=12.1895k
node48_random_add<unodb::db>/2                                     4.20 us         4.20 us       167072 items_per_second=14.7666M/s size=12.1895k
node48_random_add<unodb::db>/2                                     4.20 us         4.20 us       167072 items_per_second=14.7611M/s size=12.1895k
node48_random_add<unodb::db>/2                                     4.19 us         4.19 us       167072 items_per_second=14.8059M/s size=12.1895k
node48_random_add<unodb::db>/2                                     4.19 us         4.19 us       167072 items_per_second=14.7881M/s size=12.1895k
node48_random_add<unodb::db>/2                                     4.19 us         4.19 us       167072 items_per_second=14.8038M/s size=12.1895k
node48_random_add<unodb::db>/2                                     4.18 us         4.18 us       167072 items_per_second=14.8387M/s size=12.1895k
node48_random_add<unodb::db>/2_mean                                4.19 us         4.19 us            9 items_per_second=14.7924M/s size=12.1895k
node48_random_add<unodb::db>/2_median                              4.19 us         4.19 us            9 items_per_second=14.7881M/s size=12.1895k
node48_random_add<unodb::db>/2_stddev                             0.007 us        0.007 us            9 items_per_second=23.7159k/s size=0
node48_random_add<unodb::db>/8                                     14.6 us         14.6 us        47958 items_per_second=16.9904M/s size=48.6953k
node48_random_add<unodb::db>/8                                     14.6 us         14.6 us        47958 items_per_second=16.9919M/s size=48.6953k
node48_random_add<unodb::db>/8                                     14.6 us         14.6 us        47958 items_per_second=16.9781M/s size=48.6953k
node48_random_add<unodb::db>/8                                     14.6 us         14.6 us        47958 items_per_second=17.0078M/s size=48.6953k
node48_random_add<unodb::db>/8                                     14.6 us         14.6 us        47958 items_per_second=17.0035M/s size=48.6953k
node48_random_add<unodb::db>/8                                     14.6 us         14.6 us        47958 items_per_second=16.9812M/s size=48.6953k
node48_random_add<unodb::db>/8                                     14.6 us         14.6 us        47958 items_per_second=16.9683M/s size=48.6953k
node48_random_add<unodb::db>/8                                     14.6 us         14.6 us        47958 items_per_second=16.9691M/s size=48.6953k
node48_random_add<unodb::db>/8                                     14.6 us         14.6 us        47958 items_per_second=16.9763M/s size=48.6953k
node48_random_add<unodb::db>/8_mean                                14.6 us         14.6 us            9 items_per_second=16.9852M/s size=48.6953k
node48_random_add<unodb::db>/8_median                              14.6 us         14.6 us            9 items_per_second=16.9812M/s size=48.6953k
node48_random_add<unodb::db>/8_stddev                             0.010 us        0.012 us            9 items_per_second=14.193k/s size=0
node48_random_add<unodb::db>/64                                     126 us          126 us         5553 items_per_second=16.4621M/s size=402.013k
node48_random_add<unodb::db>/64                                     126 us          126 us         5553 items_per_second=16.4704M/s size=402.013k
node48_random_add<unodb::db>/64                                     126 us          126 us         5553 items_per_second=16.443M/s size=402.013k
node48_random_add<unodb::db>/64                                     126 us          126 us         5553 items_per_second=16.4612M/s size=402.013k
node48_random_add<unodb::db>/64                                     126 us          126 us         5553 items_per_second=16.4578M/s size=402.013k
node48_random_add<unodb::db>/64                                     126 us          126 us         5553 items_per_second=16.4753M/s size=402.013k
node48_random_add<unodb::db>/64                                     126 us          126 us         5553 items_per_second=16.4809M/s size=402.013k
node48_random_add<unodb::db>/64                                     126 us          126 us         5553 items_per_second=16.4531M/s size=402.013k
node48_random_add<unodb::db>/64                                     126 us          126 us         5553 items_per_second=16.4801M/s size=402.013k
node48_random_add<unodb::db>/64_mean                                126 us          126 us            9 items_per_second=16.4649M/s size=402.013k
node48_random_add<unodb::db>/64_median                              126 us          126 us            9 items_per_second=16.4621M/s size=402.013k
node48_random_add<unodb::db>/64_stddev                            0.096 us        0.098 us            9 items_per_second=12.8305k/s size=0
node48_random_add<unodb::db>/512                                   1350 us         1350 us          519 items_per_second=12.448M/s size=3.16333M
node48_random_add<unodb::db>/512                                   1352 us         1351 us          519 items_per_second=12.4323M/s size=3.16333M
node48_random_add<unodb::db>/512                                   1352 us         1352 us          519 items_per_second=12.4304M/s size=3.16333M
node48_random_add<unodb::db>/512                                   1351 us         1351 us          519 items_per_second=12.4385M/s size=3.16333M
node48_random_add<unodb::db>/512                                   1352 us         1352 us          519 items_per_second=12.4259M/s size=3.16333M
node48_random_add<unodb::db>/512                                   1353 us         1352 us          519 items_per_second=12.4254M/s size=3.16333M
node48_random_add<unodb::db>/512                                   1353 us         1352 us          519 items_per_second=12.4249M/s size=3.16333M
node48_random_add<unodb::db>/512                                   1351 us         1351 us          519 items_per_second=12.4402M/s size=3.16333M
node48_random_add<unodb::db>/512                                   1352 us         1351 us          519 items_per_second=12.4342M/s size=3.16333M
node48_random_add<unodb::db>/512_mean                              1352 us         1351 us            9 items_per_second=12.4333M/s size=3.16333M
node48_random_add<unodb::db>/512_median                            1352 us         1351 us            9 items_per_second=12.4323M/s size=3.16333M
node48_random_add<unodb::db>/512_stddev                           0.847 us        0.847 us            9 items_per_second=7.79362k/s size=0
node48_random_add<unodb::db>/4096                                 18880 us        18878 us           37 items_per_second=7.12008M/s size=25.3126M
node48_random_add<unodb::db>/4096                                 18850 us        18849 us           37 items_per_second=7.13113M/s size=25.3126M
node48_random_add<unodb::db>/4096                                 18879 us        18878 us           37 items_per_second=7.12038M/s size=25.3126M
node48_random_add<unodb::db>/4096                                 18856 us        18855 us           37 items_per_second=7.12911M/s size=25.3126M
node48_random_add<unodb::db>/4096                                 18861 us        18859 us           37 items_per_second=7.12735M/s size=25.3126M
node48_random_add<unodb::db>/4096                                 18884 us        18881 us           37 items_per_second=7.11898M/s size=25.3126M
node48_random_add<unodb::db>/4096                                 18842 us        18840 us           37 items_per_second=7.13447M/s size=25.3126M
node48_random_add<unodb::db>/4096                                 18857 us        18855 us           37 items_per_second=7.12883M/s size=25.3126M
node48_random_add<unodb::db>/4096                                 18864 us        18863 us           37 items_per_second=7.12592M/s size=25.3126M
node48_random_add<unodb::db>/4096_mean                            18864 us        18862 us            9 items_per_second=7.12625M/s size=25.3126M
node48_random_add<unodb::db>/4096_median                          18861 us        18859 us            9 items_per_second=7.12735M/s size=25.3126M
node48_random_add<unodb::db>/4096_stddev                           14.5 us         14.3 us            9 items_per_second=5.39576k/s size=0
minimal_node48_tree_full_scan<unodb::db>/4                         2.00 us         2.00 us       351314 items_per_second=34.0803M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4                         2.00 us         2.00 us       351314 items_per_second=34.0299M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4                         2.00 us         2.00 us       351314 items_per_second=34.0815M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4                         2.00 us         2.00 us       351314 items_per_second=34.0555M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4                         2.00 us         2.00 us       351314 items_per_second=34.0184M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4                         1.99 us         1.99 us       351314 items_per_second=34.1486M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4                         1.99 us         1.99 us       351314 items_per_second=34.1228M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4                         1.99 us         1.99 us       351314 items_per_second=34.1437M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4                         1.99 us         1.99 us       351314 items_per_second=34.1356M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4_mean                    1.99 us         1.99 us            9 items_per_second=34.0907M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4_median                  2.00 us         2.00 us            9 items_per_second=34.0815M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::db>/4_stddev                 0.003 us        0.003 us            9 items_per_second=49.4533k/s size=0
minimal_node48_tree_full_scan<unodb::db>/8                         3.67 us         3.67 us       190911 items_per_second=37.0566M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8                         3.67 us         3.67 us       190911 items_per_second=37.1074M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8                         3.66 us         3.66 us       190911 items_per_second=37.1088M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8                         3.65 us         3.65 us       190911 items_per_second=37.2558M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8                         3.65 us         3.65 us       190911 items_per_second=37.28M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8                         3.66 us         3.66 us       190911 items_per_second=37.1504M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8                         3.67 us         3.67 us       190911 items_per_second=37.0873M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8                         3.67 us         3.67 us       190911 items_per_second=37.0815M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8                         3.64 us         3.64 us       190911 items_per_second=37.3445M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8_mean                    3.66 us         3.66 us            9 items_per_second=37.1636M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8_median                  3.66 us         3.66 us            9 items_per_second=37.1088M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::db>/8_stddev                 0.010 us        0.010 us            9 items_per_second=103.141k/s size=0
minimal_node48_tree_full_scan<unodb::db>/64                        39.9 us         39.9 us        17510 items_per_second=27.3023M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64                        39.9 us         39.9 us        17510 items_per_second=27.3002M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64                        39.9 us         39.9 us        17510 items_per_second=27.3018M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64                        39.9 us         39.9 us        17510 items_per_second=27.2815M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64                        39.9 us         39.9 us        17510 items_per_second=27.2802M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64                        39.9 us         39.9 us        17510 items_per_second=27.3021M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64                        39.9 us         39.9 us        17510 items_per_second=27.255M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64                        39.9 us         39.9 us        17510 items_per_second=27.2771M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64                        39.9 us         39.9 us        17510 items_per_second=27.294M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64_mean                   39.9 us         39.9 us            9 items_per_second=27.2883M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64_median                 39.9 us         39.9 us            9 items_per_second=27.294M/s size=163.188k
minimal_node48_tree_full_scan<unodb::db>/64_stddev                0.024 us        0.024 us            9 items_per_second=16.151k/s size=0
minimal_node48_tree_full_scan<unodb::db>/512                        383 us          383 us         1828 items_per_second=22.7219M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512                        383 us          383 us         1828 items_per_second=22.7262M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512                        383 us          383 us         1828 items_per_second=22.7274M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512                        383 us          383 us         1828 items_per_second=22.7191M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512                        384 us          384 us         1828 items_per_second=22.6751M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512                        383 us          383 us         1828 items_per_second=22.7238M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512                        383 us          383 us         1828 items_per_second=22.7274M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512                        383 us          383 us         1828 items_per_second=22.7291M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512                        384 us          384 us         1828 items_per_second=22.6645M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512_mean                   383 us          383 us            9 items_per_second=22.7127M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512_median                 383 us          383 us            9 items_per_second=22.7238M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::db>/512_stddev               0.416 us        0.417 us            9 items_per_second=24.6727k/s size=0
minimal_node48_tree_full_scan<unodb::db>/4096                      3408 us         3408 us          205 items_per_second=20.4313M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096                      3411 us         3411 us          205 items_per_second=20.4133M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096                      3421 us         3421 us          205 items_per_second=20.3546M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096                      3417 us         3417 us          205 items_per_second=20.3775M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096                      3408 us         3408 us          205 items_per_second=20.4306M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096                      3412 us         3412 us          205 items_per_second=20.4071M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096                      3408 us         3408 us          205 items_per_second=20.4345M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096                      3415 us         3415 us          205 items_per_second=20.3898M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096                      3413 us         3413 us          205 items_per_second=20.4048M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096_mean                 3413 us         3413 us            9 items_per_second=20.4048M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096_median               3412 us         3412 us            9 items_per_second=20.4071M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::db>/4096_stddev               4.52 us         4.51 us            9 items_per_second=26.9759k/s size=0
minimal_node48_tree_full_scan<unodb::db>/6144                      6144 us         6144 us          114 items_per_second=17.0012M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144                      6124 us         6124 us          114 items_per_second=17.0549M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144                      6130 us         6130 us          114 items_per_second=17.0389M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144                      6143 us         6143 us          114 items_per_second=17.0033M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144                      6136 us         6136 us          114 items_per_second=17.0216M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144                      6123 us         6123 us          114 items_per_second=17.0579M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144                      6157 us         6157 us          114 items_per_second=16.9642M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144                      6124 us         6124 us          114 items_per_second=17.0562M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144                      6130 us         6130 us          114 items_per_second=17.0385M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144_mean                 6135 us         6135 us            9 items_per_second=17.0263M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144_median               6130 us         6130 us            9 items_per_second=17.0385M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::db>/6144_stddev               11.4 us         11.4 us            9 items_per_second=31.7142k/s size=0
minimal_node48_tree_random_gets<unodb::db>/4                      0.516 us        0.517 us      1353481 items_per_second=1.93577M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4                      0.516 us        0.517 us      1353481 items_per_second=1.93542M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4                      0.517 us        0.518 us      1353481 items_per_second=1.93137M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4                      0.516 us        0.517 us      1353481 items_per_second=1.93373M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4                      0.516 us        0.517 us      1353481 items_per_second=1.9352M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4                      0.516 us        0.517 us      1353481 items_per_second=1.93425M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4                      0.516 us        0.517 us      1353481 items_per_second=1.93432M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4                      0.516 us        0.517 us      1353481 items_per_second=1.9357M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4                      0.516 us        0.517 us      1353481 items_per_second=1.93322M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4_mean                 0.516 us        0.517 us            9 items_per_second=1.93433M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4_median               0.516 us        0.517 us            9 items_per_second=1.93432M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::db>/4_stddev               0.000 us        0.000 us            9 items_per_second=1.42467k/s size=0
minimal_node48_tree_random_gets<unodb::db>/8                      0.515 us        0.517 us      1348516 items_per_second=1.93558M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8                      0.515 us        0.517 us      1348516 items_per_second=1.93531M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8                      0.515 us        0.517 us      1348516 items_per_second=1.93491M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8                      0.515 us        0.517 us      1348516 items_per_second=1.9349M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8                      0.517 us        0.518 us      1348516 items_per_second=1.92969M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8                      0.515 us        0.517 us      1348516 items_per_second=1.93475M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8                      0.515 us        0.516 us      1348516 items_per_second=1.93646M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8                      0.515 us        0.516 us      1348516 items_per_second=1.93651M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8                      0.516 us        0.518 us      1348516 items_per_second=1.93228M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8_mean                 0.516 us        0.517 us            9 items_per_second=1.93449M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8_median               0.515 us        0.517 us            9 items_per_second=1.93491M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::db>/8_stddev               0.001 us        0.001 us            9 items_per_second=2.18556k/s size=0
minimal_node48_tree_random_gets<unodb::db>/64                     0.520 us        0.522 us      1329963 items_per_second=1.91492M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64                     0.520 us        0.522 us      1329963 items_per_second=1.91618M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64                     0.520 us        0.522 us      1329963 items_per_second=1.91578M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64                     0.520 us        0.522 us      1329963 items_per_second=1.91696M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64                     0.520 us        0.522 us      1329963 items_per_second=1.91525M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64                     0.520 us        0.522 us      1329963 items_per_second=1.91488M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64                     0.520 us        0.522 us      1329963 items_per_second=1.91605M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64                     0.520 us        0.523 us      1329963 items_per_second=1.91383M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64                     0.520 us        0.522 us      1329963 items_per_second=1.91509M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64_mean                0.520 us        0.522 us            9 items_per_second=1.91544M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64_median              0.520 us        0.522 us            9 items_per_second=1.91525M/s size=163.188k
minimal_node48_tree_random_gets<unodb::db>/64_stddev              0.000 us        0.000 us            9 items_per_second=912.672/s size=0
minimal_node48_tree_random_gets<unodb::db>/512                    0.541 us        0.542 us      1289508 items_per_second=1.84354M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512                    0.541 us        0.542 us      1289508 items_per_second=1.84409M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512                    0.541 us        0.542 us      1289508 items_per_second=1.84515M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512                    0.541 us        0.542 us      1289508 items_per_second=1.84406M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512                    0.541 us        0.543 us      1289508 items_per_second=1.84318M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512                    0.541 us        0.542 us      1289508 items_per_second=1.84363M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512                    0.541 us        0.543 us      1289508 items_per_second=1.8433M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512                    0.541 us        0.542 us      1289508 items_per_second=1.84423M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512                    0.542 us        0.543 us      1289508 items_per_second=1.84239M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512_mean               0.541 us        0.542 us            9 items_per_second=1.84373M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512_median             0.541 us        0.542 us            9 items_per_second=1.84363M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::db>/512_stddev             0.000 us        0.000 us            9 items_per_second=778.836/s size=0
minimal_node48_tree_random_gets<unodb::db>/4096                   0.563 us        0.564 us      1213487 items_per_second=1.77383M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096                   0.564 us        0.565 us      1213487 items_per_second=1.7713M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096                   0.563 us        0.564 us      1213487 items_per_second=1.77299M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096                   0.563 us        0.564 us      1213487 items_per_second=1.7725M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096                   0.563 us        0.564 us      1213487 items_per_second=1.77279M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096                   0.565 us        0.566 us      1213487 items_per_second=1.76745M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096                   0.565 us        0.566 us      1213487 items_per_second=1.76668M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096                   0.563 us        0.564 us      1213487 items_per_second=1.77263M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096                   0.564 us        0.565 us      1213487 items_per_second=1.76884M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096_mean              0.564 us        0.565 us            9 items_per_second=1.771M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096_median            0.563 us        0.564 us            9 items_per_second=1.7725M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::db>/4096_stddev            0.001 us        0.001 us            9 items_per_second=2.64838k/s size=0
minimal_node48_tree_random_gets<unodb::db>/6144                   0.572 us        0.574 us      1174416 items_per_second=1.7426M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144                   0.572 us        0.574 us      1174416 items_per_second=1.7429M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144                   0.572 us        0.574 us      1174416 items_per_second=1.7435M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144                   0.572 us        0.574 us      1174416 items_per_second=1.74307M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144                   0.572 us        0.573 us      1174416 items_per_second=1.74398M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144                   0.572 us        0.574 us      1174416 items_per_second=1.74347M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144                   0.572 us        0.574 us      1174416 items_per_second=1.7423M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144                   0.572 us        0.574 us      1174416 items_per_second=1.74329M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144                   0.572 us        0.574 us      1174416 items_per_second=1.74162M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144_mean              0.572 us        0.574 us            9 items_per_second=1.74297M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144_median            0.572 us        0.574 us            9 items_per_second=1.74307M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::db>/6144_stddev            0.000 us        0.000 us            9 items_per_second=712.179/s size=0
full_node48_tree_full_scan<unodb::db>/128                          3.61 us         3.61 us       194313 items_per_second=35.4927M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128                          3.61 us         3.61 us       194313 items_per_second=35.4354M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128                          3.61 us         3.61 us       194313 items_per_second=35.4659M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128                          3.61 us         3.61 us       194313 items_per_second=35.4625M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128                          3.61 us         3.61 us       194313 items_per_second=35.4625M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128                          3.60 us         3.60 us       194313 items_per_second=35.5121M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128                          3.60 us         3.60 us       194313 items_per_second=35.5239M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128                          3.69 us         3.69 us       194313 items_per_second=34.7133M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128                          3.62 us         3.62 us       194313 items_per_second=35.3988M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128_mean                     3.62 us         3.62 us            9 items_per_second=35.3852M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128_median                   3.61 us         3.61 us            9 items_per_second=35.4625M/s size=16.0938k
full_node48_tree_full_scan<unodb::db>/128_stddev                  0.026 us        0.026 us            9 items_per_second=254.816k/s size=0
full_node48_tree_full_scan<unodb::db>/512                          13.3 us         13.3 us        52745 items_per_second=38.5548M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512                          13.3 us         13.3 us        52745 items_per_second=38.5624M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512                          13.3 us         13.3 us        52745 items_per_second=38.4837M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512                          13.3 us         13.3 us        52745 items_per_second=38.4864M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512                          13.3 us         13.3 us        52745 items_per_second=38.4745M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512                          13.3 us         13.3 us        52745 items_per_second=38.5014M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512                          13.3 us         13.3 us        52745 items_per_second=38.4958M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512                          13.3 us         13.3 us        52745 items_per_second=38.5021M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512                          13.3 us         13.3 us        52745 items_per_second=38.4948M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512_mean                     13.3 us         13.3 us            9 items_per_second=38.5062M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512_median                   13.3 us         13.3 us            9 items_per_second=38.4958M/s size=63.7031k
full_node48_tree_full_scan<unodb::db>/512_stddev                  0.011 us        0.011 us            9 items_per_second=31.0263k/s size=0
full_node48_tree_full_scan<unodb::db>/4096                          148 us          148 us         4731 items_per_second=27.6226M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096                          148 us          148 us         4731 items_per_second=27.6526M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096                          148 us          148 us         4731 items_per_second=27.6495M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096                          148 us          148 us         4731 items_per_second=27.6179M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096                          148 us          148 us         4731 items_per_second=27.6211M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096                          148 us          148 us         4731 items_per_second=27.6289M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096                          149 us          149 us         4731 items_per_second=27.5373M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096                          148 us          148 us         4731 items_per_second=27.633M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096                          148 us          148 us         4731 items_per_second=27.6301M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096_mean                     148 us          148 us            9 items_per_second=27.6214M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096_median                   148 us          148 us            9 items_per_second=27.6289M/s size=507.938k
full_node48_tree_full_scan<unodb::db>/4096_stddev                 0.182 us        0.182 us            9 items_per_second=33.7718k/s size=0
full_node48_tree_full_scan<unodb::db>/32768                        1088 us         1088 us          643 items_per_second=30.1218M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768                        1088 us         1088 us          643 items_per_second=30.1202M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768                        1089 us         1089 us          643 items_per_second=30.0803M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768                        1089 us         1089 us          643 items_per_second=30.1035M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768                        1090 us         1090 us          643 items_per_second=30.0591M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768                        1090 us         1090 us          643 items_per_second=30.0565M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768                        1088 us         1088 us          643 items_per_second=30.1093M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768                        1088 us         1088 us          643 items_per_second=30.1111M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768                        1089 us         1089 us          643 items_per_second=30.0991M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768_mean                   1089 us         1089 us            9 items_per_second=30.0957M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768_median                 1089 us         1089 us            9 items_per_second=30.1035M/s size=3.96761M
full_node48_tree_full_scan<unodb::db>/32768_stddev                0.895 us        0.895 us            9 items_per_second=24.7363k/s size=0
full_node48_tree_full_scan<unodb::db>/131064                       6239 us         6239 us          112 items_per_second=21.0059M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064                       6232 us         6232 us          112 items_per_second=21.031M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064                       6243 us         6242 us          112 items_per_second=20.9958M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064                       6233 us         6232 us          112 items_per_second=21.0292M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064                       6237 us         6237 us          112 items_per_second=21.0141M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064                       6235 us         6235 us          112 items_per_second=21.0215M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064                       6227 us         6227 us          112 items_per_second=21.0476M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064                       6234 us         6234 us          112 items_per_second=21.0245M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064                       6236 us         6236 us          112 items_per_second=21.0169M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064_mean                  6235 us         6235 us            9 items_per_second=21.0207M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064_median                6235 us         6235 us            9 items_per_second=21.0215M/s size=15.8692M
full_node48_tree_full_scan<unodb::db>/131064_stddev                4.49 us         4.47 us            9 items_per_second=15.0672k/s size=0
full_node48_tree_random_gets<unodb::db>/128                        66.2 us         66.3 us        10574 items_per_second=1.93059M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128                        66.1 us         66.2 us        10574 items_per_second=1.93246M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128                        66.1 us         66.2 us        10574 items_per_second=1.93403M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128                        66.2 us         66.3 us        10574 items_per_second=1.93044M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128                        66.2 us         66.3 us        10574 items_per_second=1.93111M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128                        66.2 us         66.3 us        10574 items_per_second=1.92923M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128                        66.2 us         66.3 us        10574 items_per_second=1.93057M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128                        66.3 us         66.4 us        10574 items_per_second=1.92825M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128                        66.3 us         66.4 us        10574 items_per_second=1.927M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128_mean                   66.2 us         66.3 us            9 items_per_second=1.93041M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128_median                 66.2 us         66.3 us            9 items_per_second=1.93057M/s size=16.0938k
full_node48_tree_random_gets<unodb::db>/128_stddev                0.073 us        0.072 us            9 items_per_second=2.1077k/s size=0
full_node48_tree_random_gets<unodb::db>/512                         265 us          266 us         2632 items_per_second=1.9249M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512                         266 us          266 us         2632 items_per_second=1.92295M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512                         265 us          266 us         2632 items_per_second=1.92645M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512                         265 us          266 us         2632 items_per_second=1.92813M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512                         265 us          266 us         2632 items_per_second=1.92771M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512                         265 us          266 us         2632 items_per_second=1.92577M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512                         265 us          266 us         2632 items_per_second=1.92729M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512                         265 us          266 us         2632 items_per_second=1.92646M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512                         265 us          266 us         2632 items_per_second=1.92669M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512_mean                    265 us          266 us            9 items_per_second=1.92626M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512_median                  265 us          266 us            9 items_per_second=1.92646M/s size=63.7031k
full_node48_tree_random_gets<unodb::db>/512_stddev                0.261 us        0.218 us            9 items_per_second=1.57833k/s size=0
full_node48_tree_random_gets<unodb::db>/4096                       2160 us         2167 us          324 items_per_second=1.88992M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096                       2157 us         2164 us          324 items_per_second=1.89317M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096                       2157 us         2163 us          324 items_per_second=1.89343M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096                       2157 us         2164 us          324 items_per_second=1.89311M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096                       2156 us         2163 us          324 items_per_second=1.8938M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096                       2157 us         2164 us          324 items_per_second=1.89318M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096                       2157 us         2163 us          324 items_per_second=1.89326M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096                       2157 us         2163 us          324 items_per_second=1.89356M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096                       2159 us         2166 us          324 items_per_second=1.89131M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096_mean                  2157 us         2164 us            9 items_per_second=1.89275M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096_median                2157 us         2164 us            9 items_per_second=1.89318M/s size=507.938k
full_node48_tree_random_gets<unodb::db>/4096_stddev                1.44 us         1.46 us            9 items_per_second=1.27825k/s size=0
full_node48_tree_random_gets<unodb::db>/32768                     17851 us        17903 us           39 items_per_second=1.83036M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768                     17817 us        17864 us           39 items_per_second=1.83431M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768                     17858 us        17905 us           39 items_per_second=1.83006M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768                     18083 us        18130 us           39 items_per_second=1.80743M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768                     17816 us        17864 us           39 items_per_second=1.83434M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768                     17818 us        17865 us           39 items_per_second=1.83421M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768                     17840 us        17887 us           39 items_per_second=1.83193M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768                     17815 us        17861 us           39 items_per_second=1.83462M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768                     17871 us        17927 us           39 items_per_second=1.8279M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768_mean                17863 us        17912 us            9 items_per_second=1.82946M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768_median              17840 us        17887 us            9 items_per_second=1.83193M/s size=3.96761M
full_node48_tree_random_gets<unodb::db>/32768_stddev               85.0 us         85.0 us            9 items_per_second=8.59933k/s size=0
full_node48_tree_random_gets<unodb::db>/131064                    80643 us        81827 us            8 items_per_second=1.60172M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064                    80580 us        81740 us            8 items_per_second=1.60342M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064                    80497 us        81659 us            8 items_per_second=1.60501M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064                    80648 us        81811 us            8 items_per_second=1.60203M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064                    80342 us        81501 us            8 items_per_second=1.60812M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064                    80474 us        81647 us            8 items_per_second=1.60526M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064                    80375 us        81526 us            8 items_per_second=1.60764M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064                    80902 us        82098 us            8 items_per_second=1.59644M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064                    80649 us        81827 us            8 items_per_second=1.60172M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064_mean               80568 us        81737 us            9 items_per_second=1.60349M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064_median             80580 us        81740 us            9 items_per_second=1.60342M/s size=15.8692M
full_node48_tree_random_gets<unodb::db>/131064_stddev               170 us          182 us            9 items_per_second=3.57461k/s size=0
full_node48_tree_sequential_delete<unodb::db>/192                  7.14 us         7.12 us        98404 items_per_second=17.4141M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192                  7.13 us         7.11 us        98404 items_per_second=17.4366M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192                  7.13 us         7.12 us        98404 items_per_second=17.4182M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192                  7.09 us         7.08 us        98404 items_per_second=17.5074M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192                  7.09 us         7.09 us        98404 items_per_second=17.4966M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192                  7.13 us         7.12 us        98404 items_per_second=17.4223M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192                  7.13 us         7.12 us        98404 items_per_second=17.4202M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192                  7.13 us         7.12 us        98404 items_per_second=17.4228M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192                  7.14 us         7.12 us        98404 items_per_second=17.409M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192_mean             7.12 us         7.11 us            9 items_per_second=17.4386M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192_median           7.13 us         7.12 us            9 items_per_second=17.4223M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::db>/192_stddev          0.018 us        0.015 us            9 items_per_second=36.8116k/s size=0
full_node48_tree_sequential_delete<unodb::db>/512                  16.9 us         16.9 us        41508 items_per_second=19.2408M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512                  16.9 us         16.9 us        41508 items_per_second=19.2705M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512                  16.9 us         16.9 us        41508 items_per_second=19.2653M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512                  16.9 us         16.9 us        41508 items_per_second=19.2026M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512                  16.9 us         16.9 us        41508 items_per_second=19.213M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512                  16.9 us         16.8 us        41508 items_per_second=19.2942M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512                  16.9 us         16.9 us        41508 items_per_second=19.2808M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512                  16.9 us         16.8 us        41508 items_per_second=19.3086M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512                  16.9 us         16.9 us        41508 items_per_second=19.28M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512_mean             16.9 us         16.9 us            9 items_per_second=19.2618M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512_median           16.9 us         16.9 us            9 items_per_second=19.2705M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::db>/512_stddev          0.029 us        0.032 us            9 items_per_second=35.964k/s size=0
full_node48_tree_sequential_delete<unodb::db>/4096                 62.4 us         62.3 us        11201 items_per_second=16.9315M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096                 62.4 us         62.3 us        11201 items_per_second=16.9238M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096                 62.5 us         62.3 us        11201 items_per_second=16.9125M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096                 62.3 us         62.1 us        11201 items_per_second=16.9657M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096                 62.4 us         62.2 us        11201 items_per_second=16.9466M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096                 62.3 us         62.1 us        11201 items_per_second=16.968M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096                 62.2 us         62.1 us        11201 items_per_second=16.9811M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096                 62.3 us         62.1 us        11201 items_per_second=16.9647M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096                 62.3 us         62.2 us        11201 items_per_second=16.9563M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096_mean            62.3 us         62.2 us            9 items_per_second=16.95M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096_median          62.3 us         62.2 us            9 items_per_second=16.9563M/s size=507.938k
full_node48_tree_sequential_delete<unodb::db>/4096_stddev         0.084 us        0.085 us            9 items_per_second=23.0321k/s size=0
full_node48_tree_sequential_delete<unodb::db>/32768                 437 us          437 us         1604 items_per_second=17.6374M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768                 437 us          436 us         1604 items_per_second=17.648M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768                 436 us          436 us         1604 items_per_second=17.6711M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768                 438 us          437 us         1604 items_per_second=17.6122M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768                 438 us          437 us         1604 items_per_second=17.6188M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768                 437 us          436 us         1604 items_per_second=17.6513M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768                 437 us          436 us         1604 items_per_second=17.653M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768                 437 us          436 us         1604 items_per_second=17.655M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768                 438 us          438 us         1604 items_per_second=17.5878M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768_mean            437 us          437 us            9 items_per_second=17.6372M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768_median          437 us          436 us            9 items_per_second=17.648M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::db>/32768_stddev        0.639 us        0.647 us            9 items_per_second=26.0913k/s size=0
full_node48_tree_sequential_delete<unodb::db>/196608               1352 us         1351 us          518 items_per_second=13.2667M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608               1351 us         1350 us          518 items_per_second=13.2742M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608               1339 us         1337 us          518 items_per_second=13.3975M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608               1352 us         1351 us          518 items_per_second=13.2667M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608               1352 us         1350 us          518 items_per_second=13.27M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608               1343 us         1341 us          518 items_per_second=13.359M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608               1342 us         1341 us          518 items_per_second=13.3626M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608               1351 us         1349 us          518 items_per_second=13.282M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608               1342 us         1340 us          518 items_per_second=13.37M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608_mean          1347 us         1346 us            9 items_per_second=13.3165M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608_median        1351 us         1349 us            9 items_per_second=13.282M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::db>/196608_stddev        5.46 us         5.46 us            9 items_per_second=54.1319k/s size=0
full_node48_tree_random_delete<unodb::db>/192                      6.24 us         6.22 us       112222 items_per_second=19.9283M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192                      6.25 us         6.23 us       112222 items_per_second=19.9161M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192                      6.24 us         6.22 us       112222 items_per_second=19.9337M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192                      6.27 us         6.24 us       112222 items_per_second=19.8565M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192                      6.25 us         6.23 us       112222 items_per_second=19.8929M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192                      6.25 us         6.23 us       112222 items_per_second=19.8952M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192                      6.25 us         6.23 us       112222 items_per_second=19.9087M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192                      6.25 us         6.23 us       112222 items_per_second=19.908M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192                      6.25 us         6.22 us       112222 items_per_second=19.9226M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192_mean                 6.25 us         6.23 us            9 items_per_second=19.9069M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192_median               6.25 us         6.23 us            9 items_per_second=19.9087M/s size=23.7969k
full_node48_tree_random_delete<unodb::db>/192_stddev              0.007 us        0.007 us            9 items_per_second=23.3868k/s size=0
full_node48_tree_random_delete<unodb::db>/512                      14.8 us         14.8 us        47274 items_per_second=21.9557M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512                      14.9 us         14.8 us        47274 items_per_second=21.9145M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512                      14.8 us         14.8 us        47274 items_per_second=21.9357M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512                      14.8 us         14.8 us        47274 items_per_second=21.9387M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512                      14.8 us         14.8 us        47274 items_per_second=21.9512M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512                      14.8 us         14.8 us        47274 items_per_second=21.9628M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512                      14.8 us         14.8 us        47274 items_per_second=21.9499M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512                      14.8 us         14.8 us        47274 items_per_second=21.9608M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512                      14.8 us         14.8 us        47274 items_per_second=21.9941M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512_mean                 14.8 us         14.8 us            9 items_per_second=21.9515M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512_median               14.8 us         14.8 us            9 items_per_second=21.9512M/s size=63.7031k
full_node48_tree_random_delete<unodb::db>/512_stddev              0.015 us        0.015 us            9 items_per_second=21.8731k/s size=0
full_node48_tree_random_delete<unodb::db>/4096                     61.7 us         61.6 us        11325 items_per_second=17.119M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096                     61.7 us         61.6 us        11325 items_per_second=17.1152M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096                     61.8 us         61.6 us        11325 items_per_second=17.1045M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096                     61.8 us         61.6 us        11325 items_per_second=17.1061M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096                     61.7 us         61.6 us        11325 items_per_second=17.1141M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096                     61.8 us         61.6 us        11325 items_per_second=17.1062M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096                     61.8 us         61.6 us        11325 items_per_second=17.0989M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096                     61.8 us         61.6 us        11325 items_per_second=17.1136M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096                     61.7 us         61.6 us        11325 items_per_second=17.1159M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096_mean                61.8 us         61.6 us            9 items_per_second=17.1104M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096_median              61.8 us         61.6 us            9 items_per_second=17.1136M/s size=507.938k
full_node48_tree_random_delete<unodb::db>/4096_stddev             0.023 us        0.024 us            9 items_per_second=6.65266k/s size=0
full_node48_tree_random_delete<unodb::db>/32768                     564 us          564 us         1234 items_per_second=13.6687M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768                     565 us          564 us         1234 items_per_second=13.6589M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768                     564 us          564 us         1234 items_per_second=13.6694M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768                     565 us          564 us         1234 items_per_second=13.6551M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768                     564 us          564 us         1234 items_per_second=13.6632M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768                     565 us          564 us         1234 items_per_second=13.6537M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768                     567 us          566 us         1234 items_per_second=13.602M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768                     558 us          558 us         1234 items_per_second=13.812M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768                     558 us          558 us         1234 items_per_second=13.8063M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768_mean                563 us          563 us            9 items_per_second=13.6877M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768_median              564 us          564 us            9 items_per_second=13.6632M/s size=3.96761M
full_node48_tree_random_delete<unodb::db>/32768_stddev             3.01 us         2.94 us            9 items_per_second=71.7764k/s size=0
full_node48_tree_random_delete<unodb::db>/196608                   2873 us         2869 us          244 items_per_second=6.24487M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608                   2874 us         2871 us          244 items_per_second=6.24082M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608                   2867 us         2864 us          244 items_per_second=6.25643M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608                   2859 us         2856 us          244 items_per_second=6.27485M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608                   2879 us         2876 us          244 items_per_second=6.23056M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608                   2852 us         2849 us          244 items_per_second=6.29006M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608                   2862 us         2859 us          244 items_per_second=6.26686M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608                   2837 us         2834 us          244 items_per_second=6.3232M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608                   2837 us         2833 us          244 items_per_second=6.32451M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608_mean              2860 us         2857 us            9 items_per_second=6.27246M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608_median            2862 us         2859 us            9 items_per_second=6.26686M/s size=23.8046M
full_node48_tree_random_delete<unodb::db>/196608_stddev            15.5 us         15.6 us            9 items_per_second=34.2868k/s size=0
shrink_node256_to_node48_sequentially<unodb::db>/4                 1.48 us         1.45 us       481673 items_per_second=2.06567M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4                 1.48 us         1.45 us       481673 items_per_second=2.06855M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4                 1.48 us         1.45 us       481673 items_per_second=2.06579M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4                 1.48 us         1.45 us       481673 items_per_second=2.06738M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4                 1.48 us         1.45 us       481673 items_per_second=2.06651M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4                 1.49 us         1.45 us       481673 items_per_second=2.06831M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4                 1.48 us         1.45 us       481673 items_per_second=2.07023M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4                 1.48 us         1.45 us       481673 items_per_second=2.0729M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4                 1.48 us         1.45 us       481673 items_per_second=2.06498M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4_mean            1.48 us         1.45 us            9 items_per_second=2.06781M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4_median          1.48 us         1.45 us            9 items_per_second=2.06738M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::db>/4_stddev         0.002 us        0.002 us            9 items_per_second=2.52741k/s size=0
shrink_node256_to_node48_sequentially<unodb::db>/8                 2.06 us         2.01 us       348168 items_per_second=3.48211M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8                 2.06 us         2.01 us       348168 items_per_second=3.47533M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8                 2.06 us         2.01 us       348168 items_per_second=3.48034M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8                 2.06 us         2.01 us       348168 items_per_second=3.47642M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8                 2.06 us         2.01 us       348168 items_per_second=3.47777M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8                 2.07 us         2.02 us       348168 items_per_second=3.47067M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8                 2.07 us         2.02 us       348168 items_per_second=3.47065M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8                 2.07 us         2.01 us       348168 items_per_second=3.47615M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8                 2.06 us         2.01 us       348168 items_per_second=3.4802M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8_mean            2.06 us         2.01 us            9 items_per_second=3.47663M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8_median          2.06 us         2.01 us            9 items_per_second=3.47642M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::db>/8_stddev         0.005 us        0.002 us            9 items_per_second=4.04773k/s size=0
shrink_node256_to_node48_sequentially<unodb::db>/64                12.0 us         11.8 us        59095 items_per_second=5.31926M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64                12.0 us         11.8 us        59095 items_per_second=5.31678M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64                12.0 us         11.8 us        59095 items_per_second=5.32048M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64                12.0 us         11.8 us        59095 items_per_second=5.3329M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64                12.0 us         11.8 us        59095 items_per_second=5.33319M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64                12.0 us         11.8 us        59095 items_per_second=5.32138M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64                12.0 us         11.8 us        59095 items_per_second=5.34972M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64                12.0 us         11.8 us        59095 items_per_second=5.35546M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64                12.0 us         11.8 us        59095 items_per_second=5.34023M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64_mean           12.0 us         11.8 us            9 items_per_second=5.33216M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64_median         12.0 us         11.8 us            9 items_per_second=5.3329M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::db>/64_stddev        0.031 us        0.031 us            9 items_per_second=14.0236k/s size=0
shrink_node256_to_node48_sequentially<unodb::db>/512               94.6 us         94.3 us         7423 items_per_second=5.42149M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512               94.7 us         94.3 us         7423 items_per_second=5.41685M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512               94.8 us         94.4 us         7423 items_per_second=5.41168M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512               94.6 us         94.3 us         7423 items_per_second=5.41974M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512               94.6 us         94.3 us         7423 items_per_second=5.41949M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512               94.6 us         94.3 us         7423 items_per_second=5.41974M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512               94.7 us         94.4 us         7423 items_per_second=5.41551M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512               94.2 us         93.9 us         7423 items_per_second=5.44083M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512               94.2 us         93.9 us         7423 items_per_second=5.4402M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512_mean          94.6 us         94.2 us            9 items_per_second=5.42284M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512_median        94.6 us         94.3 us            9 items_per_second=5.41974M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::db>/512_stddev       0.192 us        0.181 us            9 items_per_second=10.4379k/s size=0
shrink_node256_to_node48_sequentially<unodb::db>/2048               406 us          402 us         1737 items_per_second=5.09059M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048               406 us          402 us         1737 items_per_second=5.0912M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048               406 us          402 us         1737 items_per_second=5.09058M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048               406 us          402 us         1737 items_per_second=5.09396M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048               406 us          402 us         1737 items_per_second=5.09572M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048               406 us          402 us         1737 items_per_second=5.09245M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048               406 us          402 us         1737 items_per_second=5.09694M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048               406 us          402 us         1737 items_per_second=5.09577M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048               405 us          401 us         1737 items_per_second=5.10982M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048_mean          406 us          402 us            9 items_per_second=5.09523M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048_median        406 us          402 us            9 items_per_second=5.09396M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::db>/2048_stddev      0.444 us        0.470 us            9 items_per_second=5.96733k/s size=0
shrink_node256_to_node48_randomly<unodb::db>/4                     1.70 us         1.67 us       420022 items_per_second=2.396M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4                     1.70 us         1.67 us       420022 items_per_second=2.39875M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4                     1.70 us         1.67 us       420022 items_per_second=2.3978M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4                     1.69 us         1.67 us       420022 items_per_second=2.40192M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4                     1.70 us         1.67 us       420022 items_per_second=2.39995M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4                     1.70 us         1.66 us       420022 items_per_second=2.40266M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4                     1.69 us         1.66 us       420022 items_per_second=2.40671M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4                     1.69 us         1.66 us       420022 items_per_second=2.4026M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4                     1.70 us         1.67 us       420022 items_per_second=2.40132M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4_mean                1.70 us         1.67 us            9 items_per_second=2.40086M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4_median              1.70 us         1.67 us            9 items_per_second=2.40132M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::db>/4_stddev             0.003 us        0.002 us            9 items_per_second=3.16339k/s size=0
shrink_node256_to_node48_randomly<unodb::db>/8                     2.35 us         2.30 us       303753 items_per_second=3.47232M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8                     2.36 us         2.31 us       303753 items_per_second=3.46806M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8                     2.35 us         2.30 us       303753 items_per_second=3.47141M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8                     2.36 us         2.31 us       303753 items_per_second=3.46708M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8                     2.36 us         2.31 us       303753 items_per_second=3.46173M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8                     2.36 us         2.31 us       303753 items_per_second=3.46381M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8                     2.36 us         2.31 us       303753 items_per_second=3.46474M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8                     2.36 us         2.31 us       303753 items_per_second=3.46433M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8                     2.35 us         2.30 us       303753 items_per_second=3.4717M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8_mean                2.36 us         2.31 us            9 items_per_second=3.46724M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8_median              2.36 us         2.31 us            9 items_per_second=3.46708M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::db>/8_stddev             0.002 us        0.003 us            9 items_per_second=3.88256k/s size=0
shrink_node256_to_node48_randomly<unodb::db>/64                    12.7 us         12.5 us        56175 items_per_second=5.1349M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64                    12.7 us         12.5 us        56175 items_per_second=5.12239M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64                    12.7 us         12.5 us        56175 items_per_second=5.13798M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64                    12.7 us         12.5 us        56175 items_per_second=5.13586M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64                    12.7 us         12.5 us        56175 items_per_second=5.13317M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64                    12.7 us         12.5 us        56175 items_per_second=5.13643M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64                    12.7 us         12.5 us        56175 items_per_second=5.14002M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64                    12.7 us         12.5 us        56175 items_per_second=5.13808M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64                    12.7 us         12.5 us        56175 items_per_second=5.13606M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64_mean               12.7 us         12.5 us            9 items_per_second=5.13499M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64_median             12.7 us         12.5 us            9 items_per_second=5.13606M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::db>/64_stddev            0.015 us        0.012 us            9 items_per_second=5.1219k/s size=0
shrink_node256_to_node48_randomly<unodb::db>/512                   95.7 us         95.4 us         7326 items_per_second=5.36639M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512                   95.8 us         95.4 us         7326 items_per_second=5.36546M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512                   95.8 us         95.4 us         7326 items_per_second=5.36425M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512                   95.5 us         95.2 us         7326 items_per_second=5.378M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512                   95.6 us         95.3 us         7326 items_per_second=5.37374M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512                   95.8 us         95.4 us         7326 items_per_second=5.3679M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512                   95.7 us         95.3 us         7326 items_per_second=5.37095M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512                   95.6 us         95.2 us         7326 items_per_second=5.3754M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512                   95.7 us         95.3 us         7326 items_per_second=5.37027M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512_mean              95.7 us         95.3 us            9 items_per_second=5.37026M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512_median            95.7 us         95.3 us            9 items_per_second=5.37027M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::db>/512_stddev           0.084 us        0.084 us            9 items_per_second=4.72658k/s size=0
shrink_node256_to_node48_randomly<unodb::db>/2048                   427 us          423 us         1653 items_per_second=4.83776M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048                   427 us          423 us         1653 items_per_second=4.83821M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048                   428 us          424 us         1653 items_per_second=4.83218M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048                   427 us          423 us         1653 items_per_second=4.84438M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048                   428 us          424 us         1653 items_per_second=4.8306M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048                   427 us          423 us         1653 items_per_second=4.83846M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048                   427 us          423 us         1653 items_per_second=4.84054M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048                   428 us          424 us         1653 items_per_second=4.8319M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048                   427 us          423 us         1653 items_per_second=4.84294M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048_mean              427 us          423 us            9 items_per_second=4.83744M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048_median            427 us          423 us            9 items_per_second=4.83821M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::db>/2048_stddev          0.440 us        0.432 us            9 items_per_second=4.93659k/s size=0
RUNNING: ./micro_benchmark_node48 --benchmark_repetitions=9 --benchmark_filter=unodb::mutex_db --benchmark_out=/tmp/tmp2n6m41bp
2021-03-08T10:42:11+01:00
Running ./micro_benchmark_node48
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.06, 1.08, 1.02
-----------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                   Time             CPU   Iterations UserCounters...
-----------------------------------------------------------------------------------------------------------------------------
grow_node16_to_node48_sequentially<unodb::mutex_db>/8                    2.15 us         2.13 us       328330 items_per_second=3.75459M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8                    2.15 us         2.13 us       328330 items_per_second=3.75055M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8                    2.15 us         2.13 us       328330 items_per_second=3.74868M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8                    2.15 us         2.13 us       328330 items_per_second=3.75745M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8                    2.15 us         2.13 us       328330 items_per_second=3.75801M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8                    2.16 us         2.14 us       328330 items_per_second=3.73218M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8                    2.16 us         2.14 us       328330 items_per_second=3.73008M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8                    2.16 us         2.14 us       328330 items_per_second=3.7305M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8                    2.16 us         2.14 us       328330 items_per_second=3.73075M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8_mean               2.15 us         2.14 us            9 items_per_second=3.74364M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8_median             2.15 us         2.13 us            9 items_per_second=3.74868M/s size=20.3994k
grow_node16_to_node48_sequentially<unodb::mutex_db>/8_stddev            0.007 us        0.007 us            9 items_per_second=12.4704k/s size=0
grow_node16_to_node48_sequentially<unodb::mutex_db>/64                   10.8 us         10.7 us        65198 items_per_second=5.95601M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64                   10.8 us         10.7 us        65198 items_per_second=5.96329M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64                   10.8 us         10.7 us        65198 items_per_second=5.95768M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64                   10.8 us         10.7 us        65198 items_per_second=5.95906M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64                   10.8 us         10.7 us        65198 items_per_second=5.97977M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64                   10.7 us         10.6 us        65198 items_per_second=6.02498M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64                   10.7 us         10.6 us        65198 items_per_second=6.05129M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64                   10.6 us         10.6 us        65198 items_per_second=6.05941M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64                   10.6 us         10.6 us        65198 items_per_second=6.05774M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64_mean              10.7 us         10.7 us            9 items_per_second=6.00103M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64_median            10.8 us         10.7 us            9 items_per_second=5.97977M/s size=161.954k
grow_node16_to_node48_sequentially<unodb::mutex_db>/64_stddev           0.084 us        0.082 us            9 items_per_second=46.4601k/s size=0
grow_node16_to_node48_sequentially<unodb::mutex_db>/512                  84.1 us         83.8 us         8351 items_per_second=6.10617M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512                  84.1 us         83.8 us         8351 items_per_second=6.10801M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512                  84.2 us         83.9 us         8351 items_per_second=6.10257M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512                  84.3 us         84.1 us         8351 items_per_second=6.09055M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512                  84.0 us         83.8 us         8351 items_per_second=6.11073M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512                  83.7 us         83.5 us         8351 items_per_second=6.13308M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512                  83.9 us         83.7 us         8351 items_per_second=6.12021M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512                  84.0 us         83.8 us         8351 items_per_second=6.11046M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512                  83.8 us         83.6 us         8351 items_per_second=6.12308M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512_mean             84.0 us         83.8 us            9 items_per_second=6.11165M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512_median           84.0 us         83.8 us            9 items_per_second=6.11046M/s size=1.26364M
grow_node16_to_node48_sequentially<unodb::mutex_db>/512_stddev          0.176 us        0.170 us            9 items_per_second=12.4322k/s size=0
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096                  738 us          736 us          953 items_per_second=5.5682M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096                  738 us          735 us          953 items_per_second=5.57137M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096                  738 us          735 us          953 items_per_second=5.57153M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096                  738 us          736 us          953 items_per_second=5.56894M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096                  737 us          734 us          953 items_per_second=5.57907M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096                  737 us          734 us          953 items_per_second=5.57996M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096                  737 us          734 us          953 items_per_second=5.57863M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096                  736 us          734 us          953 items_per_second=5.58004M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096                  738 us          735 us          953 items_per_second=5.57003M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096_mean             737 us          735 us            9 items_per_second=5.5742M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096_median           738 us          735 us            9 items_per_second=5.57153M/s size=10.1082M
grow_node16_to_node48_sequentially<unodb::mutex_db>/4096_stddev         0.685 us        0.670 us            9 items_per_second=5.08418k/s size=0
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192                 1877 us         1876 us          374 items_per_second=4.36729M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192                 1874 us         1873 us          374 items_per_second=4.37472M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192                 1872 us         1871 us          374 items_per_second=4.37775M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192                 1871 us         1870 us          374 items_per_second=4.38132M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192                 1874 us         1873 us          374 items_per_second=4.37383M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192                 1871 us         1870 us          374 items_per_second=4.38091M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192                 1871 us         1870 us          374 items_per_second=4.38103M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192                 1872 us         1871 us          374 items_per_second=4.37926M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192                 1873 us         1872 us          374 items_per_second=4.37592M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192_mean            1873 us         1872 us            9 items_per_second=4.37689M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192_median          1872 us         1871 us            9 items_per_second=4.37775M/s size=20.2163M
grow_node16_to_node48_sequentially<unodb::mutex_db>/8192_stddev          1.92 us         1.95 us            9 items_per_second=4.56126k/s size=0
grow_node16_to_node48_randomly<unodb::mutex_db>/8                        2.17 us         2.16 us       323274 items_per_second=3.6982M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8                        2.19 us         2.17 us       323274 items_per_second=3.67922M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8                        2.19 us         2.18 us       323274 items_per_second=3.67706M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8                        2.20 us         2.18 us       323274 items_per_second=3.67018M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8                        2.20 us         2.18 us       323274 items_per_second=3.66939M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8                        2.20 us         2.19 us       323274 items_per_second=3.6595M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8                        2.20 us         2.18 us       323274 items_per_second=3.66256M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8                        2.19 us         2.18 us       323274 items_per_second=3.67606M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8                        2.18 us         2.16 us       323274 items_per_second=3.69552M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8_mean                   2.19 us         2.18 us            9 items_per_second=3.67641M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8_median                 2.19 us         2.18 us            9 items_per_second=3.67606M/s size=20.2891k
grow_node16_to_node48_randomly<unodb::mutex_db>/8_stddev                0.009 us        0.008 us            9 items_per_second=13.2956k/s size=0
grow_node16_to_node48_randomly<unodb::mutex_db>/64                       10.8 us         10.7 us        65364 items_per_second=5.96398M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64                       10.9 us         10.8 us        65364 items_per_second=5.95334M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64                       10.8 us         10.7 us        65364 items_per_second=5.97367M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64                       10.8 us         10.7 us        65364 items_per_second=5.962M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64                       10.9 us         10.8 us        65364 items_per_second=5.9456M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64                       10.8 us         10.7 us        65364 items_per_second=5.9541M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64                       10.8 us         10.7 us        65364 items_per_second=5.96806M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64                       10.8 us         10.7 us        65364 items_per_second=5.97827M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64                       10.8 us         10.7 us        65364 items_per_second=5.98022M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64_mean                  10.8 us         10.7 us            9 items_per_second=5.96436M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64_median                10.8 us         10.7 us            9 items_per_second=5.96398M/s size=161.734k
grow_node16_to_node48_randomly<unodb::mutex_db>/64_stddev               0.021 us        0.021 us            9 items_per_second=11.8831k/s size=0
grow_node16_to_node48_randomly<unodb::mutex_db>/512                      85.4 us         85.2 us         8227 items_per_second=6.00963M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512                      85.5 us         85.3 us         8227 items_per_second=6.00483M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512                      85.4 us         85.1 us         8227 items_per_second=6.01398M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512                      85.4 us         85.2 us         8227 items_per_second=6.00821M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512                      85.5 us         85.3 us         8227 items_per_second=6.00127M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512                      85.4 us         85.2 us         8227 items_per_second=6.00694M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512                      85.5 us         85.2 us         8227 items_per_second=6.00677M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512                      85.4 us         85.2 us         8227 items_per_second=6.01261M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512                      85.4 us         85.2 us         8227 items_per_second=6.01233M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512_mean                 85.4 us         85.2 us            9 items_per_second=6.00851M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512_median               85.4 us         85.2 us            9 items_per_second=6.00821M/s size=1.26353M
grow_node16_to_node48_randomly<unodb::mutex_db>/512_stddev              0.061 us        0.058 us            9 items_per_second=4.09545k/s size=0
grow_node16_to_node48_randomly<unodb::mutex_db>/4096                      788 us          785 us          890 items_per_second=5.21599M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096                      786 us          783 us          890 items_per_second=5.22803M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096                      788 us          785 us          890 items_per_second=5.21766M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096                      789 us          786 us          890 items_per_second=5.20843M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096                      788 us          785 us          890 items_per_second=5.21588M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096                      788 us          786 us          890 items_per_second=5.2125M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096                      787 us          785 us          890 items_per_second=5.22083M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096                      789 us          786 us          890 items_per_second=5.20856M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096                      787 us          784 us          890 items_per_second=5.22375M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096_mean                 788 us          785 us            9 items_per_second=5.21685M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096_median               788 us          785 us            9 items_per_second=5.21599M/s size=10.1081M
grow_node16_to_node48_randomly<unodb::mutex_db>/4096_stddev              1.02 us        0.994 us            9 items_per_second=6.60783k/s size=0
grow_node16_to_node48_randomly<unodb::mutex_db>/8192                     2728 us         2727 us          258 items_per_second=3.00375M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192                     2728 us         2727 us          258 items_per_second=3.00392M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192                     2741 us         2740 us          258 items_per_second=2.98994M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192                     2739 us         2738 us          258 items_per_second=2.99225M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192                     2740 us         2740 us          258 items_per_second=2.9903M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192                     2753 us         2751 us          258 items_per_second=2.97814M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192                     2759 us         2758 us          258 items_per_second=2.97076M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192                     2763 us         2762 us          258 items_per_second=2.96611M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192                     2762 us         2761 us          258 items_per_second=2.96754M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192_mean                2746 us         2745 us            9 items_per_second=2.98475M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192_median              2741 us         2740 us            9 items_per_second=2.98994M/s size=20.2162M
grow_node16_to_node48_randomly<unodb::mutex_db>/8192_stddev              13.6 us         13.5 us            9 items_per_second=14.6845k/s size=0
node48_sequential_add<unodb::mutex_db>/2                                 5.89 us         5.89 us       118970 items_per_second=10.5325M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2                                 5.89 us         5.89 us       118970 items_per_second=10.5281M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2                                 5.89 us         5.89 us       118970 items_per_second=10.5334M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2                                 5.91 us         5.91 us       118970 items_per_second=10.4942M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2                                 5.90 us         5.90 us       118970 items_per_second=10.5068M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2                                 5.90 us         5.90 us       118970 items_per_second=10.5172M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2                                 5.91 us         5.91 us       118970 items_per_second=10.4959M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2                                 5.89 us         5.90 us       118970 items_per_second=10.5167M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2                                 5.95 us         5.95 us       118970 items_per_second=10.4134M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2_mean                            5.90 us         5.90 us            9 items_per_second=10.5042M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2_median                          5.90 us         5.90 us            9 items_per_second=10.5167M/s size=12.1895k
node48_sequential_add<unodb::mutex_db>/2_stddev                         0.021 us        0.021 us            9 items_per_second=37.0285k/s size=0
node48_sequential_add<unodb::mutex_db>/8                                 20.6 us         20.6 us        34007 items_per_second=12.0489M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8                                 20.6 us         20.6 us        34007 items_per_second=12.0331M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8                                 20.6 us         20.6 us        34007 items_per_second=12.0234M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8                                 20.8 us         20.8 us        34007 items_per_second=11.9319M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8                                 20.8 us         20.7 us        34007 items_per_second=11.9536M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8                                 20.7 us         20.7 us        34007 items_per_second=11.9903M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8                                 20.7 us         20.7 us        34007 items_per_second=11.9897M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8                                 20.7 us         20.7 us        34007 items_per_second=11.9928M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8                                 20.7 us         20.7 us        34007 items_per_second=11.9885M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8_mean                            20.7 us         20.7 us            9 items_per_second=11.9947M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8_median                          20.7 us         20.7 us            9 items_per_second=11.9903M/s size=48.6953k
node48_sequential_add<unodb::mutex_db>/8_stddev                         0.066 us        0.064 us            9 items_per_second=37.0181k/s size=0
node48_sequential_add<unodb::mutex_db>/64                                 177 us          177 us         3927 items_per_second=11.7489M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64                                 177 us          176 us         3927 items_per_second=11.772M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64                                 177 us          177 us         3927 items_per_second=11.7149M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64                                 177 us          177 us         3927 items_per_second=11.7499M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64                                 177 us          177 us         3927 items_per_second=11.7667M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64                                 177 us          177 us         3927 items_per_second=11.7549M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64                                 177 us          177 us         3927 items_per_second=11.735M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64                                 177 us          177 us         3927 items_per_second=11.7466M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64                                 177 us          177 us         3927 items_per_second=11.7398M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64_mean                            177 us          177 us            9 items_per_second=11.7476M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64_median                          177 us          177 us            9 items_per_second=11.7489M/s size=402.013k
node48_sequential_add<unodb::mutex_db>/64_stddev                        0.261 us        0.256 us            9 items_per_second=16.9901k/s size=0
node48_sequential_add<unodb::mutex_db>/512                               1543 us         1542 us          454 items_per_second=10.8938M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512                               1543 us         1543 us          454 items_per_second=10.8921M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512                               1541 us         1541 us          454 items_per_second=10.9032M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512                               1540 us         1540 us          454 items_per_second=10.911M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512                               1541 us         1541 us          454 items_per_second=10.9058M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512                               1544 us         1544 us          454 items_per_second=10.8807M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512                               1542 us         1542 us          454 items_per_second=10.898M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512                               1541 us         1541 us          454 items_per_second=10.9017M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512                               1542 us         1542 us          454 items_per_second=10.8983M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512_mean                          1542 us         1542 us            9 items_per_second=10.8983M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512_median                        1542 us         1542 us            9 items_per_second=10.8983M/s size=3.16333M
node48_sequential_add<unodb::mutex_db>/512_stddev                        1.25 us         1.25 us            9 items_per_second=8.80522k/s size=0
node48_sequential_add<unodb::mutex_db>/4096                             17855 us        17855 us           39 items_per_second=7.52839M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096                             17842 us        17841 us           39 items_per_second=7.53406M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096                             17884 us        17883 us           39 items_per_second=7.51644M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096                             17829 us        17828 us           39 items_per_second=7.53965M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096                             17832 us        17831 us           39 items_per_second=7.53822M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096                             17852 us        17850 us           39 items_per_second=7.53015M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096                             17825 us        17823 us           39 items_per_second=7.54155M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096                             17805 us        17803 us           39 items_per_second=7.55024M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096                             17824 us        17823 us           39 items_per_second=7.54182M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096_mean                        17839 us        17837 us            9 items_per_second=7.53561M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096_median                      17832 us        17831 us            9 items_per_second=7.53822M/s size=25.3126M
node48_sequential_add<unodb::mutex_db>/4096_stddev                       22.9 us         23.1 us            9 items_per_second=9.7645k/s size=0
node48_random_add<unodb::mutex_db>/2                                     5.07 us         5.07 us       138257 items_per_second=12.2367M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2                                     5.06 us         5.06 us       138257 items_per_second=12.2564M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2                                     5.07 us         5.07 us       138257 items_per_second=12.2355M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2                                     5.04 us         5.04 us       138257 items_per_second=12.304M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2                                     5.03 us         5.03 us       138257 items_per_second=12.3216M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2                                     5.07 us         5.07 us       138257 items_per_second=12.2287M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2                                     5