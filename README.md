# Claude 3D Builds demo: an AI wrist cuff

[Claude 3D Builds](https://claude.com/resources/articles/claude-3d-builds) is a new type of Claude artifact for the design of physical objects. You describe an object, and Claude makes a 3D model that you can change, test and export.

This page shows one complete design, an AI wrist cuff. A second one, a [poinsettia stand](#also-here-a-poinsettia-stand), is at the end. **Claude Opus 5.6 designed the cuff in Claude Code.** The brief was: *"build me an AI wearable that is NOT a pendant, NOT a pair of eye glasses."* A second message confirmed 3D printing and a wrist 165 mm around.

## Watch the design take shape

https://github.com/user-attachments/assets/b8fe1916-cd13-41c8-b5d0-4754ac8e8eb4

The recording is 2 min 55 s long and has no sound. It shows the early sketch. If the player does not load, [play the video on the web page](https://az9713.github.io/claude-3d-build-demo/#video).

## Open the results

| [Live 3D design](https://claude.ai/artifact/NkZtNJGFaZ2WxW9BEna4WU) | [Design decisions web page](https://az9713.github.io/claude-3d-build-demo/) |
|---|---|
| [![The finished wrist cuff](docs/media/hero.jpg)](https://claude.ai/artifact/NkZtNJGFaZ2WxW9BEna4WU) | [![Preview of the design decisions page](docs/media/page-preview.jpg)](https://az9713.github.io/claude-3d-build-demo/) |
| Turn the model, pull it apart, press the key in **Try it**, and read the steps in **Build it**. | Each decision, its reason, the rejected option, the checks and the safety review. |

## The cuff

You press the copper key and speak. The cuff is meant to answer with a vibration, an amber light, and sound from your phone. It has no screen and no speaker.

| Exploded | Section | Flat edge with USB-C |
|---|---|---|
| ![Exploded view](docs/media/exploded.jpg) | ![Section view](docs/media/section.jpg) | ![Flat edge with USB-C port](docs/media/back.jpg) |

> [!WARNING]
> **This is an untested concept.** Nobody has printed, wired or worn the cuff. It holds a lithium battery close to the skin, and it is not waterproof. It has no firmware and no phone app, so it cannot answer you yet. Have someone who is qualified in lithium batteries check the design before anyone builds or wears it.

## 3D files

GitHub shows each STL file in 3D. Click a name to turn the model.

| File | Contents |
|---|---|
| [whole-cuff.stl](models/whole-cuff.stl) | The complete cuff, for viewing |
| [cuff-shell.stl](models/cuff-shell.stl) | Shell, cream PETG |
| [skin-cover.stl](models/skin-cover.stl) | Cover on the skin side, cream PETG |
| [light-line.stl](models/light-line.stl) | Light line, translucent amber PETG |
| [talk-key.stl](models/talk-key.stl) | Talk key, copper-colored PLA |
| [ai-wrist-cuff.step](models/ai-wrist-cuff.step) | The complete cuff for CAD programs |
| [print-plates-plate-1-petg.3mf](models/print-plates-plate-1-petg.3mf) | Print plate with the shell, the cover and the light line. Print the light line separately in amber. |
| [print-plates-plate-2-pla.3mf](models/print-plates-plate-2-pla.3mf) | Print plate with the key |

## What the checks found

- **Strength:** the first shape had a safety factor of 1.93 against a target of 3. The final shape has 3.18, which is an estimated pass from a computer test.
- **Battery:** a safety review found three faults that could cause a burn or a fire. The final design has a larger battery space, grooves for the wires, and a battery that plugs in last. These changes are meant to lower the risk. They do not prove that the cuff is safe.

The [design decisions page](https://az9713.github.io/claude-3d-build-demo/#checks) has all the numbers.

## Also here: a poinsettia stand

[![The stand by day, with the grow light on, and closed for the long night](poinsettia-stand/visuals/try-it/day-light-night.gif)](poinsettia-stand/README.md)

A two-plant birch stand, 48 in wide, that is meant to keep poinsettias healthy after the holidays and bring them back into color the next year. It has drip pans that slide out, a grow light that moves with the plants, and a blackout shade for long nights.

It is also an untested concept. **[See the pictures, build steps, strength tests and files](poinsettia-stand/README.md).**
