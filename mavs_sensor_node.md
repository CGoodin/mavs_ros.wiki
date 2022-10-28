# Sensor Node
The sensor node simulates a vehicle-mounted lidar.

## Subuscribed Topics
* *mavs_ros/odometry_true* ([nav_msgs/Odometry](http://docs.ros.org/en/kinetic/api/nav_msgs/html/msg/Odometry.html)) The "true" state of the vehicle, as calculated by the vehicle dynamics simulation.

## Published Topics
* *mavs_ros/point_cloud2* ([sensor_msgs/PointCloud2](http://docs.ros.org/en/kinetic/api/sensor_msgs/html/msg/PointCloud2.html)) The measured point cloud from one revolution of the sensor.

## Parameters
* *~scene_file* (string, default: "/home/msucavs/mavs/data/scenes/forester_scene_less_trees_simple.json") Full path to the MAVS scene to load.
* *~rain_rate* (double, default: "0.0") The simulated rain rate in mm/h.
* *~display_lidar* (bool, default: true) Set to true to display the point cloud in an X-window during the simulation.
* *~use_lidar* (bool, default: "true") Set to true to turn the lidar on.
* *~register_lidar* (bool, default: true) If "true", the lidar point cloud will be automatically registered to world coordinates. If "false", it will be published in sensor coordinates.
* *~rp3d_vehicle_file* (string, default: "/home/msucavs/mavs/data/vehicles/rp3d_vehicles/mrzr4.json") The MAVS Vehicle file to load - for rendering only in the sensor node.
* *~lidar_type* (string, default: "OS1") The lidar type may be "OS1", "OS1", "M8", "HDLE32E", "HDL64E", or "VLP16".
* *~blanking_dist* (double, default: 5.0) The smallest range of the lidar to consider. Can be used to discard points that return from the vehicle.
