To understand the current hardware state of `DyRET` we have integrated support for [`diagnostics`](https://wiki.ros.org/diagnostics) in version `0.3.0` of [`dyret_hardware`](https://github.com/dyret-robot/dyret_hardware).

By default `DyRET` will output status data on the `/diagnostic` topic. To further aid users we have also created a small `diagnostic_aggregator` setup in the `monitor.launch` file. This can be run in addition to the `standalone.launch` file and will aggregate status message and present a nice user interface.

## User interface
The default user interface launched by the `monitor.launch` file is based on [`rqt_robot_monitor`](https://wiki.ros.org/rqt_robot_monitor?distro=melodic). In the status window you should see an entry for `dyret` which can be expanded to show detailed status information about each joint and the publishing rate of the [`~/state` topic](https://github.com/dyret-robot/dyret_documentation/wiki/Interface#output). Double click on any entry under either `Joints` or `State publishing` to view detailed information.

During operation some warnings may be ephemeral (only present some of the time) and can be difficult to spot. To aid this the `rqt_robot_monitor` has a timeline at the bottom (the green squares) which can be clicked to jump to older information. It is therefor important that users watch this timeline for changes in color from time-to-time to catch potential problems.

[![Illustration of robot monitor user interface](https://docs.google.com/drawings/d/e/2PACX-1vRTNBLEkj0Z0zzz1sO-BHeO1LSl-ma42cJ-nZ5Q9kODgZsKH-50IqZ8N6GjR2X8v6-mWqCeMOry_cMS/pub?w=928&h=492)](https://docs.google.com/drawings/d/e/2PACX-1vRTNBLEkj0Z0zzz1sO-BHeO1LSl-ma42cJ-nZ5Q9kODgZsKH-50IqZ8N6GjR2X8v6-mWqCeMOry_cMS/pub?w=1393&h=738)

1. The main window of the user interface
2. The status message for each entry presenting a summary of the state for that element
3. Clickable timeline of events
4. Detailed information shown when clicking an entry in `2.`