# Delivery Plus

Plus version of the instant delivery reinforcement learning demo.

Scenario:

- 50x50 city maze map
- 1 courier
- 5 merchants, 5 customers, 5 dynamic orders
- order arrival steps: 0, 20, 40, 60, 70
- courier capacity: 3 orders
- action space: up, down, left, right, wait
- 4 synchronized traffic signal groups
- signal cycle: green x3, yellow x1, red x3
- red signal cells are temporary blocked cells
- Double DQN training

Main files:

- `config.py`: map, order, signal, reward-related constants
- `env.py`: RL environment
- `dqn_agent.py`: Double DQN agent and replay buffer
- `train.py`: training entry
- `demo.py`: trained-model demo or heuristic visual demo
- `render.py`: map rendering
- `map_previews/`: design previews and visual demo files

Quick smoke test:

```powershell
conda activate par_env
Set-Location "D:\AllProject\PythonProject\PeiSong\delivery_plus"
python train.py --episodes 3 --max_steps 40 --output_dir outputs\smoke_test --device cuda --plot_every 3 --save_every 3
```

Formal training:

```powershell
conda activate par_env
Set-Location "D:\AllProject\PythonProject\PeiSong\delivery_plus"
python train.py --episodes 20000 --max_steps 420 --output_dir outputs\run_plus_20000 --device cuda
```

Continue from 20000 to 30000 episodes:

```powershell
python train.py --episodes 30000 --max_steps 420 --output_dir outputs\run_plus_30000 --device cuda --resume outputs\run_plus_20000\checkpoint_ep20000.pt
```

Demo after training:

```powershell
python demo.py --model outputs\run_plus_20000\final_model.pt --output_dir outputs\run_plus_20000\demo_final --max_steps 420 --device cuda
```
# DeliveryMARL
# DeliveryMARL
# DeliveryMARL
