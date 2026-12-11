# robot_action_interfaces

Shared goal, result, and feedback types for robot-specific operations.
`RaiseArms` uses the same robot indices as Dig and Dump (Bruno 0, Frontloader
1, Ground Drum 2). The goal sets a common normalized `height` for both arms,
from 0 (fully lowered) to 1 (fully raised, the default). Feedback reports each
arm's extension separately on the opposite scale. A height of 1 targets an
extension of 0. ROSIDL generates the types used by action clients and servers.

`EmptyDrums` takes Bruno's index (0), front and back drum selections, a duration
in seconds, and a positive normalized speed (default 1.0). Its result reports
success and its feedback reports the current phase.

`Spin` takes an angle in radians. Set `index: 0` for a relative turn or
`index: 1` for an absolute yaw target. The worker configures the turn speed.
For absolute goals, set `frame_id`
to the target frame or leave it empty to use the worker's odometry frame.
Absolute turns take the shortest path. Feedback and results report
the measured yaw change so a mission can calculate a return turn. Its outcome
is `SUCCEEDED`, `CANCELED`, `TIMED_OUT`, `STALLED`, `ODOMETRY_LOST`, or
`FRAME_UNAVAILABLE`.

`DriveStraight` takes a signed `distance` in meters along the initial heading.
Positive values drive forward and negative values drive in reverse. Leave
`target_y_frame` empty to drive that distance. Set it to a frame such as
`map` to stop at `target_y` in meters in that frame. In this mode the sign of
`distance` selects direction and its magnitude limits travel. Reaching the
limit before the target reports `DISTANCE_LIMIT`. Feedback and results
report signed `traveled_distance` in both modes.

From the root of the ROS 2 Jazzy workspace:

```bash
colcon build --packages-select robot_action_interfaces
source install/local_setup.bash
ros2 interface show robot_action_interfaces/action/RaiseArms
ros2 interface show robot_action_interfaces/action/DriveStraight
```

The command should print the goal, result, and feedback fields. It requires
the Jazzy environment and works without Gazebo or hardware.
