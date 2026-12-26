# Decisions and open questions

Why the software is designed this way. The design itself is in the [README](README.md).
Last updated 2026-12-26. Nothing here has been tested on the real hardware yet unless it
says so.

## Decided

**One repo.** The web UI moved here from `nzge/raspi_web-app` because topic names, message
types and limits must match between the firmware and the UI. That repo's history was not
brought over: it held only a Next.js starter app with a drone page (simulated data), a Pi
stats page and an empty Stewart platform page. The app is still there at commit `faf354d`.

**Hand-written web app.** The goal is to learn how it works, so there is no framework, build
step or client library. rosbridge messages are plain JSON, so the browser's built-in
`WebSocket` is enough.

**Keep the Teensy 4.0, connected to the Pi by USB.** The hardware, wiring and servo code
already use it. Only the Pi has to be on the network. The Teensy was first meant to join the
router's network directly, but it has no network hardware.

| Alternative | Why not |
| --- | --- |
| Teensy 4.1 with Ethernet jack | Works, but means new hardware for no real gain |
| Pico or Pico 2 | No radio, so the same USB link as the Teensy |
| Pico W or Pico 2 W | micro-ROS has no ready-made Wi-Fi support for it |
| ESP32 as the controller | Best choice if the controller itself must be wireless, but needs a rebuild |
| ESP32 as a Wi-Fi link on the Teensy's serial pins | A second board to program for a job the Pi already does |
| USB Wi-Fi dongle on the Teensy | No practical driver support |

USB also avoids Wi-Fi delays between the Pi and the servos. The link can change later
without touching the topics, kinematics or UI.

**Raspberry Pi Zero 2 W.** It acts as the Teensy's wireless link. Mounting it on the platform's
base would leave only power cables, but where it goes is not decided. It has a 64 GB microSD card. That is storage, not
RAM: swap prevents crashes but is too slow for anything that controls motion. If memory runs
out, first try running the agent without Docker, then move to a Pi 4 or 5. The connections
stay the same.

**ROS 2 Jazzy.** It has ready-made packages for 64-bit Ubuntu 24.04 and support until May
2029. Kilted, the micro-ROS PlatformIO default, reached end of life in November 2026.

**Safety checks live on the Teensy.** It has to reject poses out of reach and stop when
commands cease, because the browser, Wi-Fi or Pi can fail at any time.

## Leaning towards

**Inverse kinematics on the Teensy.** The browser sends one target pose and the Teensy works
out six angles. That puts the reach check next to the servos.

**Fixed-size messages.** They are simpler in micro-ROS than arrays, which need their memory
set up by hand. `geometry_msgs/Pose` fits the meaning but uses a quaternion for rotation, so
either the browser or the Teensy must convert from roll, pitch and yaw.

## Open questions

- [ ] What voltage and current is the servo supply? The diagram shows a 3.7 V, 1100 mAh
      battery, which looks like a placeholder.
- [ ] Is PCA9685 VCC connected on the real build? The diagram shows it unconnected.
- [ ] Which topic names, message types and units will the UI and firmware share?
- [ ] What language is the web server written in?
- [ ] How long without a command before the Teensy stops, and does it hold or go home?
- [ ] How does each kinematics angle map to a servo angle? See below.
- [ ] Does memory hold up with rosbridge and the agent both running?

## Kinematics facts

From [`stewart_inverse-kinematics.ipynb`](../stewart_inverse-kinematics.ipynb), re-run
separately on 2026-12-26. Use these to check the C++ port.

- Leg 110 mm, horn 30 mm. Home height is 100.63 mm, and all six legs agree on it.
- At home every angle is 0, meaning the horns are horizontal. This is not servo angle 0.
- `z = +20 mm` gives 37.5 degrees on all six.
- `roll = +10 degrees` gives 17.3, 17.3, -6.2, -12.3, -12.3, -6.2 for legs 1 to 6.
- Rotation order is `Rz(yaw) * Ry(pitch) * Rx(roll)`. `z` is measured from home height.

Reach along one axis at a time, with horn angles kept within 90 degrees of horizontal:

| Axis | Minimum | Maximum |
| --- | --- | --- |
| x | -55 mm | +55 mm |
| y | -63 mm | +52.5 mm |
| z | -25 mm | +34.5 mm |
| roll | -29 deg | +37 deg |
| pitch | -31.5 deg | +31.5 deg |
| yaw | -57.5 deg | +57.5 deg |

These are not safe limits. They ignore collisions, ball joint limits and real servo travel,
and combined moves reach less. Start the UI with much smaller limits.

## Firmware notes

State of `stewart-teensy` as of 2026-12-26. It takes one angle over USB serial and sends it
to all six servos. It has no micro-ROS or kinematics yet.

- A blank or non-numeric line is read as 0 and moves all servos to 0 degrees.
- Startup sets the angles to 90 in memory but never sends them, so nothing moves until the
  first command.
- The angle mapping needs measuring. `constants.h` maps 0 to 180 degrees onto 500 to 2000 us,
  but its comment says 2500 us is the real maximum, at about 250 degrees.
- The horns alternate in direction around the base, so some servos will probably need their
  angle reversed. Each one also needs its own centre offset.
- The only limit is 0 to 180 degrees per servo. Nothing checks whether a pose is reachable.
- Angles are whole degrees, which will make small movements coarse.
- The `PID` class is not used. Hobby servos give no position feedback, so it has nothing to
  act on without an added sensor.

## Leftovers to clean up

- `.gitmodules` lists a Pico SDK submodule that no longer exists in the repo.
- `code/micro_ros_raspberrypi_pico_sdk-6.0.0.zip` and `code/pico-code/` are for the Pico, which
  is not being used.
