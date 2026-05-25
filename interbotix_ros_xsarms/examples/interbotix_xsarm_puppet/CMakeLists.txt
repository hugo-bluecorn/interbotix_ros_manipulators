cmake_minimum_required(VERSION 3.14)
project(interbotix_xsarm_puppet)

if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 20)
endif()

if(CMAKE_COMPILER_IS_GNUXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(interbotix_xs_msgs REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)

set(ROS_DEPENDENCIES
  interbotix_xs_msgs
  rclcpp
  sensor_msgs
)

include_directories(
  include
)

add_executable(xsarm_puppet src/xsarm_puppet.cpp)
target_link_libraries(xsarm_puppet
  PRIVATE
  ${interbotix_xs_msgs_TARGETS}
  rclcpp::rclcpp
  ${sensor_msgs_TARGETS}
)

add_executable(xsarm_puppet_single src/xsarm_puppet_single.cpp)
target_link_libraries(xsarm_puppet_single
  PRIVATE
  ${interbotix_xs_msgs_TARGETS}
  rclcpp::rclcpp
  ${sensor_msgs_TARGETS}
)

install(
  TARGETS
    xsarm_puppet
    xsarm_puppet_single
  DESTINATION
    lib/${PROJECT_NAME}
)

install(
  DIRECTORY
    bag
    config
    launch
    rviz
  DESTINATION
    share/${PROJECT_NAME}/
)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()
