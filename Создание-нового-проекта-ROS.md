Создание Workspace:  
`mkdir -p ~/catkin_ws/src`  
`cd ~/catkin_ws/`  
`catkin_make`  
`source devel/setup.bash`  
  
Создание Package:  
`cd ~/catkin_ws/src`  
`catkin_create_pkg my_pkg std_msgs rospy roscpp`  
`. ~/ws/devel/setup.bash`  

Создание ноды:  
source /opt/ros/kinetic/setup.bash
# In a CMake project
mkdir build  
cd build  
cmake  
make  
