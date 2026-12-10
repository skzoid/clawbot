# ClawBot

An arcade claw machine built in simulation, then made smarter one layer at a time.

ClawBot looks at a pile of plush toys, finds the one you ask for in 3D, picks a grasp,
learns from human demos, practises by trial and error, and imagines outcomes before it grabs.
Grabbing an odd-shaped toy is a small version of a real robotics problem: irregular
objects, uncertain outcomes and very little real training data.

## Projects

| # | Project | What ClawBot can do | Key skills | Status |
|---|---------|---------------------|------------|--------|
| 1 | [Perception](01-perception) | Finds "the green dino" and returns its 3D position | YOLO, depth, camera geometry, VLM pointing | 🚧 |
| 2 | [Grasping](02-grasping) | Grabs toys with a learned grasp scorer | MuJoCo, transforms, grasp sampling | ⏳ |
| 3 | [Imitation learning](03-imitation-learning) | Copies grabs from recorded demos, follows text commands | LeRobot, ACT, SmolVLA | ⏳ |
| 4 | [Reinforcement learning](04-reinforcement-learning) | Learns to grab (and turn a cube with a robot hand) by trial and error | PPO, Gymnasium, MuJoCo Playground | ⏳ |
| 5 | [World model](05-world-model) | Predicts several possible futures and plans grabs inside them | VAEs, latent dynamics, synthetic data | ⏳ |

Each project folder has its own README with a demo GIF, a results table and run instructions.

## Setup

Ubuntu 22.04/24.04, Python 3.12, CPU only. Heavy training runs on Kaggle/Colab.

    git clone git@github.com:skzoid/clawbot.git
    cd clawbot
    uv venv && source .venv/bin/activate
    uv pip install -r requirements.txt

Trained models and datasets live on the Hugging Face Hub: [huggingface.co/skzoid](https://huggingface.co/skzoid)

## About

Built by Shaurya, Dec 2026 – Jan 2027.
