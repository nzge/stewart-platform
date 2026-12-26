# Stewart platform software

A small web server on a Raspberry Pi serves a hand-written UI that controls the
Stewart platform. Everything runs on a self-contained travel-router network, with
no internet needed at runtime.

| Folder | Runs on | Contents |
| --- | --- | --- |
| [`web/`](web) | Pi and browser | Web server and UI |
| [`pi/`](pi) | Pi | Setup steps, later ROS launch and startup files |
| [`stewart-teensy/`](stewart-teensy) | Teensy 4.0 | Servo firmware |
| [`pico-code/`](pico-code) | Pico 2 | Unused PlatformIO template |

The reasons behind this design, rejected options and open questions are in
[DECISIONS.md](DECISIONS.md).

The web app is being built from first principles: no frontend framework, no build
step, and the code is written by hand. AI is for guidance and debugging help.

## Architecture

```
Browser (phone/laptop, on the travel router's network)
   |  HTTP       loads the page
   |  WebSocket  JSON messages, port 9090
   v
Raspberry Pi Zero 2 W (on the router's 2.4 GHz Wi-Fi)
   |- web server       serves static HTML/CSS/JS
   |- rosbridge        WebSocket <-> ROS 2 topics
   `- micro-ROS agent  ROS 2 topics <-> Teensy
   |
   |  USB serial (see "Teensy link")
   v
Teensy 4.0
   |- micro-ROS client  receives the target pose
   |- inverse kinematics  pose -> 6 servo angles (planned)
   `- PCA9685 over I2C  -> 6x MG996R servos
```

## Constraints

- **Teensy link.** The Teensy 4.0 has no Ethernet or Wi-Fi, and micro-ROS supports
  only serial on it. It plugs into the Pi by USB. Putting the Teensy itself on the
  router's network needs a Teensy 4.1 with an Ethernet jack.
- **ROS 2 Jazzy everywhere.** It needs 64-bit Ubuntu 24.04 on the Pi, or Docker on
  64-bit Raspberry Pi OS. `micro_ros_platformio` defaults to Kilted, so set
  `board_microros_distro = jazzy` in the firmware's `platformio.ini`.
- **micro-ROS agent.** It is not in the Jazzy apt packages. Use the prebuilt
  `microros/micro-ros-agent:jazzy` Docker image (it has an arm64 build) rather than
  compiling it on the Pi. rosbridge is available from apt.
- **Memory.** The Zero 2 W has 512 MB of RAM. Run Ubuntu Server without a desktop and
  add a swap file. Not yet measured with rosbridge and the agent both running.
- **Works offline.** No CDN scripts or web fonts: the router has no internet.
- **Fails safe.** The Teensy must check limits and handle lost commands itself, not
  rely on the browser or the Pi to do so. Not implemented yet.

## Wiring changes before connecting USB

The current build follows the [wiring diagram](../wiring/stewart%20schematic_bb.png), which
joins servo power to the Teensy's 5V pin. That pin is also joined to USB power, so do
not connect the Teensy to the Pi or a laptop with the servo supply attached until:

- [ ] The wire from PCA9685 V+ to the Teensy 5V pin is removed (USB powers the Teensy).
- [ ] The ground wire between the Teensy and PCA9685 is still in place.
- [ ] PCA9685 VCC is on the Teensy's 3.3V pin, not 5V and not left unconnected.
- [ ] A multimeter shows no connection between V+ and the Teensy 5V pin.

V+ keeps getting power from the screw terminal. The I2C pins follow VCC, and the Teensy 4.0
is damaged by more than 3.3V on them. If the V+ wire has to stay, the alternative is to cut
the link between the VUSB and VIN pads under the Teensy.

Power up with only USB first, then add servo power with the horns or legs detached in case
the servos jump.

## Build order

- [ ] Fix the wiring (above).
- [ ] Set up the Pi and measure free memory ([`pi/`](pi)).
- [ ] Serve one static HTML page from the Pi and open it on a phone.
- [ ] Write a small WebSocket echo server and client.
- [ ] Connect the page to rosbridge with the browser's built-in `WebSocket`.
- [ ] Blink the Teensy's LED from a ROS topic through micro-ROS.
- [ ] Move one servo from a slider, and stop when commands cease.
- [ ] Measure each servo's angle range, direction and centre.
- [ ] Port the [inverse kinematics](../stewart_inverse-kinematics.ipynb) to C++, check it
      against the notebook, then drive all six servos.
- [ ] Start everything when the Pi boots.
