A shared understanding of `DyRET` is important in order for messages and services to work predictably across different project. In this document we will detail how the legs and servos are numbered along with some limits so that users can ensure they are limiting their output to the correct range. The values are extracted from the hardware implementation and are enforced on the simulation in the same way.

## Revolute joints
The legs of `DyRET` are arranged as follows:

<img src="https://docs.google.com/drawings/d/e/2PACX-1vRdREscHbLsAwSaWp2swdbqpGYsQFcEsjvYjMRXbluQLDQTKcbNB0pQzQ8v_Vs1i54nBBwQpu9taEYA/pub?w=927&amp;h=518">

On the left we see the top down view, where the legs are arranged from `0` to `3` going clockwise. In other words, the front left leg is `0`, front right is `1`, back right is `2` and back left is `3`. On the right we can see that individual _revolute_ joints are marked from `0` to `2`.

Messages that interact with the robot follows this convention only laid out in a single contiguous array, e.g. [`Pose.msg`](https://github.com/dyret-robot/dyret_common/blob/next/msg/Pose.msg). That means that to address the front left leg and the joint in the middle of the leg (joint 1) one would use `revolute[1]`. To address the same servo in the back right leg one would use `revolute[7]`. The calculation is `leg_number * 3 + joint_number`, where `3` signifies the number of joints per leg.

### Direction
To keep the hardware simple all joints are oriented in the same frame of reference. This means that all joints rotate in the same frame so that we can easily interpret what a rotation value means. For all joint `0` positive rotation is out to the left according to the left image above. This means that joint `0` of the right legs are rotates inwards (under the robot) with a positive value and out from the body with a negative value. For the other revolute joints positive direction is backwards on the left image. So joint `1` of leg `0` moves back under the body if we send it a positive value and out in-front of `DyRET` if we send a negative value. 

### Limits
To avoid total destruction in hardware the revolute joints are limited to `[-PI/2, PI/2]`. This is a hardware set limit, but we implore users to implement similar limitations in controllers to avoid stressing the limits of the joints. Values outside this range is discarded with a warning to the user.

## Prismatic joints
The prismatic joints are laid out as follows:

<img src="https://docs.google.com/drawings/d/e/2PACX-1vS0k3GdW_76RTx9To1RYGfCzfWkGt2Acp_Ej-ySWoVrKpSZ3ELK0SojumDe2vQ8IidsQl5mqM73gvfe/pub?w=545&amp;h=689">

On the left we see the numbering arrangement for the prismatic joints. The legs follow the same arrangement as revolute joints and the only change is in the number of prismatic joints compared to revolute. To calculate the single dimension index of a prismatic joint use `leg_number * 2 + joint_number`. On the right we have illustrated the maximum extension of both joints.

The interface to the prismatic joints are slightly different compared to revolute joints. For revolute we require all joints to be present to change a single angle, for prismatic we also support an array of length two. If the [`Pose.msg [prismatic]`](https://github.com/dyret-robot/dyret_common/blob/next/msg/Pose.msg) is sent with only two arguments then simulation and hardware will interpret that as a command to change all prismatic joints, all joint `0` will be set to the first value and all joint `1` will be set to the second value. 

### Limits
The limits of the prismatic joints are set to `25 mm` for all joint `0` and `100 mm` for all joint `1`. Any value between that is accepted and anything above is ignored with a warning.