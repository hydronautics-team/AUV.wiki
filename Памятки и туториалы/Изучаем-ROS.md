Must read:  
[ROS Nodes](http://wiki.ros.org/ROS/Tutorials/UnderstandingNodes)  
[ROS Topics](http://wiki.ros.org/ROS/Tutorials/UnderstandingTopics)  
[ROS Messages list](http://wiki.ros.org/common_msgs)  
  
RVIZ, Gazebo, urdf:  
`roscd urdf_sim_tutorial`  
`roslaunch urdf_sim_tutorial 13-diffdrive.launch`  
  
Запуск ноды "turtlesim_node" из пакета "turtlesim" с переименованием ноды в my_turtle:  
`rosrun turtlesim turtlesim_node __name:=my_turtle`  
Публикация единичного сообщения типа "geometry_msgs/Twist" в топик "/turtle1/cmd_vel"  
`rostopic pub -1 /turtle1/cmd_vel geometry_msgs/Twist -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, 1.8]'`  
Публикация сообщений типа "geometry_msgs/Twist" в топик "/turtle1/cmd_vel с частотой 1Гц" 
`rostopic pub /turtle1/cmd_vel geometry_msgs/Twist -r 1 -- '[2.0, 0.0, 0.0]' '[0.0, 0.0, -1.8]'`  
Запуск ноды управления turtlesim-ом с клавиатуры:  
`rosrun turtlesim turtle_teleop_key`

