# How much overhead concurrency management adds for single-threaded workloads?

Optimistic lock coupling performs extra actions at every step. How expensive are they if the workload is single-threaded?

After the initial OLC commit:
````
Comparing unodb::db to unodb::olc_db (from ./micro_benchmark_key_prefix)
Benchmark                                                                            Time             CPU      Time Old      Time New       CPU Old       CPU New
-----------------------------------------------------------------------------------------------------------------------------------------------------------------
unpredictable_get_shared_length<[unodb::db vs. unodb::olc_db]>                    +1.5010         +1.4950             1             2             1             2
unpredictable_leaf_key_prefix_split<[unodb::db vs. unodb::olc_db]>                +1.8351         +1.8390            17            49            17            49
unpredictable_cut_key_prefix<[unodb::db vs. unodb::olc_db]>                       +1.8779         +1.8815            18            53            18            53
unpredictable_prepend_key_prefix<[unodb::db vs. unodb::olc_db]>                   +2.3361         +2.3415            19            63            19            63
````