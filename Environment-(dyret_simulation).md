One central element of simulation is the environment. In Gazebo the environment is defined in a [`.world` file](http://gazebosim.org/tutorials?cat=build_world). This file is a regular [`SDF`](http://sdformat.org/spec?ver=1.6&elem=world) file and can be loaded by pointing `world` in the launch file [`empty_world.launch`](https://github.com/dyret-robot/dyret_simulation/blob/master/dyret_gazebo/launch/empty_world.launch) at the desired `.world` to load.

```bash
$ roslaunch dyret_gazebo empty_world.launch world:=/path/to/my_world.world
```

There are many ready-made elements that can be added to a world so we recommend going through the [Gazebo tutorial](http://gazebosim.org/tutorials?cat=build_world) for inspiration. Below we will explain a few key concepts that might be valuable when performing experiments with `DyRET`.

## Configure the physics engine
Any experiment dealing with Gazebo will at some point need to look at the settings for the physics engine. The full parameter description is detailed [here](http://sdformat.org/spec?ver=1.6&elem=physics), but the most important elements are described below.

```xml
<physics type="ode">
    <max_step_size>0.001</max_step_size>
    <real_time_factor>1</real_time_factor>
    <real_time_update_rate>1000</real_time_update_rate>
    <ode>
      <solver>
        <type>quick</type>
        <iters>50</iters>
        <sor>1.4</sor>
      </solver>
      <constraints>
        <cfm>0</cfm>
        <erp>1</erp>
        <contact_max_correcting_vel>0</contact_max_correcting_vel>
        <contact_surface_layer>0</contact_surface_layer>
      </constraints>
    </ode>
</physics>
```

The first thing to note is the `type="ode"`. This defines which physics engine to utilize. Gazebo is mainly developed with `ODE` in mind so before changing physics engine, make sure that everything needed is supported.

> NOTE: When using Gazebo and ROS changing `type="ode"` might not be enough for physics engine to be affected. Gazebo
> also comes with a command-line argument `--physics` which might also have to be updated for the change to take 
> effect.

The next thing that user will want to change is `<max_step_size>`, `<real_time_factor>` and `<real_time_update_rate>`. These parameters control how fast simulation is performed and how many steps are performed per simulated second. `<max_step_size>` controls how many steps are performed per simulated seconds. `<real_time_update_rate>` controls the number of simulated seconds to perform per real-world second (set it to `0` to have the physics engine run as quick as possible). Lastly, `<real_time_factor>` is a sort of sanity check for the two others (and can be omitted most of the time).

The last piece of the puzzle is `<solver>` this element describes how each step of the simulation should be handled. `<type>` should for the most part just be `quick`, while `<iters>` is the main parameter to change. `<iters>` describes how many iterations of the physics engine should be performed per simulation tick (related to `<max_step_size>` above). The higher the number is the more "realistic" the simulation becomes, at the prize of performance.

> The `<iters>` default value seems to be a good value for experiments and gives both realistic results and quick 
> enough performance that it should not be changed.

The rest of the elements in `<physics>` are for advance usage and a description can be found [here](http://sdformat.org/spec?ver=1.6&elem=physics).

## Useful worlds
### Quick
The following `world` definition will create an empty world with a ground plane which will be simulated as quickly as the physics engine is capable of.
```xml
<?xml version="1.0" ?>
<sdf version="1.5">
  <world name="default">
    <include>
      <uri>model://ground_plane</uri>
    </include>
    <include>
      <uri>model://sun</uri>
    </include>
    <physics type="ode">
      <gravity>0 0 -9.81</gravity>
      <max_step_size>0.001</max_step_size>
      <real_time_update_rate>0.0</real_time_update_rate>
    </physics>
  </world>
</sdf>
```
Store this as `quick.world` and test it together with `DyRET` by launching:
```bash
$ roslaunch dyret_gazebo empty_world.launch world:=quick.world
```