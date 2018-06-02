### [Создание Workspace](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment):  
`mkdir -p ~/catkin_ws/src`  
`cd ~/catkin_ws/`  
`catkin_make`  
`source devel/setup.bash`  
`echo $ROS_PACKAGE_PATH`  
  
### [Создание Package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage):  
`cd ~/catkin_ws/src`  
`catkin_create_pkg my_pkg std_msgs rospy roscpp`  
`. ~/catkin_ws/devel/setup.bash`  

### [Сборка Package](http://wiki.ros.org/ROS/Tutorials/BuildingPackages):  
1. `source /opt/ros/kinetic/setup.bash`  
2. In catkin worspace: `catkin_make`  


### Создание ноды:  
source /opt/ros/kinetic/setup.bash
# In a CMake project
mkdir build  
cd build  
cmake  
make  
