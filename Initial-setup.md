This repository contains all of the necessary files to run both Stage and Rviz on seven different maps, with the wagon rut costmap layer and the layers supporting it. In order to set this up, clone the repository into a catkin workspace. (Information on setting up a catkin workspace can be found [here](http://wiki.ros.org/catkin/Tutorials/create_a_workspace)). The package was originally created for ROS kinetic.

The package depends on:
costmap_2d;
dynamic_reconfigure;
pluginlib;
roscpp;
and stage_ros.

Once you clone the repository into a catkin workspace and set up the proper dependencies, you'll have to change a few variables in order to save and reload wagon ruts on a particular map. In both efface_current_pose.cpp and load_old_map.cpp you should change the file paths to be the path to the maps directory within your repository. 

There is a separate launch file for each of the seven maps that have yaml and world files included in the repository. In order to use this package on a new map, add yaml, world, and image files for it to the "world_files" directory and then roslaunch any of the launch files, changing the world_file and map_file parameters to be the appropriate paths. For example, to launch with  
a map called newmap_large, you would use this command:

roslaunch wagon_rut_costmap turtlebot_costmap_nav.launch world_file:="/home/strider/catkin_ws/src/wagon_rut_costmap/world_files/newmap_large.world" map_file:="/home/strider/catkin_ws/src/wagon_rut_costmap/world_files/newmap_large.yaml"

You should do this once with the load_old_map layer disabled (you can disable it by commenting it out in the file global_costmap_params.yaml) before re-launching with the layer enabled.