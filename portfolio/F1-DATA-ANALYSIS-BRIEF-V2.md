# When is another lap worth waiting for?

[Current manuscript](../paper/Anirudh-Daga-F1-Pit-Stop-Strategy.pdf) · [Study results](../README.md) · [Reproduction guide](../paper/REPRODUCIBILITY-V2.md)

A driver can stop now or spend another lap on worn tyres. If a new observation could change the next decision, waiting has an information benefit. The question is whether that benefit covers the cost.

## The comparison

Both policies use the same observations. The comparator plans as if its current belief will hold, then updates when the next observation arrives. The adaptive policy anticipates that update. This isolates the value of planning for learning.

## A numerical problem

The comparator can switch actions abruptly as the probability of high degradation changes. Its realised continuation cost can jump at those boundaries. Integrating separately across the policy regions avoids smoothing over those jumps. The study checks 24 selected cases with 50,000 paired trajectories each.

## What transferred to race data?

The adaptive strategy delayed 319 of 2,187 simulated decisions relative to the comparator. The historical replay produced 11 initial disagreements across 526 states, ten of them in Hungary. The observation model forecast lap times less accurately than the last-lap benchmark at every held-out race.

A useful next experiment would separate traffic effects from tyre degradation and test the revised forecast on new events before drawing conclusions about strategy.
