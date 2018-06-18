For simulation experiments setting the initial pose can be an important task. To support arbitrary initial poses the launch files in [`dyret_gazebo`](https://github.com/dyret-robot/dyret_simulation/tree/master/dyret_gazebo) supports loading poses from [YAML](https://wiki.ros.org/ROS/YAMLCommandLine). Additionally setting pose parameters can be used to reset `DyRET` to the correct initial position after a fall or when starting a new iteration.

## Launching with initial Pose
Both the [`empty_world.launch`](https://github.com/dyret-robot/dyret_simulation/blob/master/dyret_gazebo/launch/empty_world.launch) and [`spawn_dyret.launch`](https://github.com/dyret-robot/dyret_simulation/blob/master/dyret_gazebo/launch/spawn_dyret.launch) supports loading the initial Pose from YAML as follows.

```xml
<launch>
    ...
    <arg name="posed" default="true" doc="Should initial spawn be posed?" />
    <arg name="pose" default="$(find dyret_gazebo)/cfg/default_pose.yaml"
        doc="YAML configuration laying out default pose" />
    <arg name="spawn_height" default="0.4" doc="Height of dyret when spawned" />
    ...
</launch>
```
The first argument, `posed`, determines if `DyRET` should get an initial pose or not. `pose` refers to the YAML file that will be loaded, which contains the initial pose. Lastly, `spawn_height`, represents the height that `DyRET` will be spawned with which can be useful to avoid large initial drops. The simplest way to find the correct `spawn_height` is to experiment using `roslaunch empty_world.launch paused:=true` to see if the height is acceptable.

> When using `paused:=true` it can happen that the pose is not applied right away. This is because the physics
> engine has not run yet. In the Gazebo user interface there is a button which will step the physics engine,
> stepping the physics engine one time should be enough to reveal the desired pose.

### YAML Pose
By default the pose in `$(find dyret_gazebo)/cfg/default_pose.yaml` is loaded. For most purposes that should be a good default, but if not an identical file can be used.

```yaml
dyret:
        fl_joint0: 0.18
        fr_joint0: -0.18
        bl_joint0: 0.18
        br_joint0: -0.18

        fl_joint1: 0.71
        fr_joint1: 0.71
        bl_joint1: -0.71
        br_joint1: -0.71

        fl_joint2: -1.2
        fr_joint2: -1.2
        bl_joint2: 1.2
        br_joint2: 1.2
```
The YAML pose must include `dyret:` so that the pose is loaded into `dyret` [namespace](https://wiki.ros.org/Parameter%20Server#Private_Parameters). Then comes any number of [joints](https://github.com/dyret-robot/dyret_common/blob/next/include/dyret_common/joints.h). You can specify all joints or some joints, *if a joint is not specified it will get `0.0` as default*.

## Resetting back to initial Pose
During simulation it can sometimes be necessary to reset `DyRET` to a known good state. This can be done by resetting model poses in Gazebo using the [`/gazebo/reset_world`](http://gazebosim.org/tutorials?tut=ros_comm&cat=connect_ros#Services:Simulationcontrol) and `/dyret/simulation/reset` services. The first will reset Gazebo (not time!) and the second will reset `DyRET` and all internal controllers. When resetting, `DyRET` will utilize the same parameters as for the initial pose.

The service `/dyret/simulation/reset` expects a [`std_srvs/SetBool`](https://docs.ros.org/api/std_srvs/html/srv/SetBool.html) message where the `data` element determines if prismatic joints are reset or not. Usually `data` should be set to `true`.

### Changing reset pose
If desired the initial pose can be changed after simulation has started. This is supported by overloading the parameters loaded from the YAML file above. Since parameters loaded from YAML are placed on the parameter server as any other parameters one can simply change parameters (in [`rospy`](https://wiki.ros.org/rospy_tutorials/Tutorials/Parameters) or [`roscpp`](https://wiki.ros.org/roscpp/Overview/Parameter%20Server)) for `/dyret/joint_name_here` and that will be loaded at reset.

So, to change value for `fl_joint2` call
```python
# ... More code above
rospy.set_param('/dyret/fl_joint2', 0.2)
# ... Continue with simulation
# Do not forget to reset for the change to affect DyRET!
```