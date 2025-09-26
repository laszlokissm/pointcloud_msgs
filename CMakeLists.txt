cmake_minimum_required(VERSION 3.8)
project(pointcloud_msgs)

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
find_package(std_msgs REQUIRED)
find_package(sensor_msgs REQUIRED)

find_package(rosidl_default_generators REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/DetectionMask.msg"
  "msg/DetectionMaskArray.msg"
  DEPENDENCIES std_msgs sensor_msgs
)

ament_package()
