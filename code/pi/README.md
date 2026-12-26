# Raspberry Pi Zero 2 W setup

These steps follow the official docs but have not been run on the Pi yet. The Pi needs
internet while you do them, but not afterwards.

## Hardware

- **Board:** it must be a Zero 2 W. The original Zero W is 32-bit and cannot run this setup.
  Check with `cat /proc/device-tree/model`.
- **Teensy cable:** use the inner micro-USB port (marked USB, not PWR) with a micro-USB OTG
  adapter, then a data cable to the Teensy. It should appear as `/dev/ttyACM0`.
- **Power:** a steady 5V supply into the PWR port, not shared with the servos.
- **Wi-Fi:** 2.4 GHz only.

## 1. Flash the SD card

Use Raspberry Pi Imager to write Ubuntu Server 24.04 (64-bit). Set the router's 2.4 GHz
Wi-Fi details and enable SSH in the Imager settings.

## 2. Add swap

```bash
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile && echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## 3. Install ROS 2 Jazzy, rosbridge and Docker

Check that the `Suites:` line in `/etc/apt/sources.list.d/ubuntu.sources` includes
`noble-updates` and `noble-backports`. Then add the ROS 2 package source by following
"Enable required repositories" in the
[Jazzy install guide](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html),
and install:

```bash
sudo apt update && sudo apt upgrade -y
```

```bash
sudo apt install -y ros-jazzy-ros-base ros-jazzy-rosbridge-server docker.io
```

## 4. Get the code without the CAD files

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/nzge/stewart-platform
```

```bash
cd stewart-platform && git sparse-checkout set code/web code/pi
```

## 5. Measure memory

Finish the wiring changes in the [design README](../README.md) before plugging in the
Teensy. Then run these in separate terminals:

```bash
source /opt/ros/jazzy/setup.bash && ros2 launch rosbridge_server rosbridge_websocket_launch.xml
```

```bash
sudo docker run -it --rm -v /dev:/dev --privileged --net=host microros/micro-ros-agent:jazzy serial --dev /dev/ttyACM0 -b 115200
```

```bash
free -h
```

As a rule of thumb, "available" above about 100 MB is comfortable. If it is close to zero, or
swap use keeps climbing while commands are being sent, see the Pi section of
[DECISIONS.md](../DECISIONS.md).

The agent will not show a connected Teensy until the firmware includes micro-ROS.

rosbridge has no login, so anyone on the network can move the platform. Keep port 9090 on
the travel router's network and do not expose it to the internet.
