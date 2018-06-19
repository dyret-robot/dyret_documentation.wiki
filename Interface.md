The main interface to `DyRET` is described in the messages and services found in [`dyret_common`](https://github.com/dyret-robot/dyret_common). This document will try to describe the main messages and services that are supported and also detail how we envision extensions to this model (specifically additional sensors).

## Input
The main input to `DyRET` is the [`Pose.msg`](https://github.com/dyret-robot/dyret_common/blob/next/msg/Pose.msg) which is available on the topic `/dyret/command`. The message looks like this:

```yaml
# Joint pose
std_msgs/Header header
# There are 12 revolute joints that have to be
# specified. Valid messages contains either 0 or 12 revolute angles
float32[] revolute
# For prismatic we allow either 0, 2 or 8 values, either
# specifying all joints or 1 for top extension and one
# for bottom extension for all legs
float32[] prismatic
```

This message describe the full pose that is desired for `DyRET` with some useful omissions if desired. As noted in the comments, for `revolute` we expect either `0` or `12` values, where each index specifies the joint according to [this description](https://github.com/dyret-robot/dyret_documentation/wiki/Leg-Configuration#revolute-joints). The same is true for prismatic joints, however, here we handle `0`, `2` or `8` values. A message containing `2` values would be interpreted as a change for all upper and lower prismatic joints, in accordance with [this description](https://github.com/dyret-robot/dyret_documentation/wiki/Leg-Configuration#prismatic-joints).

For most use-cases one would either fill in `revolute` _or_ `prismatic` to impose a walking gait or a change in morphology respectively, yet filling in both is also valid. As one would expect the newest message will be the one to take effect, however, if a value is not specified then the old value will still be the current set-point.

Handling errors in the `Pose.msg` is implementation specific, but you should at least see a warning if an implementation is not able to interpret your input. For now it is up to each implementation if the rest of the message is honoured if an error occurs.

## Output
The main output of `DyRET` is found in [`State.msg`](https://github.com/dyret-robot/dyret_common/blob/next/msg/State.msg). This message is a combination of [`RevoluteState.msg`](https://github.com/dyret-robot/dyret_common/blob/next/msg/RevoluteState.msg) and [`PrismaticState.msg`](https://github.com/dyret-robot/dyret_common/blob/next/msg/PrismaticState.msg) containing a list of each. One thing to note about the `State.msg` is that it will always contain `12` revolute state items and `8` prismatic state items (this is guaranteed by ROS and an error if an implementation does not fill the whole message). This is in contrast to the `Pose.msg` where the size of the two lists are kept unspecified.

Each implementation will output `State.msg` at regular intervals (real-world as quickly as servos allow and simulation can be configured) on the topic `/dyret/state`.

An example output from simulation is given below (note that we have removed all but one revolute and prismatic state):
```yaml
---
header: 
  seq: 343
  stamp: 
    secs: 7
    nsecs:  68000000
  frame_id: ''
revolute: 
  - 
    position: 0.179866015911
    velocity: -0.0163880866021
    current: 0.135681331158
    voltage: 0.0
    temperature: 0.0
    set_point: 0.180000007153
    status: 0
...
prismatic: 
  - 
    position: 0.00269765988924
    set_point: 0.0
...
```

In the message above we can see that each revolute joint gives quite detailed output (reflecting the actual information available in the real-world), it is important to note the `status` flag which describes any errors that may occur. The prismatic joints are simpler and supports only current position and desired set-point.

### `Status`
The `status` field of revolute joints can take any of the following states (again, reflecting real-world status):

```
uint8 STATUS_NOERROR       = 0
uint8 STATUS_INSTRUCTION   = 1
uint8 STATUS_OVERLOAD      = 2
uint8 STATUS_CHECKSUM      = 3
uint8 STATUS_RANGE         = 4
uint8 STATUS_OVERHEATING   = 5
uint8 STATUS_ANGLE_LIMIT   = 6
uint8 STATUS_INPUT_VOLTAGE = 7
```

## Configuration
To change parameters on one or more servos, both hardware and simulation, expose a service on `/dyret/configuration` which can be utilized to change individual servo configurations.

The [`Configure.srv`](https://github.com/dyret-robot/dyret_common/blob/next/srv/Configure.srv) shows the operation of the service which mostly consist of separate configuration items for each type of joint and the errors that can be returned (we recommend printing the `message` field if something goes wrong for a human-readable message).

### Changing parameters
To change parameters related to revolute joints use the [`RevoluteConfig.msg`](https://github.com/dyret-robot/dyret_common/blob/next/msg/RevoluteConfig.msg). For each service call only one type can change and each `id` specified must have an accompanying `parameters` index even if all `id`s changed will get the same value (e.g. when changing speed for servo `2` and `3` the `parameters` vector must contain two values `[speed_for_servo_2, speed_for_servo_3]` even if `speed_for_servo_2 == speed_for_servo_3`).

To change parameters related to prismatic joints use the [`PrismaticConfig.msg`](https://github.com/dyret-robot/dyret_common/blob/next/msg/PrismaticConfig.msg) part of the `Configuration.msg`. As with the revolute configuration, each `id` specified must have a unique `parameters` index associated with it.

## Sensors
All sensors connected to `DyRET` is expected to publish values under `/dyret/sensor/name`. Currently there is only one such sensor guaranteed to be present, the [IMU](https://en.wikipedia.org/wiki/Inertial_measurement_unit) sensor.

### IMU
The IMU sensor publishes [`sensor_msgs/IMU`](https://docs.ros.org/api/sensor_msgs/html/msg/Imu.html) on the topic `/dyret/sensor/imu`. In hardware the sensor is an [xsense MTi-10](https://www.xsens.com/products/mti-10-series/).

### Pose
Currently we have partial support for getting the true [`geometry_msgs/Pose`](https://docs.ros.org/api/geometry_msgs/html/msg/Pose.html) for the robot. The message is published to `/dyret/sensor/pose` and is effectively always available in simulation, but requires motion-capture for true real-world values. For this reason we recommend utilizing `/dyret/sensor/pose` as a truth in simulation, but not depend on it for control values.

### Foot contact
The `URDF` description of `DyRET` also supports adding foot contact sensors on all legs. This capability is disabled by default, but can be activated by utilizing the `contact_enabled` flag in [`dyret_gazebo`](https://github.com/dyret-robot/dyret_simulation/tree/master/dyret_gazebo/launch) launch files. This capability exposes four contact sensors, one for each leg, which publishes [`gazebo_msgs/ContactStates`](https://docs.ros.org/kinetic/api/gazebo_msgs/html/msg/ContactsState.html) on `/dyret/sensor/contact/[fl, fr, br, bl]`. Currently these sensors are highly connected to Gazebo and will most likely change in the future to a more generalized interface (reflecting real-world sensors). For more information about this "sensor" see the [Gazebo reference](http://gazebosim.org/tutorials?tut=ros_gzplugins&cat=connect_ros#Bumper) or the [ROS implementation](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/kinetic-devel/gazebo_plugins/src/gazebo_ros_bumper.cpp).