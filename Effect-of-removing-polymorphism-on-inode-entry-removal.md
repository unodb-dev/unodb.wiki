[Baseline commit](https://github.com/laurynas-biveinis/unodb/commit/2a2b73b099d9f32bf255a10f80d264cf0cc8adfa), [patch](https://github.com/laurynas-biveinis/unodb/commit/51160afda5acbd370621604ab9098e981581bad1)

- `micro_benchmark_node4`: 4% slowdown (`shrink_node16_to_node4_randomly<unodb::db>/25`) to 2% speedup (`full_node4_to_minimal_sequential_delete<unodb::db>/32768`)
- `micro_benchmark_node16`: 2% slowdown (`full_node16_tree_sequential_delete<unodb::db>/512`) to 2% speedup (`shrink_node48_to_node16_randomly<unodb::db>/4`)
- `micro_benchmark_node48`: 3% slowdown (`full_node48_tree_sequential_delete<unodb::db>/192_mean`) to 2% speedup (`full_node48_tree_random_delete<unodb::db>/192`)

### `perf stat` on `full_node48_tree_sequential_delete<unodb::db>/192_mean`

Baseline:
```
$ perf stat ./micro_benchmark_node48 --benchmark_filter='full_node48_tree_random_delete<unodb::db>/192'
2021-05-05T05:09:27+02:00
Running ./micro_benchmark_node48
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 0.23, 0.05, 0.02
--------------------------------------------------------------------------------------------------------
Benchmark                                              Time             CPU   Iterations UserCounters...
--------------------------------------------------------------------------------------------------------
full_node48_tree_random_delete<unodb::db>/192       6.18 us         6.16 us       113653 items_per_second=20.1299M/s size=23.7969k

 Performance counter stats for './micro_benchmark_node48 --benchmark_filter=full_node48_tree_random_delete<unodb::db>/192':

          3,362.81 msec task-clock                #    0.995 CPUs utilized          
                 7      context-switches          #    0.002 K/sec                  
                 0      cpu-migrations            #    0.000 K/sec                  
               172      page-faults               #    0.051 K/sec                  
    12,791,617,561      cycles                    #    3.804 GHz                      (83.35%)
     3,362,737,072      stalled-cycles-frontend   #   26.29% frontend cycles idle     (83.35%)
     1,571,608,103      stalled-cycles-backend    #   12.29% backend cycles idle      (66.70%)
    26,394,524,255      instructions              #    2.06  insn per cycle         
                                                  #    0.13  stalled cycles per insn  (83.35%)
     4,368,111,063      branches                  # 1298.947 M/sec                    (83.35%)
        59,282,956      branch-misses             #    1.36% of all branches          (83.26%)

       3.380935961 seconds time elapsed

       3.263031000 seconds user
       0.100092000 seconds sys
```

Patch:
```
$ perf stat ./micro_benchmark_node48 --benchmark_filter='full_node48_tree_random_delete<unodb::db>/192'
2021-05-05T05:08:52+02:00
Running ./micro_benchmark_node48
Run on (8 X 3800 MHz CPU s)
CPU Caches:
  L1 Data 32 KiB (x4)
  L1 Instruction 32 KiB (x4)
  L2 Unified 256 KiB (x4)
  L3 Unified 8192 KiB (x1)
Load Average: 0.00, 0.00, 0.00
--------------------------------------------------------------------------------------------------------
Benchmark                                              Time             CPU   Iterations UserCounters...
--------------------------------------------------------------------------------------------------------
full_node48_tree_random_delete<unodb::db>/192       5.93 us         5.90 us       118402 items_per_second=21.0036M/s size=23.7969k

 Performance counter stats for './micro_benchmark_node48 --benchmark_filter=full_node48_tree_random_delete<unodb::db>/192':

          3,308.91 msec task-clock                #    0.995 CPUs utilized          
                23      context-switches          #    0.007 K/sec                  
                 0      cpu-migrations            #    0.000 K/sec                  
               170      page-faults               #    0.051 K/sec                  
    12,588,995,933      cycles                    #    3.805 GHz                      (83.37%)
     3,444,284,998      stalled-cycles-frontend   #   27.36% frontend cycles idle     (83.32%)
     1,400,722,360      stalled-cycles-backend    #   11.13% backend cycles idle      (66.64%)
    26,802,716,169      instructions              #    2.13  insn per cycle         
                                                  #    0.13  stalled cycles per insn  (83.32%)
     4,396,427,876      branches                  # 1328.664 M/sec                    (83.32%)
        37,248,075      branch-misses             #    0.85% of all branches          (83.36%)

       3.326893647 seconds time elapsed

       3.169066000 seconds user
       0.140224000 seconds sys
```