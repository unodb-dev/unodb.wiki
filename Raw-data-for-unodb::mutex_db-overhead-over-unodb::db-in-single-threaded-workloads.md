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
<summary>perf stat micro_benchmark_node4 --benchmark_filter=unodb::db</summary>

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

