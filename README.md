# Actions as Signals in Locally Private Reinforcement Learning: Optimal State Dependence at Fixed Horizon

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/locally-private-rl-actions-as-signals.html) | [DOI](https://doi.org/10.5281/zenodo.25836728) | [alphaXiv](https://www.alphaxiv.org/abs/2701.actions-signals-private-reinforcement-learning)

A server sends one policy per episode and receives a single locally private message from the resulting trajectory. The reporting channel is fixed before learning and cannot see the policy table. For every fixed horizon H ≥ 2 and privacy level 0 < ε < ∞, we show that minimax expected regret in tabular reinforcement learning is, up to logarithms, min{K,√(SAK)+S√(AK e^ε)/(e^ε−1)} for S states, A actions and K episodes. This removes a factor of S from the previous upper bound in the high-privacy regime at fixed horizon. The difficulty is that realized returns underestimate the value of acting optimally later. We correlate the choice between two plausible actions with a random sign retained by the server. A fixed channel reporting noisy action bits then lets the server estimate downstream uncertainty for each earlier state. When only one plausible action remains, there is no decision loss to signal. The algorithm uses logarithmic communication from each user. The bound has an exponential factor in H.

Research question: How efficiently can a server learn a tabular policy from one locally private message per episode? The protocol uses actions as signals even though the reporting channel cannot inspect the policy table.

Keywords: local differential privacy, reinforcement learning, tabular Markov decision processes, fixed channels, regret minimization
