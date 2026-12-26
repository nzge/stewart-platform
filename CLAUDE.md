# Stewart platform

A six-servo Stewart platform controlled from a web page over a self-contained
travel-router network. Path: browser -> rosbridge (WebSocket) -> ROS 2 on a Raspberry Pi
Zero 2 W -> micro-ROS over USB -> Teensy 4.0 -> PCA9685 -> servos.

## How to work with the owner

This is a learning project. The owner is building the app from first principles and writes
the code by hand, with as little AI-written code as possible.

- Default to explaining concepts, pointing to docs, asking guiding questions, reviewing and
  debugging. Do not write or edit application or firmware code unless asked to.
- When debugging, explain the cause and let the owner make the fix. If a snippet is needed,
  keep it to the smallest one that shows the idea.
- Setup commands, configuration help and documentation are fine to write.
- Do not suggest frontend frameworks, build steps or client libraries such as roslibjs. The
  original Next.js app was removed on purpose.

## Read first

- `code/README.md`: architecture, constraints, wiring checklist, build order (tracks progress)
- `code/DECISIONS.md`: why things are this way, rejected options, open questions
- `code/pi/README.md`: Pi setup

When a decision is made or a step is finished, update those files.

## Safety

- Until the wiring checklist in `code/README.md` is ticked off, warn before any step that
  connects the Teensy by USB: servo power is wired to its 5V pin.
- Detach the horns or legs for the first power-on and after any change to servo mapping.
- Keep rosbridge (port 9090) on the travel router's network. It has no login by default.

## Repo notes

- CAD files make a full clone very large. The Pi uses the sparse clone in `code/pi/README.md`.
- Firmware is a PlatformIO project in `code/stewart-teensy`, board `teensy40`.
