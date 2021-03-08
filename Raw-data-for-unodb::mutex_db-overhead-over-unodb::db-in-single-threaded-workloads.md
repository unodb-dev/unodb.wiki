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
node48_random_add<unodb::mutex_db>/2                                     5.06 us         5.06 us       138257 items_per_second=12.2532M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2                                     5.09 us         5.08 us       138257 items_per_second=12.1948M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2                                     5.08 us         5.08 us       138257 items_per_second=12.2039M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2_mean                                5.06 us         5.06 us            9 items_per_second=12.2483M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2_median                              5.07 us         5.07 us            9 items_per_second=12.2367M/s size=12.1895k
node48_random_add<unodb::mutex_db>/2_stddev                             0.018 us        0.017 us            9 items_per_second=41.967k/s size=0
node48_random_add<unodb::mutex_db>/8                                     17.7 us         17.7 us        39663 items_per_second=14.0414M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8                                     17.7 us         17.7 us        39663 items_per_second=14.0292M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8                                     17.7 us         17.7 us        39663 items_per_second=14.0224M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8                                     17.7 us         17.6 us        39663 items_per_second=14.0626M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8                                     17.7 us         17.6 us        39663 items_per_second=14.0614M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8                                     17.7 us         17.7 us        39663 items_per_second=14.0312M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8                                     17.7 us         17.6 us        39663 items_per_second=14.0621M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8                                     17.7 us         17.7 us        39663 items_per_second=14.0374M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8                                     17.7 us         17.7 us        39663 items_per_second=14.0451M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8_mean                                17.7 us         17.7 us            9 items_per_second=14.0437M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8_median                              17.7 us         17.7 us            9 items_per_second=14.0414M/s size=48.6953k
node48_random_add<unodb::mutex_db>/8_stddev                             0.018 us        0.019 us            9 items_per_second=15.3203k/s size=0
node48_random_add<unodb::mutex_db>/64                                     151 us          150 us         4652 items_per_second=13.8097M/s size=402.013k
node48_random_add<unodb::mutex_db>/64                                     151 us          151 us         4652 items_per_second=13.7951M/s size=402.013k
node48_random_add<unodb::mutex_db>/64                                     151 us          151 us         4652 items_per_second=13.7794M/s size=402.013k
node48_random_add<unodb::mutex_db>/64                                     151 us          150 us         4652 items_per_second=13.8105M/s size=402.013k
node48_random_add<unodb::mutex_db>/64                                     151 us          151 us         4652 items_per_second=13.787M/s size=402.013k
node48_random_add<unodb::mutex_db>/64                                     151 us          151 us         4652 items_per_second=13.7903M/s size=402.013k
node48_random_add<unodb::mutex_db>/64                                     151 us          151 us         4652 items_per_second=13.7648M/s size=402.013k
node48_random_add<unodb::mutex_db>/64                                     151 us          151 us         4652 items_per_second=13.7971M/s size=402.013k
node48_random_add<unodb::mutex_db>/64                                     151 us          151 us         4652 items_per_second=13.7826M/s size=402.013k
node48_random_add<unodb::mutex_db>/64_mean                                151 us          151 us            9 items_per_second=13.7907M/s size=402.013k
node48_random_add<unodb::mutex_db>/64_median                              151 us          151 us            9 items_per_second=13.7903M/s size=402.013k
node48_random_add<unodb::mutex_db>/64_stddev                            0.163 us        0.159 us            9 items_per_second=14.5488k/s size=0
node48_random_add<unodb::mutex_db>/512                                   1520 us         1519 us          461 items_per_second=11.059M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512                                   1521 us         1521 us          461 items_per_second=11.0488M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512                                   1522 us         1522 us          461 items_per_second=11.0391M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512                                   1519 us         1519 us          461 items_per_second=11.0606M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512                                   1520 us         1520 us          461 items_per_second=11.0544M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512                                   1521 us         1521 us          461 items_per_second=11.0459M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512                                   1517 us         1517 us          461 items_per_second=11.0751M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512                                   1519 us         1519 us          461 items_per_second=11.0638M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512                                   1521 us         1521 us          461 items_per_second=11.0494M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512_mean                              1520 us         1520 us            9 items_per_second=11.0551M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512_median                            1520 us         1520 us            9 items_per_second=11.0544M/s size=3.16333M
node48_random_add<unodb::mutex_db>/512_stddev                            1.49 us         1.49 us            9 items_per_second=10.8228k/s size=0
node48_random_add<unodb::mutex_db>/4096                                 20282 us        20281 us           35 items_per_second=6.62762M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096                                 20298 us        20297 us           35 items_per_second=6.62244M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096                                 20263 us        20262 us           35 items_per_second=6.634M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096                                 20289 us        20287 us           35 items_per_second=6.62583M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096                                 20356 us        20354 us           35 items_per_second=6.60397M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096                                 20334 us        20333 us           35 items_per_second=6.61072M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096                                 20311 us        20309 us           35 items_per_second=6.61838M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096                                 20333 us        20332 us           35 items_per_second=6.61108M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096                                 20298 us        20297 us           35 items_per_second=6.62234M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096_mean                            20307 us        20306 us            9 items_per_second=6.6196M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096_median                          20298 us        20297 us            9 items_per_second=6.62234M/s size=25.3126M
node48_random_add<unodb::mutex_db>/4096_stddev                           29.2 us         29.2 us            9 items_per_second=9.50919k/s size=0
minimal_node48_tree_full_scan<unodb::mutex_db>/4                         2.57 us         2.57 us       272234 items_per_second=26.4283M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4                         2.58 us         2.58 us       272234 items_per_second=26.4071M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4                         2.59 us         2.59 us       272234 items_per_second=26.2814M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4                         2.57 us         2.57 us       272234 items_per_second=26.431M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4                         2.57 us         2.57 us       272234 items_per_second=26.4466M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4                         2.58 us         2.58 us       272234 items_per_second=26.39M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4                         2.57 us         2.57 us       272234 items_per_second=26.4122M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4                         2.57 us         2.57 us       272234 items_per_second=26.4226M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4                         2.57 us         2.57 us       272234 items_per_second=26.4335M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4_mean                    2.58 us         2.58 us            9 items_per_second=26.4059M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4_median                  2.57 us         2.57 us            9 items_per_second=26.4226M/s size=10.1133k
minimal_node48_tree_full_scan<unodb::mutex_db>/4_stddev                 0.005 us        0.005 us            9 items_per_second=49.5202k/s size=0
minimal_node48_tree_full_scan<unodb::mutex_db>/8                         5.13 us         5.13 us       136549 items_per_second=26.5167M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8                         5.14 us         5.14 us       136549 items_per_second=26.4558M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8                         5.15 us         5.15 us       136549 items_per_second=26.4328M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8                         5.15 us         5.15 us       136549 items_per_second=26.3999M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8                         5.15 us         5.15 us       136549 items_per_second=26.3948M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8                         5.14 us         5.14 us       136549 items_per_second=26.4506M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8                         5.15 us         5.15 us       136549 items_per_second=26.4041M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8                         5.14 us         5.14 us       136549 items_per_second=26.4531M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8                         5.16 us         5.16 us       136549 items_per_second=26.3538M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8_mean                    5.15 us         5.15 us            9 items_per_second=26.4291M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8_median                  5.15 us         5.15 us            9 items_per_second=26.4328M/s size=20.2891k
minimal_node48_tree_full_scan<unodb::mutex_db>/8_stddev                 0.009 us        0.009 us            9 items_per_second=47.1143k/s size=0
minimal_node48_tree_full_scan<unodb::mutex_db>/64                        49.2 us         49.2 us        14217 items_per_second=22.1062M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64                        49.2 us         49.2 us        14217 items_per_second=22.1081M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64                        49.3 us         49.3 us        14217 items_per_second=22.0724M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64                        49.3 us         49.3 us        14217 items_per_second=22.0834M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64                        49.4 us         49.4 us        14217 items_per_second=22.0448M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64                        49.3 us         49.3 us        14217 items_per_second=22.0678M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64                        49.4 us         49.4 us        14217 items_per_second=22.0229M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64                        49.4 us         49.4 us        14217 items_per_second=22.0451M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64                        49.2 us         49.2 us        14217 items_per_second=22.0943M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64_mean                   49.3 us         49.3 us            9 items_per_second=22.0717M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64_median                 49.3 us         49.3 us            9 items_per_second=22.0724M/s size=163.188k
minimal_node48_tree_full_scan<unodb::mutex_db>/64_stddev                0.066 us        0.066 us            9 items_per_second=29.5559k/s size=0
minimal_node48_tree_full_scan<unodb::mutex_db>/512                        462 us          462 us         1518 items_per_second=18.8591M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512                        461 us          461 us         1518 items_per_second=18.8627M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512                        461 us          461 us         1518 items_per_second=18.8652M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512                        461 us          461 us         1518 items_per_second=18.8738M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512                        461 us          461 us         1518 items_per_second=18.8734M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512                        463 us          463 us         1518 items_per_second=18.8092M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512                        463 us          463 us         1518 items_per_second=18.7898M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512                        462 us          462 us         1518 items_per_second=18.8418M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512                        461 us          461 us         1518 items_per_second=18.8611M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512_mean                   462 us          462 us            9 items_per_second=18.8485M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512_median                 461 us          461 us            9 items_per_second=18.8611M/s size=1.27794M
minimal_node48_tree_full_scan<unodb::mutex_db>/512_stddev               0.729 us        0.728 us            9 items_per_second=29.6815k/s size=0
minimal_node48_tree_full_scan<unodb::mutex_db>/4096                      4141 us         4141 us          169 items_per_second=16.8155M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096                      4144 us         4143 us          169 items_per_second=16.8053M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096                      4143 us         4143 us          169 items_per_second=16.8064M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096                      4138 us         4138 us          169 items_per_second=16.8277M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096                      4133 us         4133 us          169 items_per_second=16.8488M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096                      4148 us         4148 us          169 items_per_second=16.7875M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096                      4148 us         4148 us          169 items_per_second=16.7872M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096                      4144 us         4144 us          169 items_per_second=16.8043M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096                      4141 us         4141 us          169 items_per_second=16.8136M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096_mean                 4142 us         4142 us            9 items_per_second=16.8107M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096_median               4143 us         4143 us            9 items_per_second=16.8064M/s size=10.2257M
minimal_node48_tree_full_scan<unodb::mutex_db>/4096_stddev               4.70 us         4.73 us            9 items_per_second=19.2207k/s size=0
minimal_node48_tree_full_scan<unodb::mutex_db>/6144                      7044 us         7044 us           99 items_per_second=14.8281M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144                      7037 us         7036 us           99 items_per_second=14.8439M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144                      7031 us         7031 us           99 items_per_second=14.8546M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144                      7073 us         7073 us           99 items_per_second=14.7682M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144                      7059 us         7059 us           99 items_per_second=14.7966M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144                      7031 us         7031 us           99 items_per_second=14.8562M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144                      7075 us         7075 us           99 items_per_second=14.7629M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144                      7044 us         7044 us           99 items_per_second=14.8285M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144                      7043 us         7043 us           99 items_per_second=14.831M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144_mean                 7048 us         7048 us            9 items_per_second=14.8189M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144_median               7044 us         7044 us            9 items_per_second=14.8285M/s size=15.3397M
minimal_node48_tree_full_scan<unodb::mutex_db>/6144_stddev               16.8 us         16.7 us            9 items_per_second=35.0361k/s size=0
minimal_node48_tree_random_gets<unodb::mutex_db>/4                      0.514 us        0.516 us      1353654 items_per_second=1.93784M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4                      0.514 us        0.516 us      1353654 items_per_second=1.93746M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4                      0.514 us        0.516 us      1353654 items_per_second=1.9379M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4                      0.512 us        0.515 us      1353654 items_per_second=1.9429M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4                      0.512 us        0.514 us      1353654 items_per_second=1.94495M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4                      0.513 us        0.516 us      1353654 items_per_second=1.93984M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4                      0.512 us        0.514 us      1353654 items_per_second=1.94374M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4                      0.512 us        0.514 us      1353654 items_per_second=1.94418M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4                      0.513 us        0.515 us      1353654 items_per_second=1.94246M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4_mean                 0.513 us        0.515 us            9 items_per_second=1.94125M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4_median               0.513 us        0.515 us            9 items_per_second=1.94246M/s size=10.1133k
minimal_node48_tree_random_gets<unodb::mutex_db>/4_stddev               0.001 us        0.001 us            9 items_per_second=2.99639k/s size=0
minimal_node48_tree_random_gets<unodb::mutex_db>/8                      0.514 us        0.516 us      1357425 items_per_second=1.9377M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8                      0.514 us        0.516 us      1357425 items_per_second=1.93807M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8                      0.513 us        0.515 us      1357425 items_per_second=1.94037M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8                      0.513 us        0.515 us      1357425 items_per_second=1.9424M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8                      0.513 us        0.516 us      1357425 items_per_second=1.93964M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8                      0.513 us        0.515 us      1357425 items_per_second=1.94121M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8                      0.513 us        0.515 us      1357425 items_per_second=1.94033M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8                      0.513 us        0.515 us      1357425 items_per_second=1.94023M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8                      0.513 us        0.516 us      1357425 items_per_second=1.93935M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8_mean                 0.513 us        0.515 us            9 items_per_second=1.93992M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8_median               0.513 us        0.515 us            9 items_per_second=1.94023M/s size=20.2891k
minimal_node48_tree_random_gets<unodb::mutex_db>/8_stddev               0.000 us        0.000 us            9 items_per_second=1.45866k/s size=0
minimal_node48_tree_random_gets<unodb::mutex_db>/64                     0.524 us        0.526 us      1326010 items_per_second=1.90147M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64                     0.524 us        0.526 us      1326010 items_per_second=1.90219M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64                     0.524 us        0.526 us      1326010 items_per_second=1.90123M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64                     0.525 us        0.527 us      1326010 items_per_second=1.89882M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64                     0.524 us        0.525 us      1326010 items_per_second=1.90377M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64                     0.524 us        0.526 us      1326010 items_per_second=1.90167M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64                     0.524 us        0.526 us      1326010 items_per_second=1.90238M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64                     0.526 us        0.528 us      1326010 items_per_second=1.89474M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64                     0.525 us        0.526 us      1326010 items_per_second=1.89937M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64_mean                0.524 us        0.526 us            9 items_per_second=1.90063M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64_median              0.524 us        0.526 us            9 items_per_second=1.90147M/s size=163.188k
minimal_node48_tree_random_gets<unodb::mutex_db>/64_stddev              0.001 us        0.001 us            9 items_per_second=2.6687k/s size=0
minimal_node48_tree_random_gets<unodb::mutex_db>/512                    0.540 us        0.542 us      1291557 items_per_second=1.84487M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512                    0.540 us        0.543 us      1291557 items_per_second=1.84321M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512                    0.539 us        0.542 us      1291557 items_per_second=1.84556M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512                    0.541 us        0.543 us      1291557 items_per_second=1.84092M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512                    0.540 us        0.542 us      1291557 items_per_second=1.84489M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512                    0.540 us        0.543 us      1291557 items_per_second=1.84292M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512                    0.540 us        0.542 us      1291557 items_per_second=1.8443M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512                    0.541 us        0.544 us      1291557 items_per_second=1.83853M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512                    0.539 us        0.542 us      1291557 items_per_second=1.84639M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512_mean               0.540 us        0.542 us            9 items_per_second=1.84351M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512_median             0.540 us        0.542 us            9 items_per_second=1.8443M/s size=1.27794M
minimal_node48_tree_random_gets<unodb::mutex_db>/512_stddev             0.001 us        0.001 us            9 items_per_second=2.47081k/s size=0
minimal_node48_tree_random_gets<unodb::mutex_db>/4096                   0.562 us        0.564 us      1218931 items_per_second=1.7739M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096                   0.562 us        0.564 us      1218931 items_per_second=1.77422M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096                   0.561 us        0.562 us      1218931 items_per_second=1.77805M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096                   0.560 us        0.562 us      1218931 items_per_second=1.77973M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096                   0.561 us        0.563 us      1218931 items_per_second=1.77588M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096                   0.560 us        0.562 us      1218931 items_per_second=1.78031M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096                   0.561 us        0.563 us      1218931 items_per_second=1.77684M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096                   0.561 us        0.563 us      1218931 items_per_second=1.77582M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096                   0.560 us        0.562 us      1218931 items_per_second=1.77873M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096_mean              0.561 us        0.563 us            9 items_per_second=1.77705M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096_median            0.561 us        0.563 us            9 items_per_second=1.77684M/s size=10.2257M
minimal_node48_tree_random_gets<unodb::mutex_db>/4096_stddev            0.001 us        0.001 us            9 items_per_second=2.30576k/s size=0
minimal_node48_tree_random_gets<unodb::mutex_db>/6144                   0.576 us        0.578 us      1166986 items_per_second=1.73008M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144                   0.577 us        0.579 us      1166986 items_per_second=1.72697M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144                   0.577 us        0.579 us      1166986 items_per_second=1.72676M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144                   0.575 us        0.577 us      1166986 items_per_second=1.73319M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144                   0.575 us        0.577 us      1166986 items_per_second=1.73268M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144                   0.580 us        0.582 us      1166986 items_per_second=1.71788M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144                   0.577 us        0.579 us      1166986 items_per_second=1.72626M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144                   0.580 us        0.582 us      1166986 items_per_second=1.71898M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144                   0.578 us        0.580 us      1166986 items_per_second=1.72287M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144_mean              0.577 us        0.579 us            9 items_per_second=1.72618M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144_median            0.577 us        0.579 us            9 items_per_second=1.72676M/s size=15.3397M
minimal_node48_tree_random_gets<unodb::mutex_db>/6144_stddev            0.002 us        0.002 us            9 items_per_second=5.46869k/s size=0
full_node48_tree_full_scan<unodb::mutex_db>/128                          4.74 us         4.74 us       147601 items_per_second=26.9939M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128                          4.75 us         4.75 us       147601 items_per_second=26.9445M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128                          4.74 us         4.74 us       147601 items_per_second=27.0014M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128                          4.74 us         4.74 us       147601 items_per_second=27M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128                          4.74 us         4.74 us       147601 items_per_second=27.0057M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128                          4.74 us         4.74 us       147601 items_per_second=26.9982M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128                          4.74 us         4.74 us       147601 items_per_second=26.9962M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128                          4.74 us         4.74 us       147601 items_per_second=26.993M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128                          4.74 us         4.74 us       147601 items_per_second=26.9962M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128_mean                     4.74 us         4.74 us            9 items_per_second=26.9921M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128_median                   4.74 us         4.74 us            9 items_per_second=26.9962M/s size=16.0938k
full_node48_tree_full_scan<unodb::mutex_db>/128_stddev                  0.003 us        0.003 us            9 items_per_second=18.2703k/s size=0
full_node48_tree_full_scan<unodb::mutex_db>/512                          19.2 us         19.2 us        36462 items_per_second=26.6373M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512                          19.2 us         19.2 us        36462 items_per_second=26.6541M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512                          19.2 us         19.2 us        36462 items_per_second=26.6255M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512                          19.2 us         19.2 us        36462 items_per_second=26.6488M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512                          19.2 us         19.2 us        36462 items_per_second=26.6428M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512                          19.2 us         19.2 us        36462 items_per_second=26.6595M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512                          19.2 us         19.2 us        36462 items_per_second=26.6551M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512                          19.2 us         19.2 us        36462 items_per_second=26.623M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512                          19.2 us         19.2 us        36462 items_per_second=26.6528M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512_mean                     19.2 us         19.2 us            9 items_per_second=26.6443M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512_median                   19.2 us         19.2 us            9 items_per_second=26.6488M/s size=63.7031k
full_node48_tree_full_scan<unodb::mutex_db>/512_stddev                  0.010 us        0.010 us            9 items_per_second=13.1965k/s size=0
full_node48_tree_full_scan<unodb::mutex_db>/4096                          181 us          181 us         3857 items_per_second=22.5857M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096                          182 us          182 us         3857 items_per_second=22.5513M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096                          181 us          181 us         3857 items_per_second=22.595M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096                          181 us          181 us         3857 items_per_second=22.5775M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096                          182 us          182 us         3857 items_per_second=22.5639M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096                          182 us          182 us         3857 items_per_second=22.5617M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096                          181 us          181 us         3857 items_per_second=22.5817M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096                          182 us          182 us         3857 items_per_second=22.5441M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096                          181 us          181 us         3857 items_per_second=22.5935M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096_mean                     181 us          181 us            9 items_per_second=22.5727M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096_median                   181 us          181 us            9 items_per_second=22.5775M/s size=507.938k
full_node48_tree_full_scan<unodb::mutex_db>/4096_stddev                 0.147 us        0.147 us            9 items_per_second=18.2968k/s size=0
full_node48_tree_full_scan<unodb::mutex_db>/32768                        1465 us         1465 us          478 items_per_second=22.3656M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768                        1466 us         1466 us          478 items_per_second=22.3489M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768                        1466 us         1466 us          478 items_per_second=22.3549M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768                        1467 us         1467 us          478 items_per_second=22.3344M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768                        1464 us         1464 us          478 items_per_second=22.3874M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768                        1464 us         1464 us          478 items_per_second=22.3774M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768                        1466 us         1466 us          478 items_per_second=22.3558M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768                        1464 us         1464 us          478 items_per_second=22.3798M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768                        1464 us         1464 us          478 items_per_second=22.3823M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768_mean                   1465 us         1465 us            9 items_per_second=22.3652M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768_median                 1465 us         1465 us            9 items_per_second=22.3656M/s size=3.96761M
full_node48_tree_full_scan<unodb::mutex_db>/32768_stddev                 1.17 us         1.17 us            9 items_per_second=17.8746k/s size=0
full_node48_tree_full_scan<unodb::mutex_db>/131064                       7205 us         7205 us           97 items_per_second=18.191M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064                       7208 us         7209 us           97 items_per_second=18.1817M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064                       7216 us         7215 us           97 items_per_second=18.1645M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064                       7208 us         7207 us           97 items_per_second=18.1844M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064                       7210 us         7209 us           97 items_per_second=18.1798M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064                       7199 us         7199 us           97 items_per_second=18.2067M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064                       7203 us         7203 us           97 items_per_second=18.195M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064                       7219 us         7219 us           97 items_per_second=18.1566M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064                       7207 us         7207 us           97 items_per_second=18.1857M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064_mean                  7208 us         7208 us            9 items_per_second=18.1828M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064_median                7208 us         7207 us            9 items_per_second=18.1844M/s size=15.8692M
full_node48_tree_full_scan<unodb::mutex_db>/131064_stddev                6.14 us         5.99 us            9 items_per_second=15.1161k/s size=0
full_node48_tree_random_gets<unodb::mutex_db>/128                        65.9 us         66.0 us        10635 items_per_second=1.93829M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128                        65.8 us         66.0 us        10635 items_per_second=1.93859M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128                        65.8 us         66.0 us        10635 items_per_second=1.94052M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128                        65.8 us         65.9 us        10635 items_per_second=1.94178M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128                        65.9 us         66.1 us        10635 items_per_second=1.93789M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128                        65.7 us         65.9 us        10635 items_per_second=1.94234M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128                        65.6 us         65.8 us        10635 items_per_second=1.94442M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128                        65.7 us         65.9 us        10635 items_per_second=1.94156M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128                        65.7 us         65.9 us        10635 items_per_second=1.94311M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128_mean                   65.8 us         65.9 us            9 items_per_second=1.94094M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128_median                 65.8 us         65.9 us            9 items_per_second=1.94156M/s size=16.0938k
full_node48_tree_random_gets<unodb::mutex_db>/128_stddev                0.077 us        0.078 us            9 items_per_second=2.28592k/s size=0
full_node48_tree_random_gets<unodb::mutex_db>/512                         264 us          264 us         2651 items_per_second=1.93578M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512                         264 us          264 us         2651 items_per_second=1.93716M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512                         264 us          265 us         2651 items_per_second=1.9331M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512                         264 us          264 us         2651 items_per_second=1.93754M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512                         264 us          264 us         2651 items_per_second=1.93711M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512                         264 us          264 us         2651 items_per_second=1.93753M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512                         264 us          265 us         2651 items_per_second=1.93442M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512                         264 us          264 us         2651 items_per_second=1.93712M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512                         263 us          264 us         2651 items_per_second=1.93961M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512_mean                    264 us          264 us            9 items_per_second=1.9366M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512_median                  264 us          264 us            9 items_per_second=1.93712M/s size=63.7031k
full_node48_tree_random_gets<unodb::mutex_db>/512_stddev                0.249 us        0.262 us            9 items_per_second=1.91571k/s size=0
full_node48_tree_random_gets<unodb::mutex_db>/4096                       2169 us         2173 us          322 items_per_second=1.88486M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096                       2179 us         2183 us          322 items_per_second=1.8763M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096                       2172 us         2176 us          322 items_per_second=1.88248M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096                       2170 us         2174 us          322 items_per_second=1.8843M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096                       2169 us         2172 us          322 items_per_second=1.88547M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096                       2173 us         2177 us          322 items_per_second=1.88175M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096                       2175 us         2178 us          322 items_per_second=1.88038M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096                       2176 us         2179 us          322 items_per_second=1.87964M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096                       2176 us         2180 us          322 items_per_second=1.87927M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096_mean                  2173 us         2177 us            9 items_per_second=1.88161M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096_median                2173 us         2177 us            9 items_per_second=1.88175M/s size=507.938k
full_node48_tree_random_gets<unodb::mutex_db>/4096_stddev                3.66 us         3.49 us            9 items_per_second=3.01234k/s size=0
full_node48_tree_random_gets<unodb::mutex_db>/32768                     17957 us        17994 us           38 items_per_second=1.82108M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768                     17978 us        18017 us           38 items_per_second=1.81871M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768                     17953 us        17990 us           38 items_per_second=1.82141M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768                     17925 us        17958 us           38 items_per_second=1.82469M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768                     17892 us        17924 us           38 items_per_second=1.82819M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768                     17937 us        17970 us           38 items_per_second=1.82346M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768                     17882 us        17913 us           38 items_per_second=1.82928M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768                     17883 us        17914 us           38 items_per_second=1.82916M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768                     17884 us        17915 us           38 items_per_second=1.82913M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768_mean                17921 us        17955 us            9 items_per_second=1.82501M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768_median              17925 us        17958 us            9 items_per_second=1.82469M/s size=3.96761M
full_node48_tree_random_gets<unodb::mutex_db>/32768_stddev               37.0 us         40.2 us            9 items_per_second=4.08056k/s size=0
full_node48_tree_random_gets<unodb::mutex_db>/131064                    80004 us        80727 us            9 items_per_second=1.62355M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064                    79957 us        80682 us            9 items_per_second=1.62445M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064                    79873 us        80580 us            9 items_per_second=1.62652M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064                    79874 us        80587 us            9 items_per_second=1.62637M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064                    80219 us        80953 us            9 items_per_second=1.61902M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064                    80077 us        80790 us            9 items_per_second=1.62227M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064                    80528 us        81279 us            9 items_per_second=1.61252M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064                    79948 us        80648 us            9 items_per_second=1.62514M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064                    80405 us        81125 us            9 items_per_second=1.61558M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064_mean               80098 us        80819 us            9 items_per_second=1.62171M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064_median             80004 us        80727 us            9 items_per_second=1.62355M/s size=15.8692M
full_node48_tree_random_gets<unodb::mutex_db>/131064_stddev               236 us          248 us            9 items_per_second=4.96321k/s size=0
full_node48_tree_sequential_delete<unodb::mutex_db>/192                  8.50 us         8.48 us        82442 items_per_second=14.6309M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192                  8.49 us         8.46 us        82442 items_per_second=14.6605M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192                  8.49 us         8.46 us        82442 items_per_second=14.6555M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192                  8.47 us         8.44 us        82442 items_per_second=14.6847M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192                  8.47 us         8.45 us        82442 items_per_second=14.6816M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192                  8.50 us         8.48 us        82442 items_per_second=14.6212M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192                  8.48 us         8.46 us        82442 items_per_second=14.6535M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192                  8.47 us         8.45 us        82442 items_per_second=14.6676M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192                  8.53 us         8.51 us        82442 items_per_second=14.5697M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192_mean             8.49 us         8.47 us            9 items_per_second=14.6472M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192_median           8.49 us         8.46 us            9 items_per_second=14.6555M/s size=23.7969k
full_node48_tree_sequential_delete<unodb::mutex_db>/192_stddev          0.020 us        0.021 us            9 items_per_second=35.785k/s size=0
full_node48_tree_sequential_delete<unodb::mutex_db>/512                  20.9 us         20.9 us        33496 items_per_second=15.5475M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512                  20.9 us         20.9 us        33496 items_per_second=15.5301M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512                  20.9 us         20.9 us        33496 items_per_second=15.5532M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512                  20.9 us         20.9 us        33496 items_per_second=15.5725M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512                  20.9 us         20.9 us        33496 items_per_second=15.5667M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512                  20.9 us         20.9 us        33496 items_per_second=15.5533M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512                  20.9 us         20.9 us        33496 items_per_second=15.5496M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512                  20.8 us         20.8 us        33496 items_per_second=15.6071M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512                  20.8 us         20.8 us        33496 items_per_second=15.6247M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512_mean             20.9 us         20.9 us            9 items_per_second=15.5672M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512_median           20.9 us         20.9 us            9 items_per_second=15.5533M/s size=63.7031k
full_node48_tree_sequential_delete<unodb::mutex_db>/512_stddev          0.039 us        0.041 us            9 items_per_second=30.3961k/s size=0
full_node48_tree_sequential_delete<unodb::mutex_db>/4096                 74.0 us         73.8 us         9487 items_per_second=14.2779M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096                 73.9 us         73.7 us         9487 items_per_second=14.2972M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096                 73.8 us         73.6 us         9487 items_per_second=14.3245M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096                 73.9 us         73.7 us         9487 items_per_second=14.3079M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096                 73.9 us         73.7 us         9487 items_per_second=14.2994M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096                 73.9 us         73.7 us         9487 items_per_second=14.3054M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096                 74.0 us         73.8 us         9487 items_per_second=14.282M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096                 74.0 us         73.8 us         9487 items_per_second=14.2908M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096                 73.9 us         73.6 us         9487 items_per_second=14.3125M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096_mean            73.9 us         73.7 us            9 items_per_second=14.2998M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096_median          73.9 us         73.7 us            9 items_per_second=14.2994M/s size=507.938k
full_node48_tree_sequential_delete<unodb::mutex_db>/4096_stddev         0.079 us        0.076 us            9 items_per_second=14.8081k/s size=0
full_node48_tree_sequential_delete<unodb::mutex_db>/32768                 532 us          531 us         1319 items_per_second=14.4962M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768                 531 us          531 us         1319 items_per_second=14.519M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768                 531 us          530 us         1319 items_per_second=14.5292M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768                 532 us          531 us         1319 items_per_second=14.509M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768                 533 us          532 us         1319 items_per_second=14.4825M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768                 531 us          531 us         1319 items_per_second=14.5152M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768                 532 us          532 us         1319 items_per_second=14.4903M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768                 532 us          532 us         1319 items_per_second=14.4849M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768                 532 us          531 us         1319 items_per_second=14.4955M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768_mean            532 us          531 us            9 items_per_second=14.5024M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768_median          532 us          531 us            9 items_per_second=14.4962M/s size=3.96761M
full_node48_tree_sequential_delete<unodb::mutex_db>/32768_stddev        0.625 us        0.598 us            9 items_per_second=16.3462k/s size=0
full_node48_tree_sequential_delete<unodb::mutex_db>/196608               1546 us         1544 us          454 items_per_second=11.6019M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608               1545 us         1544 us          454 items_per_second=11.6061M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608               1545 us         1544 us          454 items_per_second=11.606M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608               1541 us         1540 us          454 items_per_second=11.6345M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608               1544 us         1543 us          454 items_per_second=11.6143M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608               1550 us         1548 us          454 items_per_second=11.5738M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608               1569 us         1568 us          454 items_per_second=11.4308M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608               1555 us         1554 us          454 items_per_second=11.5315M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608               1576 us         1575 us          454 items_per_second=11.3793M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608_mean          1552 us         1551 us            9 items_per_second=11.5531M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608_median        1546 us         1544 us            9 items_per_second=11.6019M/s size=23.8046M
full_node48_tree_sequential_delete<unodb::mutex_db>/196608_stddev        12.2 us         12.1 us            9 items_per_second=89.7331k/s size=0
full_node48_tree_random_delete<unodb::mutex_db>/192                      7.69 us         7.67 us        91527 items_per_second=16.1767M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192                      7.68 us         7.66 us        91527 items_per_second=16.1908M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192                      7.69 us         7.67 us        91527 items_per_second=16.174M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192                      7.67 us         7.64 us        91527 items_per_second=16.2236M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192                      7.67 us         7.65 us        91527 items_per_second=16.2157M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192                      7.69 us         7.67 us        91527 items_per_second=16.175M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192                      7.68 us         7.66 us        91527 items_per_second=16.1931M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192                      7.70 us         7.68 us        91527 items_per_second=16.1542M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192                      7.69 us         7.67 us        91527 items_per_second=16.1678M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192_mean                 7.69 us         7.66 us            9 items_per_second=16.1857M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192_median               7.69 us         7.67 us            9 items_per_second=16.1767M/s size=23.7969k
full_node48_tree_random_delete<unodb::mutex_db>/192_stddev              0.010 us        0.011 us            9 items_per_second=22.5191k/s size=0
full_node48_tree_random_delete<unodb::mutex_db>/512                      19.2 us         19.1 us        36694 items_per_second=16.9883M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512                      19.2 us         19.1 us        36694 items_per_second=16.9861M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512                      19.1 us         19.1 us        36694 items_per_second=17.0059M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512                      19.2 us         19.1 us        36694 items_per_second=16.998M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512                      19.2 us         19.1 us        36694 items_per_second=16.9967M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512                      19.1 us         19.1 us        36694 items_per_second=17.0126M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512                      19.2 us         19.1 us        36694 items_per_second=16.9913M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512                      19.1 us         19.1 us        36694 items_per_second=17.0276M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512                      19.1 us         19.1 us        36694 items_per_second=17.0367M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512_mean                 19.1 us         19.1 us            9 items_per_second=17.0048M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512_median               19.2 us         19.1 us            9 items_per_second=16.998M/s size=63.7031k
full_node48_tree_random_delete<unodb::mutex_db>/512_stddev              0.020 us        0.020 us            9 items_per_second=17.7404k/s size=0
full_node48_tree_random_delete<unodb::mutex_db>/4096                     72.7 us         72.4 us         9687 items_per_second=14.5579M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096                     72.6 us         72.3 us         9687 items_per_second=14.5694M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096                     72.6 us         72.3 us         9687 items_per_second=14.5712M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096                     72.6 us         72.3 us         9687 items_per_second=14.5707M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096                     72.7 us         72.4 us         9687 items_per_second=14.5575M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096                     72.6 us         72.4 us         9687 items_per_second=14.5659M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096                     73.1 us         72.9 us         9687 items_per_second=14.4617M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096                     72.7 us         72.4 us         9687 items_per_second=14.5536M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096                     72.6 us         72.3 us         9687 items_per_second=14.5682M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096_mean                72.7 us         72.4 us            9 items_per_second=14.5529M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096_median              72.6 us         72.4 us            9 items_per_second=14.5659M/s size=507.938k
full_node48_tree_random_delete<unodb::mutex_db>/4096_stddev             0.176 us        0.174 us            9 items_per_second=34.8002k/s size=0
full_node48_tree_random_delete<unodb::mutex_db>/32768                     657 us          657 us         1064 items_per_second=11.7333M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768                     658 us          658 us         1064 items_per_second=11.711M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768                     659 us          658 us         1064 items_per_second=11.7053M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768                     660 us          659 us         1064 items_per_second=11.6817M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768                     660 us          659 us         1064 items_per_second=11.6841M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768                     660 us          659 us         1064 items_per_second=11.6883M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768                     656 us          655 us         1064 items_per_second=11.7588M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768                     647 us          646 us         1064 items_per_second=11.9228M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768                     648 us          647 us         1064 items_per_second=11.8977M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768_mean                656 us          655 us            9 items_per_second=11.7537M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768_median              658 us          658 us            9 items_per_second=11.711M/s size=3.96761M
full_node48_tree_random_delete<unodb::mutex_db>/32768_stddev             5.12 us         5.11 us            9 items_per_second=92.3681k/s size=0
full_node48_tree_random_delete<unodb::mutex_db>/196608                   3072 us         3069 us          227 items_per_second=5.83918M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608                   3065 us         3062 us          227 items_per_second=5.85238M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608                   3067 us         3063 us          227 items_per_second=5.84941M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608                   3071 us         3067 us          227 items_per_second=5.84165M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608                   3055 us         3051 us          227 items_per_second=5.87241M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608                   3060 us         3056 us          227 items_per_second=5.86265M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608                   3057 us         3054 us          227 items_per_second=5.86687M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608                   3060 us         3056 us          227 items_per_second=5.86264M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608                   3052 us         3049 us          227 items_per_second=5.87623M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608_mean              3062 us         3059 us            9 items_per_second=5.85816M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608_median            3060 us         3056 us            9 items_per_second=5.86264M/s size=23.8046M
full_node48_tree_random_delete<unodb::mutex_db>/196608_stddev            6.94 us         6.88 us            9 items_per_second=13.1761k/s size=0
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4                 1.52 us         1.47 us       477542 items_per_second=2.04769M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4                 1.52 us         1.47 us       477542 items_per_second=2.04561M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4                 1.52 us         1.47 us       477542 items_per_second=2.04472M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4                 1.51 us         1.46 us       477542 items_per_second=2.04952M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4                 1.52 us         1.46 us       477542 items_per_second=2.04805M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4                 1.52 us         1.47 us       477542 items_per_second=2.04468M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4                 1.52 us         1.46 us       477542 items_per_second=2.04888M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4                 1.51 us         1.47 us       477542 items_per_second=2.047M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4                 1.52 us         1.47 us       477542 items_per_second=2.04444M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4_mean            1.52 us         1.47 us            9 items_per_second=2.04673M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4_median          1.52 us         1.47 us            9 items_per_second=2.047M/s size=28.2529k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/4_stddev         0.003 us        0.001 us            9 items_per_second=1.93184k/s size=0
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8                 2.14 us         2.08 us       337067 items_per_second=3.37222M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8                 2.14 us         2.08 us       337067 items_per_second=3.36932M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8                 2.14 us         2.08 us       337067 items_per_second=3.36913M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8                 2.15 us         2.08 us       337067 items_per_second=3.36287M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8                 2.15 us         2.09 us       337067 items_per_second=3.35331M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8                 2.15 us         2.09 us       337067 items_per_second=3.35573M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8                 2.15 us         2.08 us       337067 items_per_second=3.36654M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8                 2.14 us         2.08 us       337067 items_per_second=3.37193M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8                 2.15 us         2.08 us       337067 items_per_second=3.36765M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8_mean            2.15 us         2.08 us            9 items_per_second=3.36541M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8_median          2.15 us         2.08 us            9 items_per_second=3.36765M/s size=58.0537k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/8_stddev         0.005 us        0.004 us            9 items_per_second=6.80804k/s size=0
  shrink_node256_to_node48_sequentially<unodb::mutex_db>/64                12.8 us         12.6 us        55364 items_per_second=4.98604M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64                12.8 us         12.6 us        55364 items_per_second=4.98213M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64                12.9 us         12.7 us        55364 items_per_second=4.97875M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64                12.8 us         12.6 us        55364 items_per_second=4.98622M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64                12.8 us         12.6 us        55364 items_per_second=4.98572M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64                12.8 us         12.6 us        55364 items_per_second=4.99849M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64                12.8 us         12.6 us        55364 items_per_second=4.99292M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64                12.8 us         12.6 us        55364 items_per_second=4.99789M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64                12.8 us         12.6 us        55364 items_per_second=5.00079M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64_mean           12.8 us         12.6 us            9 items_per_second=4.98988M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64_median         12.8 us         12.6 us            9 items_per_second=4.98622M/s size=474.421k
shrink_node256_to_node48_sequentially<unodb::mutex_db>/64_stddev        0.021 us        0.020 us            9 items_per_second=7.8724k/s size=0
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512               99.9 us         99.3 us         7044 items_per_second=5.14529M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512               99.9 us         99.3 us         7044 items_per_second=5.14501M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512              100.0 us         99.4 us         7044 items_per_second=5.14199M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512               99.8 us         99.2 us         7044 items_per_second=5.15189M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512               99.8 us         99.2 us         7044 items_per_second=5.14902M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512               99.9 us         99.2 us         7044 items_per_second=5.14906M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512               99.9 us         99.3 us         7044 items_per_second=5.1456M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512               99.9 us         99.2 us         7044 items_per_second=5.14966M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512               99.9 us         99.3 us         7044 items_per_second=5.14854M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512_mean          99.9 us         99.3 us            9 items_per_second=5.14734M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512_median        99.9 us         99.3 us            9 items_per_second=5.14854M/s size=3.71701M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/512_stddev       0.056 us        0.059 us            9 items_per_second=3.05293k/s size=0
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048               438 us          434 us         1612 items_per_second=4.71836M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048               438 us          434 us         1612 items_per_second=4.71174M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048               438 us          434 us         1612 items_per_second=4.71898M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048               438 us          434 us         1612 items_per_second=4.71635M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048               438 us          434 us         1612 items_per_second=4.71591M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048               438 us          435 us         1612 items_per_second=4.70999M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048               438 us          434 us         1612 items_per_second=4.71466M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048               438 us          434 us         1612 items_per_second=4.71836M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048               438 us          434 us         1612 items_per_second=4.71399M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048_mean          438 us          434 us            9 items_per_second=4.71537M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048_median        438 us          434 us            9 items_per_second=4.71591M/s size=14.8718M
shrink_node256_to_node48_sequentially<unodb::mutex_db>/2048_stddev      0.304 us        0.285 us            9 items_per_second=3.09513k/s size=0
shrink_node256_to_node48_randomly<unodb::mutex_db>/4                     1.76 us         1.72 us       408210 items_per_second=2.32673M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4                     1.76 us         1.72 us       408210 items_per_second=2.32572M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4                     1.76 us         1.72 us       408210 items_per_second=2.32634M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4                     1.76 us         1.72 us       408210 items_per_second=2.32575M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4                     1.76 us         1.72 us       408210 items_per_second=2.32438M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4                     1.77 us         1.72 us       408210 items_per_second=2.32543M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4                     1.76 us         1.72 us       408210 items_per_second=2.32849M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4                     1.76 us         1.72 us       408210 items_per_second=2.33047M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4                     1.77 us         1.72 us       408210 items_per_second=2.32543M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4_mean                1.76 us         1.72 us            9 items_per_second=2.32653M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4_median              1.76 us         1.72 us            9 items_per_second=2.32575M/s size=29.7383k
shrink_node256_to_node48_randomly<unodb::mutex_db>/4_stddev             0.003 us        0.001 us            9 items_per_second=1.86153k/s size=0
shrink_node256_to_node48_randomly<unodb::mutex_db>/8                     2.49 us         2.43 us       288245 items_per_second=3.29712M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8                     2.50 us         2.43 us       288245 items_per_second=3.29278M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8                     2.49 us         2.43 us       288245 items_per_second=3.29458M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8                     2.50 us         2.43 us       288245 items_per_second=3.28776M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8                     2.50 us         2.43 us       288245 items_per_second=3.28861M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8                     2.49 us         2.43 us       288245 items_per_second=3.292M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8                     2.49 us         2.43 us       288245 items_per_second=3.29302M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8                     2.49 us         2.43 us       288245 items_per_second=3.29431M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8                     2.49 us         2.43 us       288245 items_per_second=3.29636M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8_mean                2.49 us         2.43 us            9 items_per_second=3.29295M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8_median              2.49 us         2.43 us            9 items_per_second=3.29302M/s size=59.5391k
shrink_node256_to_node48_randomly<unodb::mutex_db>/8_stddev             0.003 us        0.002 us            9 items_per_second=3.16653k/s size=0
shrink_node256_to_node48_randomly<unodb::mutex_db>/64                    13.5 us         13.3 us        52672 items_per_second=4.8121M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64                    13.5 us         13.3 us        52672 items_per_second=4.8141M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64                    13.5 us         13.3 us        52672 items_per_second=4.81347M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64                    13.5 us         13.3 us        52672 items_per_second=4.81706M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64                    13.5 us         13.3 us        52672 items_per_second=4.8137M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64                    13.5 us         13.3 us        52672 items_per_second=4.81244M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64                    13.5 us         13.3 us        52672 items_per_second=4.81289M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64                    13.5 us         13.3 us        52672 items_per_second=4.81099M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64                    13.5 us         13.3 us        52672 items_per_second=4.81541M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64_mean               13.5 us         13.3 us            9 items_per_second=4.81357M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64_median             13.5 us         13.3 us            9 items_per_second=4.81347M/s size=475.906k
shrink_node256_to_node48_randomly<unodb::mutex_db>/64_stddev            0.007 us        0.005 us            9 items_per_second=1.81699k/s size=0
  shrink_node256_to_node48_randomly<unodb::mutex_db>/512                    101 us          100 us         6974 items_per_second=5.10092M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512                    101 us          100 us         6974 items_per_second=5.10375M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512                    101 us          100 us         6974 items_per_second=5.09897M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512                    101 us          100 us         6974 items_per_second=5.09897M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512                    101 us          100 us         6974 items_per_second=5.09954M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512                    101 us          101 us         6974 items_per_second=5.09284M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512                    101 us          100 us         6974 items_per_second=5.10371M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512                    101 us          100 us         6974 items_per_second=5.09458M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512                    101 us          101 us         6974 items_per_second=5.09213M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512_mean               101 us          100 us            9 items_per_second=5.09838M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512_median             101 us          100 us            9 items_per_second=5.09897M/s size=3.71846M
shrink_node256_to_node48_randomly<unodb::mutex_db>/512_stddev           0.087 us        0.085 us            9 items_per_second=4.32866k/s size=0
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048                   464 us          460 us         1523 items_per_second=4.44894M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048                   463 us          460 us         1523 items_per_second=4.45294M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048                   465 us          461 us         1523 items_per_second=4.44102M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048                   464 us          460 us         1523 items_per_second=4.44816M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048                   464 us          460 us         1523 items_per_second=4.44807M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048                   464 us          461 us         1523 items_per_second=4.44457M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048                   464 us          461 us         1523 items_per_second=4.44682M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048                   465 us          461 us         1523 items_per_second=4.44234M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048                   464 us          460 us         1523 items_per_second=4.4503M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048_mean              464 us          461 us            9 items_per_second=4.44702M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048_median            464 us          460 us            9 items_per_second=4.44807M/s size=14.8732M
shrink_node256_to_node48_randomly<unodb::mutex_db>/2048_stddev          0.412 us        0.394 us            9 items_per_second=3.80545k/s size=0
Comparing unodb::db to unodb::mutex_db (from ./micro_benchmark_node48)
Benchmark                                                                                            Time             CPU      Time Old      Time New       CPU Old       CPU New
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                             +0.0672         +0.0581             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                             +0.0679         +0.0588             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                             +0.0649         +0.0621             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                             +0.0660         +0.0565             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                             +0.0656         +0.0551             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                             +0.0685         +0.0610             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                             +0.0717         +0.0632             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                             +0.0704         +0.0619             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                             +0.0685         +0.0609             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8_mean                        +0.0678         +0.0597             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8_median                      +0.0674         +0.0579             2             2             2             2
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8_stddev                      +1.2661         +0.8976             0             0             0             0
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                            +0.0946         +0.0904            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                            +0.0929         +0.0888            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                            +0.0960         +0.0924            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                            +0.0927         +0.0905            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                            +0.0922         +0.0887            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                            +0.0913         +0.0888            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                            +0.0939         +0.0903            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                            +0.0944         +0.0903            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                            +0.0964         +0.0939            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64_mean                       +0.0938         +0.0905            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64_median                     +0.0922         +0.0887            10            11            10            11
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64_stddev                     +0.0429         +0.0198             0             0             0             0
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                           +0.0792         +0.0800            78            84            78            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                           +0.0791         +0.0798            78            84            78            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                           +0.0798         +0.0807            78            84            78            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                           +0.0800         +0.0813            78            84            78            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                           +0.0783         +0.0796            78            84            78            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                           +0.0766         +0.0773            78            84            77            83
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                           +0.0800         +0.0811            78            84            77            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                           +0.0785         +0.0793            78            84            78            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                           +0.0764         +0.0774            78            84            78            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512_mean                      +0.0787         +0.0796            78            84            78            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512_median                    +0.0783         +0.0794            78            84            78            84
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512_stddev                    +0.6019         +0.6651             0             0             0             0
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                          +0.0652         +0.0667           693           738           690           736
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                          +0.0634         +0.0649           694           738           690           735
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                          +0.0639         +0.0655           693           738           690           735
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                          +0.0649         +0.0664           693           738           690           736
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                          +0.0636         +0.0652           693           737           689           734
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                          +0.0612         +0.0629           694           737           691           734
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                          +0.0612         +0.0628           694           737           691           734
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                          +0.0610         +0.0627           694           736           691           734
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096                          +0.0622         +0.0639           695           738           691           735
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_mean                     +0.0630         +0.0646           694           737           690           735
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_median                   +0.0634         +0.0649           694           738           690           735
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4096_stddev                   +0.0009         +0.0279             1             1             1             1
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192                          +0.0439         +0.0442          1798          1877          1796          1876
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192                          +0.0428         +0.0430          1797          1874          1795          1873
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192                          +0.0428         +0.0431          1795          1872          1794          1871
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192                          +0.0416         +0.0419          1796          1871          1795          1870
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192                          +0.0429         +0.0432          1797          1874          1795          1873
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192                          +0.0411         +0.0412          1797          1871          1796          1870
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192                          +0.0424         +0.0425          1795          1871          1794          1870
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192                          +0.0423         +0.0426          1796          1872          1794          1871
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192                          +0.0421         +0.0423          1797          1873          1796          1872
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192_mean                     +0.0424         +0.0426          1796          1873          1795          1872
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192_median                   +0.0420         +0.0423          1797          1872          1795          1871
grow_node16_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8192_stddev                   +0.9844         +0.9718             1             2             1             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                                 +0.0371         +0.0350             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                                 +0.0426         +0.0393             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                                 +0.0454         +0.0424             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                                 +0.0477         +0.0428             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                                 +0.0506         +0.0455             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                                 +0.0455         +0.0448             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                                 +0.0465         +0.0448             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                                 +0.0456         +0.0417             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                                 +0.0304         +0.0264             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8_mean                            +0.0435         +0.0403             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8_median                          +0.0459         +0.0411             2             2             2             2
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8_stddev                          +0.3281         +0.1425             0             0             0             0
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                                +0.0629         +0.0574            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                                +0.0565         +0.0511            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                                +0.0601         +0.0547            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                                +0.0608         +0.0555            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                                +0.0639         +0.0587            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                                +0.0642         +0.0592            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                                +0.0607         +0.0551            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                                +0.0617         +0.0559            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                                +0.0605         +0.0550            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64_mean                           +0.0613         +0.0558            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64_median                         +0.0618         +0.0564            10            11            10            11
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64_stddev                         -0.2705         -0.1944             0             0             0             0
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                               +0.0534         +0.0533            81            85            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                               +0.0542         +0.0541            81            86            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                               +0.0504         +0.0508            81            85            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                               +0.0533         +0.0537            81            85            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                               +0.0545         +0.0548            81            86            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                               +0.0553         +0.0557            81            85            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                               +0.0566         +0.0567            81            85            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                               +0.0547         +0.0549            81            85            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                               +0.0550         +0.0554            81            85            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512_mean                          +0.0541         +0.0544            81            85            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512_median                        +0.0534         +0.0537            81            85            81            85
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512_stddev                        -0.4964         -0.5110             0             0             0             0
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096                              +0.0247         +0.0258           769           788           766           785
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096                              +0.0235         +0.0248           768           786           765           783
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096                              +0.0245         +0.0257           769           788           765           785
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096                              +0.0259         +0.0271           769           789           766           786
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096                              +0.0254         +0.0267           768           788           765           785
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096                              +0.0253         +0.0265           769           788           766           786
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096                              +0.0249         +0.0261           768           787           765           785
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096                              +0.0264         +0.0276           769           789           765           786
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096                              +0.0232         +0.0243           769           787           765           784
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096_mean                         +0.0249         +0.0261           769           788           765           785
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096_median                       +0.0248         +0.0260           769           788           765           785
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4096_stddev                       +1.4069         +1.3339             0             1             0             1
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192                              +0.0125         +0.0126          2695          2728          2693          2727
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192                              +0.0111         +0.0113          2698          2728          2697          2727
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192                              +0.0168         +0.0170          2695          2741          2694          2740
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192                              +0.0160         +0.0163          2696          2739          2694          2738
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192                              +0.0126         +0.0127          2706          2740          2705          2740
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192                              +0.0179         +0.0174          2705          2753          2704          2751
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192                              +0.0196         +0.0197          2705          2759          2704          2758
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192                              +0.0209         +0.0211          2706          2763          2705          2762
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192                              +0.0189         +0.0190          2710          2762          2709          2761
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192_mean                         +0.0163         +0.0164          2702          2746          2701          2745
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192_median                       +0.0133         +0.0134          2705          2741          2704          2740
grow_node16_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8192_stddev                       +1.3213         +1.2435             6            14             6            14
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2                                          +0.1423         +0.1432             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2                                          +0.1424         +0.1429             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2                                          +0.1421         +0.1425             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2                                          +0.1450         +0.1452             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2                                          +0.1450         +0.1451             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2                                          +0.1428         +0.1434             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2                                          +0.1451         +0.1457             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2                                          +0.1434         +0.1441             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2                                          +0.1557         +0.1564             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2_pvalue                                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2_mean                                     +0.1449         +0.1454             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2_median                                   +0.1435         +0.1441             5             6             5             6
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/2_stddev                                   +6.0377         +5.2914             0             0             0             0
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                          +0.1625         +0.1619            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                          +0.1654         +0.1648            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                          +0.1679         +0.1673            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                          +0.1799         +0.1788            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                          +0.1774         +0.1763            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                          +0.1767         +0.1755            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                          +0.1756         +0.1745            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                          +0.1693         +0.1683            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                          +0.1682         +0.1674            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8_pvalue                                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8_mean                                     +0.1714         +0.1705            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8_median                                   +0.1713         +0.1705            18            21            18            21
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/8_stddev                                   +0.4061         +0.3772             0             0             0             0
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.1852         +0.1853           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.1848         +0.1849           149           177           149           176
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.1920         +0.1921           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.1860         +0.1862           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.1854         +0.1854           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.1869         +0.1871           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.1909         +0.1909           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.1898         +0.1897           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                         +0.1885         +0.1884           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_pvalue                                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_mean                                    +0.1877         +0.1878           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_median                                  +0.1874         +0.1875           149           177           149           177
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_stddev                                  +0.4847         +0.4547             0             0             0             0
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1686         +0.1686          1320          1543          1320          1542
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1685         +0.1685          1320          1543          1320          1543
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1676         +0.1677          1320          1541          1320          1541
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1651         +0.1652          1322          1540          1322          1540
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1681         +0.1681          1319          1541          1319          1541
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1715         +0.1716          1318          1544          1318          1544
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1698         +0.1698          1318          1542          1318          1542
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1681         +0.1681          1320          1541          1319          1541
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                        +0.1698         +0.1698          1318          1542          1318          1542
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_mean                                   +0.1686         +0.1686          1319          1542          1319          1542
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_median                                 +0.1685         +0.1685          1320          1542          1319          1542
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_stddev                                 +0.0197         +0.0246             1             1             1             1
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1178         +0.1178         15974         17855         15973         17855
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1169         +0.1169         15974         17842         15973         17841
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1192         +0.1193         15979         17884         15978         17883
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1152         +0.1152         15988         17829         15986         17828
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1158         +0.1158         15982         17832         15981         17831
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1154         +0.1154         16005         17852         16003         17850
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1162         +0.1162         15969         17825         15968         17823
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1148         +0.1148         15971         17805         15970         17803
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096                                       +0.1160         +0.1160         15972         17824         15970         17823
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096_mean                                  +0.1164         +0.1164         15979         17839         15978         17837
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096_median                                +0.1163         +0.1163         15974         17832         15973         17831
node48_sequential_add<[unodb::db vs. unodb::mutex_db]>/4096_stddev                                +1.0542         +1.1050            11            23            11            23
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2                                              +0.2096         +0.2098             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2                                              +0.2057         +0.2060             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2                                              +0.2077         +0.2081             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2                                              +0.1992         +0.2001             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2                                              +0.1973         +0.1980             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2                                              +0.2102         +0.2107             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2                                              +0.2068         +0.2069             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2                                              +0.2143         +0.2139             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2                                              +0.2162         +0.2159             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2_pvalue                                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2_mean                                         +0.2074         +0.2077             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2_median                                       +0.2088         +0.2085             4             5             4             5
node48_random_add<[unodb::db vs. unodb::mutex_db]>/2_stddev                                       +1.4244         +1.5785             0             0             0             0
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8                                              +0.2100         +0.2100            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8                                              +0.2110         +0.2112            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8                                              +0.2105         +0.2108            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8                                              +0.2093         +0.2094            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8                                              +0.2091         +0.2092            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8                                              +0.2103         +0.2103            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8                                              +0.2068         +0.2067            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8                                              +0.2092         +0.2088            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8                                              +0.2092         +0.2087            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8_pvalue                                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8_mean                                         +0.2095         +0.2095            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8_median                                       +0.2094         +0.2094            15            18            15            18
node48_random_add<[unodb::db vs. unodb::mutex_db]>/8_stddev                                       +0.8207         +0.5792             0             0             0             0
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1919         +0.1921           126           151           126           150
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1937         +0.1939           126           151           126           151
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1932         +0.1933           126           151           126           151
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1918         +0.1919           126           151           126           150
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1936         +0.1937           126           151           126           151
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1946         +0.1947           126           151           126           151
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1972         +0.1973           126           151           126           151
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1923         +0.1925           126           151           126           151
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64                                             +0.1955         +0.1957           126           151           126           151
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64_pvalue                                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64_mean                                        +0.1938         +0.1939           126           151           126           151
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64_median                                      +0.1937         +0.1937           126           151           126           151
node48_random_add<[unodb::db vs. unodb::mutex_db]>/64_stddev                                      +0.6971         +0.6164             0             0             0             0
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1256         +0.1256          1350          1520          1350          1519
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1252         +0.1252          1352          1521          1351          1521
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1260         +0.1260          1352          1522          1352          1522
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1246         +0.1246          1351          1519          1351          1519
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1241         +0.1241          1352          1520          1352          1520
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1249         +0.1249          1353          1521          1352          1521
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1219         +0.1219          1353          1517          1352          1517
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1244         +0.1244          1351          1519          1351          1519
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512                                            +0.1253         +0.1253          1352          1521          1351          1521
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512_mean                                       +0.1247         +0.1247          1352          1520          1351          1520
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512_median                                     +0.1246         +0.1246          1352          1520          1351          1520
node48_random_add<[unodb::db vs. unodb::mutex_db]>/512_stddev                                     +0.7544         +0.7565             1             1             1             1
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.0743         +0.0743         18880         20282         18878         20281
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.0768         +0.0768         18850         20298         18849         20297
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.0733         +0.0733         18879         20263         18878         20262
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.0760         +0.0760         18856         20289         18855         20287
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.0793         +0.0793         18861         20356         18859         20354
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.0768         +0.0769         18884         20334         18881         20333
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.0779         +0.0780         18842         20311         18840         20309
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.0783         +0.0783         18857         20333         18855         20332
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096                                           +0.0760         +0.0760         18864         20298         18863         20297
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096_mean                                      +0.0765         +0.0765         18864         20307         18862         20306
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096_median                                    +0.0762         +0.0763         18861         20298         18859         20297
node48_random_add<[unodb::db vs. unodb::mutex_db]>/4096_stddev                                    +1.0184         +1.0429            14            29            14            29
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                  +0.2895         +0.2895             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                  +0.2886         +0.2887             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                  +0.2968         +0.2968             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                  +0.2885         +0.2885             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                  +0.2863         +0.2863             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                  +0.2940         +0.2940             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                  +0.2919         +0.2919             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                  +0.2922         +0.2922             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                  +0.2914         +0.2914             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4_mean                             +0.2910         +0.2910             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4_median                           +0.2899         +0.2899             2             3             2             3
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4_stddev                           +0.6741         +0.6744             0             0             0             0
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                  +0.3975         +0.3975             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                  +0.4026         +0.4026             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                  +0.4039         +0.4039             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                  +0.4112         +0.4112             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                  +0.4124         +0.4124             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                  +0.4045         +0.4045             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                  +0.4046         +0.4046             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                  +0.4018         +0.4018             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                  +0.4171         +0.4170             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8_mean                             +0.4062         +0.4062             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8_median                           +0.4039         +0.4039             4             5             4             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8_stddev                           -0.0959         -0.0956             0             0             0             0
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2350         +0.2350            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2348         +0.2349            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2369         +0.2369            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2354         +0.2354            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2375         +0.2375            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2372         +0.2372            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2376         +0.2376            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2373         +0.2373            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                 +0.2353         +0.2353            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_mean                            +0.2363         +0.2363            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_median                          +0.2366         +0.2366            40            49            40            49
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_stddev                          +1.7973         +1.7967             0             0             0             0
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2048         +0.2048           383           462           383           462
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2048         +0.2048           383           461           383           461
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2047         +0.2047           383           461           383           461
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2037         +0.2037           383           461           383           461
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2014         +0.2014           384           461           384           461
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2081         +0.2081           383           463           383           463
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2095         +0.2096           383           463           383           463
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2063         +0.2063           383           462           383           462
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                +0.2017         +0.2017           384           461           384           461
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_mean                           +0.2050         +0.2050           383           462           383           462
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_median                         +0.2048         +0.2048           383           461           383           461
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_stddev                         +0.7513         +0.7474             0             1             0             1
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.2150         +0.2150          3408          4141          3408          4141
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.2147         +0.2147          3411          4144          3411          4143
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.2111         +0.2111          3421          4143          3421          4143
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.2109         +0.2109          3417          4138          3417          4138
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.2126         +0.2126          3408          4133          3408          4133
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.2156         +0.2156          3412          4148          3412          4148
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.2173         +0.2173          3408          4148          3408          4148
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.2133         +0.2134          3415          4144          3415          4144
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                               +0.2136         +0.2136          3413          4141          3413          4141
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_mean                          +0.2138         +0.2138          3413          4142          3413          4142
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_median                        +0.2142         +0.2142          3412          4143          3412          4143
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_stddev                        +0.0406         +0.0482             5             5             5             5
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144                               +0.1466         +0.1466          6144          7044          6144          7044
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144                               +0.1489         +0.1490          6124          7037          6124          7036
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144                               +0.1470         +0.1470          6130          7031          6130          7031
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144                               +0.1514         +0.1513          6143          7073          6143          7073
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144                               +0.1503         +0.1504          6136          7059          6136          7059
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144                               +0.1482         +0.1482          6123          7031          6123          7031
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144                               +0.1491         +0.1491          6157          7075          6157          7075
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144                               +0.1502         +0.1502          6124          7044          6124          7044
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144                               +0.1488         +0.1488          6130          7043          6130          7043
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144_mean                          +0.1489         +0.1490          6135          7048          6135          7048
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144_median                        +0.1490         +0.1490          6130          7044          6130          7044
minimal_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/6144_stddev                        +0.4709         +0.4585            11            17            11            17
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                                -0.0032         -0.0011             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                                -0.0035         -0.0011             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                                -0.0059         -0.0034             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                                -0.0072         -0.0047             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                                -0.0078         -0.0050             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                                -0.0059         -0.0029             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                                -0.0077         -0.0048             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                                -0.0071         -0.0044             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                                -0.0068         -0.0048             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4_mean                           -0.0061         -0.0036             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4_median                         -0.0068         -0.0042             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4_stddev                         +1.0955         +1.0875             0             0             0             0
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                                -0.0030         -0.0011             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                                -0.0034         -0.0014             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                                -0.0047         -0.0028             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                                -0.0054         -0.0039             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                                -0.0066         -0.0051             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                                -0.0048         -0.0033             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                                -0.0034         -0.0020             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                                -0.0033         -0.0019             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                                -0.0053         -0.0036             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8_mean                           -0.0044         -0.0028             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8_median                         -0.0043         -0.0027             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8_stddev                         -0.3642         -0.3373             0             0             0             0
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0073         +0.0071             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0080         +0.0074             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0082         +0.0077             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0099         +0.0096             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0065         +0.0060             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0076         +0.0069             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0079         +0.0072             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0108         +0.0101             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                               +0.0087         +0.0083             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_mean                          +0.0083         +0.0078             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_median                        +0.0078         +0.0072             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_stddev                        +1.9330         +1.9744             0             0             0             0
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              -0.0030         -0.0007             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              -0.0018         +0.0005             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              -0.0026         -0.0002             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              -0.0005         +0.0017             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              -0.0033         -0.0009             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              -0.0018         +0.0004             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              -0.0027         -0.0005             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              +0.0005         +0.0031             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                              -0.0045         -0.0022             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_pvalue                        0.0047          0.7239      U Test, Repetitions: 9 vs 9
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_mean                         -0.0022         +0.0001             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_median                       -0.0026         -0.0004             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_stddev                       +2.6421         +2.1770             0             0             0             0
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             -0.0017         -0.0000             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             -0.0038         -0.0016             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             -0.0046         -0.0028             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             -0.0057         -0.0041             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             -0.0036         -0.0017             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             -0.0088         -0.0072             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             -0.0075         -0.0057             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             -0.0037         -0.0018             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                             -0.0071         -0.0056             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_mean                        -0.0052         -0.0034             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_median                      -0.0041         -0.0024             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_stddev                      -0.1476         -0.1361             0             0             0             0
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144                             +0.0068         +0.0072             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144                             +0.0092         +0.0092             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144                             +0.0096         +0.0097             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144                             +0.0056         +0.0057             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144                             +0.0064         +0.0065             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144                             +0.0144         +0.0149             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144                             +0.0090         +0.0093             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144                             +0.0135         +0.0141             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144                             +0.0105         +0.0109             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144_mean                        +0.0094         +0.0097             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144_median                      +0.0094         +0.0094             1             1             1             1
minimal_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/6144_stddev                      +6.4674         +6.8332             0             0             0             0
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                   +0.3148         +0.3148             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                   +0.3151         +0.3151             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                   +0.3135         +0.3135             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                   +0.3134         +0.3134             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                   +0.3132         +0.3132             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                   +0.3153         +0.3154             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                   +0.3159         +0.3159             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                   +0.2860         +0.2860             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                   +0.3112         +0.3112             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128_pvalue                             0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128_mean                              +0.3109         +0.3109             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128_median                            +0.3136         +0.3136             4             5             4             5
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128_stddev                            -0.8784         -0.8786             0             0             0             0
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.4474         +0.4474            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.4468         +0.4468            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.4454         +0.4454            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.4442         +0.4442            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.4441         +0.4441            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.4442         +0.4442            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.4442         +0.4442            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.4462         +0.4462            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                   +0.4443         +0.4443            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_pvalue                             0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_mean                              +0.4452         +0.4452            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_median                            +0.4446         +0.4446            13            19            13            19
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_stddev                            -0.1026         -0.1107             0             0             0             0
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.2230         +0.2230           148           181           148           181
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.2262         +0.2262           148           182           148           182
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.2237         +0.2237           148           181           148           181
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.2233         +0.2232           148           181           148           181
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.2241         +0.2241           148           182           148           182
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.2246         +0.2246           148           182           148           182
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.2195         +0.2194           149           181           149           181
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.2257         +0.2257           148           182           148           182
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                  +0.2229         +0.2229           148           181           148           181
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_mean                             +0.2237         +0.2237           148           181           148           181
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_median                           +0.2237         +0.2237           148           181           148           181
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_stddev                           -0.1925         -0.1903             0             0             0             0
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3468         +0.3468          1088          1465          1088          1465
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3477         +0.3477          1088          1466          1088          1466
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3456         +0.3456          1089          1466          1089          1466
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3478         +0.3479          1089          1467          1089          1467
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3427         +0.3427          1090          1464          1090          1464
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3432         +0.3432          1090          1464          1090          1464
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3468         +0.3468          1088          1466          1088          1466
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3455         +0.3455          1088          1464          1088          1464
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                 +0.3448         +0.3448          1089          1464          1089          1464
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_mean                            +0.3456         +0.3456          1089          1465          1089          1465
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_median                          +0.3460         +0.3460          1089          1465          1089          1465
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_stddev                          +0.3077         +0.3082             1             1             1             1
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                                +0.1547         +0.1547          6239          7205          6239          7205
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                                +0.1567         +0.1567          6232          7208          6232          7209
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                                +0.1559         +0.1559          6243          7216          6242          7215
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                                +0.1564         +0.1564          6233          7208          6232          7207
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                                +0.1559         +0.1559          6237          7210          6237          7209
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                                +0.1546         +0.1546          6235          7199          6235          7199
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                                +0.1568         +0.1568          6227          7203          6227          7203
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                                +0.1580         +0.1580          6234          7219          6234          7219
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                                +0.1556         +0.1557          6236          7207          6236          7207
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064_mean                           +0.1561         +0.1561          6235          7208          6235          7208
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064_median                         +0.1560         +0.1560          6235          7208          6235          7207
full_node48_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064_stddev                         +0.3691         +0.3413             4             6             4             6
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                 -0.0048         -0.0040            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                 -0.0041         -0.0032            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                 -0.0042         -0.0033            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                 -0.0063         -0.0058            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                 -0.0044         -0.0035            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                 -0.0076         -0.0068            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                 -0.0080         -0.0071            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                 -0.0079         -0.0069            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                 -0.0093         -0.0083            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128_mean                            -0.0063         -0.0054            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128_median                          -0.0063         -0.0057            66            66            66            66
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128_stddev                          +0.0496         +0.0730             0             0             0             0
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 -0.0056         -0.0056           265           264           266           264
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 -0.0074         -0.0073           266           264           266           264
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 -0.0030         -0.0034           265           264           266           265
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 -0.0044         -0.0049           265           264           266           264
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 -0.0043         -0.0049           265           264           266           264
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 -0.0053         -0.0061           265           264           266           264
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 -0.0031         -0.0037           265           264           266           265
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 -0.0051         -0.0055           265           264           266           264
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                 -0.0064         -0.0067           265           263           266           264
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_mean                            -0.0050         -0.0053           265           264           266           264
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_median                          -0.0051         -0.0055           265           264           266           264
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_stddev                          -0.0486         +0.2005             0             0             0             0
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0038         +0.0027          2160          2169          2167          2173
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0104         +0.0090          2157          2179          2164          2183
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0071         +0.0058          2157          2172          2163          2176
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0061         +0.0047          2157          2170          2164          2174
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0057         +0.0044          2156          2169          2163          2172
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0074         +0.0061          2157          2173          2164          2177
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0084         +0.0069          2157          2175          2163          2178
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0091         +0.0074          2157          2176          2163          2179
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                                +0.0076         +0.0064          2159          2176          2166          2180
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_mean                           +0.0073         +0.0059          2157          2173          2164          2177
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_median                         +0.0075         +0.0061          2157          2173          2164          2177
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_stddev                         +1.5423         +1.3834             1             4             1             3
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                               +0.0059         +0.0051         17851         17957         17903         17994
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                               +0.0090         +0.0086         17817         17978         17864         18017
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                               +0.0053         +0.0047         17858         17953         17905         17990
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                               -0.0087         -0.0095         18083         17925         18130         17958
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                               +0.0042         +0.0034         17816         17892         17864         17924
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                               +0.0067         +0.0059         17818         17937         17865         17970
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                               +0.0024         +0.0014         17840         17882         17887         17913
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                               +0.0038         +0.0030         17815         17883         17861         17914
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                               +0.0007         -0.0007         17871         17884         17927         17915
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                         0.0062          0.0171      U Test, Repetitions: 9 vs 9
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_mean                          +0.0032         +0.0024         17863         17921         17912         17955
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_median                        +0.0048         +0.0040         17840         17925         17887         17958
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_stddev                        -0.5645         -0.5275            85            37            85            40
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                              -0.0079         -0.0134         80643         80004         81827         80727
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                              -0.0077         -0.0129         80580         79957         81740         80682
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                              -0.0077         -0.0132         80497         79873         81659         80580
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                              -0.0096         -0.0150         80648         79874         81811         80587
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                              -0.0015         -0.0067         80342         80219         81501         80953
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                              -0.0049         -0.0105         80474         80077         81647         80790
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                              +0.0019         -0.0030         80375         80528         81526         81279
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                              -0.0118         -0.0177         80902         79948         82098         80648
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                              -0.0030         -0.0086         80649         80405         81827         81125
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064_pvalue                        0.0027          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064_mean                         -0.0058         -0.0112         80568         80098         81737         80819
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064_median                       -0.0071         -0.0124         80580         80004         81740         80727
full_node48_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064_stddev                       +0.3876         +0.3591           170           236           182           248
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                           +0.1916         +0.1902             7             9             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                           +0.1908         +0.1894             7             8             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                           +0.1899         +0.1885             7             8             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                           +0.1950         +0.1922             7             8             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                           +0.1946         +0.1917             7             8             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                           +0.1921         +0.1916             7             9             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                           +0.1894         +0.1888             7             8             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                           +0.1884         +0.1878             7             8             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                           +0.1958         +0.1949             7             9             7             9
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192_mean                      +0.1920         +0.1906             7             8             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192_median                    +0.1899         +0.1888             7             8             7             8
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192_stddev                    +0.0968         +0.3848             0             0             0             0
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.2379         +0.2376            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.2412         +0.2409            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.2388         +0.2387            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.2338         +0.2331            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.2350         +0.2342            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.2407         +0.2405            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.2401         +0.2400            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.2366         +0.2372            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                           +0.2345         +0.2339            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_mean                      +0.2376         +0.2373            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_median                    +0.2390         +0.2390            17            21            17            21
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_stddev                    +0.3710         +0.2907             0             0             0             0
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1861         +0.1859            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1840         +0.1837            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1809         +0.1807            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1856         +0.1858            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1851         +0.1851            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1864         +0.1861            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1894         +0.1890            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1874         +0.1871            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                          +0.1851         +0.1847            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_mean                     +0.1856         +0.1853            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_median                   +0.1860         +0.1858            62            74            62            74
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_stddev                   -0.0562         -0.0971             0             0             0             0
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.2168         +0.2167           437           532           437           531
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.2156         +0.2155           437           531           436           531
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.2165         +0.2162           436           531           436           530
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.2144         +0.2139           438           532           437           531
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.2171         +0.2166           438           533           437           532
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.2165         +0.2161           437           531           436           531
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.2188         +0.2183           437           532           436           532
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.2195         +0.2189           437           532           436           532
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                         +0.2139         +0.2133           438           532           438           531
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_mean                    +0.2166         +0.2162           437           532           437           531
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_median                  +0.2175         +0.2174           437           532           436           531
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_stddev                  -0.0225         -0.0746             1             1             1             1
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                        +0.1432         +0.1435          1352          1546          1351          1544
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                        +0.1434         +0.1437          1351          1545          1350          1544
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                        +0.1542         +0.1544          1339          1545          1337          1544
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                        +0.1400         +0.1403          1352          1541          1351          1540
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                        +0.1422         +0.1426          1352          1544          1350          1543
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                        +0.1539         +0.1542          1343          1550          1341          1548
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                        +0.1687         +0.1690          1342          1569          1341          1568
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                        +0.1515         +0.1518          1351          1555          1349          1554
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                        +0.1746         +0.1749          1342          1576          1340          1575
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608_pvalue                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608_mean                   +0.1524         +0.1527          1347          1552          1346          1551
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608_median                 +0.1445         +0.1448          1351          1546          1349          1544
full_node48_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608_stddev                 +1.2257         +1.2229             5            12             5            12
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                               +0.2311         +0.2319             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                               +0.2296         +0.2301             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                               +0.2320         +0.2324             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                               +0.2239         +0.2239             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                               +0.2269         +0.2268             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                               +0.2297         +0.2300             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                               +0.2292         +0.2295             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                               +0.2320         +0.2324             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                               +0.2317         +0.2322             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192_mean                          +0.2296         +0.2299             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192_median                        +0.2299         +0.2307             6             8             6             8
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192_stddev                        +0.4415         +0.4540             0             0             0             0
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.2925         +0.2924            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.2902         +0.2901            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.2894         +0.2899            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.2906         +0.2907            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.2914         +0.2915            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.2910         +0.2910            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.2918         +0.2918            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.2896         +0.2897            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                               +0.2910         +0.2910            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_mean                          +0.2908         +0.2909            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_median                        +0.2914         +0.2914            15            19            15            19
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_stddev                        +0.3376         +0.3510             0             0             0             0
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1770         +0.1759            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1759         +0.1747            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1750         +0.1739            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1752         +0.1740            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1768         +0.1756            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1757         +0.1744            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1836         +0.1824            62            73            62            73
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1771         +0.1759            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1762         +0.1749            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_mean                         +0.1769         +0.1757            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_median                       +0.1761         +0.1749            62            73            62            72
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_stddev                       +6.5739         +6.2681             0             0             0             0
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1647         +0.1649           564           657           564           657
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1661         +0.1663           565           658           564           658
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1676         +0.1678           564           659           564           658
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1687         +0.1689           565           660           564           659
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1692         +0.1694           564           660           564           659
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1679         +0.1681           565           660           564           659
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1566         +0.1567           567           656           566           655
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1586         +0.1584           558           647           558           646
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                             +0.1605         +0.1604           558           648           558           647
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_mean                        +0.1644         +0.1646           563           656           563           655
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_median                      +0.1665         +0.1667           564           658           564           658
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_stddev                      +0.7004         +0.7397             3             5             3             5
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                            +0.0694         +0.0695          2873          3072          2869          3069
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                            +0.0663         +0.0664          2874          3065          2871          3062
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                            +0.0696         +0.0696          2867          3067          2864          3063
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                            +0.0741         +0.0742          2859          3071          2856          3067
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                            +0.0609         +0.0610          2879          3055          2876          3051
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                            +0.0728         +0.0729          2852          3060          2849          3056
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                            +0.0681         +0.0682          2862          3057          2859          3054
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                            +0.0784         +0.0786          2837          3060          2834          3056
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                            +0.0761         +0.0763          2837          3052          2833          3049
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608_mean                       +0.0706         +0.0707          2860          3062          2857          3059
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608_median                     +0.0689         +0.0689          2862          3060          2859          3056
full_node48_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608_stddev                     -0.5538         -0.5582            16             7            16             7
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4                          +0.0239         +0.0088             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4                          +0.0260         +0.0112             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4                          +0.0255         +0.0103             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4                          +0.0219         +0.0087             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4                          +0.0225         +0.0090             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4                          +0.0225         +0.0116             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4                          +0.0241         +0.0104             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4                          +0.0233         +0.0126             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4                          +0.0206         +0.0100             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4_mean                     +0.0234         +0.0103             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4_median                   +0.0227         +0.0100             1             2             1             1
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/4_stddev                   +0.1082         -0.2191             0             0             0             0
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                          +0.0410         +0.0326             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                          +0.0404         +0.0315             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                          +0.0415         +0.0330             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                          +0.0413         +0.0338             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                          +0.0441         +0.0371             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                          +0.0419         +0.0343             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                          +0.0379         +0.0309             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                          +0.0337         +0.0309             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8                          +0.0413         +0.0334             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8_mean                     +0.0403         +0.0330             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8_median                   +0.0409         +0.0323             2             2             2             2
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/8_stddev                   +0.1716         +0.7971             0             0             0             0
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                         +0.0664         +0.0668            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                         +0.0669         +0.0672            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                         +0.0682         +0.0686            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                         +0.0700         +0.0695            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                         +0.0703         +0.0697            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                         +0.0645         +0.0646            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                         +0.0711         +0.0715            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                         +0.0708         +0.0715            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64                         +0.0681         +0.0679            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64_pvalue                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64_mean                    +0.0685         +0.0686            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64_median                  +0.0695         +0.0695            12            13            12            13
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/64_stddev                  -0.3354         -0.3583             0             0             0             0
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                        +0.0564         +0.0537            95           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                        +0.0555         +0.0528            95           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                        +0.0551         +0.0524            95           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                        +0.0546         +0.0520            95           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                        +0.0552         +0.0525            95           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                        +0.0555         +0.0526            95           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                        +0.0556         +0.0525            95           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                        +0.0598         +0.0565            94           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512                        +0.0599         +0.0567            94           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512_pvalue                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512_mean                   +0.0564         +0.0535            95           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512_median                 +0.0555         +0.0527            95           100            94            99
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/512_stddev                 -0.7075         -0.6747             0             0             0             0
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                       +0.0772         +0.0789           406           438           402           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                       +0.0791         +0.0805           406           438           402           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                       +0.0771         +0.0787           406           438           402           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                       +0.0786         +0.0801           406           438           402           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                       +0.0790         +0.0805           406           438           402           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                       +0.0795         +0.0812           406           438           402           435
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                       +0.0794         +0.0811           406           438           402           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                       +0.0782         +0.0800           406           438           402           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                       +0.0821         +0.0840           405           438           401           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048_pvalue                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048_mean                  +0.0789         +0.0806           406           438           402           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048_median                +0.0786         +0.0802           406           438           402           434
shrink_node256_to_node48_sequentially<[unodb::db vs. unodb::mutex_db]>/2048_stddev                -0.3157         -0.3930             0             0             0             0
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4                              +0.0362         +0.0298             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4                              +0.0381         +0.0314             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4                              +0.0364         +0.0307             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4                              +0.0377         +0.0328             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4                              +0.0380         +0.0325             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4                              +0.0418         +0.0332             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4                              +0.0421         +0.0336             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4                              +0.0390         +0.0310             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4                              +0.0414         +0.0326             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4_mean                         +0.0390         +0.0319             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4_median                       +0.0392         +0.0325             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/4_stddev                       +0.0238         -0.3737             0             0             0             0
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                              +0.0588         +0.0531             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                              +0.0596         +0.0532             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                              +0.0595         +0.0537             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                              +0.0606         +0.0545             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                              +0.0585         +0.0526             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                              +0.0580         +0.0522             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                              +0.0575         +0.0521             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                              +0.0570         +0.0516             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8                              +0.0575         +0.0532             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8_mean                         +0.0586         +0.0529             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8_median                       +0.0590         +0.0529             2             2             2             2
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/8_stddev                       +0.0071         -0.0954             0             0             0             0
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                             +0.0661         +0.0671            13            14            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                             +0.0629         +0.0640            13            14            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                             +0.0667         +0.0674            13            14            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                             +0.0643         +0.0662            13            13            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                             +0.0644         +0.0664            13            14            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                             +0.0663         +0.0673            13            14            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                             +0.0674         +0.0680            13            14            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                             +0.0670         +0.0680            13            14            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64                             +0.0655         +0.0666            13            13            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64_mean                        +0.0656         +0.0668            13            14            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64_median                      +0.0663         +0.0670            13            14            12            13
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/64_stddev                      -0.5521         -0.5971             0             0             0             0
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                            +0.0525         +0.0520            96           101            95           100
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                            +0.0518         +0.0513            96           101            95           100
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                            +0.0526         +0.0520            96           101            95           100
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                            +0.0552         +0.0547            96           101            95           100
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                            +0.0543         +0.0538            96           101            95           100
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                            +0.0541         +0.0540            96           101            95           101
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                            +0.0524         +0.0524            96           101            95           100
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                            +0.0553         +0.0551            96           101            95           100
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512                            +0.0547         +0.0546            96           101            95           101
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512_mean                       +0.0537         +0.0533            96           101            95           100
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512_median                     +0.0533         +0.0532            96           101            95           100
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/512_stddev                     +0.0330         +0.0165             0             0             0             0
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048                           +0.0853         +0.0874           427           464           423           460
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048                           +0.0843         +0.0865           427           463           423           460
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048                           +0.0860         +0.0881           428           465           424           461
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048                           +0.0869         +0.0891           427           464           423           460
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048                           +0.0838         +0.0860           428           464           424           460
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048                           +0.0865         +0.0886           427           464           423           461
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048                           +0.0864         +0.0885           427           464           423           461
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048                           +0.0855         +0.0877           428           465           424           461
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048                           +0.0860         +0.0882           427           464           423           460
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048_mean                      +0.0856         +0.0878           427           464           423           461
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048_median                    +0.0855         +0.0877           427           464           423           460
shrink_node256_to_node48_randomly<[unodb::db vs. unodb::mutex_db]>/2048_stddev                    -0.0643         -0.0878             0             0             0             0
````
</details>

<details>
<summary>micro_benchmark_node256 unodb::db unodb::mutex_db --benchmark_repetitions=9</summary>

````
$ python3 ../../3rd_party/benchmark/tools/compare.py filters ./micro_benchmark_node256 unodb::db unodb::mutex_db --benchmark_repetitions=9
RUNNING: ./micro_benchmark_node256 --benchmark_repetitions=9 --benchmark_filter=unodb::db --benchmark_out=/tmp/tmp4_eaqcrm
2021-03-08T15:05:05+01:00
Running ./micro_benchmark_node256
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 0.00, 0.21, 0.58
-----------------------------------------------------------------------------------------------------------------------
Benchmark                                                             Time             CPU   Iterations UserCounters...
-----------------------------------------------------------------------------------------------------------------------
grow_node48_to_node256_sequentially<unodb::db>/2                   1.19 us         1.18 us       595471 items_per_second=850.436k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2                   1.19 us         1.18 us       595471 items_per_second=850.136k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2                   1.19 us         1.18 us       595471 items_per_second=848.842k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2                   1.18 us         1.17 us       595471 items_per_second=855.553k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2                   1.18 us         1.17 us       595471 items_per_second=855.622k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2                   1.19 us         1.18 us       595471 items_per_second=850.983k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2                   1.19 us         1.17 us       595471 items_per_second=851.918k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2                   1.18 us         1.17 us       595471 items_per_second=852.251k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2                   1.18 us         1.17 us       595471 items_per_second=854.899k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2_mean              1.18 us         1.17 us            9 items_per_second=852.293k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2_median            1.19 us         1.17 us            9 items_per_second=851.918k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::db>/2_stddev           0.004 us        0.003 us            9 items_per_second=2.50925k/s size=0
grow_node48_to_node256_sequentially<unodb::db>/8                   2.37 us         2.32 us       302350 items_per_second=3.02256M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8                   2.37 us         2.31 us       302350 items_per_second=3.0243M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8                   2.37 us         2.32 us       302350 items_per_second=3.02017M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8                   2.37 us         2.32 us       302350 items_per_second=3.01814M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8                   2.36 us         2.31 us       302350 items_per_second=3.02775M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8                   2.37 us         2.32 us       302350 items_per_second=3.02104M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8                   2.37 us         2.32 us       302350 items_per_second=3.01555M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8                   2.37 us         2.32 us       302350 items_per_second=3.01267M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8                   2.37 us         2.32 us       302350 items_per_second=3.01098M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8_mean              2.37 us         2.32 us            9 items_per_second=3.01924M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8_median            2.37 us         2.32 us            9 items_per_second=3.02017M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::db>/8_stddev           0.003 us        0.004 us            9 items_per_second=5.47037k/s size=0
grow_node48_to_node256_sequentially<unodb::db>/64                  14.5 us         14.3 us        48902 items_per_second=4.40552M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64                  14.5 us         14.3 us        48902 items_per_second=4.40668M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64                  14.5 us         14.3 us        48902 items_per_second=4.4065M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64                  14.4 us         14.2 us        48902 items_per_second=4.42875M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64                  14.4 us         14.2 us        48902 items_per_second=4.4286M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64                  14.3 us         14.1 us        48902 items_per_second=4.45507M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64                  14.3 us         14.1 us        48902 items_per_second=4.46654M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64                  14.3 us         14.1 us        48902 items_per_second=4.45683M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64                  14.3 us         14.1 us        48902 items_per_second=4.45486M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64_mean             14.4 us         14.2 us            9 items_per_second=4.43437M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64_median           14.4 us         14.2 us            9 items_per_second=4.42875M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::db>/64_stddev          0.080 us        0.079 us            9 items_per_second=24.5681k/s size=0
grow_node48_to_node256_sequentially<unodb::db>/512                  131 us          131 us         5356 items_per_second=3.9124M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512                  130 us          130 us         5356 items_per_second=3.92361M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512                  130 us          130 us         5356 items_per_second=3.9278M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512                  131 us          130 us         5356 items_per_second=3.91927M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512                  131 us          131 us         5356 items_per_second=3.91252M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512                  133 us          132 us         5356 items_per_second=3.85935M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512                  132 us          132 us         5356 items_per_second=3.86544M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512                  132 us          132 us         5356 items_per_second=3.86555M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512                  132 us          132 us         5356 items_per_second=3.87852M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512_mean             131 us          131 us            9 items_per_second=3.89605M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512_median           131 us          131 us            9 items_per_second=3.9124M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::db>/512_stddev         0.968 us        0.951 us            9 items_per_second=28.2115k/s size=0
grow_node48_to_node256_sequentially<unodb::db>/2048                 784 us          782 us          895 items_per_second=2.61687M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048                 784 us          782 us          895 items_per_second=2.61635M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048                 784 us          782 us          895 items_per_second=2.61765M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048                 784 us          782 us          895 items_per_second=2.61882M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048                 784 us          782 us          895 items_per_second=2.61621M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048                 784 us          782 us          895 items_per_second=2.61646M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048                 785 us          783 us          895 items_per_second=2.61407M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048                 781 us          779 us          895 items_per_second=2.62746M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048                 782 us          780 us          895 items_per_second=2.62463M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048_mean            784 us          782 us            9 items_per_second=2.61872M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048_median          784 us          782 us            9 items_per_second=2.61687M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::db>/2048_stddev         1.33 us         1.31 us            9 items_per_second=4.39455k/s size=0
grow_node48_to_node256_randomly<unodb::db>/2                       1.42 us         1.42 us       495328 items_per_second=1.41292M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2                       1.42 us         1.41 us       495328 items_per_second=1.41372M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2                       1.42 us         1.41 us       495328 items_per_second=1.41357M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2                       1.42 us         1.42 us       495328 items_per_second=1.41248M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2                       1.42 us         1.41 us       495328 items_per_second=1.41414M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2                       1.42 us         1.42 us       495328 items_per_second=1.41182M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2                       1.42 us         1.42 us       495328 items_per_second=1.41055M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2                       1.41 us         1.41 us       495328 items_per_second=1.41771M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2                       1.41 us         1.41 us       495328 items_per_second=1.42131M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2_mean                  1.42 us         1.41 us            9 items_per_second=1.41425M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2_median                1.42 us         1.41 us            9 items_per_second=1.41357M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::db>/2_stddev               0.004 us        0.003 us            9 items_per_second=3.29998k/s size=0
grow_node48_to_node256_randomly<unodb::db>/8                       2.69 us         2.64 us       265334 items_per_second=3.03276M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8                       2.69 us         2.64 us       265334 items_per_second=3.03253M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8                       2.69 us         2.64 us       265334 items_per_second=3.03305M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8                       2.69 us         2.64 us       265334 items_per_second=3.03156M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8                       2.69 us         2.64 us       265334 items_per_second=3.03272M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8                       2.69 us         2.64 us       265334 items_per_second=3.03158M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8                       2.69 us         2.64 us       265334 items_per_second=3.03069M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8                       2.69 us         2.64 us       265334 items_per_second=3.02968M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8                       2.69 us         2.64 us       265334 items_per_second=3.02798M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8_mean                  2.69 us         2.64 us            9 items_per_second=3.0314M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8_median                2.69 us         2.64 us            9 items_per_second=3.03158M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::db>/8_stddev               0.001 us        0.001 us            9 items_per_second=1.68951k/s size=0
grow_node48_to_node256_randomly<unodb::db>/64                      15.4 us         15.2 us        46001 items_per_second=4.20243M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64                      15.4 us         15.2 us        46001 items_per_second=4.19984M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64                      15.4 us         15.2 us        46001 items_per_second=4.19951M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64                      15.4 us         15.2 us        46001 items_per_second=4.20076M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64                      15.4 us         15.2 us        46001 items_per_second=4.20561M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64                      15.4 us         15.2 us        46001 items_per_second=4.20438M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64                      15.4 us         15.2 us        46001 items_per_second=4.20167M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64                      15.4 us         15.2 us        46001 items_per_second=4.20372M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64                      15.4 us         15.2 us        46001 items_per_second=4.20115M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64_mean                 15.4 us         15.2 us            9 items_per_second=4.20212M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64_median               15.4 us         15.2 us            9 items_per_second=4.20167M/s size=475.906k
grow_node48_to_node256_randomly<unodb::db>/64_stddev              0.008 us        0.008 us            9 items_per_second=2.09077k/s size=0
grow_node48_to_node256_randomly<unodb::db>/512                      119 us          119 us         5930 items_per_second=4.30314M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512                      119 us          118 us         5930 items_per_second=4.32593M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512                      119 us          118 us         5930 items_per_second=4.32697M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512                      119 us          118 us         5930 items_per_second=4.33161M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512                      119 us          119 us         5930 items_per_second=4.31334M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512                      119 us          118 us         5930 items_per_second=4.32485M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512                      119 us          118 us         5930 items_per_second=4.32582M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512                      119 us          118 us         5930 items_per_second=4.333M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512                      119 us          118 us         5930 items_per_second=4.33111M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512_mean                 119 us          118 us            9 items_per_second=4.32397M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512_median               119 us          118 us            9 items_per_second=4.32593M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::db>/512_stddev             0.264 us        0.267 us            9 items_per_second=9.71482k/s size=0
grow_node48_to_node256_randomly<unodb::db>/2048                     760 us          757 us          939 items_per_second=2.70625M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048                     758 us          755 us          939 items_per_second=2.71267M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048                     764 us          761 us          939 items_per_second=2.69113M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048                     760 us          757 us          939 items_per_second=2.70589M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048                     755 us          752 us          939 items_per_second=2.72314M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048                     759 us          756 us          939 items_per_second=2.7088M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048                     764 us          761 us          939 items_per_second=2.69165M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048                     760 us          757 us          939 items_per_second=2.70565M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048                     759 us          756 us          939 items_per_second=2.70821M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048_mean                760 us          757 us            9 items_per_second=2.70593M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048_median              760 us          757 us            9 items_per_second=2.70625M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::db>/2048_stddev             2.74 us         2.76 us            9 items_per_second=9.86299k/s size=0
node256_sequential_add<unodb::db>/1                                12.4 us         12.4 us        56118 items_per_second=16.6405M/s size=30.4229k
node256_sequential_add<unodb::db>/1                                12.4 us         12.4 us        56118 items_per_second=16.6565M/s size=30.4229k
node256_sequential_add<unodb::db>/1                                12.4 us         12.4 us        56118 items_per_second=16.658M/s size=30.4229k
node256_sequential_add<unodb::db>/1                                12.4 us         12.4 us        56118 items_per_second=16.7253M/s size=30.4229k
node256_sequential_add<unodb::db>/1                                12.4 us         12.4 us        56118 items_per_second=16.6997M/s size=30.4229k
node256_sequential_add<unodb::db>/1                                12.4 us         12.4 us        56118 items_per_second=16.6576M/s size=30.4229k
node256_sequential_add<unodb::db>/1                                12.4 us         12.4 us        56118 items_per_second=16.6557M/s size=30.4229k
node256_sequential_add<unodb::db>/1                                12.4 us         12.4 us        56118 items_per_second=16.6666M/s size=30.4229k
node256_sequential_add<unodb::db>/1                                12.5 us         12.5 us        56118 items_per_second=16.6093M/s size=30.4229k
node256_sequential_add<unodb::db>/1_mean                           12.4 us         12.4 us            9 items_per_second=16.6632M/s size=30.4229k
node256_sequential_add<unodb::db>/1_median                         12.4 us         12.4 us            9 items_per_second=16.6576M/s size=30.4229k
node256_sequential_add<unodb::db>/1_stddev                        0.027 us        0.025 us            9 items_per_second=33.1341k/s size=0
node256_sequential_add<unodb::db>/8                                91.2 us         91.1 us         7641 items_per_second=18.173M/s size=243.32k
node256_sequential_add<unodb::db>/8                                91.3 us         91.3 us         7641 items_per_second=18.1411M/s size=243.32k
node256_sequential_add<unodb::db>/8                                91.2 us         91.2 us         7641 items_per_second=18.1621M/s size=243.32k
node256_sequential_add<unodb::db>/8                                91.1 us         91.0 us         7641 items_per_second=18.1897M/s size=243.32k
node256_sequential_add<unodb::db>/8                                91.2 us         91.2 us         7641 items_per_second=18.1539M/s size=243.32k
node256_sequential_add<unodb::db>/8                                91.1 us         91.1 us         7641 items_per_second=18.1846M/s size=243.32k
node256_sequential_add<unodb::db>/8                                91.0 us         91.0 us         7641 items_per_second=18.1971M/s size=243.32k
node256_sequential_add<unodb::db>/8                                91.1 us         91.1 us         7641 items_per_second=18.1831M/s size=243.32k
node256_sequential_add<unodb::db>/8                                91.2 us         91.1 us         7641 items_per_second=18.1712M/s size=243.32k
node256_sequential_add<unodb::db>/8_mean                           91.2 us         91.1 us            9 items_per_second=18.1729M/s size=243.32k
node256_sequential_add<unodb::db>/8_median                         91.2 us         91.1 us            9 items_per_second=18.173M/s size=243.32k
node256_sequential_add<unodb::db>/8_stddev                        0.089 us        0.090 us            9 items_per_second=18.0364k/s size=0
node256_sequential_add<unodb::db>/64                                821 us          821 us          852 items_per_second=16.3938M/s size=1.92557M
node256_sequential_add<unodb::db>/64                                820 us          820 us          852 items_per_second=16.4057M/s size=1.92557M
node256_sequential_add<unodb::db>/64                                820 us          820 us          852 items_per_second=16.4033M/s size=1.92557M
node256_sequential_add<unodb::db>/64                                820 us          820 us          852 items_per_second=16.4141M/s size=1.92557M
node256_sequential_add<unodb::db>/64                                821 us          821 us          852 items_per_second=16.387M/s size=1.92557M
node256_sequential_add<unodb::db>/64                                820 us          820 us          852 items_per_second=16.4097M/s size=1.92557M
node256_sequential_add<unodb::db>/64                                820 us          820 us          852 items_per_second=16.4116M/s size=1.92557M
node256_sequential_add<unodb::db>/64                                821 us          820 us          852 items_per_second=16.3988M/s size=1.92557M
node256_sequential_add<unodb::db>/64                                821 us          821 us          852 items_per_second=16.3941M/s size=1.92557M
node256_sequential_add<unodb::db>/64_mean                           820 us          820 us            9 items_per_second=16.402M/s size=1.92557M
node256_sequential_add<unodb::db>/64_median                         820 us          820 us            9 items_per_second=16.4033M/s size=1.92557M
node256_sequential_add<unodb::db>/64_stddev                       0.460 us        0.461 us            9 items_per_second=9.21019k/s size=0
node256_sequential_add<unodb::db>/512                              8071 us         8070 us           87 items_per_second=13.3892M/s size=15.4518M
node256_sequential_add<unodb::db>/512                              8058 us         8057 us           87 items_per_second=13.4105M/s size=15.4518M
node256_sequential_add<unodb::db>/512                              8068 us         8067 us           87 items_per_second=13.3939M/s size=15.4518M
node256_sequential_add<unodb::db>/512                              8072 us         8071 us           87 items_per_second=13.3878M/s size=15.4518M
node256_sequential_add<unodb::db>/512                              8058 us         8057 us           87 items_per_second=13.4108M/s size=15.4518M
node256_sequential_add<unodb::db>/512                              8063 us         8062 us           87 items_per_second=13.4037M/s size=15.4518M
node256_sequential_add<unodb::db>/512                              8061 us         8060 us           87 items_per_second=13.406M/s size=15.4518M
node256_sequential_add<unodb::db>/512                              8066 us         8065 us           87 items_per_second=13.3977M/s size=15.4518M
node256_sequential_add<unodb::db>/512                              8078 us         8077 us           87 items_per_second=13.3787M/s size=15.4518M
node256_sequential_add<unodb::db>/512_mean                         8066 us         8065 us            9 items_per_second=13.3976M/s size=15.4518M
node256_sequential_add<unodb::db>/512_median                       8066 us         8065 us            9 items_per_second=13.3977M/s size=15.4518M
node256_sequential_add<unodb::db>/512_stddev                       6.76 us         6.68 us            9 items_per_second=11.0872k/s size=0
node256_sequential_add<unodb::db>/1024                            20267 us        20264 us           35 items_per_second=10.6646M/s size=30.9042M
node256_sequential_add<unodb::db>/1024                            20275 us        20273 us           35 items_per_second=10.6597M/s size=30.9042M
node256_sequential_add<unodb::db>/1024                            20277 us        20275 us           35 items_per_second=10.6591M/s size=30.9042M
node256_sequential_add<unodb::db>/1024                            20254 us        20252 us           35 items_per_second=10.671M/s size=30.9042M
node256_sequential_add<unodb::db>/1024                            20280 us        20277 us           35 items_per_second=10.6579M/s size=30.9042M
node256_sequential_add<unodb::db>/1024                            20275 us        20274 us           35 items_per_second=10.6596M/s size=30.9042M
node256_sequential_add<unodb::db>/1024                            20253 us        20250 us           35 items_per_second=10.6722M/s size=30.9042M
node256_sequential_add<unodb::db>/1024                            20253 us        20251 us           35 items_per_second=10.6716M/s size=30.9042M
node256_sequential_add<unodb::db>/1024                            20247 us        20245 us           35 items_per_second=10.6749M/s size=30.9042M
node256_sequential_add<unodb::db>/1024_mean                       20265 us        20262 us            9 items_per_second=10.6656M/s size=30.9042M
node256_sequential_add<unodb::db>/1024_median                     20267 us        20264 us            9 items_per_second=10.6646M/s size=30.9042M
node256_sequential_add<unodb::db>/1024_stddev                      12.9 us         12.9 us            9 items_per_second=6.78778k/s size=0
node256_random_add<unodb::db>/1                                    10.4 us         10.4 us        67150 items_per_second=19.8446M/s size=30.4229k
node256_random_add<unodb::db>/1                                    10.4 us         10.4 us        67150 items_per_second=19.8538M/s size=30.4229k
node256_random_add<unodb::db>/1                                    10.4 us         10.4 us        67150 items_per_second=19.8749M/s size=30.4229k
node256_random_add<unodb::db>/1                                    10.4 us         10.4 us        67150 items_per_second=19.8353M/s size=30.4229k
node256_random_add<unodb::db>/1                                    10.4 us         10.4 us        67150 items_per_second=19.8518M/s size=30.4229k
node256_random_add<unodb::db>/1                                    10.5 us         10.5 us        67150 items_per_second=19.6471M/s size=30.4229k
node256_random_add<unodb::db>/1                                    10.6 us         10.6 us        67150 items_per_second=19.6201M/s size=30.4229k
node256_random_add<unodb::db>/1                                    10.5 us         10.5 us        67150 items_per_second=19.6395M/s size=30.4229k
node256_random_add<unodb::db>/1                                    10.5 us         10.5 us        67150 items_per_second=19.7124M/s size=30.4229k
node256_random_add<unodb::db>/1_mean                               10.5 us         10.5 us            9 items_per_second=19.7644M/s size=30.4229k
node256_random_add<unodb::db>/1_median                             10.4 us         10.4 us            9 items_per_second=19.8353M/s size=30.4229k
node256_random_add<unodb::db>/1_stddev                            0.056 us        0.057 us            9 items_per_second=107.356k/s size=0
node256_random_add<unodb::db>/8                                    75.2 us         75.1 us         9280 items_per_second=22.0469M/s size=243.32k
node256_random_add<unodb::db>/8                                    75.1 us         75.1 us         9280 items_per_second=22.0612M/s size=243.32k
node256_random_add<unodb::db>/8                                    75.2 us         75.1 us         9280 items_per_second=22.0385M/s size=243.32k
node256_random_add<unodb::db>/8                                    75.1 us         75.1 us         9280 items_per_second=22.0573M/s size=243.32k
node256_random_add<unodb::db>/8                                    75.1 us         75.1 us         9280 items_per_second=22.0594M/s size=243.32k
node256_random_add<unodb::db>/8                                    75.2 us         75.1 us         9280 items_per_second=22.0385M/s size=243.32k
node256_random_add<unodb::db>/8                                    75.2 us         75.1 us         9280 items_per_second=22.0474M/s size=243.32k
node256_random_add<unodb::db>/8                                    75.2 us         75.1 us         9280 items_per_second=22.0397M/s size=243.32k
node256_random_add<unodb::db>/8                                    75.2 us         75.2 us         9280 items_per_second=22.0252M/s size=243.32k
node256_random_add<unodb::db>/8_mean                               75.2 us         75.1 us            9 items_per_second=22.046M/s size=243.32k
node256_random_add<unodb::db>/8_median                             75.2 us         75.1 us            9 items_per_second=22.0469M/s size=243.32k
node256_random_add<unodb::db>/8_stddev                            0.039 us        0.040 us            9 items_per_second=11.8526k/s size=0
node256_random_add<unodb::db>/64                                    756 us          755 us          927 items_per_second=17.8133M/s size=1.92557M
node256_random_add<unodb::db>/64                                    756 us          755 us          927 items_per_second=17.8125M/s size=1.92557M
node256_random_add<unodb::db>/64                                    757 us          756 us          927 items_per_second=17.7891M/s size=1.92557M
node256_random_add<unodb::db>/64                                    756 us          756 us          927 items_per_second=17.8029M/s size=1.92557M
node256_random_add<unodb::db>/64                                    756 us          756 us          927 items_per_second=17.8042M/s size=1.92557M
node256_random_add<unodb::db>/64                                    756 us          756 us          927 items_per_second=17.8083M/s size=1.92557M
node256_random_add<unodb::db>/64                                    756 us          756 us          927 items_per_second=17.794M/s size=1.92557M
node256_random_add<unodb::db>/64                                    756 us          756 us          927 items_per_second=17.7993M/s size=1.92557M
node256_random_add<unodb::db>/64                                    756 us          756 us          927 items_per_second=17.8002M/s size=1.92557M
node256_random_add<unodb::db>/64_mean                               756 us          756 us            9 items_per_second=17.8026M/s size=1.92557M
node256_random_add<unodb::db>/64_median                             756 us          756 us            9 items_per_second=17.8029M/s size=1.92557M
node256_random_add<unodb::db>/64_stddev                           0.344 us        0.343 us            9 items_per_second=8.08544k/s size=0
node256_random_add<unodb::db>/512                                  9290 us         9288 us           75 items_per_second=11.6333M/s size=15.4518M
node256_random_add<unodb::db>/512                                  9288 us         9287 us           75 items_per_second=11.6347M/s size=15.4518M
node256_random_add<unodb::db>/512                                  9285 us         9284 us           75 items_per_second=11.639M/s size=15.4518M
node256_random_add<unodb::db>/512                                  9297 us         9296 us           75 items_per_second=11.6238M/s size=15.4518M
node256_random_add<unodb::db>/512                                  9290 us         9289 us           75 items_per_second=11.633M/s size=15.4518M
node256_random_add<unodb::db>/512                                  9285 us         9284 us           75 items_per_second=11.6391M/s size=15.4518M
node256_random_add<unodb::db>/512                                  9297 us         9295 us           75 items_per_second=11.625M/s size=15.4518M
node256_random_add<unodb::db>/512                                  9289 us         9288 us           75 items_per_second=11.6335M/s size=15.4518M
node256_random_add<unodb::db>/512                                  9302 us         9301 us           75 items_per_second=11.6177M/s size=15.4518M
node256_random_add<unodb::db>/512_mean                             9291 us         9290 us            9 items_per_second=11.631M/s size=15.4518M
node256_random_add<unodb::db>/512_median                           9290 us         9288 us            9 items_per_second=11.6333M/s size=15.4518M
node256_random_add<unodb::db>/512_stddev                           5.92 us         5.81 us            9 items_per_second=7.2655k/s size=0
node256_random_add<unodb::db>/1024                                25073 us        25071 us           28 items_per_second=8.61995M/s size=30.9042M
node256_random_add<unodb::db>/1024                                25026 us        25025 us           28 items_per_second=8.63561M/s size=30.9042M
node256_random_add<unodb::db>/1024                                25035 us        25033 us           28 items_per_second=8.633M/s size=30.9042M
node256_random_add<unodb::db>/1024                                25070 us        25068 us           28 items_per_second=8.6208M/s size=30.9042M
node256_random_add<unodb::db>/1024                                25089 us        25086 us           28 items_per_second=8.61457M/s size=30.9042M
node256_random_add<unodb::db>/1024                                25050 us        25048 us           28 items_per_second=8.62776M/s size=30.9042M
node256_random_add<unodb::db>/1024                                25093 us        25091 us           28 items_per_second=8.61307M/s size=30.9042M
node256_random_add<unodb::db>/1024                                25034 us        25033 us           28 items_per_second=8.63306M/s size=30.9042M
node256_random_add<unodb::db>/1024                                25044 us        25042 us           28 items_per_second=8.62994M/s size=30.9042M
node256_random_add<unodb::db>/1024_mean                           25057 us        25055 us            9 items_per_second=8.62531M/s size=30.9042M
node256_random_add<unodb::db>/1024_median                         25050 us        25048 us            9 items_per_second=8.62776M/s size=30.9042M
node256_random_add<unodb::db>/1024_stddev                          24.9 us         24.5 us            9 items_per_second=8.41872k/s size=0
minimal_node256_tree_full_scan<unodb::db>/4                        4.72 us         4.72 us       148090 items_per_second=41.507M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4                        4.72 us         4.72 us       148090 items_per_second=41.5114M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4                        4.72 us         4.72 us       148090 items_per_second=41.5112M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4                        4.72 us         4.72 us       148090 items_per_second=41.5158M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4                        4.72 us         4.72 us       148090 items_per_second=41.5047M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4                        4.72 us         4.72 us       148090 items_per_second=41.5106M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4                        4.72 us         4.72 us       148090 items_per_second=41.5095M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4                        4.73 us         4.73 us       148090 items_per_second=41.4579M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4                        4.72 us         4.72 us       148090 items_per_second=41.4819M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4_mean                   4.72 us         4.72 us            9 items_per_second=41.5011M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4_median                 4.72 us         4.72 us            9 items_per_second=41.5095M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::db>/4_stddev                0.002 us        0.002 us            9 items_per_second=18.9253k/s size=0
minimal_node256_tree_full_scan<unodb::db>/8                        9.58 us         9.58 us        72934 items_per_second=40.9047M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8                        9.58 us         9.58 us        72934 items_per_second=40.9083M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8                        9.59 us         9.59 us        72934 items_per_second=40.8728M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8                        9.59 us         9.59 us        72934 items_per_second=40.8553M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8                        9.61 us         9.61 us        72934 items_per_second=40.7976M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8                        9.56 us         9.56 us        72934 items_per_second=40.9891M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8                        9.58 us         9.58 us        72934 items_per_second=40.9059M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8                        9.57 us         9.57 us        72934 items_per_second=40.9494M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8                        9.56 us         9.56 us        72934 items_per_second=41.0079M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8_mean                   9.58 us         9.58 us            9 items_per_second=40.9101M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8_median                 9.58 us         9.58 us            9 items_per_second=40.9059M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::db>/8_stddev                0.015 us        0.015 us            9 items_per_second=65.6089k/s size=0
minimal_node256_tree_full_scan<unodb::db>/64                       96.6 us         96.6 us         7245 items_per_second=32.4597M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64                       96.6 us         96.6 us         7245 items_per_second=32.4641M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64                       96.7 us         96.7 us         7245 items_per_second=32.433M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64                       96.7 us         96.7 us         7245 items_per_second=32.4343M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64                       96.6 us         96.6 us         7245 items_per_second=32.4631M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64                       96.5 us         96.5 us         7245 items_per_second=32.4854M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64                       96.6 us         96.6 us         7245 items_per_second=32.4773M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64                       96.5 us         96.5 us         7245 items_per_second=32.488M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64                       96.7 us         96.7 us         7245 items_per_second=32.4385M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64_mean                  96.6 us         96.6 us            9 items_per_second=32.4604M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64_median                96.6 us         96.6 us            9 items_per_second=32.4631M/s size=477.281k
minimal_node256_tree_full_scan<unodb::db>/64_stddev               0.063 us        0.063 us            9 items_per_second=21.2256k/s size=0
minimal_node256_tree_full_scan<unodb::db>/512                       767 us          767 us          913 items_per_second=32.7303M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512                       768 us          768 us          913 items_per_second=32.678M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512                       768 us          768 us          913 items_per_second=32.6593M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512                       766 us          766 us          913 items_per_second=32.733M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512                       766 us          766 us          913 items_per_second=32.7343M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512                       766 us          766 us          913 items_per_second=32.7334M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512                       767 us          767 us          913 items_per_second=32.7169M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512                       768 us          768 us          913 items_per_second=32.6486M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512                       768 us          768 us          913 items_per_second=32.6494M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512_mean                  767 us          767 us            9 items_per_second=32.6981M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512_median                767 us          767 us            9 items_per_second=32.7169M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::db>/512_stddev              0.905 us        0.905 us            9 items_per_second=38.5755k/s size=0
minimal_node256_tree_full_scan<unodb::db>/4096                     8599 us         8599 us           81 items_per_second=23.3406M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096                     8599 us         8599 us           81 items_per_second=23.3398M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096                     8597 us         8597 us           81 items_per_second=23.3456M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096                     8601 us         8601 us           81 items_per_second=23.3351M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096                     8595 us         8595 us           81 items_per_second=23.3513M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096                     8595 us         8595 us           81 items_per_second=23.3507M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096                     8615 us         8615 us           81 items_per_second=23.2973M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096                     8595 us         8594 us           81 items_per_second=23.3528M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096                     8594 us         8594 us           81 items_per_second=23.3546M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096_mean                8599 us         8599 us            9 items_per_second=23.3409M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096_median              8597 us         8597 us            9 items_per_second=23.3456M/s size=29.858M
minimal_node256_tree_full_scan<unodb::db>/4096_stddev              6.54 us         6.51 us            9 items_per_second=17.6611k/s size=0
minimal_node256_tree_random_gets<unodb::db>/4                     0.501 us        0.502 us      1393116 items_per_second=1.9922M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4                     0.500 us        0.502 us      1393116 items_per_second=1.99359M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4                     0.501 us        0.502 us      1393116 items_per_second=1.99108M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4                     0.500 us        0.501 us      1393116 items_per_second=1.99668M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4                     0.500 us        0.501 us      1393116 items_per_second=1.99483M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4                     0.500 us        0.501 us      1393116 items_per_second=1.99402M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4                     0.500 us        0.501 us      1393116 items_per_second=1.99589M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4                     0.500 us        0.502 us      1393116 items_per_second=1.99398M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4                     0.500 us        0.501 us      1393116 items_per_second=1.99444M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4_mean                0.500 us        0.501 us            9 items_per_second=1.99408M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4_median              0.500 us        0.501 us            9 items_per_second=1.99402M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::db>/4_stddev              0.000 us        0.000 us            9 items_per_second=1.71288k/s size=0
minimal_node256_tree_random_gets<unodb::db>/8                     0.501 us        0.502 us      1393666 items_per_second=1.99083M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8                     0.500 us        0.501 us      1393666 items_per_second=1.99435M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8                     0.501 us        0.502 us      1393666 items_per_second=1.99187M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8                     0.501 us        0.502 us      1393666 items_per_second=1.99156M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8                     0.501 us        0.502 us      1393666 items_per_second=1.99152M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8                     0.501 us        0.502 us      1393666 items_per_second=1.99236M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8                     0.501 us        0.502 us      1393666 items_per_second=1.99142M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8                     0.501 us        0.503 us      1393666 items_per_second=1.99M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8                     0.501 us        0.502 us      1393666 items_per_second=1.99145M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8_mean                0.501 us        0.502 us            9 items_per_second=1.99171M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8_median              0.501 us        0.502 us            9 items_per_second=1.99152M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::db>/8_stddev              0.000 us        0.000 us            9 items_per_second=1.19165k/s size=0
minimal_node256_tree_random_gets<unodb::db>/64                    0.515 us        0.517 us      1353944 items_per_second=1.9357M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64                    0.510 us        0.512 us      1353944 items_per_second=1.95292M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64                    0.511 us        0.512 us      1353944 items_per_second=1.95207M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64                    0.511 us        0.513 us      1353944 items_per_second=1.95017M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64                    0.510 us        0.512 us      1353944 items_per_second=1.95233M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64                    0.511 us        0.512 us      1353944 items_per_second=1.95189M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64                    0.511 us        0.513 us      1353944 items_per_second=1.95095M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64                    0.510 us        0.512 us      1353944 items_per_second=1.95174M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64                    0.511 us        0.513 us      1353944 items_per_second=1.95079M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64_mean               0.511 us        0.513 us            9 items_per_second=1.94984M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64_median             0.511 us        0.512 us            9 items_per_second=1.95174M/s size=477.281k
minimal_node256_tree_random_gets<unodb::db>/64_stddev             0.001 us        0.001 us            9 items_per_second=5.37058k/s size=0
minimal_node256_tree_random_gets<unodb::db>/512                   0.516 us        0.518 us      1353671 items_per_second=1.93213M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512                   0.515 us        0.516 us      1353671 items_per_second=1.93682M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512                   0.515 us        0.517 us      1353671 items_per_second=1.9345M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512                   0.515 us        0.517 us      1353671 items_per_second=1.93421M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512                   0.515 us        0.517 us      1353671 items_per_second=1.93267M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512                   0.515 us        0.517 us      1353671 items_per_second=1.93483M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512                   0.515 us        0.517 us      1353671 items_per_second=1.93408M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512                   0.515 us        0.517 us      1353671 items_per_second=1.93533M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512                   0.515 us        0.517 us      1353671 items_per_second=1.93386M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512_mean              0.515 us        0.517 us            9 items_per_second=1.93427M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512_median            0.515 us        0.517 us            9 items_per_second=1.93421M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::db>/512_stddev            0.000 us        0.000 us            9 items_per_second=1.38632k/s size=0
minimal_node256_tree_random_gets<unodb::db>/4096                  0.539 us        0.540 us      1262438 items_per_second=1.85053M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096                  0.539 us        0.540 us      1262438 items_per_second=1.85034M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096                  0.539 us        0.541 us      1262438 items_per_second=1.84986M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096                  0.540 us        0.541 us      1262438 items_per_second=1.84766M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096                  0.539 us        0.541 us      1262438 items_per_second=1.84982M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096                  0.539 us        0.540 us      1262438 items_per_second=1.85116M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096                  0.540 us        0.541 us      1262438 items_per_second=1.84901M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096                  0.540 us        0.541 us      1262438 items_per_second=1.84699M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096                  0.539 us        0.540 us      1262438 items_per_second=1.85048M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096_mean             0.539 us        0.541 us            9 items_per_second=1.84954M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096_median           0.539 us        0.541 us            9 items_per_second=1.84986M/s size=29.858M
minimal_node256_tree_random_gets<unodb::db>/4096_stddev           0.000 us        0.000 us            9 items_per_second=1.39548k/s size=0
full_node256_tree_full_scan<unodb::db>/128                         1.11 us         1.11 us       631254 items_per_second=115.446M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128                         1.11 us         1.11 us       631254 items_per_second=115.394M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128                         1.11 us         1.11 us       631254 items_per_second=115.44M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128                         1.11 us         1.11 us       631254 items_per_second=115.064M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128                         1.11 us         1.11 us       631254 items_per_second=115.451M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128                         1.11 us         1.11 us       631254 items_per_second=115.42M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128                         1.11 us         1.11 us       631254 items_per_second=115.447M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128                         1.11 us         1.11 us       631254 items_per_second=115.103M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128                         1.11 us         1.11 us       631254 items_per_second=115.307M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128_mean                    1.11 us         1.11 us            9 items_per_second=115.341M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128_median                  1.11 us         1.11 us            9 items_per_second=115.42M/s size=16.251k
full_node256_tree_full_scan<unodb::db>/128_stddev                 0.001 us        0.001 us            9 items_per_second=153.367k/s size=0
full_node256_tree_full_scan<unodb::db>/512                         5.77 us         5.77 us       121147 items_per_second=88.6958M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512                         5.79 us         5.79 us       121147 items_per_second=88.4734M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512                         5.77 us         5.77 us       121147 items_per_second=88.7057M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512                         5.77 us         5.77 us       121147 items_per_second=88.7643M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512                         5.77 us         5.77 us       121147 items_per_second=88.7751M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512                         5.78 us         5.78 us       121147 items_per_second=88.5657M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512                         5.78 us         5.78 us       121147 items_per_second=88.5504M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512                         5.77 us         5.77 us       121147 items_per_second=88.6892M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512                         5.77 us         5.77 us       121147 items_per_second=88.6861M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512_mean                    5.78 us         5.78 us            9 items_per_second=88.6562M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512_median                  5.77 us         5.77 us            9 items_per_second=88.6892M/s size=60.6885k
full_node256_tree_full_scan<unodb::db>/512_stddev                 0.007 us        0.007 us            9 items_per_second=102.852k/s size=0
full_node256_tree_full_scan<unodb::db>/4096                        43.3 us         43.3 us        16137 items_per_second=94.564M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096                        43.3 us         43.3 us        16137 items_per_second=94.5561M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096                        43.3 us         43.3 us        16137 items_per_second=94.5628M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096                        43.3 us         43.3 us        16137 items_per_second=94.581M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096                        43.3 us         43.3 us        16137 items_per_second=94.5617M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096                        43.3 us         43.3 us        16137 items_per_second=94.5476M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096                        43.3 us         43.3 us        16137 items_per_second=94.5738M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096                        43.4 us         43.4 us        16137 items_per_second=94.4108M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096                        43.3 us         43.3 us        16137 items_per_second=94.5844M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096_mean                   43.3 us         43.3 us            9 items_per_second=94.5491M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096_median                 43.3 us         43.3 us            9 items_per_second=94.5628M/s size=485.001k
full_node256_tree_full_scan<unodb::db>/4096_stddev                0.024 us        0.024 us            9 items_per_second=53.1906k/s size=0
full_node256_tree_full_scan<unodb::db>/32768                        364 us          364 us         1923 items_per_second=90.0744M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768                        364 us          364 us         1923 items_per_second=89.9985M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768                        364 us          364 us         1923 items_per_second=89.9986M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768                        364 us          364 us         1923 items_per_second=90.0616M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768                        364 us          364 us         1923 items_per_second=90.0771M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768                        364 us          364 us         1923 items_per_second=89.9773M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768                        364 us          364 us         1923 items_per_second=90.0602M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768                        364 us          364 us         1923 items_per_second=89.9337M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768                        364 us          364 us         1923 items_per_second=89.9514M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768_mean                   364 us          364 us            9 items_per_second=90.0148M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768_median                 364 us          364 us            9 items_per_second=89.9986M/s size=3.78528M
full_node256_tree_full_scan<unodb::db>/32768_stddev               0.223 us        0.223 us            9 items_per_second=55.0268k/s size=0
full_node256_tree_full_scan<unodb::db>/131064                      3131 us         3131 us          223 items_per_second=41.8574M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064                      3131 us         3131 us          223 items_per_second=41.8565M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064                      3132 us         3132 us          223 items_per_second=41.847M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064                      3144 us         3144 us          223 items_per_second=41.6898M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064                      3143 us         3142 us          223 items_per_second=41.7073M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064                      3132 us         3132 us          223 items_per_second=41.8524M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064                      3131 us         3131 us          223 items_per_second=41.8572M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064                      3144 us         3144 us          223 items_per_second=41.6835M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064                      3137 us         3137 us          223 items_per_second=41.7842M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064_mean                 3136 us         3136 us            9 items_per_second=41.7928M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064_median               3132 us         3132 us            9 items_per_second=41.847M/s size=15.136M
full_node256_tree_full_scan<unodb::db>/131064_stddev               5.88 us         5.87 us            9 items_per_second=78.1196k/s size=0
full_node256_tree_random_gets<unodb::db>/128                       61.5 us         61.4 us        11398 items_per_second=2.08507M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128                       61.5 us         61.4 us        11398 items_per_second=2.08507M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128                       61.5 us         61.4 us        11398 items_per_second=2.08526M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128                       61.6 us         61.5 us        11398 items_per_second=2.08147M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128                       61.4 us         61.4 us        11398 items_per_second=2.08527M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128                       61.4 us         61.4 us        11398 items_per_second=2.08418M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128                       61.4 us         61.4 us        11398 items_per_second=2.08497M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128                       61.5 us         61.4 us        11398 items_per_second=2.08307M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128                       61.4 us         61.4 us        11398 items_per_second=2.08482M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128_mean                  61.5 us         61.4 us            9 items_per_second=2.08435M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128_median                61.5 us         61.4 us            9 items_per_second=2.08497M/s size=16.251k
full_node256_tree_random_gets<unodb::db>/128_stddev               0.047 us        0.038 us            9 items_per_second=1.28803k/s size=0
full_node256_tree_random_gets<unodb::db>/512                        252 us          252 us         2780 items_per_second=2.03437M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512                        252 us          252 us         2780 items_per_second=2.03218M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512                        252 us          252 us         2780 items_per_second=2.03146M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512                        252 us          252 us         2780 items_per_second=2.03245M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512                        252 us          252 us         2780 items_per_second=2.03213M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512                        252 us          252 us         2780 items_per_second=2.03396M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512                        252 us          252 us         2780 items_per_second=2.03228M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512                        252 us          252 us         2780 items_per_second=2.03327M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512                        252 us          252 us         2780 items_per_second=2.03191M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512_mean                   252 us          252 us            9 items_per_second=2.03267M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512_median                 252 us          252 us            9 items_per_second=2.03228M/s size=60.6885k
full_node256_tree_random_gets<unodb::db>/512_stddev               0.109 us        0.121 us            9 items_per_second=979.66/s size=0
full_node256_tree_random_gets<unodb::db>/4096                      2036 us         2036 us          344 items_per_second=2.0119M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096                      2034 us         2034 us          344 items_per_second=2.0134M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096                      2031 us         2032 us          344 items_per_second=2.01579M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096                      2034 us         2034 us          344 items_per_second=2.01344M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096                      2032 us         2032 us          344 items_per_second=2.01548M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096                      2031 us         2032 us          344 items_per_second=2.01623M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096                      2033 us         2034 us          344 items_per_second=2.0137M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096                      2031 us         2032 us          344 items_per_second=2.01601M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096                      2032 us         2032 us          344 items_per_second=2.01566M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096_mean                 2033 us         2033 us            9 items_per_second=2.01462M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096_median               2032 us         2032 us            9 items_per_second=2.01548M/s size=485.001k
full_node256_tree_random_gets<unodb::db>/4096_stddev               1.71 us         1.55 us            9 items_per_second=1.5343k/s size=0
full_node256_tree_random_gets<unodb::db>/32768                    16630 us        16625 us           42 items_per_second=1.97095M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768                    16636 us        16634 us           42 items_per_second=1.96994M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768                    16624 us        16628 us           42 items_per_second=1.97071M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768                    16641 us        16643 us           42 items_per_second=1.96887M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768                    16653 us        16653 us           42 items_per_second=1.96769M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768                    16637 us        16631 us           42 items_per_second=1.97025M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768                    16628 us        16630 us           42 items_per_second=1.97038M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768                    16628 us        16632 us           42 items_per_second=1.9702M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768                    16672 us        16673 us           42 items_per_second=1.9653M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768_mean               16639 us        16639 us            9 items_per_second=1.96937M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768_median             16636 us        16632 us            9 items_per_second=1.9702M/s size=3.78528M
full_node256_tree_random_gets<unodb::db>/32768_stddev              15.2 us         15.5 us            9 items_per_second=1.82776k/s size=0
full_node256_tree_random_gets<unodb::db>/131064                   73972 us        74874 us            9 items_per_second=1.75047M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064                   73975 us        74881 us            9 items_per_second=1.7503M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064                   73992 us        74901 us            9 items_per_second=1.74984M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064                   74134 us        75068 us            9 items_per_second=1.74594M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064                   73980 us        74912 us            9 items_per_second=1.74958M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064                   73962 us        74877 us            9 items_per_second=1.75039M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064                   73967 us        74862 us            9 items_per_second=1.75073M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064                   74499 us        75474 us            9 items_per_second=1.73655M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064                   73987 us        74925 us            9 items_per_second=1.74928M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064_mean              74052 us        74975 us            9 items_per_second=1.74812M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064_median            73980 us        74901 us            9 items_per_second=1.74984M/s size=15.136M
full_node256_tree_random_gets<unodb::db>/131064_stddev              176 us          197 us            9 items_per_second=4.57223k/s size=0
full_node256_tree_sequential_delete<unodb::db>/192                 6.20 us         6.18 us       113326 items_per_second=23.2979M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192                 6.19 us         6.17 us       113326 items_per_second=23.3364M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192                 6.20 us         6.18 us       113326 items_per_second=23.3118M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192                 6.18 us         6.16 us       113326 items_per_second=23.3923M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192                 6.18 us         6.16 us       113326 items_per_second=23.3825M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192                 6.16 us         6.14 us       113326 items_per_second=23.4618M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192                 6.17 us         6.15 us       113326 items_per_second=23.4273M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192                 6.16 us         6.13 us       113326 items_per_second=23.4727M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192                 6.16 us         6.14 us       113326 items_per_second=23.4342M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192_mean            6.18 us         6.16 us            9 items_per_second=23.3908M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192_median          6.18 us         6.16 us            9 items_per_second=23.3923M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::db>/192_stddev         0.017 us        0.017 us            9 items_per_second=64.1028k/s size=0
full_node256_tree_sequential_delete<unodb::db>/512                 18.9 us         18.9 us        37047 items_per_second=21.9094M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512                 18.9 us         18.9 us        37047 items_per_second=21.9106M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512                 18.9 us         18.9 us        37047 items_per_second=21.9124M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512                 18.9 us         18.9 us        37047 items_per_second=21.9226M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512                 18.9 us         18.9 us        37047 items_per_second=21.9306M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512                 18.9 us         18.9 us        37047 items_per_second=21.9589M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512                 18.9 us         18.9 us        37047 items_per_second=21.9374M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512                 18.9 us         18.9 us        37047 items_per_second=21.9323M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512                 18.9 us         18.9 us        37047 items_per_second=21.9273M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512_mean            18.9 us         18.9 us            9 items_per_second=21.9268M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512_median          18.9 us         18.9 us            9 items_per_second=21.9273M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::db>/512_stddev         0.013 us        0.014 us            9 items_per_second=15.7232k/s size=0
full_node256_tree_sequential_delete<unodb::db>/4096                 142 us          142 us         4909 items_per_second=23.3212M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096                 142 us          142 us         4909 items_per_second=23.3199M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096                 142 us          142 us         4909 items_per_second=23.329M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096                 143 us          143 us         4909 items_per_second=23.1684M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096                 142 us          142 us         4909 items_per_second=23.2776M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096                 142 us          142 us         4909 items_per_second=23.285M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096                 142 us          142 us         4909 items_per_second=23.2775M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096                 142 us          142 us         4909 items_per_second=23.267M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096                 142 us          142 us         4909 items_per_second=23.272M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096_mean            142 us          142 us            9 items_per_second=23.2797M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096_median          142 us          142 us            9 items_per_second=23.2776M/s size=485.001k
full_node256_tree_sequential_delete<unodb::db>/4096_stddev        0.291 us        0.294 us            9 items_per_second=47.9558k/s size=0
full_node256_tree_sequential_delete<unodb::db>/32768                425 us          425 us         1647 items_per_second=23.8545M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768                425 us          425 us         1647 items_per_second=23.8659M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768                426 us          426 us         1647 items_per_second=23.7987M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768                426 us          426 us         1647 items_per_second=23.8142M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768                426 us          426 us         1647 items_per_second=23.8212M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768                427 us          427 us         1647 items_per_second=23.7783M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768                426 us          426 us         1647 items_per_second=23.8177M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768                426 us          426 us         1647 items_per_second=23.808M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768                426 us          426 us         1647 items_per_second=23.8314M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768_mean           426 us          426 us            9 items_per_second=23.8211M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768_median         426 us          426 us            9 items_per_second=23.8177M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::db>/32768_stddev       0.479 us        0.481 us            9 items_per_second=26.9122k/s size=0
full_node256_tree_sequential_delete<unodb::db>/196608              1644 us         1643 us          426 items_per_second=18.5258M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608              1644 us         1643 us          426 items_per_second=18.5218M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608              1644 us         1643 us          426 items_per_second=18.5206M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608              1648 us         1646 us          426 items_per_second=18.4817M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608              1649 us         1647 us          426 items_per_second=18.4716M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608              1646 us         1645 us          426 items_per_second=18.5003M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608              1644 us         1643 us          426 items_per_second=18.5253M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608              1644 us         1643 us          426 items_per_second=18.5195M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608              1644 us         1643 us          426 items_per_second=18.5225M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608_mean         1645 us         1644 us            9 items_per_second=18.5099M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608_median       1644 us         1643 us            9 items_per_second=18.5206M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::db>/196608_stddev       1.81 us         1.82 us            9 items_per_second=20.4735k/s size=0
full_node256_tree_random_delete<unodb::db>/192                     6.11 us         6.08 us       115072 items_per_second=23.6784M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192                     6.11 us         6.08 us       115072 items_per_second=23.6794M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192                     6.12 us         6.09 us       115072 items_per_second=23.6474M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192                     6.10 us         6.08 us       115072 items_per_second=23.6885M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192                     6.09 us         6.07 us       115072 items_per_second=23.7236M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192                     6.09 us         6.07 us       115072 items_per_second=23.7342M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192                     6.10 us         6.07 us       115072 items_per_second=23.7239M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192                     6.10 us         6.07 us       115072 items_per_second=23.7212M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192                     6.08 us         6.06 us       115072 items_per_second=23.7687M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192_mean                6.10 us         6.07 us            9 items_per_second=23.7073M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192_median              6.10 us         6.07 us            9 items_per_second=23.7212M/s size=23.3135k
full_node256_tree_random_delete<unodb::db>/192_stddev             0.010 us        0.009 us            9 items_per_second=36.7132k/s size=0
full_node256_tree_random_delete<unodb::db>/512                     18.0 us         18.0 us        38881 items_per_second=22.974M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512                     18.0 us         18.0 us        38881 items_per_second=23.0072M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512                     18.0 us         18.0 us        38881 items_per_second=22.9557M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512                     18.0 us         18.0 us        38881 items_per_second=23.0203M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512                     18.0 us         18.0 us        38881 items_per_second=22.9904M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512                     18.0 us         18.0 us        38881 items_per_second=22.976M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512                     18.0 us         18.0 us        38881 items_per_second=23.0125M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512                     18.0 us         18.0 us        38881 items_per_second=22.9744M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512                     18.0 us         18.0 us        38881 items_per_second=23.009M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512_mean                18.0 us         18.0 us            9 items_per_second=22.9911M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512_median              18.0 us         18.0 us            9 items_per_second=22.9904M/s size=60.6885k
full_node256_tree_random_delete<unodb::db>/512_stddev             0.018 us        0.017 us            9 items_per_second=22.2054k/s size=0
full_node256_tree_random_delete<unodb::db>/4096                     157 us          157 us         4455 items_per_second=21.069M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096                     157 us          157 us         4455 items_per_second=21.0584M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096                     157 us          157 us         4455 items_per_second=21.0601M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096                     157 us          157 us         4455 items_per_second=21.063M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096                     157 us          157 us         4455 items_per_second=21.0498M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096                     157 us          157 us         4455 items_per_second=21.0416M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096                     157 us          157 us         4455 items_per_second=21.0794M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096                     157 us          157 us         4455 items_per_second=21.0583M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096                     157 us          157 us         4455 items_per_second=21.0638M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096_mean                157 us          157 us            9 items_per_second=21.0604M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096_median              157 us          157 us            9 items_per_second=21.0601M/s size=485.001k
full_node256_tree_random_delete<unodb::db>/4096_stddev            0.080 us        0.080 us            9 items_per_second=10.7493k/s size=0
full_node256_tree_random_delete<unodb::db>/32768                    562 us          562 us         1239 items_per_second=18.0361M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768                    562 us          562 us         1239 items_per_second=18.0616M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768                    561 us          561 us         1239 items_per_second=18.0723M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768                    562 us          562 us         1239 items_per_second=18.0463M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768                    562 us          562 us         1239 items_per_second=18.0571M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768                    562 us          562 us         1239 items_per_second=18.0564M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768                    562 us          562 us         1239 items_per_second=18.0601M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768                    561 us          561 us         1239 items_per_second=18.0879M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768                    561 us          561 us         1239 items_per_second=18.072M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768_mean               562 us          562 us            9 items_per_second=18.0611M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768_median             562 us          562 us            9 items_per_second=18.0601M/s size=3.78528M
full_node256_tree_random_delete<unodb::db>/32768_stddev           0.470 us        0.473 us            9 items_per_second=15.206k/s size=0
full_node256_tree_random_delete<unodb::db>/196608                  4214 us         4212 us          166 items_per_second=7.22499M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608                  4191 us         4188 us          166 items_per_second=7.26531M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608                  4187 us         4185 us          166 items_per_second=7.27106M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608                  4180 us         4178 us          166 items_per_second=7.28392M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608                  4194 us         4192 us          166 items_per_second=7.25965M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608                  4215 us         4213 us          166 items_per_second=7.22306M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608                  4198 us         4195 us          166 items_per_second=7.25367M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608                  4196 us         4193 us          166 items_per_second=7.25654M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608                  4200 us         4197 us          166 items_per_second=7.2496M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608_mean             4197 us         4195 us            9 items_per_second=7.2542M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608_median           4196 us         4193 us            9 items_per_second=7.25654M/s size=22.7053M
full_node256_tree_random_delete<unodb::db>/196608_stddev           11.5 us         11.5 us            9 items_per_second=19.9073k/s size=0
RUNNING: ./micro_benchmark_node256 --benchmark_repetitions=9 --benchmark_filter=unodb::mutex_db --benchmark_out=/tmp/tmpn6r7rr3d
2021-03-08T15:34:44+01:00
Running ./micro_benchmark_node256
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 1.02, 1.01, 0.99
-----------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                   Time             CPU   Iterations UserCounters...
-----------------------------------------------------------------------------------------------------------------------------
grow_node48_to_node256_sequentially<unodb::mutex_db>/2                   1.25 us         1.24 us       563344 items_per_second=806.491k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2                   1.25 us         1.24 us       563344 items_per_second=807.099k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2                   1.24 us         1.24 us       563344 items_per_second=808.774k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2                   1.25 us         1.23 us       563344 items_per_second=810.169k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2                   1.24 us         1.23 us       563344 items_per_second=810.916k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2                   1.25 us         1.24 us       563344 items_per_second=807.549k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2                   1.25 us         1.24 us       563344 items_per_second=808.372k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2                   1.25 us         1.23 us       563344 items_per_second=809.967k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2                   1.25 us         1.23 us       563344 items_per_second=810.592k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2_mean              1.25 us         1.24 us            9 items_per_second=808.881k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2_median            1.25 us         1.24 us            9 items_per_second=808.774k/s size=13.4072k
grow_node48_to_node256_sequentially<unodb::mutex_db>/2_stddev           0.004 us        0.002 us            9 items_per_second=1.61405k/s size=0
grow_node48_to_node256_sequentially<unodb::mutex_db>/8                   2.52 us         2.48 us       282596 items_per_second=2.82235M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8                   2.53 us         2.48 us       282596 items_per_second=2.81874M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8                   2.52 us         2.48 us       282596 items_per_second=2.82208M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8                   2.53 us         2.49 us       282596 items_per_second=2.80914M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8                   2.52 us         2.48 us       282596 items_per_second=2.82595M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8                   2.52 us         2.48 us       282596 items_per_second=2.82453M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8                   2.52 us         2.48 us       282596 items_per_second=2.82405M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8                   2.52 us         2.48 us       282596 items_per_second=2.82303M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8                   2.52 us         2.48 us       282596 items_per_second=2.82161M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8_mean              2.52 us         2.48 us            9 items_per_second=2.82128M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8_median            2.52 us         2.48 us            9 items_per_second=2.82235M/s size=58.0537k
grow_node48_to_node256_sequentially<unodb::mutex_db>/8_stddev           0.004 us        0.004 us            9 items_per_second=4.98674k/s size=0
grow_node48_to_node256_sequentially<unodb::mutex_db>/64                  15.3 us         15.1 us        46292 items_per_second=4.16979M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64                  15.3 us         15.1 us        46292 items_per_second=4.17051M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64                  15.3 us         15.1 us        46292 items_per_second=4.17123M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64                  15.2 us         15.1 us        46292 items_per_second=4.17901M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64                  15.2 us         15.1 us        46292 items_per_second=4.17831M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64                  15.2 us         15.0 us        46292 items_per_second=4.1888M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64                  15.2 us         15.0 us        46292 items_per_second=4.18914M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64                  15.2 us         15.0 us        46292 items_per_second=4.1958M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64                  15.2 us         15.0 us        46292 items_per_second=4.19821M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64_mean             15.2 us         15.1 us            9 items_per_second=4.18231M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64_median           15.2 us         15.1 us            9 items_per_second=4.17901M/s size=474.421k
grow_node48_to_node256_sequentially<unodb::mutex_db>/64_stddev          0.035 us        0.040 us            9 items_per_second=11.0059k/s size=0
grow_node48_to_node256_sequentially<unodb::mutex_db>/512                  136 us          136 us         5123 items_per_second=3.76302M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512                  136 us          135 us         5123 items_per_second=3.77224M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512                  136 us          136 us         5123 items_per_second=3.76945M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512                  137 us          137 us         5123 items_per_second=3.73373M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512                  138 us          138 us         5123 items_per_second=3.7022M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512                  138 us          138 us         5123 items_per_second=3.70491M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512                  139 us          138 us         5123 items_per_second=3.69412M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512                  138 us          138 us         5123 items_per_second=3.69885M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512                  139 us          138 us         5123 items_per_second=3.69618M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512_mean             137 us          137 us            9 items_per_second=3.72608M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512_median           138 us          138 us            9 items_per_second=3.70491M/s size=3.71701M
grow_node48_to_node256_sequentially<unodb::mutex_db>/512_stddev          1.26 us         1.24 us            9 items_per_second=33.7461k/s size=0
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048                 811 us          809 us          865 items_per_second=2.52918M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048                 811 us          810 us          865 items_per_second=2.5278M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048                 811 us          810 us          865 items_per_second=2.52677M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048                 810 us          809 us          865 items_per_second=2.53093M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048                 810 us          809 us          865 items_per_second=2.53143M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048                 811 us          809 us          865 items_per_second=2.5293M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048                 811 us          809 us          865 items_per_second=2.52914M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048                 811 us          810 us          865 items_per_second=2.52832M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048                 811 us          810 us          865 items_per_second=2.52848M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048_mean            811 us          809 us            9 items_per_second=2.52904M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048_median          811 us          809 us            9 items_per_second=2.52914M/s size=14.8718M
grow_node48_to_node256_sequentially<unodb::mutex_db>/2048_stddev        0.448 us        0.465 us            9 items_per_second=1.45397k/s size=0
grow_node48_to_node256_randomly<unodb::mutex_db>/2                       1.47 us         1.47 us       476798 items_per_second=1.36277M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2                       1.47 us         1.47 us       476798 items_per_second=1.36285M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2                       1.48 us         1.47 us       476798 items_per_second=1.36053M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2                       1.47 us         1.47 us       476798 items_per_second=1.36201M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2                       1.47 us         1.47 us       476798 items_per_second=1.36244M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2                       1.49 us         1.49 us       476798 items_per_second=1.34638M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2                       1.49 us         1.49 us       476798 items_per_second=1.34672M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2                       1.48 us         1.48 us       476798 items_per_second=1.35414M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2                       1.48 us         1.47 us       476798 items_per_second=1.36022M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2_mean                  1.48 us         1.47 us            9 items_per_second=1.35756M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2_median                1.48 us         1.47 us            9 items_per_second=1.36053M/s size=14.8926k
grow_node48_to_node256_randomly<unodb::mutex_db>/2_stddev               0.007 us        0.007 us            9 items_per_second=6.78971k/s size=0
grow_node48_to_node256_randomly<unodb::mutex_db>/8                       2.83 us         2.80 us       250088 items_per_second=2.86032M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8                       2.83 us         2.80 us       250088 items_per_second=2.85845M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8                       2.83 us         2.80 us       250088 items_per_second=2.86086M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8                       2.83 us         2.80 us       250088 items_per_second=2.85645M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8                       2.83 us         2.80 us       250088 items_per_second=2.8544M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8                       2.82 us         2.79 us       250088 items_per_second=2.86464M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8                       2.82 us         2.79 us       250088 items_per_second=2.86413M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8                       2.82 us         2.79 us       250088 items_per_second=2.86349M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8                       2.82 us         2.79 us       250088 items_per_second=2.86423M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8_mean                  2.83 us         2.80 us            9 items_per_second=2.86077M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8_median                2.83 us         2.80 us            9 items_per_second=2.86086M/s size=59.5391k
grow_node48_to_node256_randomly<unodb::mutex_db>/8_stddev               0.004 us        0.004 us            9 items_per_second=3.71477k/s size=0
grow_node48_to_node256_randomly<unodb::mutex_db>/64                      16.1 us         15.9 us        43935 items_per_second=4.01892M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64                      16.1 us         15.9 us        43935 items_per_second=4.01708M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64                      16.1 us         15.9 us        43935 items_per_second=4.01804M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64                      16.1 us         15.9 us        43935 items_per_second=4.0186M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64                      16.1 us         15.9 us        43935 items_per_second=4.01895M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64                      16.1 us         15.9 us        43935 items_per_second=4.01743M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64                      16.1 us         15.9 us        43935 items_per_second=4.01677M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64                      16.1 us         15.9 us        43935 items_per_second=4.02096M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64                      16.1 us         15.9 us        43935 items_per_second=4.01952M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64_mean                 16.1 us         15.9 us            9 items_per_second=4.01847M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64_median               16.1 us         15.9 us            9 items_per_second=4.0186M/s size=475.906k
grow_node48_to_node256_randomly<unodb::mutex_db>/64_stddev              0.005 us        0.005 us            9 items_per_second=1.31429k/s size=0
grow_node48_to_node256_randomly<unodb::mutex_db>/512                      126 us          126 us         5577 items_per_second=4.07845M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512                      126 us          125 us         5577 items_per_second=4.08713M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512                      126 us          126 us         5577 items_per_second=4.07579M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512                      126 us          125 us         5577 items_per_second=4.09044M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512                      126 us          125 us         5577 items_per_second=4.08208M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512                      126 us          125 us         5577 items_per_second=4.08474M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512                      126 us          126 us         5577 items_per_second=4.06419M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512                      126 us          125 us         5577 items_per_second=4.08512M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512                      126 us          125 us         5577 items_per_second=4.08429M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512_mean                 126 us          125 us            9 items_per_second=4.08136M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512_median               126 us          125 us            9 items_per_second=4.08429M/s size=3.71846M
grow_node48_to_node256_randomly<unodb::mutex_db>/512_stddev             0.238 us        0.240 us            9 items_per_second=7.7841k/s size=0
grow_node48_to_node256_randomly<unodb::mutex_db>/2048                     799 us          797 us          884 items_per_second=2.56963M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048                     790 us          788 us          884 items_per_second=2.59912M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048                     802 us          800 us          884 items_per_second=2.56152M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048                     793 us          790 us          884 items_per_second=2.59077M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048                     782 us          780 us          884 items_per_second=2.62586M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048                     790 us          787 us          884 items_per_second=2.60129M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048                     784 us          782 us          884 items_per_second=2.61902M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048                     778 us          776 us          884 items_per_second=2.64085M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048                     779 us          777 us          884 items_per_second=2.63732M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048_mean                789 us          786 us            9 items_per_second=2.60504M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048_median              790 us          787 us            9 items_per_second=2.60129M/s size=14.8732M
grow_node48_to_node256_randomly<unodb::mutex_db>/2048_stddev             8.50 us         8.53 us            9 items_per_second=28.1818k/s size=0
node256_sequential_add<unodb::mutex_db>/1                                15.3 us         15.3 us        45630 items_per_second=13.5029M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1                                15.4 us         15.4 us        45630 items_per_second=13.4772M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1                                15.4 us         15.4 us        45630 items_per_second=13.4513M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1                                15.3 us         15.3 us        45630 items_per_second=13.4964M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1                                15.4 us         15.4 us        45630 items_per_second=13.4737M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1                                15.3 us         15.3 us        45630 items_per_second=13.5213M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1                                15.3 us         15.3 us        45630 items_per_second=13.5187M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1                                15.3 us         15.3 us        45630 items_per_second=13.507M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1                                15.3 us         15.3 us        45630 items_per_second=13.5243M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1_mean                           15.3 us         15.3 us            9 items_per_second=13.497M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1_median                         15.3 us         15.3 us            9 items_per_second=13.5029M/s size=30.4229k
node256_sequential_add<unodb::mutex_db>/1_stddev                        0.030 us        0.028 us            9 items_per_second=24.9028k/s size=0
node256_sequential_add<unodb::mutex_db>/8                                 114 us          114 us         6117 items_per_second=14.4739M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8                                 114 us          114 us         6117 items_per_second=14.4722M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8                                 114 us          114 us         6117 items_per_second=14.4707M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8                                 115 us          115 us         6117 items_per_second=14.4603M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8                                 115 us          115 us         6117 items_per_second=14.4581M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8                                 115 us          115 us         6117 items_per_second=14.4585M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8                                 114 us          114 us         6117 items_per_second=14.471M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8                                 115 us          115 us         6117 items_per_second=14.4543M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8                                 115 us          115 us         6117 items_per_second=14.4593M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8_mean                            115 us          114 us            9 items_per_second=14.4643M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8_median                          115 us          115 us            9 items_per_second=14.4603M/s size=243.32k
node256_sequential_add<unodb::mutex_db>/8_stddev                        0.062 us        0.060 us            9 items_per_second=7.53177k/s size=0
node256_sequential_add<unodb::mutex_db>/64                               1016 us         1016 us          691 items_per_second=13.246M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64                               1013 us         1013 us          691 items_per_second=13.2792M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64                               1013 us         1013 us          691 items_per_second=13.2816M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64                               1013 us         1013 us          691 items_per_second=13.2855M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64                               1015 us         1015 us          691 items_per_second=13.2615M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64                               1013 us         1013 us          691 items_per_second=13.281M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64                               1013 us         1013 us          691 items_per_second=13.2849M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64                               1013 us         1013 us          691 items_per_second=13.284M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64                               1014 us         1014 us          691 items_per_second=13.2663M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64_mean                          1014 us         1014 us            9 items_per_second=13.2744M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64_median                        1013 us         1013 us            9 items_per_second=13.281M/s size=1.92557M
node256_sequential_add<unodb::mutex_db>/64_stddev                        1.04 us         1.04 us            9 items_per_second=13.6064k/s size=0
node256_sequential_add<unodb::mutex_db>/512                              9914 us         9913 us           70 items_per_second=10.9M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512                              9912 us         9911 us           70 items_per_second=10.9027M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512                              9911 us         9910 us           70 items_per_second=10.9038M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512                              9915 us         9914 us           70 items_per_second=10.8991M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512                              9931 us         9930 us           70 items_per_second=10.8811M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512                              9915 us         9914 us           70 items_per_second=10.8987M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512                              9911 us         9911 us           70 items_per_second=10.9028M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512                              9914 us         9912 us           70 items_per_second=10.9011M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512                              9914 us         9913 us           70 items_per_second=10.9002M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512_mean                         9915 us         9914 us            9 items_per_second=10.8988M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512_median                       9914 us         9913 us            9 items_per_second=10.9002M/s size=15.4518M
node256_sequential_add<unodb::mutex_db>/512_stddev                       6.17 us         6.25 us            9 items_per_second=6.86445k/s size=0
node256_sequential_add<unodb::mutex_db>/1024                            23322 us        23320 us           30 items_per_second=9.26704M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024                            23326 us        23323 us           30 items_per_second=9.26592M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024                            23320 us        23318 us           30 items_per_second=9.26773M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024                            23333 us        23331 us           30 items_per_second=9.26288M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024                            23360 us        23358 us           30 items_per_second=9.25213M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024                            23345 us        23342 us           30 items_per_second=9.25826M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024                            23332 us        23328 us           30 items_per_second=9.26375M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024                            23333 us        23331 us           30 items_per_second=9.26261M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024                            23333 us        23331 us           30 items_per_second=9.26282M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024_mean                       23334 us        23331 us            9 items_per_second=9.26257M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024_median                     23333 us        23331 us            9 items_per_second=9.26288M/s size=30.9042M
node256_sequential_add<unodb::mutex_db>/1024_stddev                      12.2 us         12.2 us            9 items_per_second=4.83471k/s size=0
node256_random_add<unodb::mutex_db>/1                                    12.9 us         12.9 us        54329 items_per_second=16.0629M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1                                    12.9 us         12.9 us        54329 items_per_second=16.068M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1                                    12.9 us         12.9 us        54329 items_per_second=16.0192M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1                                    12.9 us         12.9 us        54329 items_per_second=16.0606M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1                                    12.9 us         12.9 us        54329 items_per_second=16.0654M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1                                    12.8 us         12.8 us        54329 items_per_second=16.1551M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1                                    12.8 us         12.8 us        54329 items_per_second=16.1836M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1                                    12.8 us         12.8 us        54329 items_per_second=16.1724M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1                                    12.8 us         12.8 us        54329 items_per_second=16.1492M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1_mean                               12.9 us         12.9 us            9 items_per_second=16.104M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1_median                             12.9 us         12.9 us            9 items_per_second=16.068M/s size=30.4229k
node256_random_add<unodb::mutex_db>/1_stddev                            0.048 us        0.048 us            9 items_per_second=60.439k/s size=0
node256_random_add<unodb::mutex_db>/8                                    95.3 us         95.3 us         7341 items_per_second=17.383M/s size=243.32k
node256_random_add<unodb::mutex_db>/8                                    95.2 us         95.2 us         7341 items_per_second=17.3905M/s size=243.32k
node256_random_add<unodb::mutex_db>/8                                    95.3 us         95.3 us         7341 items_per_second=17.3803M/s size=243.32k
node256_random_add<unodb::mutex_db>/8                                    95.4 us         95.4 us         7341 items_per_second=17.3644M/s size=243.32k
node256_random_add<unodb::mutex_db>/8                                    95.3 us         95.3 us         7341 items_per_second=17.381M/s size=243.32k
node256_random_add<unodb::mutex_db>/8                                    95.3 us         95.3 us         7341 items_per_second=17.3797M/s size=243.32k
node256_random_add<unodb::mutex_db>/8                                    95.3 us         95.3 us         7341 items_per_second=17.3816M/s size=243.32k
node256_random_add<unodb::mutex_db>/8                                    95.4 us         95.3 us         7341 items_per_second=17.368M/s size=243.32k
node256_random_add<unodb::mutex_db>/8                                    95.4 us         95.4 us         7341 items_per_second=17.3635M/s size=243.32k
node256_random_add<unodb::mutex_db>/8_mean                               95.3 us         95.3 us            9 items_per_second=17.3769M/s size=243.32k
node256_random_add<unodb::mutex_db>/8_median                             95.3 us         95.3 us            9 items_per_second=17.3803M/s size=243.32k
node256_random_add<unodb::mutex_db>/8_stddev                            0.052 us        0.051 us            9 items_per_second=9.32872k/s size=0
node256_random_add<unodb::mutex_db>/64                                    871 us          871 us          803 items_per_second=15.4501M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64                                    872 us          871 us          803 items_per_second=15.4413M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64                                    872 us          872 us          803 items_per_second=15.4242M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64                                    871 us          871 us          803 items_per_second=15.4566M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64                                    871 us          871 us          803 items_per_second=15.4538M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64                                    871 us          871 us          803 items_per_second=15.4498M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64                                    871 us          871 us          803 items_per_second=15.4553M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64                                    871 us          871 us          803 items_per_second=15.4544M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64                                    871 us          871 us          803 items_per_second=15.4459M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64_mean                               871 us          871 us            9 items_per_second=15.4479M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64_median                             871 us          871 us            9 items_per_second=15.4501M/s size=1.92557M
node256_random_add<unodb::mutex_db>/64_stddev                           0.582 us        0.573 us            9 items_per_second=10.148k/s size=0
node256_random_add<unodb::mutex_db>/512                                 10750 us        10750 us           65 items_per_second=10.0519M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512                                 10750 us        10749 us           65 items_per_second=10.0522M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512                                 10772 us        10770 us           65 items_per_second=10.0325M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512                                 10753 us        10752 us           65 items_per_second=10.0494M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512                                 10762 us        10762 us           65 items_per_second=10.0408M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512                                 10758 us        10757 us           65 items_per_second=10.0454M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512                                 10756 us        10755 us           65 items_per_second=10.0468M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512                                 10765 us        10765 us           65 items_per_second=10.0379M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512                                 10769 us        10768 us           65 items_per_second=10.0349M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512_mean                            10759 us        10759 us            9 items_per_second=10.0435M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512_median                          10758 us        10757 us            9 items_per_second=10.0454M/s size=15.4518M
node256_random_add<unodb::mutex_db>/512_stddev                           7.99 us         7.85 us            9 items_per_second=7.32739k/s size=0
node256_random_add<unodb::mutex_db>/1024                                27679 us        27677 us           25 items_per_second=7.80826M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024                                27707 us        27706 us           25 items_per_second=7.80013M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024                                27719 us        27717 us           25 items_per_second=7.79691M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024                                27687 us        27685 us           25 items_per_second=7.80593M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024                                27673 us        27672 us           25 items_per_second=7.80967M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024                                27728 us        27727 us           25 items_per_second=7.7942M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024                                27700 us        27698 us           25 items_per_second=7.80227M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024                                27666 us        27664 us           25 items_per_second=7.81196M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024                                27675 us        27673 us           25 items_per_second=7.80938M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024_mean                           27692 us        27691 us            9 items_per_second=7.8043M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024_median                         27687 us        27685 us            9 items_per_second=7.80593M/s size=30.9042M
node256_random_add<unodb::mutex_db>/1024_stddev                          21.9 us         22.1 us            9 items_per_second=6.224k/s size=0
minimal_node256_tree_full_scan<unodb::mutex_db>/4                        6.61 us         6.61 us       106143 items_per_second=29.6378M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4                        6.60 us         6.60 us       106143 items_per_second=29.6958M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4                        6.60 us         6.60 us       106143 items_per_second=29.6771M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4                        6.60 us         6.60 us       106143 items_per_second=29.7002M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4                        6.60 us         6.60 us       106143 items_per_second=29.7044M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4                        6.59 us         6.59 us       106143 items_per_second=29.7544M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4                        6.59 us         6.59 us       106143 items_per_second=29.7237M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4                        6.63 us         6.63 us       106143 items_per_second=29.5768M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4                        6.60 us         6.60 us       106143 items_per_second=29.6758M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4_mean                   6.60 us         6.60 us            9 items_per_second=29.6829M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4_median                 6.60 us         6.60 us            9 items_per_second=29.6958M/s size=29.7383k
minimal_node256_tree_full_scan<unodb::mutex_db>/4_stddev                0.011 us        0.011 us            9 items_per_second=51.3364k/s size=0
minimal_node256_tree_full_scan<unodb::mutex_db>/8                        13.5 us         13.5 us        51915 items_per_second=29.0837M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8                        13.5 us         13.5 us        51915 items_per_second=29.1005M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8                        13.5 us         13.5 us        51915 items_per_second=29.0324M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8                        13.5 us         13.5 us        51915 items_per_second=29.0787M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8                        13.5 us         13.5 us        51915 items_per_second=29.0196M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8                        13.5 us         13.5 us        51915 items_per_second=29.0067M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8                        13.5 us         13.5 us        51915 items_per_second=29.0495M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8                        13.5 us         13.5 us        51915 items_per_second=29.0533M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8                        13.5 us         13.5 us        51915 items_per_second=29.0585M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8_mean                   13.5 us         13.5 us            9 items_per_second=29.0536M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8_median                 13.5 us         13.5 us            9 items_per_second=29.0533M/s size=59.5391k
minimal_node256_tree_full_scan<unodb::mutex_db>/8_stddev                0.014 us        0.014 us            9 items_per_second=30.7959k/s size=0
minimal_node256_tree_full_scan<unodb::mutex_db>/64                        125 us          125 us         5582 items_per_second=25.0225M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64                        125 us          125 us         5582 items_per_second=25.0202M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64                        125 us          125 us         5582 items_per_second=25.0182M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64                        125 us          125 us         5582 items_per_second=25.0207M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64                        125 us          125 us         5582 items_per_second=25.0083M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64                        125 us          125 us         5582 items_per_second=25.0151M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64                        125 us          125 us         5582 items_per_second=25.0165M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64                        125 us          125 us         5582 items_per_second=25.029M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64                        126 us          126 us         5582 items_per_second=24.9784M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64_mean                   125 us          125 us            9 items_per_second=25.0143M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64_median                 125 us          125 us            9 items_per_second=25.0182M/s size=477.281k
minimal_node256_tree_full_scan<unodb::mutex_db>/64_stddev               0.073 us        0.073 us            9 items_per_second=14.5958k/s size=0
minimal_node256_tree_full_scan<unodb::mutex_db>/512                      1000 us         1000 us          699 items_per_second=25.0814M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512                      1000 us         1000 us          699 items_per_second=25.0821M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512                      1003 us         1003 us          699 items_per_second=25.0142M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512                      1000 us         1000 us          699 items_per_second=25.0946M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512                      1000 us         1000 us          699 items_per_second=25.0776M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512                      1000 us         1000 us          699 items_per_second=25.0877M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512                      1000 us         1000 us          699 items_per_second=25.095M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512                      1003 us         1003 us          699 items_per_second=25.0147M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512                      1000 us         1000 us          699 items_per_second=25.0826M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512_mean                 1001 us         1001 us            9 items_per_second=25.07M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512_median               1000 us         1000 us            9 items_per_second=25.0821M/s size=3.73189M
minimal_node256_tree_full_scan<unodb::mutex_db>/512_stddev               1.28 us         1.28 us            9 items_per_second=32.0328k/s size=0
minimal_node256_tree_full_scan<unodb::mutex_db>/4096                    10282 us        10282 us           68 items_per_second=19.5198M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096                    10293 us        10293 us           68 items_per_second=19.4988M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096                    10292 us        10292 us           68 items_per_second=19.5008M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096                    10285 us        10285 us           68 items_per_second=19.5151M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096                    10282 us        10282 us           68 items_per_second=19.5198M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096                    10289 us        10289 us           68 items_per_second=19.5065M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096                    10291 us        10291 us           68 items_per_second=19.5025M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096                    10309 us        10309 us           68 items_per_second=19.469M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096                    10285 us        10285 us           68 items_per_second=19.5141M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096_mean               10290 us        10290 us            9 items_per_second=19.5052M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096_median             10289 us        10289 us            9 items_per_second=19.5065M/s size=29.858M
minimal_node256_tree_full_scan<unodb::mutex_db>/4096_stddev              8.26 us         8.31 us            9 items_per_second=15.7342k/s size=0
minimal_node256_tree_random_gets<unodb::mutex_db>/4                     0.529 us        0.531 us      1314817 items_per_second=1.88499M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4                     0.528 us        0.530 us      1314817 items_per_second=1.88678M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4                     0.529 us        0.530 us      1314817 items_per_second=1.88562M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4                     0.529 us        0.531 us      1314817 items_per_second=1.88482M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4                     0.529 us        0.530 us      1314817 items_per_second=1.88503M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4                     0.528 us        0.530 us      1314817 items_per_second=1.88617M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4                     0.528 us        0.530 us      1314817 items_per_second=1.8859M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4                     0.529 us        0.530 us      1314817 items_per_second=1.88559M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4                     0.528 us        0.530 us      1314817 items_per_second=1.88652M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4_mean                0.529 us        0.530 us            9 items_per_second=1.88571M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4_median              0.529 us        0.530 us            9 items_per_second=1.88562M/s size=29.7383k
minimal_node256_tree_random_gets<unodb::mutex_db>/4_stddev              0.000 us        0.000 us            9 items_per_second=693.431/s size=0
minimal_node256_tree_random_gets<unodb::mutex_db>/8                     0.529 us        0.531 us      1317697 items_per_second=1.88385M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8                     0.528 us        0.530 us      1317697 items_per_second=1.88524M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8                     0.528 us        0.530 us      1317697 items_per_second=1.88515M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8                     0.528 us        0.530 us      1317697 items_per_second=1.88564M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8                     0.529 us        0.531 us      1317697 items_per_second=1.88417M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8                     0.529 us        0.531 us      1317697 items_per_second=1.88329M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8                     0.529 us        0.531 us      1317697 items_per_second=1.88335M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8                     0.529 us        0.531 us      1317697 items_per_second=1.88398M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8                     0.529 us        0.531 us      1317697 items_per_second=1.88244M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8_mean                0.529 us        0.531 us            9 items_per_second=1.88412M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8_median              0.529 us        0.531 us            9 items_per_second=1.88398M/s size=59.5391k
minimal_node256_tree_random_gets<unodb::mutex_db>/8_stddev              0.000 us        0.000 us            9 items_per_second=1050.49/s size=0
minimal_node256_tree_random_gets<unodb::mutex_db>/64                    0.539 us        0.540 us      1295778 items_per_second=1.85142M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64                    0.539 us        0.540 us      1295778 items_per_second=1.85181M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64                    0.539 us        0.540 us      1295778 items_per_second=1.8506M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64                    0.539 us        0.541 us      1295778 items_per_second=1.84758M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64                    0.539 us        0.541 us      1295778 items_per_second=1.84869M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64                    0.538 us        0.540 us      1295778 items_per_second=1.85199M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64                    0.539 us        0.540 us      1295778 items_per_second=1.85176M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64                    0.539 us        0.540 us      1295778 items_per_second=1.85031M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64                    0.539 us        0.541 us      1295778 items_per_second=1.84996M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64_mean               0.539 us        0.540 us            9 items_per_second=1.85046M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64_median             0.539 us        0.540 us            9 items_per_second=1.8506M/s size=477.281k
minimal_node256_tree_random_gets<unodb::mutex_db>/64_stddev             0.000 us        0.000 us            9 items_per_second=1.52147k/s size=0
minimal_node256_tree_random_gets<unodb::mutex_db>/512                   0.543 us        0.544 us      1286167 items_per_second=1.83842M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512                   0.542 us        0.544 us      1286167 items_per_second=1.83855M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512                   0.543 us        0.544 us      1286167 items_per_second=1.83852M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512                   0.544 us        0.545 us      1286167 items_per_second=1.83361M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512                   0.542 us        0.544 us      1286167 items_per_second=1.83881M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512                   0.542 us        0.544 us      1286167 items_per_second=1.83869M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512                   0.542 us        0.544 us      1286167 items_per_second=1.83877M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512                   0.542 us        0.544 us      1286167 items_per_second=1.83837M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512                   0.543 us        0.544 us      1286167 items_per_second=1.8381M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512_mean              0.543 us        0.544 us            9 items_per_second=1.83798M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512_median            0.542 us        0.544 us            9 items_per_second=1.83852M/s size=3.73189M
minimal_node256_tree_random_gets<unodb::mutex_db>/512_stddev            0.000 us        0.000 us            9 items_per_second=1.6555k/s size=0
minimal_node256_tree_random_gets<unodb::mutex_db>/4096                  0.566 us        0.569 us      1202817 items_per_second=1.75846M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096                  0.571 us        0.574 us      1202817 items_per_second=1.74263M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096                  0.571 us        0.574 us      1202817 items_per_second=1.74254M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096                  0.571 us        0.574 us      1202817 items_per_second=1.74248M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096                  0.572 us        0.575 us      1202817 items_per_second=1.7399M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096                  0.572 us        0.574 us      1202817 items_per_second=1.74198M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096                  0.572 us        0.574 us      1202817 items_per_second=1.74123M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096                  0.572 us        0.575 us      1202817 items_per_second=1.74063M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096                  0.574 us        0.577 us      1202817 items_per_second=1.73426M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096_mean             0.571 us        0.574 us            9 items_per_second=1.74268M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096_median           0.572 us        0.574 us            9 items_per_second=1.74198M/s size=29.858M
minimal_node256_tree_random_gets<unodb::mutex_db>/4096_stddev           0.002 us        0.002 us            9 items_per_second=6.46623k/s size=0
full_node256_tree_full_scan<unodb::mutex_db>/128                         2.73 us         2.73 us       256784 items_per_second=46.9536M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128                         2.72 us         2.72 us       256784 items_per_second=47.0065M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128                         2.72 us         2.72 us       256784 items_per_second=47.0008M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128                         2.73 us         2.73 us       256784 items_per_second=46.9661M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128                         2.73 us         2.73 us       256784 items_per_second=46.8768M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128                         2.73 us         2.73 us       256784 items_per_second=46.9069M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128                         2.73 us         2.73 us       256784 items_per_second=46.904M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128                         2.73 us         2.73 us       256784 items_per_second=46.9293M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128                         2.72 us         2.72 us       256784 items_per_second=47.0161M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128_mean                    2.73 us         2.73 us            9 items_per_second=46.9511M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128_median                  2.73 us         2.73 us            9 items_per_second=46.9536M/s size=16.251k
full_node256_tree_full_scan<unodb::mutex_db>/128_stddev                 0.003 us        0.003 us            9 items_per_second=50.215k/s size=0
full_node256_tree_full_scan<unodb::mutex_db>/512                         12.1 us         12.1 us        57601 items_per_second=42.2527M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512                         12.1 us         12.1 us        57601 items_per_second=42.1936M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512                         12.1 us         12.1 us        57601 items_per_second=42.2134M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512                         12.1 us         12.1 us        57601 items_per_second=42.1407M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512                         12.1 us         12.1 us        57601 items_per_second=42.2457M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512                         12.1 us         12.1 us        57601 items_per_second=42.2487M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512                         12.1 us         12.1 us        57601 items_per_second=42.2391M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512                         12.1 us         12.1 us        57601 items_per_second=42.1508M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512                         12.1 us         12.1 us        57601 items_per_second=42.2561M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512_mean                    12.1 us         12.1 us            9 items_per_second=42.2156M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512_median                  12.1 us         12.1 us            9 items_per_second=42.2391M/s size=60.6885k
full_node256_tree_full_scan<unodb::mutex_db>/512_stddev                 0.013 us        0.013 us            9 items_per_second=44.5402k/s size=0
full_node256_tree_full_scan<unodb::mutex_db>/4096                        93.9 us         93.9 us         7455 items_per_second=43.6278M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096                        93.9 us         93.9 us         7455 items_per_second=43.6296M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096                        93.9 us         93.9 us         7455 items_per_second=43.6214M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096                        93.9 us         93.9 us         7455 items_per_second=43.6258M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096                        93.9 us         93.9 us         7455 items_per_second=43.6338M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096                        93.9 us         93.9 us         7455 items_per_second=43.6129M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096                        93.9 us         93.9 us         7455 items_per_second=43.6222M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096                        94.0 us         94.0 us         7455 items_per_second=43.5687M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096                        94.0 us         94.0 us         7455 items_per_second=43.5845M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096_mean                   93.9 us         93.9 us            9 items_per_second=43.6141M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096_median                 93.9 us         93.9 us            9 items_per_second=43.6222M/s size=485.001k
full_node256_tree_full_scan<unodb::mutex_db>/4096_stddev                0.048 us        0.048 us            9 items_per_second=22.3897k/s size=0
full_node256_tree_full_scan<unodb::mutex_db>/32768                        759 us          759 us          922 items_per_second=43.1694M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768                        759 us          759 us          922 items_per_second=43.1951M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768                        759 us          759 us          922 items_per_second=43.1997M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768                        759 us          759 us          922 items_per_second=43.1801M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768                        759 us          759 us          922 items_per_second=43.1885M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768                        759 us          759 us          922 items_per_second=43.1718M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768                        759 us          759 us          922 items_per_second=43.1535M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768                        759 us          759 us          922 items_per_second=43.1736M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768                        760 us          760 us          922 items_per_second=43.1152M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768_mean                   759 us          759 us            9 items_per_second=43.1719M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768_median                 759 us          759 us            9 items_per_second=43.1736M/s size=3.78528M
full_node256_tree_full_scan<unodb::mutex_db>/32768_stddev               0.449 us        0.449 us            9 items_per_second=25.5369k/s size=0
full_node256_tree_full_scan<unodb::mutex_db>/131064                      4174 us         4174 us          167 items_per_second=31.3997M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064                      4175 us         4175 us          167 items_per_second=31.3922M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064                      4176 us         4176 us          167 items_per_second=31.3875M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064                      4173 us         4173 us          167 items_per_second=31.4069M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064                      4169 us         4169 us          167 items_per_second=31.4379M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064                      4173 us         4173 us          167 items_per_second=31.4065M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064                      4170 us         4171 us          167 items_per_second=31.426M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064                      4178 us         4178 us          167 items_per_second=31.3736M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064                      4176 us         4176 us          167 items_per_second=31.383M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064_mean                 4174 us         4174 us            9 items_per_second=31.4015M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064_median               4174 us         4174 us            9 items_per_second=31.3997M/s size=15.136M
full_node256_tree_full_scan<unodb::mutex_db>/131064_stddev               2.78 us         2.73 us            9 items_per_second=20.5638k/s size=0
full_node256_tree_random_gets<unodb::mutex_db>/128                       65.1 us         65.2 us        10735 items_per_second=1.96287M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128                       65.2 us         65.3 us        10735 items_per_second=1.96001M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128                       65.1 us         65.2 us        10735 items_per_second=1.96365M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128                       65.1 us         65.2 us        10735 items_per_second=1.96279M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128                       65.2 us         65.3 us        10735 items_per_second=1.95872M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128                       65.1 us         65.2 us        10735 items_per_second=1.96211M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128                       65.1 us         65.2 us        10735 items_per_second=1.96305M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128                       65.1 us         65.2 us        10735 items_per_second=1.9632M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128                       65.2 us         65.3 us        10735 items_per_second=1.96045M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128_mean                  65.1 us         65.2 us            9 items_per_second=1.96187M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128_median                65.1 us         65.2 us            9 items_per_second=1.96279M/s size=16.251k
full_node256_tree_random_gets<unodb::mutex_db>/128_stddev               0.059 us        0.057 us            9 items_per_second=1.71918k/s size=0
full_node256_tree_random_gets<unodb::mutex_db>/512                        266 us          267 us         2626 items_per_second=1.92002M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512                        266 us          267 us         2626 items_per_second=1.92041M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512                        266 us          267 us         2626 items_per_second=1.92016M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512                        267 us          267 us         2626 items_per_second=1.91822M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512                        267 us          267 us         2626 items_per_second=1.91749M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512                        267 us          267 us         2626 items_per_second=1.91731M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512                        266 us          267 us         2626 items_per_second=1.91923M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512                        266 us          267 us         2626 items_per_second=1.92065M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512                        267 us          267 us         2626 items_per_second=1.91835M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512_mean                   266 us          267 us            9 items_per_second=1.91909M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512_median                 266 us          267 us            9 items_per_second=1.91923M/s size=60.6885k
full_node256_tree_random_gets<unodb::mutex_db>/512_stddev               0.155 us        0.179 us            9 items_per_second=1.28509k/s size=0
full_node256_tree_random_gets<unodb::mutex_db>/4096                      2120 us         2127 us          329 items_per_second=1.9261M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096                      2118 us         2125 us          329 items_per_second=1.92777M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096                      2117 us         2125 us          329 items_per_second=1.92792M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096                      2118 us         2124 us          329 items_per_second=1.92803M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096                      2118 us         2124 us          329 items_per_second=1.92819M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096                      2118 us         2125 us          329 items_per_second=1.92788M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096                      2118 us         2125 us          329 items_per_second=1.92792M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096                      2118 us         2125 us          329 items_per_second=1.92774M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096                      2118 us         2125 us          329 items_per_second=1.92764M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096_mean                 2118 us         2125 us            9 items_per_second=1.92769M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096_median               2118 us         2125 us            9 items_per_second=1.92788M/s size=485.001k
full_node256_tree_random_gets<unodb::mutex_db>/4096_stddev              0.648 us        0.680 us            9 items_per_second=616.657/s size=0
full_node256_tree_random_gets<unodb::mutex_db>/32768                    17306 us        17369 us           40 items_per_second=1.88659M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768                    17304 us        17365 us           40 items_per_second=1.88704M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768                    17332 us        17394 us           40 items_per_second=1.88384M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768                    17326 us        17389 us           40 items_per_second=1.88445M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768                    17319 us        17375 us           40 items_per_second=1.88591M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768                    17308 us        17368 us           40 items_per_second=1.88669M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768                    17330 us        17389 us           40 items_per_second=1.88439M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768                    17306 us        17367 us           40 items_per_second=1.88684M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768                    17309 us        17367 us           40 items_per_second=1.88675M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768_mean               17316 us        17376 us            9 items_per_second=1.88583M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768_median             17309 us        17369 us            9 items_per_second=1.88659M/s size=3.78528M
full_node256_tree_random_gets<unodb::mutex_db>/32768_stddev              11.5 us         11.6 us            9 items_per_second=1.25559k/s size=0
full_node256_tree_random_gets<unodb::mutex_db>/131064                   76787 us        77574 us            9 items_per_second=1.68952M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064                   77076 us        77846 us            9 items_per_second=1.68364M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064                   76809 us        77583 us            9 items_per_second=1.68933M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064                   76785 us        77557 us            9 items_per_second=1.6899M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064                   76768 us        77531 us            9 items_per_second=1.69046M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064                   76953 us        77723 us            9 items_per_second=1.6863M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064                   76777 us        77532 us            9 items_per_second=1.69046M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064                   76779 us        77518 us            9 items_per_second=1.69076M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064                   76790 us        77553 us            9 items_per_second=1.68999M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064_mean              76836 us        77602 us            9 items_per_second=1.68893M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064_median            76787 us        77557 us            9 items_per_second=1.6899M/s size=15.136M
full_node256_tree_random_gets<unodb::mutex_db>/131064_stddev              106 us          110 us            9 items_per_second=2.3858k/s size=0
full_node256_tree_sequential_delete<unodb::mutex_db>/192                 8.12 us         8.10 us        86417 items_per_second=17.783M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192                 8.12 us         8.10 us        86417 items_per_second=17.786M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192                 8.12 us         8.10 us        86417 items_per_second=17.7754M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192                 8.12 us         8.09 us        86417 items_per_second=17.7903M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192                 8.12 us         8.09 us        86417 items_per_second=17.7912M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192                 8.10 us         8.08 us        86417 items_per_second=17.8139M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192                 8.10 us         8.08 us        86417 items_per_second=17.8167M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192                 8.10 us         8.08 us        86417 items_per_second=17.8183M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192                 8.13 us         8.10 us        86417 items_per_second=17.775M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192_mean            8.11 us         8.09 us            9 items_per_second=17.7944M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192_median          8.12 us         8.09 us            9 items_per_second=17.7903M/s size=23.3135k
full_node256_tree_sequential_delete<unodb::mutex_db>/192_stddev         0.009 us        0.008 us            9 items_per_second=17.3949k/s size=0
full_node256_tree_sequential_delete<unodb::mutex_db>/512                 23.9 us         23.8 us        29345 items_per_second=17.3615M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512                 23.9 us         23.9 us        29345 items_per_second=17.3432M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512                 23.9 us         23.9 us        29345 items_per_second=17.3487M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512                 23.9 us         23.9 us        29345 items_per_second=17.337M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512                 23.8 us         23.8 us        29345 items_per_second=17.3667M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512                 23.9 us         23.8 us        29345 items_per_second=17.3596M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512                 23.9 us         23.8 us        29345 items_per_second=17.3621M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512                 23.8 us         23.8 us        29345 items_per_second=17.3801M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512                 23.8 us         23.8 us        29345 items_per_second=17.4028M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512_mean            23.9 us         23.8 us            9 items_per_second=17.3624M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512_median          23.9 us         23.8 us            9 items_per_second=17.3615M/s size=60.6885k
full_node256_tree_sequential_delete<unodb::mutex_db>/512_stddev         0.028 us        0.027 us            9 items_per_second=19.9119k/s size=0
full_node256_tree_sequential_delete<unodb::mutex_db>/4096                 179 us          179 us         3912 items_per_second=18.545M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096                 179 us          179 us         3912 items_per_second=18.5475M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096                 179 us          179 us         3912 items_per_second=18.5374M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096                 179 us          179 us         3912 items_per_second=18.5526M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096                 179 us          178 us         3912 items_per_second=18.5559M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096                 179 us          179 us         3912 items_per_second=18.5349M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096                 179 us          179 us         3912 items_per_second=18.5318M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096                 179 us          179 us         3912 items_per_second=18.5404M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096                 179 us          179 us         3912 items_per_second=18.5402M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096_mean            179 us          179 us            9 items_per_second=18.5429M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096_median          179 us          179 us            9 items_per_second=18.5404M/s size=485.001k
full_node256_tree_sequential_delete<unodb::mutex_db>/4096_stddev        0.074 us        0.078 us            9 items_per_second=8.05658k/s size=0
full_node256_tree_sequential_delete<unodb::mutex_db>/32768                543 us          543 us         1292 items_per_second=18.6883M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768                543 us          543 us         1292 items_per_second=18.6934M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768                543 us          543 us         1292 items_per_second=18.6928M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768                542 us          542 us         1292 items_per_second=18.7228M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768                542 us          542 us         1292 items_per_second=18.7245M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768                542 us          542 us         1292 items_per_second=18.714M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768                543 us          542 us         1292 items_per_second=18.7094M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768                543 us          543 us         1292 items_per_second=18.6953M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768                543 us          543 us         1292 items_per_second=18.696M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768_mean           543 us          542 us            9 items_per_second=18.7041M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768_median         543 us          543 us            9 items_per_second=18.696M/s size=3.78528M
full_node256_tree_sequential_delete<unodb::mutex_db>/32768_stddev       0.417 us        0.401 us            9 items_per_second=13.8229k/s size=0
full_node256_tree_sequential_delete<unodb::mutex_db>/196608              2000 us         1999 us          350 items_per_second=15.2256M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608              2000 us         1999 us          350 items_per_second=15.2255M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608              1995 us         1994 us          350 items_per_second=15.2598M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608              1994 us         1992 us          350 items_per_second=15.2723M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608              1994 us         1993 us          350 items_per_second=15.2697M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608              1995 us         1994 us          350 items_per_second=15.2619M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608              1995 us         1993 us          350 items_per_second=15.2654M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608              2000 us         1999 us          350 items_per_second=15.2213M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608              1999 us         1998 us          350 items_per_second=15.2283M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608_mean         1997 us         1996 us            9 items_per_second=15.2478M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608_median       1995 us         1994 us            9 items_per_second=15.2598M/s size=22.7053M
full_node256_tree_sequential_delete<unodb::mutex_db>/196608_stddev       2.86 us         2.85 us            9 items_per_second=21.8042k/s size=0
full_node256_tree_random_delete<unodb::mutex_db>/192                     7.96 us         7.94 us        87963 items_per_second=18.1352M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192                     7.96 us         7.94 us        87963 items_per_second=18.1382M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192                     7.96 us         7.94 us        87963 items_per_second=18.1423M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192                     7.95 us         7.93 us        87963 items_per_second=18.1529M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192                     7.96 us         7.93 us        87963 items_per_second=18.1495M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192                     7.97 us         7.95 us        87963 items_per_second=18.1052M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192                     7.97 us         7.95 us        87963 items_per_second=18.1059M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192                     7.98 us         7.96 us        87963 items_per_second=18.0842M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192                     7.96 us         7.94 us        87963 items_per_second=18.1319M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192_mean                7.96 us         7.94 us            9 items_per_second=18.1273M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192_median              7.96 us         7.94 us            9 items_per_second=18.1352M/s size=23.3135k
full_node256_tree_random_delete<unodb::mutex_db>/192_stddev             0.010 us        0.010 us            9 items_per_second=23.3787k/s size=0
full_node256_tree_random_delete<unodb::mutex_db>/512                     24.0 us         24.0 us        29172 items_per_second=17.2601M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512                     24.0 us         24.0 us        29172 items_per_second=17.2436M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512                     24.1 us         24.1 us        29172 items_per_second=17.2106M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512                     24.1 us         24.1 us        29172 items_per_second=17.2095M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512                     24.1 us         24.0 us        29172 items_per_second=17.2211M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512                     24.0 us         24.0 us        29172 items_per_second=17.2488M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512                     24.0 us         24.0 us        29172 items_per_second=17.2552M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512                     24.0 us         24.0 us        29172 items_per_second=17.2644M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512                     24.0 us         24.0 us        29172 items_per_second=17.272M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512_mean                24.0 us         24.0 us            9 items_per_second=17.2428M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512_median              24.0 us         24.0 us            9 items_per_second=17.2488M/s size=60.6885k
full_node256_tree_random_delete<unodb::mutex_db>/512_stddev             0.033 us        0.033 us            9 items_per_second=23.5035k/s size=0
full_node256_tree_random_delete<unodb::mutex_db>/4096                     201 us          201 us         3487 items_per_second=16.5082M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096                     201 us          201 us         3487 items_per_second=16.5021M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096                     201 us          201 us         3487 items_per_second=16.4812M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096                     201 us          201 us         3487 items_per_second=16.5053M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096                     201 us          201 us         3487 items_per_second=16.5085M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096                     201 us          201 us         3487 items_per_second=16.4853M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096                     201 us          201 us         3487 items_per_second=16.504M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096                     201 us          201 us         3487 items_per_second=16.5058M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096                     201 us          201 us         3487 items_per_second=16.5063M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096_mean                201 us          201 us            9 items_per_second=16.5007M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096_median              201 us          201 us            9 items_per_second=16.5053M/s size=485.001k
full_node256_tree_random_delete<unodb::mutex_db>/4096_stddev            0.123 us        0.124 us            9 items_per_second=10.1715k/s size=0
full_node256_tree_random_delete<unodb::mutex_db>/32768                    696 us          696 us         1006 items_per_second=14.5695M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768                    696 us          696 us         1006 items_per_second=14.57M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768                    696 us          696 us         1006 items_per_second=14.5777M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768                    698 us          698 us         1006 items_per_second=14.5394M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768                    697 us          697 us         1006 items_per_second=14.5578M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768                    697 us          696 us         1006 items_per_second=14.5648M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768                    696 us          696 us         1006 items_per_second=14.5714M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768                    696 us          695 us         1006 items_per_second=14.5867M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768                    696 us          696 us         1006 items_per_second=14.5746M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768_mean               696 us          696 us            9 items_per_second=14.568M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768_median             696 us          696 us            9 items_per_second=14.57M/s size=3.78528M
full_node256_tree_random_delete<unodb::mutex_db>/32768_stddev           0.647 us        0.641 us            9 items_per_second=13.403k/s size=0
full_node256_tree_random_delete<unodb::mutex_db>/196608                  4585 us         4583 us          153 items_per_second=6.63975M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608                  4578 us         4575 us          153 items_per_second=6.65059M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608                  4587 us         4585 us          153 items_per_second=6.63698M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608                  4596 us         4594 us          153 items_per_second=6.62411M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608                  4597 us         4594 us          153 items_per_second=6.62334M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608                  4579 us         4577 us          153 items_per_second=6.64834M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608                  4590 us         4588 us          153 items_per_second=6.63276M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608                  4579 us         4577 us          153 items_per_second=6.64876M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608                  4543 us         4541 us          153 items_per_second=6.70155M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608_mean             4582 us         4579 us            9 items_per_second=6.64513M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608_median           4585 us         4583 us            9 items_per_second=6.63975M/s size=22.7053M
full_node256_tree_random_delete<unodb::mutex_db>/196608_stddev           16.0 us         16.1 us            9 items_per_second=23.457k/s size=0
Comparing unodb::db to unodb::mutex_db (from ./micro_benchmark_node256)
Benchmark                                                                                            Time             CPU      Time Old      Time New       CPU Old       CPU New
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2                            +0.0514         +0.0545             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2                            +0.0507         +0.0533             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2                            +0.0493         +0.0495             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2                            +0.0615         +0.0560             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2                            +0.0522         +0.0551             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2                            +0.0566         +0.0538             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2                            +0.0522         +0.0539             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2                            +0.0518         +0.0522             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2                            +0.0568         +0.0547             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2_mean                       +0.0536         +0.0537             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2_median                     +0.0528         +0.0533             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2_stddev                     -0.0673         -0.2852             0             0             0             0
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8                            +0.0654         +0.0709             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8                            +0.0673         +0.0729             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8                            +0.0647         +0.0702             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8                            +0.0683         +0.0744             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8                            +0.0667         +0.0714             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8                            +0.0639         +0.0696             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8                            +0.0645         +0.0678             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8                            +0.0650         +0.0672             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8                            +0.0636         +0.0671             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8_mean                       +0.0655         +0.0702             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8_median                     +0.0648         +0.0701             2             3             2             2
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/8_stddev                     +0.1855         +0.0469             0             0             0             0
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64                           +0.0564         +0.0565            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64                           +0.0565         +0.0566            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64                           +0.0563         +0.0564            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64                           +0.0599         +0.0598            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64                           +0.0601         +0.0599            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64                           +0.0652         +0.0636            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64                           +0.0662         +0.0662            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64                           +0.0621         +0.0622            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64                           +0.0620         +0.0611            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64_mean                      +0.0605         +0.0602            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64_median                    +0.0599         +0.0598            14            15            14            15
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/64_stddev                    -0.5586         -0.4968             0             0             0             0
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512                          +0.0399         +0.0397           131           136           131           136
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512                          +0.0404         +0.0401           130           136           130           135
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512                          +0.0423         +0.0420           130           136           130           136
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512                          +0.0499         +0.0497           131           137           130           137
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512                          +0.0569         +0.0568           131           138           131           138
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512                          +0.0419         +0.0417           133           138           132           138
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512                          +0.0465         +0.0464           132           139           132           138
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512                          +0.0452         +0.0451           132           138           132           138
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512                          +0.0499         +0.0493           132           139           132           138
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512_mean                     +0.0459         +0.0456           131           137           131           137
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512_median                   +0.0562         +0.0560           131           138           131           138
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/512_stddev                   +0.3010         +0.3010             1             1             1             1
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                         +0.0339         +0.0347           784           811           782           809
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                         +0.0342         +0.0350           784           811           782           810
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                         +0.0352         +0.0360           784           811           782           810
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                         +0.0340         +0.0347           784           810           782           809
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                         +0.0327         +0.0335           784           810           782           809
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                         +0.0336         +0.0345           784           811           782           809
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                         +0.0329         +0.0336           785           811           783           809
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                         +0.0385         +0.0392           781           811           779           810
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048                         +0.0372         +0.0380           782           811           780           810
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048_pvalue                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048_mean                    +0.0347         +0.0355           784           811           782           809
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048_median                  +0.0339         +0.0347           784           811           782           809
grow_node48_to_node256_sequentially<[unodb::db vs. unodb::mutex_db]>/2048_stddev                  -0.6626         -0.6447             1             0             1             0
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2                                +0.0381         +0.0368             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2                                +0.0383         +0.0373             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2                                +0.0388         +0.0390             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2                                +0.0392         +0.0371             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2                                +0.0402         +0.0380             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2                                +0.0486         +0.0486             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2                                +0.0466         +0.0474             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2                                +0.0468         +0.0469             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2                                +0.0453         +0.0449             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2_mean                           +0.0424         +0.0418             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2_median                         +0.0394         +0.0390             1             1             1             1
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2_stddev                         +0.8269         +1.2485             0             0             0             0
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8                                +0.0514         +0.0603             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8                                +0.0521         +0.0609             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8                                +0.0512         +0.0602             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8                                +0.0525         +0.0613             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8                                +0.0534         +0.0625             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8                                +0.0492         +0.0583             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8                                +0.0493         +0.0582             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8                                +0.0491         +0.0580             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8                                +0.0481         +0.0572             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8_mean                           +0.0507         +0.0596             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8_median                         +0.0508         +0.0597             3             3             3             3
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/8_stddev                         +1.5680         +1.4691             0             0             0             0
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64                               +0.0443         +0.0457            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64                               +0.0439         +0.0455            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64                               +0.0436         +0.0452            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64                               +0.0436         +0.0453            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64                               +0.0449         +0.0464            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64                               +0.0451         +0.0465            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64                               +0.0444         +0.0460            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64                               +0.0441         +0.0455            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64                               +0.0436         +0.0452            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64_mean                          +0.0442         +0.0457            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64_median                        +0.0440         +0.0456            15            16            15            16
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/64_stddev                        -0.3866         -0.3126             0             0             0             0
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512                              +0.0549         +0.0551           119           126           119           126
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512                              +0.0582         +0.0584           119           126           118           125
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512                              +0.0614         +0.0616           119           126           118           126
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512                              +0.0587         +0.0590           119           126           118           125
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512                              +0.0565         +0.0567           119           126           119           125
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512                              +0.0586         +0.0588           119           126           118           125
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512                              +0.0641         +0.0644           119           126           118           126
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512                              +0.0604         +0.0607           119           126           118           125
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512                              +0.0602         +0.0604           119           126           118           125
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512_mean                         +0.0592         +0.0594           119           126           118           125
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512_median                       +0.0589         +0.0592           119           126           118           125
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/512_stddev                       -0.0970         -0.1011             0             0             0             0
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048                             +0.0520         +0.0532           760           799           757           797
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048                             +0.0425         +0.0437           758           790           755           788
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048                             +0.0493         +0.0506           764           802           761           800
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048                             +0.0432         +0.0444           760           793           757           790
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048                             +0.0358         +0.0370           755           782           752           780
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048                             +0.0401         +0.0413           759           790           756           787
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048                             +0.0266         +0.0277           764           784           761           782
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048                             +0.0236         +0.0245           760           778           757           776
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048                             +0.0258         +0.0269           759           779           756           777
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048_mean                        +0.0377         +0.0388           760           789           757           786
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048_median                      +0.0390         +0.0403           760           790           757           787
grow_node48_to_node256_randomly<[unodb::db vs. unodb::mutex_db]>/2048_stddev                      +2.0982         +2.0897             3             8             3             9
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1                                         +0.2328         +0.2324            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1                                         +0.2360         +0.2359            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1                                         +0.2387         +0.2384            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1                                         +0.2393         +0.2392            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1                                         +0.2397         +0.2394            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1                                         +0.2309         +0.2320            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1                                         +0.2308         +0.2321            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1                                         +0.2331         +0.2339            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1                                         +0.2271         +0.2281            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1_pvalue                                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1_mean                                    +0.2343         +0.2346            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1_median                                  +0.2337         +0.2336            12            15            12            15
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1_stddev                                  +0.1155         +0.1477             0             0             0             0
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                         +0.2556         +0.2556            91           114            91           114
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                         +0.2534         +0.2535            91           114            91           114
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                         +0.2551         +0.2551            91           114            91           114
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                         +0.2580         +0.2579            91           115            91           115
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                         +0.2558         +0.2556            91           115            91           115
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                         +0.2575         +0.2577            91           115            91           115
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                         +0.2574         +0.2575            91           114            91           114
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                         +0.2580         +0.2580            91           115            91           115
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8                                         +0.2567         +0.2567            91           115            91           115
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8_pvalue                                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8_mean                                    +0.2564         +0.2564            91           115            91           114
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8_median                                  +0.2568         +0.2568            91           115            91           115
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/8_stddev                                  -0.3059         -0.3411             0             0             0             0
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                        +0.2375         +0.2376           821          1016           821          1016
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                        +0.2353         +0.2354           820          1013           820          1013
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                        +0.2349         +0.2350           820          1013           820          1013
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                        +0.2353         +0.2355           820          1013           820          1013
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                        +0.2355         +0.2357           821          1015           821          1015
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                        +0.2354         +0.2356           820          1013           820          1013
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                        +0.2352         +0.2354           820          1013           820          1013
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                        +0.2343         +0.2345           821          1013           820          1013
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64                                        +0.2356         +0.2358           821          1014           821          1014
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_pvalue                                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_mean                                   +0.2355         +0.2356           820          1014           820          1014
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_median                                 +0.2350         +0.2351           820          1013           820          1013
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/64_stddev                                 +1.2672         +1.2577             0             1             0             1
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                       +0.2283         +0.2284          8071          9914          8070          9913
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                       +0.2300         +0.2300          8058          9912          8057          9911
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                       +0.2284         +0.2284          8068          9911          8067          9910
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                       +0.2283         +0.2283          8072          9915          8071          9914
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                       +0.2325         +0.2325          8058          9931          8057          9930
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                       +0.2298         +0.2298          8063          9915          8062          9914
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                       +0.2296         +0.2296          8061          9911          8060          9911
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                       +0.2291         +0.2290          8066          9914          8065          9912
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512                                       +0.2273         +0.2274          8078          9914          8077          9913
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_mean                                  +0.2292         +0.2293          8066          9915          8065          9914
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_median                                +0.2291         +0.2291          8066          9914          8065          9913
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/512_stddev                                -0.0882         -0.0634             7             6             7             6
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024                                      +0.1508         +0.1508         20267         23322         20264         23320
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024                                      +0.1504         +0.1504         20275         23326         20273         23323
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024                                      +0.1501         +0.1501         20277         23320         20275         23318
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024                                      +0.1520         +0.1520         20254         23333         20252         23331
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024                                      +0.1519         +0.1519         20280         23360         20277         23358
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024                                      +0.1514         +0.1514         20275         23345         20274         23342
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024                                      +0.1520         +0.1520         20253         23332         20250         23328
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024                                      +0.1521         +0.1521         20253         23333         20251         23331
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024                                      +0.1524         +0.1524         20247         23333         20245         23331
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024_pvalue                                0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024_mean                                 +0.1515         +0.1515         20265         23334         20262         23331
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024_median                               +0.1513         +0.1513         20267         23333         20264         23331
node256_sequential_add<[unodb::db vs. unodb::mutex_db]>/1024_stddev                               -0.0525         -0.0550            13            12            13            12
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1                                             +0.2353         +0.2354            10            13            10            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1                                             +0.2353         +0.2356            10            13            10            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1                                             +0.2394         +0.2407            10            13            10            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1                                             +0.2340         +0.2350            10            13            10            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1                                             +0.2346         +0.2357            10            13            10            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1                                             +0.2159         +0.2162            11            13            11            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1                                             +0.2118         +0.2123            11            13            11            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1                                             +0.2137         +0.2144            11            13            11            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1                                             +0.2199         +0.2206            11            13            11            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1_pvalue                                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1_mean                                        +0.2266         +0.2273            10            13            10            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1_median                                      +0.2336         +0.2345            10            13            10            13
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1_stddev                                      -0.1452         -0.1538             0             0             0             0
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8                                             +0.2679         +0.2683            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8                                             +0.2681         +0.2686            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8                                             +0.2676         +0.2680            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8                                             +0.2697         +0.2703            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8                                             +0.2687         +0.2692            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8                                             +0.2676         +0.2681            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8                                             +0.2680         +0.2684            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8                                             +0.2686         +0.2690            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8                                             +0.2681         +0.2685            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8_pvalue                                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8_mean                                        +0.2683         +0.2687            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8_median                                      +0.2681         +0.2685            75            95            75            95
node256_random_add<[unodb::db vs. unodb::mutex_db]>/8_stddev                                      +0.3484         +0.2669             0             0             0             0
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64                                            +0.1529         +0.1530           756           871           755           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64                                            +0.1536         +0.1536           756           872           755           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64                                            +0.1532         +0.1533           757           872           756           872
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64                                            +0.1517         +0.1518           756           871           756           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64                                            +0.1520         +0.1521           756           871           756           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64                                            +0.1526         +0.1527           756           871           756           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64                                            +0.1512         +0.1513           756           871           756           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64                                            +0.1516         +0.1517           756           871           756           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64                                            +0.1523         +0.1524           756           871           756           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64_pvalue                                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64_mean                                       +0.1523         +0.1524           756           871           756           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64_median                                     +0.1522         +0.1523           756           871           756           871
node256_random_add<[unodb::db vs. unodb::mutex_db]>/64_stddev                                     +0.6922         +0.6683             0             1             0             1
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512                                           +0.1572         +0.1573          9290         10750          9288         10750
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512                                           +0.1574         +0.1574          9288         10750          9287         10749
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512                                           +0.1601         +0.1601          9285         10772          9284         10770
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512                                           +0.1566         +0.1567          9297         10753          9296         10752
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512                                           +0.1585         +0.1586          9290         10762          9289         10762
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512                                           +0.1587         +0.1586          9285         10758          9284         10757
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512                                           +0.1569         +0.1571          9297         10756          9295         10755
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512                                           +0.1589         +0.1590          9289         10765          9288         10765
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512                                           +0.1577         +0.1577          9302         10769          9301         10768
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512_pvalue                                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512_mean                                      +0.1580         +0.1581          9291         10759          9290         10759
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512_median                                    +0.1580         +0.1581          9290         10758          9288         10757
node256_random_add<[unodb::db vs. unodb::mutex_db]>/512_stddev                                    +0.3491         +0.3522             6             8             6             8
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024                                          +0.1039         +0.1040         25073         27679         25071         27677
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024                                          +0.1071         +0.1071         25026         27707         25025         27706
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024                                          +0.1072         +0.1072         25035         27719         25033         27717
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024                                          +0.1044         +0.1044         25070         27687         25068         27685
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024                                          +0.1030         +0.1031         25089         27673         25086         27672
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024                                          +0.1069         +0.1069         25050         27728         25048         27727
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024                                          +0.1039         +0.1039         25093         27700         25091         27698
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024                                          +0.1051         +0.1051         25034         27666         25033         27664
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024                                          +0.1050         +0.1051         25044         27675         25042         27673
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024_pvalue                                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024_mean                                     +0.1052         +0.1052         25057         27692         25055         27691
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024_median                                   +0.1053         +0.1053         25050         27687         25048         27685
node256_random_add<[unodb::db vs. unodb::mutex_db]>/1024_stddev                                   -0.1203         -0.0969            25            22            24            22
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                 +0.4005         +0.4005             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                 +0.3979         +0.3979             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                 +0.3988         +0.3988             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                 +0.3978         +0.3978             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                 +0.3972         +0.3973             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                 +0.3951         +0.3951             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                 +0.3965         +0.3965             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                 +0.4017         +0.4017             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4                                 +0.3979         +0.3978             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4_mean                            +0.3982         +0.3982             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4_median                          +0.3978         +0.3978             5             7             5             7
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4_stddev                          +4.2800         +4.3062             0             0             0             0
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                 +0.4065         +0.4065            10            13            10            13
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                 +0.4057         +0.4058            10            13            10            13
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                 +0.4078         +0.4078            10            14            10            14
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                 +0.4050         +0.4050            10            13            10            13
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                 +0.4059         +0.4059            10            14            10            14
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                 +0.4131         +0.4131            10            14            10            14
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                 +0.4081         +0.4081            10            13            10            13
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                 +0.4094         +0.4095            10            13            10            13
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8                                 +0.4112         +0.4112            10            13            10            13
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8_mean                            +0.4081         +0.4081            10            13            10            13
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8_median                          +0.4080         +0.4080            10            13            10            13
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/8_stddev                          -0.0684         -0.0694             0             0             0             0
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                +0.2972         +0.2972            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                +0.2975         +0.2975            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                +0.2964         +0.2964            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                +0.2963         +0.2963            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                +0.2981         +0.2981            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                +0.2986         +0.2986            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                +0.2982         +0.2982            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                +0.2980         +0.2980            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64                                +0.2987         +0.2987            97           126            97           126
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_mean                           +0.2977         +0.2977            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_median                         +0.2976         +0.2976            97           125            97           125
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/64_stddev                         +0.1549         +0.1591             0             0             0             0
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                               +0.3050         +0.3050           767          1000           767          1000
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                               +0.3028         +0.3028           768          1000           768          1000
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                               +0.3056         +0.3056           768          1003           768          1003
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                               +0.3044         +0.3044           766          1000           766          1000
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                               +0.3053         +0.3053           766          1000           766          1000
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                               +0.3047         +0.3048           766          1000           766          1000
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                               +0.3037         +0.3037           767          1000           767          1000
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                               +0.3052         +0.3052           768          1003           768          1003
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                               +0.3017         +0.3017           768          1000           768          1000
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_mean                          +0.3043         +0.3043           767          1001           767          1001
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_median                        +0.3044         +0.3044           767          1000           767          1000
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_stddev                        +0.4114         +0.4142             1             1             1             1
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1958         +0.1957          8599         10282          8599         10282
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1970         +0.1970          8599         10293          8599         10293
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1971         +0.1972          8597         10292          8597         10292
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1957         +0.1957          8601         10285          8601         10285
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1963         +0.1963          8595         10282          8595         10282
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1971         +0.1971          8595         10289          8595         10289
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1945         +0.1946          8615         10291          8615         10291
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1994         +0.1995          8595         10309          8594         10309
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                              +0.1968         +0.1968          8594         10285          8594         10285
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_mean                         +0.1966         +0.1967          8599         10290          8599         10290
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_median                       +0.1968         +0.1968          8597         10289          8597         10289
minimal_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_stddev                       +0.2637         +0.2754             7             8             7             8
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                               +0.0559         +0.0569             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                               +0.0556         +0.0566             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                               +0.0548         +0.0559             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                               +0.0582         +0.0593             0             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                               +0.0572         +0.0582             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                               +0.0561         +0.0572             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                               +0.0569         +0.0583             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                               +0.0562         +0.0575             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4                               +0.0562         +0.0572             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4_mean                          +0.0563         +0.0575             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4_median                        +0.0563         +0.0575             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4_stddev                        -0.5060         -0.5474             0             0             0             0
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                               +0.0547         +0.0568             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                               +0.0554         +0.0579             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                               +0.0548         +0.0566             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                               +0.0543         +0.0562             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                               +0.0552         +0.0570             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                               +0.0563         +0.0579             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                               +0.0557         +0.0574             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                               +0.0548         +0.0563             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8                               +0.0564         +0.0579             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8_mean                          +0.0553         +0.0571             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8_median                        +0.0554         +0.0571             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/8_stddev                        +0.4110         -0.0144             0             0             0             0
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                              +0.0461         +0.0455             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                              +0.0554         +0.0546             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                              +0.0556         +0.0548             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                              +0.0558         +0.0555             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                              +0.0564         +0.0561             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                              +0.0543         +0.0539             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                              +0.0544         +0.0536             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                              +0.0557         +0.0548             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64                              +0.0555         +0.0545             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_mean                         +0.0544         +0.0537             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_median                       +0.0556         +0.0547             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/64_stddev                       -0.7341         -0.6872             0             0             0             0
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                             +0.0515         +0.0510             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                             +0.0543         +0.0535             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                             +0.0534         +0.0522             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                             +0.0556         +0.0549             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                             +0.0522         +0.0510             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                             +0.0534         +0.0523             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                             +0.0528         +0.0518             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                             +0.0537         +0.0527             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                             +0.0532         +0.0521             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_mean                        +0.0533         +0.0524             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_median                      +0.0532         +0.0520             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_stddev                      +0.1283         +0.3254             0             0             0             0
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0501         +0.0524             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0598         +0.0618             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0596         +0.0616             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0585         +0.0604             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0612         +0.0632             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0604         +0.0627             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0599         +0.0619             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0591         +0.0611             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                            +0.0647         +0.0670             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_mean                       +0.0593         +0.0613             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_median                     +0.0599         +0.0619             1             1             1             1
minimal_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_stddev                     +4.6578         +4.1872             0             0             0             0
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                  +1.4587         +1.4587             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                  +1.4548         +1.4549             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                  +1.4561         +1.4561             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                  +1.4499         +1.4499             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                  +1.4629         +1.4629             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                  +1.4606         +1.4606             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                  +1.4614         +1.4614             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                  +1.4527         +1.4527             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128                                  +1.4525         +1.4525             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128_mean                             +1.4566         +1.4566             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128_median                           +1.4582         +1.4582             1             3             1             3
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/128_stddev                           +0.9672         +0.9733             0             0             0             0
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                  +1.0991         +1.0992             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                  +1.0968         +1.0968             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                  +1.1014         +1.1014             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                  +1.1064         +1.1064             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                  +1.1014         +1.1014             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                  +1.0963         +1.0963             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                  +1.0964         +1.0964             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                  +1.1041         +1.1041             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512                                  +1.0988         +1.0988             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_pvalue                            0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_mean                             +1.1001         +1.1001             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_median                           +1.0997         +1.0997             6            12             6            12
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/512_stddev                           +0.9106         +0.9101             0             0             0             0
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                 +1.1675         +1.1675            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                 +1.1673         +1.1672            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                 +1.1678         +1.1678            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                 +1.1680         +1.1680            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                 +1.1672         +1.1672            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                 +1.1679         +1.1679            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                 +1.1680         +1.1680            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                 +1.1669         +1.1669            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096                                 +1.1701         +1.1701            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                           0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_mean                            +1.1678         +1.1679            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_median                          +1.1677         +1.1678            43            94            43            94
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/4096_stddev                          +0.9793         +0.9770             0             0             0             0
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                +1.0865         +1.0865           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                +1.0835         +1.0835           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                +1.0833         +1.0833           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                +1.0857         +1.0857           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                +1.0857         +1.0857           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                +1.0842         +1.0842           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                +1.0870         +1.0870           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                +1.0830         +1.0831           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768                                +1.0863         +1.0863           364           760           364           760
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_mean                           +1.0850         +1.0850           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_median                         +1.0846         +1.0846           364           759           364           759
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/32768_stddev                         +1.0099         +1.0187             0             0             0             0
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                               +0.3330         +0.3331          3131          4174          3131          4174
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                               +0.3333         +0.3333          3131          4175          3131          4175
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                               +0.3333         +0.3332          3132          4176          3132          4176
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                               +0.3273         +0.3274          3144          4173          3144          4173
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                               +0.3266         +0.3267          3143          4169          3142          4169
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                               +0.3326         +0.3326          3132          4173          3132          4173
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                               +0.3318         +0.3319          3131          4170          3131          4171
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                               +0.3286         +0.3286          3144          4178          3144          4178
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064                               +0.3315         +0.3314          3137          4176          3137          4176
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064_mean                          +0.3309         +0.3309          3136          4174          3136          4174
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064_median                        +0.3327         +0.3327          3132          4174          3132          4174
full_node256_tree_full_scan<[unodb::db vs. unodb::mutex_db]>/131064_stddev                        -0.5282         -0.5343             6             3             6             3
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                +0.0593         +0.0623            61            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                +0.0612         +0.0638            61            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                +0.0593         +0.0619            61            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                +0.0574         +0.0605            62            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                +0.0621         +0.0646            61            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                +0.0604         +0.0622            61            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                +0.0596         +0.0621            61            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                +0.0582         +0.0611            62            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128                                +0.0616         +0.0634            61            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128_mean                           +0.0599         +0.0624            61            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128_median                         +0.0594         +0.0622            61            65            61            65
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/128_stddev                         +0.2516         +0.5063             0             0             0             0
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                +0.0584         +0.0596           252           266           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                +0.0574         +0.0582           252           266           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                +0.0575         +0.0580           252           266           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                +0.0587         +0.0596           252           267           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                +0.0587         +0.0598           252           267           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                +0.0599         +0.0608           252           267           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                +0.0579         +0.0589           252           266           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                +0.0585         +0.0586           252           266           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512                                +0.0588         +0.0592           252           267           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_pvalue                          0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_mean                           +0.0584         +0.0592           252           266           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_median                         +0.0581         +0.0589           252           266           252           267
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/512_stddev                         +0.4171         +0.4722             0             0             0             0
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                               +0.0411         +0.0445          2036          2120          2036          2127
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                               +0.0412         +0.0444          2034          2118          2034          2125
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                               +0.0423         +0.0456          2031          2117          2032          2125
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                               +0.0409         +0.0443          2034          2118          2034          2124
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                               +0.0424         +0.0453          2032          2118          2032          2124
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                               +0.0426         +0.0458          2031          2118          2032          2125
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                               +0.0415         +0.0445          2033          2118          2034          2125
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                               +0.0427         +0.0458          2031          2118          2032          2125
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096                               +0.0425         +0.0457          2032          2118          2032          2125
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                         0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_mean                          +0.0419         +0.0451          2033          2118          2033          2125
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_median                        +0.0423         +0.0454          2032          2118          2032          2125
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/4096_stddev                        -0.6205         -0.5609             2             1             2             1
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                              +0.0407         +0.0447         16630         17306         16625         17369
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                              +0.0402         +0.0439         16636         17304         16634         17365
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                              +0.0426         +0.0461         16624         17332         16628         17394
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                              +0.0412         +0.0448         16641         17326         16643         17389
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                              +0.0399         +0.0434         16653         17319         16653         17375
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                              +0.0403         +0.0443         16637         17308         16631         17368
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                              +0.0423         +0.0456         16628         17330         16630         17389
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                              +0.0408         +0.0442         16628         17306         16632         17367
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768                              +0.0382         +0.0416         16672         17309         16673         17367
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_mean                         +0.0407         +0.0443         16639         17316         16639         17376
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_median                       +0.0404         +0.0443         16636         17309         16632         17369
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/32768_stddev                       -0.2448         -0.2515            15            11            15            12
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                             +0.0380         +0.0361         73972         76787         74874         77574
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                             +0.0419         +0.0396         73975         77076         74881         77846
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                             +0.0381         +0.0358         73992         76809         74901         77583
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                             +0.0358         +0.0332         74134         76785         75068         77557
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                             +0.0377         +0.0350         73980         76768         74912         77531
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                             +0.0404         +0.0380         73962         76953         74877         77723
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                             +0.0380         +0.0357         73967         76777         74862         77532
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                             +0.0306         +0.0271         74499         76779         75474         77518
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064                             +0.0379         +0.0351         73987         76790         74925         77553
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064_mean                        +0.0376         +0.0350         74052         76836         74975         77602
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064_median                      +0.0379         +0.0355         73980         76787         74901         77557
full_node256_tree_random_gets<[unodb::db vs. unodb::mutex_db]>/131064_stddev                      -0.3946         -0.4428           176           106           197           110
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                          +0.3094         +0.3101             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                          +0.3116         +0.3121             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                          +0.3109         +0.3115             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                          +0.3143         +0.3149             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                          +0.3136         +0.3143             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                          +0.3161         +0.3170             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                          +0.3130         +0.3149             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                          +0.3162         +0.3173             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192                          +0.3191         +0.3184             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192_mean                     +0.3138         +0.3145             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192_median                   +0.3143         +0.3149             6             8             6             8
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/192_stddev                   -0.4699         -0.5315             0             0             0             0
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                          +0.2618         +0.2620            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                          +0.2630         +0.2634            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                          +0.2627         +0.2631            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                          +0.2646         +0.2645            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                          +0.2629         +0.2628            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                          +0.2644         +0.2649            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                          +0.2630         +0.2635            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                          +0.2615         +0.2619            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512                          +0.2595         +0.2600            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_pvalue                    0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_mean                     +0.2626         +0.2629            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_median                   +0.2627         +0.2630            19            24            19            24
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/512_stddev                   +1.1982         +1.0191             0             0             0             0
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                         +0.2575         +0.2575           142           179           142           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                         +0.2572         +0.2573           142           179           142           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                         +0.2584         +0.2585           142           179           142           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                         +0.2488         +0.2488           143           179           143           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                         +0.2545         +0.2545           142           179           142           178
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                         +0.2562         +0.2563           142           179           142           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                         +0.2561         +0.2561           142           179           142           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                         +0.2548         +0.2549           142           179           142           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096                         +0.2552         +0.2552           142           179           142           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                   0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_mean                    +0.2554         +0.2554           142           179           142           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_median                  +0.2554         +0.2555           142           179           142           179
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/4096_stddev                  -0.7458         -0.7359             0             0             0             0
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                        +0.2764         +0.2764           425           543           425           543
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                        +0.2767         +0.2767           425           543           425           543
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                        +0.2732         +0.2731           426           543           426           543
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                        +0.2719         +0.2719           426           542           426           542
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                        +0.2721         +0.2722           426           542           426           542
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                        +0.2708         +0.2706           427           542           427           542
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                        +0.2734         +0.2730           426           543           426           542
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                        +0.2737         +0.2735           426           543           426           543
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768                        +0.2749         +0.2747           426           543           426           543
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                  0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_mean                   +0.2737         +0.2736           426           543           426           542
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_median                 +0.2742         +0.2739           426           543           426           543
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/32768_stddev                 -0.1298         -0.1669             0             0             0             0
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                       +0.2164         +0.2168          1644          2000          1643          1999
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                       +0.2162         +0.2165          1644          2000          1643          1999
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                       +0.2133         +0.2137          1644          1995          1643          1994
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                       +0.2098         +0.2101          1648          1994          1646          1992
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                       +0.2095         +0.2097          1649          1994          1647          1993
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                       +0.2119         +0.2122          1646          1995          1645          1994
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                       +0.2132         +0.2136          1644          1995          1643          1993
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                       +0.2164         +0.2167          1644          2000          1643          1999
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608                       +0.2159         +0.2163          1644          1999          1643          1998
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608_pvalue                 0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608_mean                  +0.2136         +0.2139          1645          1997          1644          1996
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608_median                +0.2133         +0.2137          1644          1995          1643          1994
full_node256_tree_sequential_delete<[unodb::db vs. unodb::mutex_db]>/196608_stddev                +0.5805         +0.5681             2             3             2             3
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                              +0.3038         +0.3057             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                              +0.3038         +0.3055             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                              +0.3014         +0.3034             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                              +0.3030         +0.3049             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                              +0.3054         +0.3071             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                              +0.3089         +0.3109             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                              +0.3081         +0.3103             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                              +0.3096         +0.3117             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192                              +0.3089         +0.3109             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192_mean                         +0.3059         +0.3078             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192_median                       +0.3059         +0.3080             6             8             6             8
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/192_stddev                       +0.0588         +0.0901             0             0             0             0
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                              +0.3307         +0.3310            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                              +0.3340         +0.3342            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                              +0.3335         +0.3338            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                              +0.3373         +0.3376            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                              +0.3348         +0.3350            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                              +0.3318         +0.3320            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                              +0.3335         +0.3337            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                              +0.3306         +0.3307            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512                              +0.3319         +0.3322            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_pvalue                        0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_mean                         +0.3331         +0.3334            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_median                       +0.3326         +0.3329            18            24            18            24
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/512_stddev                       +0.8910         +0.8825             0             0             0             0
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                             +0.2761         +0.2763           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                             +0.2759         +0.2761           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                             +0.2776         +0.2778           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                             +0.2759         +0.2761           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                             +0.2749         +0.2751           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                             +0.2762         +0.2764           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                             +0.2771         +0.2772           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                             +0.2756         +0.2758           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096                             +0.2759         +0.2761           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_pvalue                       0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_mean                        +0.2761         +0.2763           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_median                      +0.2758         +0.2760           157           201           157           201
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/4096_stddev                      +0.5379         +0.5426             0             0             0             0
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                            +0.2380         +0.2379           562           696           562           696
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                            +0.2397         +0.2396           562           696           562           696
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                            +0.2397         +0.2397           561           696           561           696
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                            +0.2413         +0.2412           562           698           562           698
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                            +0.2405         +0.2404           562           697           562           697
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                            +0.2399         +0.2397           562           697           562           696
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                            +0.2395         +0.2394           562           696           562           696
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                            +0.2402         +0.2400           561           696           561           695
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768                            +0.2401         +0.2400           561           696           561           696
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_pvalue                      0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_mean                       +0.2399         +0.2398           562           696           562           696
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_median                     +0.2396         +0.2395           562           696           562           696
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/32768_stddev                     +0.3768         +0.3560             0             1             0             1
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                           +0.0881         +0.0881          4214          4585          4212          4583
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                           +0.0924         +0.0924          4191          4578          4188          4575
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                           +0.0955         +0.0955          4187          4587          4185          4585
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                           +0.0995         +0.0996          4180          4596          4178          4594
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                           +0.0960         +0.0961          4194          4597          4192          4594
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                           +0.0864         +0.0864          4215          4579          4213          4577
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                           +0.0935         +0.0936          4198          4590          4195          4588
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                           +0.0914         +0.0914          4196          4579          4193          4577
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608                           +0.0818         +0.0818          4200          4543          4197          4541
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608_pvalue                     0.0004          0.0004      U Test, Repetitions: 9 vs 9
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608_mean                      +0.0916         +0.0917          4197          4582          4195          4579
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608_median                    +0.0928         +0.0929          4196          4585          4193          4583
full_node256_tree_random_delete<[unodb::db vs. unodb::mutex_db]>/196608_stddev                    +0.3933         +0.3953            12            16            12            16
````
</details>
