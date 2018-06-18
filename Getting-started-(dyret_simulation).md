This tutorial will take you through the first steps in simulating `DyRET` using [ROS](https://ros.org) and [Gazebo](http://gazebosim.org/). The tutorial will show you how to set up your [workspace](https://wiki.ros.org/catkin/Tutorials/create_a_workspace) and interact with `DyRET`. We will take a quick peak at what `DyRET` publishes with regards to messages and create a simple node to change the morphology in simulation.

This tutorial expects you to be quite familiar with ROS. We advise that you refresh your knowledge, if you don't know or don't remember, concepts such as [workspace](https://wiki.ros.org/catkin/Tutorials/create_a_workspace), [node](https://wiki.ros.org/Nodes) or [publish and subscribe](https://wiki.ros.org/rospy_tutorials/Tutorials/WritingPublisherSubscriber).

## Setting up a workspace
The first thing to do is to copy `dyret_common` and `dyret_simulation` into your workspace.

```bash
$ cd /path/to/your/workspace/src/
$ git clone https://github.com/dyret-robot/dyret_common.git
$ git clone https://github.com/dyret-robot/dyret_simulation.git
```
### Build
To build run `catkin_make -j1` or `catkin build` in your workspace.

```bash
$ cd /path/to/your/workspace/
$ catkin build
```
### Run
Remember to `source devel/setup.bash` and then start Gazebo.

```bash
$ roslaunch dyret_gazebo empty_world.launch
```

Which should result in Gazebo starting with `DyRET` proudly in the middle:
![Gazebo and dyret](https://i.imgur.com/opY8Hgi.png)

## Changing morphology
<img src="https://media.giphy.com/media/LXS1Hdtfy7UYldvPxp/giphy.gif" align="right" width="300" />

Lets now turn to interacting with `DyRET`. To describe this we will together create a small [ROS package](https://wiki.ros.org/Packages) which will listen for `State.msg`s and publish `Pose.msg` to change the morphology.

### Package
Lets start by creating a [new package](https://wiki.ros.org/ROS/Tutorials/CreatingPackage). Navigate to the same workspace as above and execute the following to auto-generate a skeleton package that we will fill out.

```bash
$ catkin_create_pkg dyret_morph rospy dyret_common
```
This should give you a package that depends on `rospy` (because we will create a Python ROS node) and `dyret_common` (because we need access to `DyRET` messages) which should look like the following:

```bash
dyret_morph
├── CMakeLists.txt
├── package.xml
└── src
```

### Node
Next we will create a small `rospy` node that will send morphology commands to the simulated version of `DyRET`. In `src/changer.py` fill in the following

```python
#!/usr/bin/env python

"""
Easily change morphology of DyRET!
"""

from __future__ import print_function
from dyret_common.msg import Pose, State
import rospy


class Changer(object):
    def __init__(self, small, large):
        self._desired = (small, large)
        self._pub = rospy.Publisher(
                '/dyret/command', Pose, queue_size=10)
        self._sub = rospy.Subscriber(
                '/dyret/state', State, self._state)

    def _state(self, state):
        """Servo state callback"""
        if not all([abs(self._desired[0] - j.set_point) < 0.01
                    for j in state.prismatic[::2]]):
                rospy.loginfo_throttle(5, "Waiting for set-point")
        dist = 0.0
        for small_joint in state.prismatic[::2]:
            dist += abs(self._desired[0] - small_joint.position)
        for large_joint in state.prismatic[1::2]:
            dist += abs(self._desired[1] - large_joint.position)
        # Calculate average distance
        dist /= float(len(state.prismatic))
        if dist < 1.0:
            rospy.loginfo("Position reached!")
            rospy.loginfo("Average error: {:.2f}mm".format(dist))
            rospy.signal_shutdown("Position reached")

    def publish(self):
        """Send message to dyret expecting it to change joint values"""
        msg = Pose()
        msg.header.stamp = rospy.Time.now()
        msg.prismatic.extend(self._desired)
        self._pub.publish(msg)
        rospy.loginfo("Published Pose message")


if __name__ == '__main__':
    import sys
    if len(sys.argv) < 3:
        sys.exit("Node requires at least 2 length parameters!")
    # Extract and turn to float arguments:
    small, large = map(float, sys.argv[1:3])
    # Create ROS node
    rospy.init_node('change_morphology', anonymous=True)
    chgr = Changer(small, large)
    try:
        # Sleep to avoid race condition when only publishing once
        rospy.sleep(0.5)
        chgr.publish()
        rospy.spin()
    except rospy.ROSInterruptException:
        pass
```

This simple node listens for state messages from `DyRET` comparing them to the desired state that the user can input. The node will publish a single message asking `DyRET` to change the two extension joints for all legs.

### Running
To run the code ensure that the file is executable (`chmod +x src/changer.py`) and run with
```bash
$ rosrun dyret_morph changer.py 25 0.0
```
Remember that the maximum range for the upper extension joints are `[0, 25.0]` (in mm) and the lower extension joints travels from `[0, 100]mm`.

## `DyRET` input and output
To understand more of what `DyRET` publishes and subscribes to, [see this page](https://github.com/dyret-robot/dyret_documentation/wiki/Interface).

## Simulation caveats
- When using Gazebo and ROS for experiments it is important to know that by default **there is no synchronization**. By that we mean that Gazebo will never stop and wait for your ROS code. Usually this works fine because physics simulation takes more computation than control algorithms, but it is important to always be aware of this fact. This can be solved by creating a custom plugin for Gazebo, but it is not implemented in `dyret_gazebo_plugin`.

## Next steps
Hopefully you will now have an idea of how to proceed with `DyRET` in simulation. Thanks to ROS, controllers you make for simulation should work with the real robot, but remember [the reality gap!](https://link.springer.com/chapter/10.1007/3-540-59496-5_337)

More documentation of simulation with `DyRET`:
- [Changing initial Pose](https://github.com/dyret-robot/dyret_documentation/wiki/Changing-initial-pose-(dyret_simulation))
- [Physics engine parameters](https://github.com/dyret-robot/dyret_documentation/wiki/Environment-(dyret_simulation))