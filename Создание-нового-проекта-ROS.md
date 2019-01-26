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
`source /opt/ros/kinetic/setup.bash`  
`cd ~/catkin_ws`  
`catkin_make`  


### [Создание ноды](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29):  
В папке package-а:  
`mkdir -p src`  
Создать файл с программой ноды;  
В CMakeLists.txt package-а добавить где-то в конец:  
`add_executable(talker src/talker.cpp)`  
`target_link_libraries(talker ${catkin_LIBRARIES})`  
`add_dependencies(talker beginner_tutorials_generate_messages_cpp)`  
  
# In a CMake project
mkdir build  
cd build  
cmake  
make  
