cmake_minimum_required(VERSION 3.14)
project(interbotix_xsarm_joy)

if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 20)
endif()

if(CMAKE_COMPILER_IS_GNUXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(ament_cmake_python REQUIRED)
find_package(interbotix_xs_msgs REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)

set(ROS_DEPENDENCIES
  ament_index_cpp
  interbotix_xs_msgs
  rclcpp
  sensor_msgs
)

find_package(ament_index_cpp REQUIRED)

add_executable(xsarm_joy src/xsarm_joy.cpp)
target_link_libraries(xsarm_joy
  PRIVATE
  ament_index_cpp::ament_index_cpp
  ${interbotix_xs_msgs_TARGETS}
  rclcpp::rclcpp
  ${sensor_msgs_TARGETS}
)

install(
  TARGETS
    xsarm_joy
  DESTINATION
    lib/${PROJECT_NAME}
)

install(
  PROGRAMS
    scripts/xsarm_robot.py
  DESTINATION
    lib/${PROJECT_NAME}
)
install(
  DIRECTORY
    config
    launch
  DESTINATION
    share/${PROJECT_NAME}/
)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()
