# Poinsettia Year-Round Stand

A two-plant birch stand, 48 in wide, 24 in deep and 46 in high. It is meant to keep poinsettias healthy after the holidays and bring them back into color the next year. Designed with [Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds).

![The stand by day, with the grow light on, and closed for the long night](visuals/try-it/day-light-night.gif)

> [!WARNING]
> **This is an untested concept.** Nobody has built it. It puts mains power near water, so use a GFCI outlet. Have someone qualified check the design before anyone builds it.

[Model](#model) · [Try it](#try-it) · [Build it](#build-it) · [Strength tests](#strength-tests) · [Files](#files)

## Model

| Assembled | Exploded |
|---|---|
| ![Assembled stand with two poinsettias](visuals/model/assembled.jpg) | ![Exploded view of every part](visuals/model/exploded.jpg) |

- **Drainage:** pots sit on cedar slats above drip pans that slide out to empty.
- **Light:** a 3 ft grow light moves in 2 in steps to follow the plants.
- **Darkness:** a blackout shade and removable panels are meant to give the long nights that reblooming needs.

## Try it

| 1. Day | 2. Grow light on |
|---|---|
| ![The stand in a kitchen by day](visuals/try-it/1-day.jpg) | ![Grow light on, about 19,000 lux at the leaves](visuals/try-it/2-grow-light.jpg) |
| **3. Empty the drip pan** | **4. Long night** |
| ![A hand slides out the drip pan](visuals/try-it/3-drip-pan.jpg) | ![Shade down, close to 0 lux at the leaves](visuals/try-it/4-long-night.jpg) |

The simulation gives about 19,000 lux at the leaves with the light on, and close to 0 with the shade down. It assumes an 8,000 lumen fixture and tight joints. Darkness in a real build is untested.

## Build it

The full plan has 64 steps. Here are the start of the shopping list and six of the steps.

| Shopping list | Step 1: mark the plywood |
|---|---|
| ![Start of the shopping list](visuals/build-it/shopping-list.jpg) | ![Marking the 1/4 in plywood](visuals/build-it/step-01-mark-plywood.jpg) |
| **Step 23: drill the long rails** | **Step 42: add the light uprights** |
| ![Drilling a long rail](visuals/build-it/step-23-drill-rails.jpg) | ![Adding the left light uprights](visuals/build-it/step-42-light-uprights.jpg) |
| **Step 52: set the pegs and light bar** | **Step 59: screw on the panels** |
| ![Frame standing, with the light bar next](visuals/build-it/step-52-light-bar.jpg) | ![Screwing on the three panels](visuals/build-it/step-59-panels.jpg) |

**Step 64: set the plants on their risers**

![The finished stand](visuals/build-it/step-64-finished.jpg)

## Strength tests

Every run is an estimated pass from a computer test, against a required safety factor of 4. Bending is exaggerated in the pictures.

| Shelf load | Watered plants |
|---|---|
| ![Stress map of the top shelf](visuals/tests/shelf-load.jpg) | ![Stress map of the base deck](visuals/tests/watered-plants.jpg) |

| Test | Load | Safety factor | Sag |
|---|---|---|---|
| Shelf load, as pictured | 1.2 lb on top | 37 | 0.017 in |
| Shelf load, earlier run | 50 lb on top | 7.3 | about 0.08 in |
| Watered plants, as pictured | 29 lb and 25 lb | 28 | 0.060 in |

These leave out screws, sudden loads and tipping.

## Files

| Path | Contents |
|---|---|
| [exports/poinsettia-stand.step](exports/poinsettia-stand.step) | Solid model for CAD programs |
| [project/](project/) | Editable 3D Builds source. Start with [main.asm.txt](project/main.asm.txt) |
| [project/build_it.tab.txt](project/build_it.tab.txt) | Full shopping list, cutting plan and steps, as data |
| [visuals/](visuals/) | The pictures on this page |
