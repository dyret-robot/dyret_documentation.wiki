This tutorial will take you through the first steps of using the DyRET robot in the real world. `dyret_controller` is used for this tutorial, but any controller can be used in its place.

## Setup the software

### Setting up a workspace
The first thing to do is to copy `dyret_common`, `dyret_controller`, and `dyret_hardware` into your workspace.

```bash
$ cd /path/to/your/workspace/src/
$ git clone https://github.com/dyret-robot/dyret_common.git
$ git clone https://github.com/dyret-robot/dyret_controller.git
$ git clone https://github.com/dyret-robot/dyret_hardware.git
```
### Build
To build run `catkin_make -j1` or `catkin build` in your workspace.

```bash
$ cd /path/to/your/workspace/
$ catkin build
```
### Add your user to the dialout group
```bash
$ sudo adduser $USER dialout
```
### Setup UDEV rules
To give the proper name to your USB devices, please copy the supplied UDEV rules file from dyret_hardware into the correct folder on your computer. For ubuntu:
```bash
$ sudo cp /path/to/your/workspace/src/dyret_hardware/install/dyret-usb-connections.rules /etc/udev/rules.d/
```
The computer might need a reboot to apply these settings.
## Run the robot
Connect the robot to power (12-14.8V) and connect all USB cables.

### Make sure the USB rules are working:
```bash
$ ls /dev/* | grep "dyretImu\|actuatorBoard\|usb2Dynamixel" -i
/dev/actuatorBoard
/dev/dyretImu
/dev/usb2dynamixel
```
If you do not get any results, make sure the cables are connected and that the rules file is installed properly.

### Run the hardware interface
Remember to `source devel/setup.bash`.

```bash
$ roslaunch dyret_hardware standalone.launch
```

The robot is now ready to receive commands from a controller. We will be using the `dyret_controller` package.

### Run the controller
```bash
$ roslaunch dyret_controller fullController.launch
```
This runs the `dyret_controller` package, and the robot should now move slowly into its restpose.

### Using remotes
Details on persistent key mappings in ubuntu for a remote can be found here: https://askubuntu.com/questions/749660/how-persistently-remap-keys-in-ubuntu-16-04

We are currently using the following for our remote:
```
xmodmap -e "keycode 112 = r"
xmodmap -e "keycode 117 = Return"
```