<p align="center">
  <img src="images/banner.png" alt="Toby Bridger: cyber security, training and building AI. Pixel art of a wifi router in front of a glowing hooded figure, beside a neural network with one path lit up in red" width="100%">
</p>

Hi, I'm Toby, a final-year Computer Science student at the University of Greenwich. I'm most interested in cyber security and security operations. In my own time, I train and build my own AI models, pushing the boundaries of what they can do through random personal projects. I also make small tools when something annoys me enough to fix it.

**I'm looking for junior cyber security and AI/ML roles.**

## Projects

### [MiniGrid Generalisation](https://github.com/tbridger11/COMP1818_Project)

**Can an AI agent trained on small grids cope with bigger ones it has never seen?** I trained reinforcement learning agents on fixed and mixed grid sizes, then tested each one on six sizes up to 40x40.

<p align="center">
  <img src="images/minigrid-results.png" alt="Line chart from the project: mean success rate on grids from 5x5 to 40x40 for eight trained agents and two random ones. Most trained agents stay above 70% up to 20x20, then drop on the 30x30 and 40x40 grids, which none of them trained on" width="640">
</p>

<p align="center"><sub>Made by the project's own plotting script. Averaged over three training seeds.</sub></p>

- Averaged over all six sizes, the tuned agent trained on mixed sizes did best at 250,000 steps, with 86% success. Without tuning it managed 75%
- On the two sizes no agent had trained on, it scored 73% and 61%, about level with the best fixed-size agents
- Training only on 20x20 grids was unreliable. One run averaged 78% and another just 5%, which a single run would have hidden
- University coursework, marked 72/100

<details>
<summary>Full results table</summary>

Success rate (%) on each test size after 250,000 training steps, as mean ± standard deviation over three seeds. The random agents had no training.

| Trained on | 5x5 | 10x10 | 15x15 | 20x20 | 30x30 | 40x40 |
| :-- | --: | --: | --: | --: | --: | --: |
| Mixed sizes, tuned | 100.0 ± 0.0 | 93.7 ± 9.5 | 96.7 ± 5.1 | 91.7 ± 4.8 | 73.3 ± 4.0 | 61.3 ± 4.5 |
| Fixed 10x10 | 88.3 ± 20.3 | 95.2 ± 2.2 | 89.1 ± 3.7 | 86.5 ± 5.0 | 73.7 ± 0.8 | 61.7 ± 1.5 |
| Fixed 15x15, tuned | 89.7 ± 12.1 | 85.9 ± 12.5 | 87.7 ± 16.9 | 84.3 ± 12.9 | 68.8 ± 9.3 | 57.7 ± 8.2 |
| Fixed 15x15 | 55.9 ± 25.6 | 89.1 ± 11.2 | 93.3 ± 8.8 | 92.1 ± 5.3 | 75.2 ± 3.2 | 64.5 ± 2.6 |
| PLR-inspired | 100.0 ± 0.0 | 96.4 ± 2.6 | 91.5 ± 4.2 | 75.1 ± 6.4 | 52.8 ± 12.4 | 37.9 ± 13.1 |
| Mixed sizes | 94.8 ± 4.8 | 89.6 ± 9.1 | 90.4 ± 3.5 | 80.4 ± 3.5 | 56.8 ± 15.6 | 37.1 ± 19.9 |
| Fixed 5x5 | 100.0 ± 0.0 | 97.5 ± 4.4 | 87.2 ± 1.7 | 71.7 ± 1.2 | 48.5 ± 1.2 | 39.2 ± 1.1 |
| Fixed 20x20 | 35.1 ± 56.3 | 48.8 ± 36.8 | 53.9 ± 39.4 | 51.9 ± 39.1 | 42.5 ± 35.0 | 34.8 ± 29.8 |
| Random navigation | 83.3 ± 0.5 | 68.3 ± 2.6 | 56.8 ± 2.5 | 55.2 ± 2.9 | 50.9 ± 5.3 | 47.5 ± 5.8 |
| Random action | 54.4 ± 2.1 | 37.6 ± 3.2 | 32.8 ± 1.1 | 28.4 ± 5.7 | 27.9 ± 2.9 | 25.5 ± 4.1 |

</details>

`Python` `Stable-Baselines3` `Optuna`

### [Chest Reader](https://github.com/tbridger11/misc/tree/main/chest-reader)

**Takes a screenshot of a Minecraft chest and names every item in it.** It's a machine learning classifier that runs on your own computer, with no graphics card needed.

- Named 99.8% of items correctly in ordinary Java Edition chests it had never seen
- Video is harder: 81% on look-alike blocks, resized and compressed to mimic a video
- Adds a **?** when two items are nearly tied, instead of pretending to be sure

`Python` `OpenCV`

### [Blocky Overlays](https://github.com/tbridger11/misc/tree/main/rainmeter/blocky-overlays)

**Keeps a timer, farm shopping list and Spotify controls on top of Minecraft.** I made it because I wanted to see how long I'd been playing, and what I still needed for my iron farm, without leaving the game.

<p align="center">
  <img src="images/blocky-overlays.gif" alt="Snipping a materials list from an iron farm video, which fills in the farm list overlay" width="560">
</p>

<p align="center"><sub>Custom-made scene, not Mojang's artwork. Unofficial, and not associated with Mojang or Microsoft.</sub></p>

- Snip the materials list from a YouTube tutorial and Chest Reader fills in the farm list, so there's no pausing to copy it down
- Tick things off or count them up as you gather them
- Overlays move out of each other's way when you drag them

`Lua` `C#` `Rainmeter`

## Tools I use

- **Languages:** Python, Lua, C#, PowerShell
- **AI and machine learning:** Stable-Baselines3, Gymnasium, Optuna, OpenCV

<p align="center"><sub>Smaller experiments live in <a href="https://github.com/tbridger11/misc">misc</a>.</sub></p>
