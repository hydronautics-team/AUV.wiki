### [Создание Workspace](http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment):  
1. `mkdir -p ~/catkin_ws/src`  
2. `cd ~/catkin_ws/`  
3. `catkin_make`  
4. `source devel/setup.bash`  
5. Проверка:  
`echo $ROS_PACKAGE_PATH`  
  
### [Создание Package](http://wiki.ros.org/ROS/Tutorials/CreatingPackage):  
1. `cd ~/catkin_ws/src`  
2. `catkin_create_pkg my_pkg std_msgs rospy roscpp`  
3. `. ~/ws/devel/setup.bash`  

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
