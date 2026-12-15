<h1 align="center">Hi, I'm Dragan 👋</h1>

<p align="center">
AI &amp; Machine Learning · Lodz University of Technology<br>
Reinforcement learning · Deep learning · ML security · Algorithms written from scratch
</p>

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white">
<img src="https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white">
<img src="https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white">
<img src="https://img.shields.io/badge/PyMC-0F2C4F">
<img src="https://img.shields.io/badge/C-A8B9CC?logo=c&logoColor=black">
</p>

---

## Featured work

<table>
<tr>
<td colspan="2" valign="top">

### ⚔️ [MAGI: hierarchical messaging for multi-agent RL](https://github.com/dragssvd/smax-hierarchical-comms)
Thesis research. Up to 100 agents per side in StarCraft-style battles ([SMAX](https://github.com/FLAIROx/JaxMARL), JAX), organised like an army:
soldiers → team leaders → general. Communication is learned end-to-end inside recurrent MAPPO.
- Messages travel only along the command hierarchy: 48 links instead of 600 for 25 agents
- 97% win rate on the outnumbered 100 v 120 map after reward shaping, up from at most 24% with the original reward
- About 93k agent-steps/s on one RTX 5080; the whole training loop is a single `jax.jit`-compiled scan
- JAX · Flax · Optax · Hydra · Weights & Biases · Docker

**[▶ Interactive results page](https://dragssvd.github.io/smax-hierarchical-comms/)**: hierarchy explorer, learning curves and battle replays

<p align="center"><img src="assets/smax_banner.gif" width="800" alt="Left: 100 learned agents (blue) defeat 120 heuristic enemies (red). Right: win rate with the original vs the shaped reward."><br>
<sub>Left: a won battle, learned agents in blue. Right: win rate on the outnumbered 100 v 120 map.</sub></p>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🖼️ [Image inpainting with autoencoders](https://github.com/dragssvd/UN_Image_Inpainting_Project)
VGG16 / U-Net autoencoders trained with perceptual loss to restore damaged artworks. Images are clustered by visual style, and the model is fine-tuned per cluster.

</td>
<td width="50%" valign="top">

### 🚗 [DQN self-driving car](https://github.com/dragssvd/dqn-self-driving-car)
A car that learns to drive a track from raw pixels: four stacked 64×64 views, replay buffer and target network. The trained agent completes a full lap.

</td>
</tr>
<tr>
<td align="center"><img src="assets/inpainting.png" width="340" alt="Damaged and reconstructed paintings"></td>
<td align="center"><img src="assets/dqn_lap.gif" width="330" alt="DQN agent driving a lap"></td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔐 [Membership inference attack](https://github.com/dragssvd/membership-inference-attack)
Ensemble AI 2024 hackathon. A LiRA-style attack with shadow models that decides whether an image was in a model's training set.

</td>
<td width="50%" valign="top">

### 👻 [GhostBusters RL](https://github.com/dragssvd/ghostbusters-rl)
A custom pygame game solved with tabular and approximate Q-learning: cover the grid while avoiding a patrolling ghost.

</td>
</tr>
<tr>
<td><img src="assets/mia.png" alt="Member vs non-member score distributions and ROC"></td>
<td align="center"><img src="assets/ghostbusters.gif" width="260" alt="Agent playing GhostBusters"></td>
</tr>
<tr>
<td width="50%" valign="top">

### 📐 [ML & RL from scratch](https://github.com/dragssvd/ml-rl-from-scratch)
SVM, neural networks, GMM/EM, kNN, PSO, ANFIS, fuzzy controllers and tabular RL, implemented in NumPy and checked against scikit-learn.

</td>
<td width="50%" valign="top">

### 🎯 [Deep RL labs](https://github.com/dragssvd/GUZW)
DQN, Double DQN, REINFORCE and Actor-Critic in PyTorch on CartPole and Atari.

</td>
</tr>
<tr>
<td align="center"><img src="assets/tank_parking.gif" width="300" alt="Fuzzy controller parking a tank"><br><sub>Fuzzy-logic controller parallel-parking a tank</sub></td>
<td><img src="assets/cartpole.png" alt="CartPole learning curves"></td>
</tr>
</table>

## Systems programming in C

### 🧠 [Heap memory allocator](https://github.com/dragssvd/Heap-memory-allocator)
`malloc`, `calloc`, `realloc` and `free` written from scratch on top of an `sbrk`-style primitive.
- Guard fences around every block and a checksum on its metadata detect overflows and corruption
- First-fit reuse, coalescing of neighbouring free blocks, and memory returned to the OS when the tail is freed
- Page-aligned variants, pointer classification and a heap validator
- Unit tests plus a 20,000-operation randomized stress test, run under AddressSanitizer and UBSan in CI

<p align="center"><img src="assets/heap_timeline.png" width="760" alt="Heap layout after each allocator call"><br>
<sub>Real heap layout after each call, traced from the allocator</sub></p>

### 🎮 [Multithreaded terminal game](https://github.com/dragssvd/PUC_Simple_Multithreaded_Game)
Real-time multiplayer game: up to 4 player processes and beast threads in one maze.
- Processes communicate through POSIX shared memory (`shm_open`, `mmap`), one slot per player
- Process-shared semaphores give each player one move per 200 ms round, so a slow client never blocks a round
- Beasts are pthreads stepping in lockstep with the server, with all writes to the board under a single mutex
- ncurses rendering, with each player seeing only a 5×5 window around them

<p align="center"><img src="assets/game_map.png" width="560" alt="Game maze"><br>
<sub>The game's maze, rendered from its map file</sub></p>
