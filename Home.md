Welcome to the wagon_rut_costmap wiki!

Here you can find information about how to use the wagon rut costmap package with the ROS move_base package, as well as some of the package's idiosyncrasies and where to look to resolve them.

The wagon rut costmap layer is a plugin for the ROS move_base package. It can be added as a layer to the global costmap. When included (along with its helper layers, load_old_map and compress_costs) it decreases the cost on the costmap wherever the robot drives. This means that over time robots will learn to prefer paths that they have already driven on. The goal of this costmap layer is to allow humans to drive robots on maps along the paths that fit the most seamlessly into the human environment, and then expect the robots to "remember" these paths. 

This has advantages on individual maps, but is also an initial step in the ultimate goal of teaching robots holistic human driving styles. Through making robot navigation more human-like we can integrate robots more easily into daily life.