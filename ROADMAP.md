# Pygame A to Z · Roadmap

[Overview](README.md) · [Learning path](LEARNING.md) · [Credits](CREDITS.md)

The public collection is a study guide. Each game has its own development history. The milestones below are proposed work, with no fixed release dates.

## 1 · Make the guide usable on its own

- [x] Introduce the four games and link each one to an experiment in the README.
- [ ] Add navigation from the README to the learning path, references, credits and this roadmap.
- [ ] Try the setup instructions in a clean environment and record the versions tested.

**Ready when** a reader can run the first two exercises without downloading course materials or accessing a private repository.

## 2 · Document one result per game

Start with Snake because its first test runs without graphics. For each experiment, save the prediction, inputs, observed result and explanation from the [learning log](LEARNING.md#learning-log).

| Game | First investigation | Evidence to collect |
| --- | --- | --- |
| Snake | Move into the old tail cell | Two board states showing growth and normal movement |
| Spaceship | Compare 30 and 60 FPS | Elapsed time, distance and speed for both runs |
| Car Race | Vary the gap between obstacles | One reachable layout and one impossible layout |
| Sharpshooter | Compare circular and rectangular hit tests | A diagram showing a miss inside the bounding box |

**Ready when** someone else can reproduce all four results from the notes.

## 3 · Connect a game to a physical controller

- [ ] Start with two keyboard mappings for Car Race.
- [ ] Add a controller and keep lane movement independent of the input device.
- [ ] Compare missed presses and accidental double moves over ten attempts per device.

**Ready when** the same sequence of actions gives the same lane changes with either device. Publish the hardware notes only after recording the actual setup tested.

## 4 · Review each game for publication

- [ ] Separate course-derived material from independent changes in the game README.
- [ ] Check the source and reuse terms of code, fonts, images, music and sound effects.
- [ ] Replace or omit material whose redistribution terms are unclear.
- [ ] Test installation and startup from a fresh copy without local saves or credentials.
- [ ] Decide on licensing and visibility for that game. Add a public link only after checking it while signed out.

**Ready when** the individual game has documented dependencies, working instructions and a completed attribution review. A game may remain private while the educational notes stay public.
