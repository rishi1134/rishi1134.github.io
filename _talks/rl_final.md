---
title: "Traffic Light Automation using Reinforcement Learning for Emergency Vehicles"
collection: talks
group: coursework
permalink: /talks/rl
level: Graduate
year: "2024"
category: exploratory
order: 5
header:
  teaser: /images/rl1.png
teaser: /images/rl1.png
tags: ["Reinforcement Learning", "DQN", "SUMO Simulation"]
affiliation: "Reinforcement Learning course project | University at Buffalo"
codeurl: "https://github.com/rishi1134/rl-final"
excerpt: "Traffic-signal control framed as an MDP in SUMO-RL. Tabular and deep RL agents (SARSA, Q-learning, DQN, DDQN, A2C) are compared on clearing emergency vehicles without stalling regular traffic."
---

Fixed-cycle traffic signals do not react when an ambulance approaches. In this course project we framed signal control at one intersection as a Markov decision process and trained agents in SUMO-RL to give emergency vehicles priority without building long queues for everyone else. We compared SARSA, tabular Q-learning, DQN, Double DQN and A2C.

- **Source Code**: [GitHub Repository (rishi1134/rl-final)](https://github.com/rishi1134/rl-final)
- **Reference Baseline**: [Diagnosing Reinforcement Learning for Traffic Signal Control (Ault & Benton, 2019)](https://arxiv.org/abs/1905.04716)

---

## Environment Setup & MDP Formulation

<figure class="project-figure">
  <img src="{{ site.baseurl }}/images/rl1.png" alt="Changes to the baseline SUMO-RL environment">
  <figcaption><strong>Figure 1.</strong> Changes we made to the baseline environment (left: original definitions from Ault &amp; Benton; right: our modified state, reward and action).</figcaption>
</figure>

- **State Space**: Normalized queue lengths per lane, one-hot phase identifiers, and binary indicators for emergency vehicle presence in approach lanes.
- **Action Space**: Discrete phase selection (hold current green phase vs. advance to next phase with mandatory yellow transition).
- **Reward Function**: Composite penalty:

  $$R_t = - \sum_{i} w_i \cdot q_i(t) - \beta \cdot \max_{j \in \text{emergency}} (\tau_j)$$

  penalizing cumulative queue lengths $$q_i$$ while applying heavy priority weighting $$\beta$$ to emergency vehicle wait times $$\tau_j$$.

---

## Experimental Comparisons & Video Demonstrations

### 1. Fixed Baseline vs. Learned Policies
The baseline controller operates on a static 42-second green / 2-second yellow cyclic schedule:

<video controls width="100%" height="auto" title="Fixed Baseline">
    <source src="{{ site.baseurl }}/assets/videos/fixed.mp4" type="video/mp4">
    Your browser does not support video playback.
</video>

### 2. Deep Q-Network (DQN)
Trained with experience replay buffer (size 500), batch size 32, discount factor $$\gamma = 0.99$$, and $$\epsilon$$-greedy exploration:

<video controls width="100%" height="auto" title="DQN Controller">
    <source src="{{ site.baseurl }}/assets/videos/dqn.mp4" type="video/mp4">
    Your browser does not support video playback.
</video>

### 3. Double DQN (DDQN)
Decouples action selection from value estimation, mitigating Q-value overestimation bias and achieving more stable convergence across peak flow variations:

<video controls width="100%" height="auto" title="DDQN Controller">
    <source src="{{ site.baseurl }}/assets/videos/ddqn.mp4" type="video/mp4">
    Your browser does not support video playback.
</video>

---

## Critical Empirical Observations

1. **Reward Shaping & Gaming**: Early reward formulations that penalized only sum of queue lengths led to severe policy gaming: the agent learned to keep one lane completely open while allowing the other lane to accumulate massive delays. Balancing maximum wait-time penalties resolved this behavior.
2. **Phase Granularity**: Highly granular phase transitions increased convergence time; enforcing realistic yellow transition constraints yielded far more stable policies.
3. **Curriculum Episode Sizing**: Training initially on shorter episodes followed by evaluation on extended horizon traffic flows yielded the fastest convergence rate.
