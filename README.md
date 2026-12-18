<p align="center">
  <img src="images/banner.png" alt="Toby Bridger: cyber security, training and building AI. Pixel art of a wifi router in front of a glowing hooded figure, beside a neural network with one path lit up in red" width="100%">
</p>

Hi, I'm Toby, a final-year Computer Science student at the University of Greenwich. I'm most interested in cyber security and security operations. In my own time, I train and build my own AI models, pushing the boundaries of what they can do through random personal projects. I also make small tools when something annoys me enough to fix it.

**I'm looking for junior cyber security and AI/ML roles.**

📫 **Questions, bugs or need help with a project?** Contact me at [tbridger11ongithub@gmail.com](mailto:tbridger11ongithub@gmail.com)

💙 [Sponsor my work](https://github.com/sponsors/tbridger11)

## Projects

### [MiniGrid Generalisation](https://github.com/tbridger11/uni-projects/tree/main/comp1818-minigrid)

**Can an AI agent trained on small grids cope with bigger ones it has never seen?** I trained reinforcement learning agents on fixed and mixed grid sizes, then tested each one on six sizes up to 40x40.

<p align="center">
  <img src="images/minigrid-heatmap.svg" alt="Heatmap of success rates for eight trained agents and two random ones on grids from 5x5 to 40x40. Average across all sizes: mixed sizes tuned 86%, 10x10 only 82%, 15x15 only tuned 79%, 15x15 only 78%, mixed sizes PLR-inspired 76%, mixed sizes 75%, 5x5 only 74%, 20x20 only 44%, random navigation 60%, random action 34%" width="100%">
</p>

<p align="center"><sub>Averages of three training runs. The <a href="https://github.com/tbridger11/uni-projects/tree/main/comp1818-minigrid#results">project page</a> has the full table, with standard deviations.</sub></p>

- Averaged over all six sizes, the tuned agent trained on mixed sizes did best at 250,000 steps, with 86% success. Without tuning it managed 75%
- On the two sizes no agent had trained on, it scored 73% and 61%, about level with the best fixed-size agents
- Training only on 20x20 grids was unreliable. One run averaged 78% and another just 5%, which a single run would have hidden
- University coursework, marked 72/100. You can [read the full report](https://github.com/tbridger11/uni-projects/blob/main/comp1818-minigrid/Toby_Bridger_COMP1818_Report.pdf)

`Python` `Stable-Baselines3` `Optuna`

### [Block Sandbox](https://github.com/tbridger11/block-sandbox)

**Describe a build to any AI chat and explore it in 3D in your browser.** It works with free chats, and there's nothing to install, no account and no API key. **[▶ Try it live](https://tbridger11.github.io/block-sandbox/)**

<p align="center">
  <img src="images/block-sandbox.gif" alt="Flying past a mountain temple and a giant treehouse made of blocks, a volcano island, floating islands and crystal hills, then a cabin with its materials list, a stone arch built by hand while flying, AI Eyes marking two mistakes in red, a temple rising layer by layer, and lanterns at night" width="560">
</p>

<p align="center"><sub>All textures are original and drawn by code. Unofficial, and not associated with Mojang or Microsoft.</sub></p>

- Every build gets a video tour, a layer-by-layer view, and a materials list for each part
- AI answers are treated as untrusted: they're plain data, checked and size-limited before anything is built
- The page can't contact any server, so your ideas stay in your browser

`JavaScript` `WebGL`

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
- **New:** a play time timer that appears when you open any game, not just Minecraft, and shows how long it's been open

`Lua` `C#` `Rainmeter`

## Tools I use

- **Languages:** Python, Lua, C#, PowerShell
- **AI and machine learning:** Stable-Baselines3, Gymnasium, Optuna, OpenCV

<p align="center"><sub>Smaller experiments live in <a href="https://github.com/tbridger11/misc">misc</a>.</sub></p>
