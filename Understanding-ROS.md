Must read:  
[ROS Nodes](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)  
[ROS Topics](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)  
[ROS Messages list](http://wiki.ros.org/common_msgs)  
  
RVIZ, Gazebo, urdf:  
`roscd urdf_sim_tutorial`  
`roslaunch urdf_sim_tutorial 13-diffdrive.launch`  
  
Запуск ноды "turtlesim_node" из пакета "turtlesim" с переименованием ноды в my_turtle:  
`rosrun turtlesim turtlesim_node __name:=my_turtle`  
Запуск ноды управления turtlesim-ом с клавиатуры:  
`rosrun turtlesim turtle_teleop_key`

