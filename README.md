![Game of Things Lab — Build. Experiment. Learn. Play.](https://raw.githubusercontent.com/GameOfThingsLab/.github/main/assets/banner.png)

# Pygame A to Z

How do you make a spaceship move at the same speed on two different computers? What happens when a snake moves into the square its tail just left?

This collection explores Python and Pygame through four games. It follows my work on Packt Publishing’s [Python for Game Programming – Pygame from A to Z](https://github.com/PacktPublishing/Python-for-Game-Programming---Pygame-from-A-to-Z) and the experiments I want to try beyond the course.

**Start with the [learning path](LEARNING.md)** to set up Python and Pygame and try ten short experiments. You can follow the guide without access to the four private game repositories.

[Game index](#game-index) · [Roadmap](ROADMAP.md) · [References](REFERENCES.md) · [Credits](CREDITS.md) · [Licensing notice](LICENSE)

## Game index

| Game | Learning focus | Question to investigate |
| --- | --- | --- |
| [Snake](#snake) | Grid movement, lists and collision checks | When should the tail move? |
| [Spaceship](#spaceship) | Input, elapsed time and movement | Does frame rate affect speed? |
| [Car Race](#car-race) | Obstacles and difficulty | Can the player always find a way through? |
| [Sharpshooter](#sharpshooter) | Mouse input, hit detection and scoring | Which clicks count as hits? |
| [Sharpshooter](#sharpshooter) | Keyboard input, projectile collisions and scoring | When should an enemy disappear? |

## First educational pre-releases

All four private games reached **v0.1.0**. The collection covers **37 standalone learning stages**. The public exercises can be explored independently.

| Game | Stages | What to investigate |
| --- | ---: | --- |
| [Snake](#snake) | 7 | Can an apple appear on the new head position? |
| [Spaceship](#spaceship) | 7 | Does the collision rectangle move with its sprite? |
| [Car Race](#car-race) | 8 | Can a hidden car still cause a crash? |
| [Sharpshooter](#sharpshooter) | 15 | Does the enemy disappear when its health reaches zero? |

All 37 study scripts ran with virtual video and audio devices on Linux using Python 3.12.16 and Pygame 2.6.1. These checks cover the local study copies. Desktop playtesting remains pending.


## Experiments

### Snake

Draw a four-segment snake in a U shape on a grid. Move its head into the square occupied by the tip of its tail.

- **Try it twice.** First let the tail move away, then repeat with the tail held in place for one growth step.
- **Check the result.** The move should be safe when the tail leaves and a collision when it stays. Use both cases to test the order of your updates.

### Spaceship

Set the ship’s speed to 150 pixels per second. Multiply that speed by the elapsed time in seconds on each frame. Keep the position as a floating-point number until you draw the ship.

- **Try it twice.** Move right for two seconds at 30 FPS and again at 60 FPS, leaving enough room to avoid the screen edge.
- **Check the result.** Both runs should cover about 300 pixels. If they differ, check the time units and where you round the position.

### Car Race

Sketch a three-lane road. Leave only the left lane open in one row of obstacles and only the right lane open in the next.

- **Try it twice.** Give the car 0.4 seconds to change one lane. Space the rows first 1 second apart, then 0.6 seconds apart.
- **Check the result.** Two lane changes take 0.8 seconds even before reaction time. Use that limit to reject impossible layouts.

### Sharpshooter
A patrolling enemy starts with nine health points. Each hit awards one point. Predict the score when the enemy disappears.

- **Try it twice.** Compare checking for zero health before a hit with checking immediately after subtracting one point.
- **Check the result.** The first approach can leave the enemy visible at zero health until a tenth hit. The second ends the encounter on the ninth hit.

## Keep a learning log

Use the [learning log template](LEARNING.md#learning-log). For each change, record the starting behaviour, your prediction, the result and one follow-up question. Label which parts follow the course and which are your own extensions.

**Hardware challenge:** replace the left and right arrow keys in Car Race with two physical buttons. Keep the lane-change rules unchanged and compare how early players start to turn.

## Credits and resources

- [Packt Publishing · Course repository](https://github.com/PacktPublishing/Python-for-Game-Programming---Pygame-from-A-to-Z) — original course reference.
- [Pygame documentation](https://www.pygame.org/docs/) — API reference for timing, input and drawing.
- [Game of Things](https://www.engdevsys.pt/pl-eds-game-of-things/) — the wider EngDevSys project.

This is an independent learning collection by [Game of Things Lab](https://github.com/GameOfThingsLab). Course materials and third-party assets are subject to their own terms.
