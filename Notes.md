# 2016.3.27
<ul>
<li> ~~`TrafficServer.observe()` has a buggy logic. Traffic in current time-slot is added to queue before compiling observation. Therefore the queue observation will double count it.~~</li>
<li> Logging format: 
     <ul>
        <li>don't know exact time</li>
        <li>When nn is learning?</li>
     </ul>
</ul>

# 2016.3.23
Traffic serve dedup logic only handles double duplication. How about larger?

# 2016.3.15
## State scaling
Works well as expected.

## Adjust reward to ~1
To test the impact of out-of-range rewards, I rescaled max-reward to 1. The expected cum reward should then be 0.42. But this raise some problem in soft-probability, as the scale of Q values differs too little after exp(). I tried exe**10(), but the probabilities differ too much this time. So I switched back to fixed_epsilon. (Seems annealing is a worthy to-do). Now after doing this, the cum rewards can come up to 0.29, not far from q-table method's 0.33 (epsilon=0.2).

## Linear output layer
A straight-forward solution for output scaling is to apply the inverse Sigmoid function. Now if the non-linearity used for the output layer is Sigmoid, then the overall effect is a linear output layer. So I modified the NN structure to have a linear output layer. The result is good for reward @1 and @10, but for @100 the agent start to stuck in the maze for ultra-long periods (100s or >1000 steps/episode) and can't learn at all.

For debugging I printed out the sum-loss in each episode. Each time the agent is stuck in a long episode, the loss will spike up. So I figured the reason may be that the samples are dominated by useless r=0 samples, so I reduced Null-reward to -1, still the problem persists. So wrong guess.

How about the gradient? For a linear output layer, the error propagated back is not squeezed at high error value, then there may be chance the learning_rate*gradient is too big a step. I reduced learning_rate from 0.01 to 0.001, now things look good. But this method seems ugly, cause we have to try a few times to figure out the proper range for learning rate. So I figured, why not simply scale the sigmoid output by some constant factor (or equivalently scale down the target)? So I tried reducing reward by a factor of 100, and it also worked, without changing learning rate. The next step should be devicing a adaptive method for updating the scaling factor.

# 2016.3.11
Test code take too long to run 100 episodes (sometimes never reach). Looked into the detailed path, find that the agent is stuck trying to walk into the wall. This obviously is due to insufficient exploration. So I implemented the soft-probability method for action choosing, by which the actions are chosen based on the exp() of its current q value.

Still, after adding soft-prob the reward/episode still stuck at around 8. There are two possible problems.

1. State scaling: Have to rescale the state representation with its range to make it fit within (-1,1) interval. Currently I'm not doing this. The resulting activation cannot distinguish between state value > 3.
2. Reward clipping: the reward value is now on the order of 100 while the NN output can only handle (-1,1). Have to do either reward clipping or reward scaling.

# 2016.1.16
1. Current format definition for `traffic_df` and `service_df` seems arbitrary and more of a 'lazy' one for easy adaptation from `active_sessions`. What makes more sense is to store each requests in separate rows, an attaching information fields such as `'sessionID'` as additional columns. But anyways, this is relevant to the needed *knowledge granularity*, if request is still too coarse, we may have to go even deeper in `traffic_df`.

# 2016.1.13
1. ~~if server has queuing capability, then the `traffic_emulator.__generate_Traffic__()` and `traffic_emulator.__update_buffer__` need to be changed.~~
1. need a wrapper for `E` and `S` to expose only `observe` and `control` and hide all other methods.

1. ~~service may be delayed, how to distinguish requests sent in different epochs?~~ Requests are unique in that they can be identified using `sessionID` and `reqID`.