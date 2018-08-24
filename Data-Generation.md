The data_generation branch is designed to generate data in order to train a neural network to predict the location and depth of wagon ruts on new maps. Specifically, it includes files to populate input and output folders, which can then act as the input and output folders for the neural network found at https://github.com/Hbeilinson/costmap_neural_networks. 

In order to use this, clone the data_generation branch, and follow the instructions on the initial setup wiki page. Then place as many maps (in pgm format) and their corresponding yaml files into the data_generation/maps directory as you would like. 

In order to run generate_folder_data.sh, you will need to insert the correct path to your directory in several places within the package. Most of these changes must take place within the file generate_map_data.sh. Change line 5 to change directories into your data_generation directory. Additionally, change the paths in the roslaunch lines to match your path.

Finally, see the "map size" wiki page if your maps are not 200x200 pixels.