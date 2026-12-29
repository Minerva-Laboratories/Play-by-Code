# Play by Code

Play by Code is a family of benchmarks. In each benchmark, a language model plays a video game, and it plays only with programs.

The model reads the state of the game as text. Then it writes a Python program, and the program controls the player. When the program ends, the game stops and the model reads the result. The model does not see a picture of the game.

![On the left a blue lizard carries a white slugcat through a ruin, on the right a player breaks a log in a forest](images/both.webp)

## The benchmarks

| Benchmark | Game | What it tests | Best result |
|---|---|---|---|
| [RainBench](#rainbench) | Rain World | Prediction of other creatures, and survival | Room 17 of 114 |
| [ModpackBench: Compact Claustrophobia](#modpackbench-compact-claustrophobia) | Minecraft 1.12.2 | A long plan with automation, in closed rooms | Escaped, 191 of 226 quests |
| [ModpackBench: Divine Journey 2](#modpackbench-divine-journey-2) | Minecraft 1.12.2 | A longer plan, in an open world | 5 of 30 chapters, 197 of 1,733 quests (partial) |

RainBench has one game. ModpackBench is a group of benches, and each bench is one Minecraft modpack. We will add more modpacks, for more versions of Minecraft.

## RainBench

The player is a small animal. Larger animals hunt it, and they remember where they last saw it. The model must survive and predict what the other animals will do.

**Hypothesis:** a language model can understand other minds from text only. It can find what they want, what they know and what they will do next.

**Why it is important:** the real world contains many others who act for their own reasons. A model that negotiates, protects a network or moves a robot through a crowd must predict their actions. It must act before it is sure, and it must adapt when they change.

![A program and the scene that it plays: a white slugcat leaps from a pole past a vulture and over a lizard](images/program.webp)

*Claude Sonnet 5.6 waits on a pole until the lizard is in the correct position. A vulture attacks when the player jumps. The game stops while the player is in the air, and the model writes the next program.*

![A white slugcat leaps over a green lizard while an orange figure stays behind](images/lizard.webp)

*The model calls this program an "ambush". The player lies on a step and jumps over the lizard when it is near. The orange figure shows where the lizard believes the player is.*

| Longest run | |
|---|---|
| Model | Claude Sonnet 5.6 |
| Programs | 9,997 |
| Days in the game | 138 |
| Progress | Room 17 of 114 |

[Repository](https://github.com/alexhergomz/RainBench) and [results](https://github.com/alexhergomz/RainBench/blob/main/docs/results.md)

## ModpackBench

[ModpackBench](https://github.com/Minerva-Laboratories/ModpackBench) uses modpacks. A modpack is a large set of modifications for Minecraft, with a quest book. The model must complete the modpack from an empty start. It has the quest book, the recipes and its own notes. It has no internet, no wiki and no guide.

### ModpackBench: Compact Claustrophobia

The player starts in a closed metal room, with a book of 226 quests. The primary goal is to go out.

**Hypothesis:** a language model can follow a plan through hundreds of steps that depend on each other. It can start from a goal that is far away, put machines into small rooms, repair them, and build automation that operates without it.

**Why it is important:** the same tasks occur in a factory, a laboratory and a data pipeline.

![A wall of 226 plates opens plate by plate onto the player at work, from the first room to a forest](images/wall.webp)

*Each plate is one quest. The first 148 quests took less than five hours. The next 42 quests took 21 hours.*

![The player steps out of the machine and rides a waterfall down into a forest](images/escape.webp)

*The exit needs a pickaxe that is made from 27 chunks of bedrock. A wall gives one chunk in approximately 1,450 hits. The model built machines that hit the walls.*

| Long run | |
|---|---|
| Model | Claude Opus 5.6 |
| Programs | 3,908 |
| Model time | 26 hours |
| Progress | Escaped at quest 190, then 191 of 226 quests |

[Bench page](https://github.com/Minerva-Laboratories/ModpackBench/tree/main/benches/compact-claustrophobia) and [data](https://github.com/Minerva-Laboratories/ModpackBench/tree/main/data/compact-claustrophobia)

### ModpackBench: Divine Journey 2

This modpack has an open world, 205 mods, and 1,733 quests in 30 chapters. The path goes through other dimensions and planets, and past bosses.

**Hypothesis:** a model that can plan in a closed space can also plan in an open world. It can explore with a purpose, stay alive, divide its resources, and learn a new mod from its manual in each chapter.

**Why it is important:** long projects are equivalent to this. A team starts without all the necessary knowledge, has limited resources and must recover from losses.

| Long run, partial data of 28 December 2026 | |
|---|---|
| Model | Claude Sonnet 5.6 |
| Programs | 17,214 |
| Model time | 54 h 50 min |
| Progress | 5 of 30 chapters, 197 of 1,733 quests |
| Status | Not complete. The run is paused. |

[Bench page](https://github.com/Minerva-Laboratories/ModpackBench/tree/main/benches/divine-journey-2) and [data](https://github.com/Minerva-Laboratories/ModpackBench/tree/main/data/divine-journey-2)

## Repositories

| Repository | Contents |
|---|---|
| [RainBench](https://github.com/alexhergomz/RainBench) | The harness, the tests and the results for Rain World |
| [ModpackBench](https://github.com/Minerva-Laboratories/ModpackBench) | The benches: one page for each modpack, with the results and the data |
| [ModpackBench-Harness](https://github.com/Minerva-Laboratories/ModpackBench-Harness) | The code that runs all ModpackBench benches: the game mod, the SDK, the sandbox and the runner |

## Add a game

A game must have these items:

- A program can control the game.
- A program can stop and continue the game.
- The game can show how far the player got.

We prefer games in which other characters have their own plans. To propose a game or a modpack, open an [issue](https://github.com/Minerva-Laboratories/Play-by-Code/issues).

## License

[Apache License 2.0](LICENSE). Rain World belongs to Videocult. Minecraft belongs to Mojang. The modpacks belong to their authors.
