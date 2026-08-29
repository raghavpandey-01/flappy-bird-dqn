# Flappy Bird DQN Agent

A Deep Q-Learning (DQN) agent trained to play Flappy Bird, built with PyTorch.

## 🎮 Overview

This project trains a reinforcement learning agent to play Flappy Bird using
Deep Q-Networks (DQN). The agent learns purely from reward signals — no
hand-coded rules — using experience replay and a target network for stable
training.

## 📁 Project Structure

```
.
├── Agent.py              # Main DQN agent class (training/eval loop)
├── dqn.py                # Neural network architecture (Q-network)
├── experience_replay.py  # Replay buffer implementation
├── parameters.yaml        # Hyperparameters (learning rate, epsilon, gamma, etc.)
├── runs/                  # Training logs and saved model checkpoints
│   ├── flappybirdv0.log
│   └── flappybirdv0.pt    # Trained model weights
├── target                 # Target network checkpoint
├── targetnetwork
├── zero
└── .gitignore
```

## 🛠️ Setup

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/flappy-bird-dqn.git
   cd flappy-bird-dqn
   ```

2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv flappy_env
   # Windows
   flappy_env\Scripts\activate
   # Linux/Mac
   source flappy_env/bin/activate

   pip install -r requirements.txt
   ```

   > Note: add a `requirements.txt` with your actual packages, e.g.
   > `torch`, `flappy-bird-gymnasium`, `numpy`, `pyyaml`, `matplotlib`

## 🚀 Usage

**Train the agent:**
```bash
python Agent.py --train
```

**Run/evaluate the trained agent:**
```bash
python Agent.py --train flappybirdv0
```

Hyperparameters (learning rate, discount factor, epsilon decay, replay buffer
size, etc.) can be tuned in `parameters.yaml`.

## 🧠 How It Works

- **State**: game observations (bird position, pipe positions, velocity, etc.)
- **Action space**: flap or don't flap
- **Reward**: +1 for surviving/passing a pipe, large negative penalty on death
- **Network**: fully-connected Q-network predicting action values
- **Stabilization**: experience replay buffer + periodically-updated target
  network to reduce training instability

## 📊 Results

The trained agent (`runs/flappybirdv0.pt`) successfully learned to play
Flappy Bird after training. *(Add a screenshot/gif or training reward curve
here if you have one — makes the repo look much better!)*

## 📝 License

MIT (or your choice)
