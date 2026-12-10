cmake_minimum_required(VERSION 3.8)
project(robot_action_interfaces)

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "action/DriveStraight.action"
  "action/EmptyDrums.action"
  "action/RaiseArms.action"
  "action/Spin.action"
)

ament_export_dependencies(rosidl_default_runtime)
ament_package()
