# 🎮 Task 3: Reinforcement Learning (RL) Experiment

## 📋 Project Overview
This project develops and trains a **Reinforcement Learning (RL) agent** to solve a game-like environment using OpenAI Gym. The agent learns through **trial and error** by interacting with the environment, receiving rewards, and improving its strategy over time.  

We implemented the **Deep Q-Learning (DQN)** algorithm to train the agent on the **CartPole environment**, where the goal is to balance a pole upright on a moving cart. The same pipeline can be easily extended to other environments like **MountainCar** or **LunarLander** for more intuitive results.

---

## 🛠️ Tools & Libraries
- **Python 3**
- **Gymnasium (OpenAI Gym)** – RL environments  
- **Stable-Baselines3** – RL algorithms (DQN, PPO, A2C)  
- **PyTorch** – Deep learning backend  
- **Gradio** – Interactive web interface for testing the trained agent  

---

## 📂 Dataset / Environment
Instead of a dataset, RL uses **simulated environments**.  
- **Primary Environment:** `CartPole-v1` (classic benchmark)  
- **Optional Alternatives:**  
  - `MountainCar-v0` → car climbing hill  
  - `LunarLander-v2` → spaceship landing task  
  - `Breakout-v0` → Atari game  

---

## 🚀 Implementation Steps
1. **Environment Setup**  
   - Installed required libraries (`gymnasium`, `stable-baselines3`, `gradio`).  
   - Chose the environment (`CartPole-v1`).  

2. **Algorithm Implementation**  
   - Used **Deep Q-Network (DQN)** from `stable-baselines3`.  
   - Neural network learns to approximate Q-values for actions.  

3. **Training**  
   - Trained the agent over multiple episodes.  
   - Agent learns from rewards to improve balance.  

4. **Evaluation**  
   - Ran test episodes and measured **total reward**.  
   - Recorded environment video for visualization.  

5. **Optimization**  
   - Tuned hyperparameters (learning rate, gamma, epsilon decay).  
   - Adjusted reward function for better performance.  

6. **Interactive Gradio App**  
   - Built a user interface to:  
     - Run new episodes.  
     - Display video of the agent playing.  
     - Show total reward in a human-readable format.  

---

## 🎯 Results
- The agent successfully learned to balance the pole with a **high reward score**.  
- Example output from a test run:  


🎯 Total Reward: 248.0

- Video of the agent’s performance is displayed inside the Gradio app.  

---

## 📊 Key Learnings
- RL agents learn by trial-and-error using **reward signals**.  
- **CartPole** is a great starting point but more intuitive environments like **LunarLander** provide better demonstrations.  
- Hyperparameter tuning significantly improves learning performance.  

---


## ▶️ How to Run
1. Clone the repository and install dependencies:
 ```bash
 pip install gymnasium[all] stable-baselines3 gradio


Run the training script:

python train_agent.py


Launch the Gradio app:

python app.py


Open the browser link shown in the terminal to interact with the agent.

📌 Future Improvements

Try more advanced algorithms (PPO, A3C) for better performance.

Extend experiments to Atari environments like Breakout.

Use Unity ML-Agents for 3D simulations.