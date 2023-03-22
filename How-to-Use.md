#### First Steps
* Can view the private plugin repository here if you're added as a contributor: https://github.com/Motive-ROS2/Motive-Plugin
* If using Jetmax robots, can find ros2 packages for it here: https://github.com/Motive-ROS2/Jetson-Ros2-Packages
* Clone the plugin repository into the "src/" directory of an existing ROS2 workspace.
* Add the NatNet library (libNatNet.so) to the path by placing it in "/lib" and "/usr/local/lib". 
* Navigate to the ROS2 workspace and build using Colcon.
* The plugin can be launched as an independent node using ```ros2 launch optitrack_plugin launch.py```.
* Communication with the plugin can be done using the optitrack_interfaces OptiTrackService over the /NatNet/Command topic.
* For any connection to be made, Motive must be running on the same subnet as the device running the plugin.
* If there are any issues with motive or the OptiTrack cameras, reach out through https://optitrack.com/support/

#### Basic Initialization
* Run the plugin
* Run Motive
* Send a connect command to the plugin using the ip and connection_type that match the settings in Motive
* Send a start_publishing command to the plugin
* Monitor the /Motive/FrameData topic to observe the data appearing in ROS