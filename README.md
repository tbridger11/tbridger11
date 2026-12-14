<p align="center">
  <img src="images/banner.png" alt="Toby Bridger: cyber security, training and building AI. Pixel art of a wifi router in front of a glowing hooded figure, beside a neural network with one path lit up in red" width="100%">
</p>

Hi, I'm Toby, a final-year Computer Science student at the University of Greenwich. I'm most interested in cyber security and security operations. In my own time, I train and build my own AI models, pushing the boundaries of what they can do through random personal projects. I also make small tools when something annoys me enough to fix it.

**I'm looking for junior cyber security and AI/ML roles.**

## Projects

### [MiniGrid Generalisation](https://github.com/tbridger11/uni-projects/tree/main/comp1818-minigrid)

**Can an AI agent trained on small grids cope with bigger ones it has never seen?** I trained reinforcement learning agents on fixed and mixed grid sizes, then tested each one on six sizes up to 40x40.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/minigrid-table-dark.png">
    <img src="images/minigrid-table-light.png" alt="Results table: success rate for eight trained agents and two random ones on grids from 5x5 to 40x40. Average across all sizes: mixed sizes, Optuna-tuned 86.1%, fixed 10x10 82.4%, fixed 15x15 Optuna-tuned 79.0%, fixed 15x15 78.4%, mixed sizes PLR-inspired 75.6%, mixed sizes 74.8%, fixed 5x5 74.0%, fixed 20x20 44.5%, random navigation 60.3%, random action 34.4%" width="100%">
  </picture>
</p>

<p align="center"><sub>Success rate (%) after 250,000 training steps, as mean ± standard deviation over three seeds. Best in each column in bold.</sub></p>

- Averaged over all six sizes, the tuned agent trained on mixed sizes did best at 250,000 steps, with 86% success. Without tuning it managed 75%
- On the two sizes no agent had trained on, it scored 73% and 61%, about level with the best fixed-size agents
- Training only on 20x20 grids was unreliable. One run averaged 78% and another just 5%, which a single run would have hidden
- University coursework, marked 72/100. You can [read the full report](https://github.com/tbridger11/uni-projects/blob/main/comp1818-minigrid/Toby_Bridger_COMP1818_Report.pdf)

`Python` `Stable-Baselines3` `Optuna`

### Minecraft Tools: Chest Reader + Blocky Overlays

**Two projects that work together.** In the demo below, Chest Reader reads a materials list snipped from a video, and Blocky Overlays shows it as a farm list on top of the game.

<p align="center">
  <img src="images/blocky-overlays.gif" alt="Snipping a materials list from an iron farm video, which fills in the farm list overlay" width="560">
</p>

<p align="center"><sub>Custom-made scene, not Mojang's artwork. Unofficial, and not associated with Mojang or Microsoft.</sub></p>

#### [Chest Reader](https://github.com/tbridger11/misc/tree/main/chest-reader)

**Takes a screenshot of a Minecraft chest and names every item in it.** It's a machine learning classifier that runs on your own computer, with no graphics card needed.

- Named 99.8% of items correctly in ordinary Java Edition chests it had never seen
- Video is harder: 81% on look-alike blocks, resized and compressed to mimic a video
- Adds a **?** when two items are nearly tied, instead of pretending to be sure

`Python` `OpenCV`

#### [Blocky Overlays](https://github.com/tbridger11/misc/tree/main/rainmeter/blocky-overlays)

**Keeps a timer, farm shopping list and Spotify controls on top of Minecraft.** I made it because I wanted to see how long I'd been playing, and what I still needed for my iron farm, without leaving the game.

- Snip the materials list from a YouTube tutorial and Chest Reader fills in the farm list, so there's no pausing to copy it down
- Tick things off or count them up as you gather them
- Overlays move out of each other's way when you drag them

`Lua` `C#` `Rainmeter`

## Tools I use

- **Languages:** Python, Lua, C#, PowerShell
- **AI and machine learning:** Stable-Baselines3, Gymnasium, Optuna, OpenCV

<p align="center"><sub>Smaller experiments live in <a href="https://github.com/tbridger11/misc">misc</a>.</sub></p>
