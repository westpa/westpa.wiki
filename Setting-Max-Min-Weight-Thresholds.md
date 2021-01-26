## Setting Max/Min Weight Thresholds

By default, there are no restrictions on the trajectory weights that can be split or merged during the WE resampling step. This can sometimes lead to very, very small weights that make it difficult to estimate rate constants from a WE simulation. Specifying a minimum weight threshold, below which trajectories are no longer split, can ameliorate this issue. There is also the option to specify maximum weight thresholds that will prevent merging if a trajectory is over a certain weight.

Note: This feature is still in beta, but will eventually be incorporated into the main branch. The code changes are all within the <code>we_driver.py</code> file, from [[this branch|https://github.com/atbogetti/westpa/tree/2.0-thresholds]]. If you would like to use this feature, overwrite your existing WESTPA-2.0 <code>we_driver.py</code> with the one in the linked branch. You will also then need to specify your max/min weights in the <code>west.cfg</code> file to turn on this feature. Add the following lines:

  we:
    weight_split_threshold: 1E-40
    weight_merge_cutoff:    1