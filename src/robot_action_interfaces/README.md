# robot_action_interfaces

Shared goal, result, and feedback types for robot-specific operations.
`RaiseArms` uses the same robot indices as Dig and Dump (Bruno 0, Frontloader
1, Ground Drum 2). The goal also sets a common normalized target for both arms.
Feedback reports each arm's position separately. ROSIDL generates the types
used by action clients and servers.

From the root of the ROS 2 Jazzy workspace:

```bash
colcon build --packages-select robot_action_interfaces
source install/local_setup.bash
ros2 interface show robot_action_interfaces/action/RaiseArms
```

The command should print the goal, result, and feedback fields. It requires
the Jazzy environment and works without Gazebo or hardware.
