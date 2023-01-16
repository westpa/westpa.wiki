## Setting Max/Min Trajectory Weight Thresholds

By default, there are no restrictions on the trajectory weights that can be split or merged during the WE resampling step. This can sometimes lead to very, very small weights that make it difficult to estimate rate constants from a WE simulation. Specifying a minimum weight threshold, below which trajectories are no longer split, can ameliorate this issue. There is also the option to specify maximum weight thresholds that will prevent merging if a trajectory is over a certain weight.

Note: This feature is already incorporated into the main branch since v2022.02. The code changes are all within the <code>we_driver.py</code> file. You will also then need to specify your max/min weights in the <code>west.cfg</code> file to turn on this feature. Add the following lines under the `west` heading:

    we:
      smallest_allowed_weight: 1E-20  #the minimum weight threshold
      largest_allowed_weight:  0.1    #the maximum weight threshold

These thresholds should be chosen carefully to ensure that you strike a good balance between efficiency and usability. For instance, specifying a minimum weight that is too low will prevent simulation progress because it will limit splitting event. At the same time, no minimum weight threshold may lead to weights that are too small to estimate rate constants.

We recommend the following when considering the choice of a minimum weight threshold. Choose a minimum weight threshold that would correspond to an energy barrier height of 30 kcal/mol, which would roughly correspond to a minimum weight of 1E-20.