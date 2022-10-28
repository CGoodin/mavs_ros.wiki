The mavs_ros package interfaces the [MAVS](https://www.cavs.msstate.edu/capabilities/mavs.php) AGV simulation library to ROS. Note that mavs_ros is for ROS-1 only. The [mavs-ros2](https://github.com/CGoodin/mavs-ros2) package can be used to interface to ROS-2.

The package implements a [MAVS vehicle node](wiki/mavs_vehicle_node), a [MAVS sensor node](wiki/mavs_sensor_node), and has an [example launch file](wiki/example_launch_file).

The *mavs_ros* package does not provide autonomy algorithms (perception, planning or control), but it can be interfaced with the [NATURE autonomy stack](https://github.com/CGoodin/nature-stack) to get access to these features.