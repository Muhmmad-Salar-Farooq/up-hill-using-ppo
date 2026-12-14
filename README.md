# Hill Climb Racing with PPO

An autonomous driving agent that learns to conquer procedurally generated hills using Proximal Policy Optimization (PPO). The environment is built from scratch as a custom Gymnasium environment, and the whole pipeline runs on a free Google Colab instance.

![Demo](assets/demo.gif)

## Overview

The agent controls a car with gas and brake. It must travel as far as possible across random, bumpy terrain without flipping over or running out of fuel. It receives no map and no hints, and learns only from trial and error.

This project covers the full RL workflow: custom environment design, reward shaping, training, evaluation, and visualization.

## Highlights

- Custom Hill Climb Racing environment with physics-based car and random terrain
- PPO agent trained with Stable-Baselines3
- Reward shaping for distance, fuel use, and stability
- Learning curve, evaluation over 20 episodes, and recorded video demo
- Reproducible on a free Colab GPU or CPU

## Environment

| Component | Description |
|---|---|
| Observation | Car angle, angular velocity, speed, wheel contact, fuel, terrain slope ahead |
| Action | Continuous gas and brake, from -1 to 1 |
| Reward | Forward distance, with penalties for flipping and for wasted fuel |
| Episode ends | Car flips, fuel runs out, or time limit reached |

## Method

PPO is an actor-critic algorithm. The actor chooses actions and the critic estimates state value. A clipped objective keeps every policy update small, which makes training stable.

- **Algorithm:** PPO (Schulman et al., 2017)
- **Policy:** MLP actor-critic
- **Advantage estimation:** GAE
- **Observation normalization:** VecNormalize

## Tech Stack

| Component | Tool |
|---|---|
| RL Library | Stable-Baselines3 |
| Environment API | Gymnasium |
| Physics | Box2D / Pymunk |
| Visualization | Matplotlib, MoviePy |
| Runtime | Google Colab |

## Getting Started

1. Open the notebook in Google Colab.
2. Install dependencies:
   ```bash
   pip install stable-baselines3 gymnasium[box2d] moviepy
   ```
3. Run all cells in order.


## Roadmap

- [ ] Add coins and fuel pickups
- [ ] Curriculum learning with harder terrain
- [ ] Compare PPO against SAC and A2C
- [ ] Vehicle upgrades as extra actions

## Reference

Schulman et al. *Proximal Policy Optimization Algorithms.* arXiv, 2017.

## License

MIT
