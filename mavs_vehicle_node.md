# Vehicle Node
The vehicle node simulates a vehicle using the [MAVS RP3D vehicle model](https://gitlab.com/cgoodin/msu-autonomous-vehicle-simulator/-/wikis/Vehicles/MavsVehicles). The node also simulates a virtual [RTK sensor](https://www.swiftnav.com/piksi-multi) for localization of the vehicle.

## Subuscribed Topics
* *mavs_avt/cmd_vel* ([geometry_msgs/Twist](http://docs.ros.org/en/kinetic/api/geometry_msgs/html/msg/Twist.html)) Driving command for the vehicle. 
  * throttle = *cmd_vel.linear.x*
  * braking = *cmd_vel.linear.y*
  * steering = *cmd_vel.angular.z*

## Published Topics
* *mavs_avt/odometry_true* ([nav_msgs/Odometry](http://docs.ros.org/en/kinetic/api/nav_msgs/html/msg/Odometry.html)) The "true" state of the vehicle, as calculated by the vehicle dynamics simulation.
* *mavs_avt/odometry* ([nav_msgs/Odometry](http://docs.ros.org/en/kinetic/api/nav_msgs/html/msg/Odometry.html)) The vehicle odometry, as measured by the [RTK sensor](https://www.swiftnav.com/piksi-multi) on the vehicle.
* *clock* ([rosgraph_msgs/clock])(http://docs.ros.org/en/api/rosgraph_msgs/html/msg/Clock.html) If the global parameter *use_sim_time* is true, the vehicle node will publish the clock update at 100 Hz.

## Parameters
* *~scene_file* (string, default: "/home/msucavs/mavs/data/scenes/forester_scene_less_trees_simple.json") Full path to the MAVS scene to load.
* *~rp3d_vehicle_file* (string, default: "/home/msucavs/mavs/data/vehicles/rp3d_vehicles/mrzr4.json") The MAVS Vehicle file to load.
* *~soil_strength* (double, default: 250.0) The desired cone-index of the soil.
* *~surface_type* (string, default: "dry") Soil type may be "clay", "sand", or "dry", which denotes dry pavement.
* *~debug_camera* (bool, default: "false") Set to true to turn on a rendering of the simulation for debugging purposes.
* *~Initial_X_Position* (double, default: -50.0) The initial x-position of the vehicle in local ENU.
* *~Initial_Y_Position* (double, default: 0.0) The initial y-position of the vehicle in local ENU.
* *~Initial_Heading* (double, default: 0.0) The initial heading of the vehicle, in radians north of east.
