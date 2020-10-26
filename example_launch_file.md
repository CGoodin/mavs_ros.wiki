# Launch File
The example launch file has several parts. The first few lines set the global scene and vehicle args.
```xml
<arg name="scene_file_arg" default="/home/msucavs/mavs/data/scenes/forester_scene_less_trees_simple.json" />
<arg name="vehicle_file_arg" default="/home/msucavs/mavs/data/vehicles/rp3d_vehicles/mrzr4.json" />
```

The next lines remap the autonomy messages from the [avt_341 autonomy package](https://github.com/CGoodin/avt_341) namespace to the mavs_avt namespace.
```xml
<arg name="cmd_vel_topic_arg" default="avt_341/cmd_vel" />
<arg name="point_cloud_topic_arg" default="avt_341/points" />
<arg name="odometry_topic_arg" default="avt_341/odometry" />
```

The following block launches the [vehicle node](wiki/mavs_vehicle_node.md).
```xml
<node name="mavs_avt_vehcicle_node" pkg="mavs_avt_example" type="mavs_avt_vehicle_node" output="screen" required="true" >
  <remap from="mavs_avt/cmd_vel" to="$(arg cmd_vel_topic_arg)"/> 
  <remap from="mavs_avt/odometry" to="$(arg odometry_topic_arg)"/> 
  <param name="rp3d_vehicle_file" value="$(arg vehicle_file_arg)" />
  <param name = "Initial_X_Position" value = "-50.0"/>
  <param name = "Initial_Y_Position" value = "0.0"/>
  <param name = "Initial_Heading" value = "0.0"/>
  <param name="scene_file" value="$(arg scene_file_arg)"/>
  <param name = "soil_strength" value = "250"/> 
  <param name = "surface_type" value = "dry"/>  
</node>
```

The last block launches the sensors node.
```xml
<node name="mavs_avt_sensors_node" pkg="mavs_avt_example" type="mavs_avt_sensors_node" output="screen" required="true" >
  <remap from="mavs_avt/point_cloud2" to="$(arg point_cloud_topic_arg)"/> 
  <param name= "debug_camera" value="true" />
  <param name= "use_lidar" value="true" />
  <param name= "display_lidar" value="true" />
  <param name= "register_lidar" value="true" />
  <param name="rp3d_vehicle_file" value="$(arg vehicle_file_arg)" />
  <param name = "lidar_type" value = "OS1"/>
  <param name="blanking_dist" value="5.0" />
  <param name="scene_file" value="$(arg scene_file_arg)"/>
</node>
```

This launch file can now be included from the [autonomy launch file](https://github.com/CGoodin/avt_341/wiki/launch_file).