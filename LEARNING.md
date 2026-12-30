# Pygame A to Z · Learning path

[Game index](README.md#game-index) · [References](REFERENCES.md) · [Roadmap](ROADMAP.md)

Work through ten short experiments with a blank Python file, simple shapes and your own inputs. You can follow this path without access to the four private game repositories. The sequence is a Game of Things Lab study plan, independent of the course chapter order.

## Set up a practice space

Use a separate practice folder with Python 3 installed. Run these commands in a terminal, replacing `python` with `python3` if needed.

```sh
python -m venv .venv
```

Activate the environment with `source .venv/bin/activate` in Bash or `.venv\\Scripts\\activate.bat` in Windows Command Prompt. Then run the following.

```sh
python -m pip install pygame
python -c "import pygame; print(pygame.version.ver)"
```

Record the version you see. Keep a personal copy of this checklist and tick each item once you can explain the result.

## 01 · Python fundamentals

Represent a snake with a list of coordinate pairs, head first. Predict what happens when the head moves into the old tail cell.

```python
body = [(1, 1), (1, 2), (2, 2), (2, 1)]
next_head = (2, 1)

for growing in (False, True):
    occupied = body if growing else body[:-1]
    print(growing, next_head in occupied)
```

- [ ] Explain why the collision result changes from False to True. Try a move into the neck as a control.

## 02 · Introduction to Pygame

Save this as `practice.py` and run `python practice.py`. Use it as the starting point for the next experiments.

```python
import pygame

pygame.init()
screen = pygame.display.set_mode((640, 360))
clock = pygame.time.Clock()
x = 40.0
running = True

while running:
    dt = clock.tick(60) / 1000
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False

    keys = pygame.key.get_pressed()
    direction = keys[pygame.K_RIGHT] - keys[pygame.K_LEFT]
    x = max(0, min(620, x + direction * 150 * dt))
    screen.fill((7, 8, 28))
    pygame.draw.rect(screen, (0, 204, 255), (round(x), 170, 20, 20))
    pygame.display.flip()

pygame.quit()
```

- [ ] Move the square to both edges and close the window. Explain why the maximum x coordinate is 620.

## 03 · Game loop and events

Add a pause flag. Toggle it on a Space key-down event. Keep processing window events and drawing while paused.

- [ ] Hold Space for a second with key repeat disabled. Check that the game toggles once and that closing still works.

## 04 · Graphics and sprites

Replace the square with a triangular ship drawn on a transparent 20 × 20 surface. Draw its bounding rectangle in a contrasting colour.

- [ ] Identify a pixel inside the rectangle but outside the ship. Explain what would happen with rectangular collision detection.

## 05 · Movement and animation

Run the [Spaceship experiment](README.md#spaceship) at 30 and 60 FPS. Log elapsed time and distance from the same starting position. Avoid the edges.

- [ ] Compare distance divided by elapsed time with 150 pixels per second. Repeat after rounding the position every frame and describe any drift.

## 06 · Collision detection

In [Sharpshooter](README.md#sharpshooter), centre a radius-30 target at (100, 100). Compare squared distance with 900.

- [ ] Test (120, 120), (125, 125) and (130, 100). The expected results are hit, miss and hit when the boundary counts.

## 07 · Sound and music

Play a short sound you recorded when a shot lands. Trigger it from the click event. Add a visible flash and a mute switch.

- [ ] Hold the mouse button down. Confirm one sound per hit, then mute the game and check that the flash still works.

## 08 · Game states and scoring

Give the player three shots. Track ready, playing and finished states. Count one point per hit and ignore shots after the round ends.

- [ ] Hit, miss, hit, then click again. The score should stay at two until restart. Check that restart restores all three shots.

## 09 · Game architecture and refactoring

Extract a function that checks whether a lane change is possible in [Car Race](README.md#car-race). Compare the number of lanes crossed times the duration per lane with the available time.

- [ ] Test two lanes at 0.4 seconds each. Allow 1.0 seconds, reject 0.6 seconds and discuss why 0.8 seconds leaves no reaction time.

## 10 · Hardware and physical computing

Map keyboard keys and a two-button controller to the same left and right actions. If you have no controller, use A and D as the second input pair.

- [ ] Replay left, right, right from the middle lane with both mappings. Confirm the same final lane and check that one press causes only one move.

## Learning log

Copy this table for each experiment. Record your own observations, including failed attempts.

| Field | What to record |
| --- | --- |
| Context | Game, module, Python and Pygame versions |
| Origin | Course exercise, independent experiment or extension |
| Prediction | One measurable outcome |
| Change | The single variable you changed |
| Result | Expected and observed values, with units |
| Next step | One question the result raises |
