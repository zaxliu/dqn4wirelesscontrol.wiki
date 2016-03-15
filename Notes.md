# 2016.3.15
To test the impact of out-of-range rewards, I rescaled max-reward to 1. The expected cum reward should then be 0.42. But this raise some problem in soft-probability, as the scale of Q values differs too little after exp(). I tried exe**10(), but the probabilities differ too much this time. So I switched back to fixed_epsilon. (Seems annealing is a worthy to-do). Now after doing this, the cum rewards can come up to 0.29, not far from q-table method's 0.33 (epsilon=0.2).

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