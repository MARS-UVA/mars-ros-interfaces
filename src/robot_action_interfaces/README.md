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

## Navigation regions

`NavigateToRegion` pairs a `geometry_msgs/PoseStamped` target with a
`GoalTolerance` supplied by the caller. The X and Y limits are measured in
meters along the axes of `target_pose.header.frame_id`. Both absolute errors
must be within their respective limits. Rotating the target leaves the
rectangle aligned with the same frame.

For example, this goal allows 15 cm of X error and 50 cm of Y error in
`map`, with any final heading.

```yaml
target_pose:
  header: {frame_id: map}
  pose:
    position: {x: 5.38, y: 2.30}
    orientation: {w: 1.0}
tolerance: {x: 0.15, y: 0.50, require_heading: false}
```

Set `require_heading` to true and supply `yaw` in radians to bound the
shortest angular difference from the target heading. Feedback reports
`current_pose` in the target frame. The result contains `success` and
`outcome`. This package defines the types only and starts no action server.

## Verify generated interfaces

Run these commands from the root of a sourced ROS 2 Jazzy workspace.

```bash
colcon build --symlink-install --packages-select robot_action_interfaces
source install/local_setup.bash
ros2 interface show robot_action_interfaces/msg/GoalTolerance
ros2 interface show robot_action_interfaces/action/NavigateToRegion
ros2 interface show robot_action_interfaces/action/RaiseArms
ros2 interface show robot_action_interfaces/action/DriveStraight
```

Check that the navigation goal includes `target_pose` and a nested `tolerance`
with `x`, `y`, `yaw`, and `require_heading` fields. These checks work without
Gazebo or hardware.
