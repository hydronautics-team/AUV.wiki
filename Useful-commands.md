`. ~/AUV/devel/setup.bash` - после исполнения команды ваш package будет виден в rospack, но только в той консоли, в которой была исполнена команда!  
`catkin_make`  
`rospack depends1 auv_vision`  
`roscore`  - надо писать   
`rosrun image_view image_view image:=/camera/image_raw`  
`rosrun image_view stereo_view stereo:=/my_stereo_cam image:=image_rect_color`  
`sudo chmod o+w /dev/bus/usb/002/002`  
`rosrun rqt_console rqt_console`  
`rosrun rqt_logger_level rqt_logger_level`  
`rosrun rqt_graph rqt_graph`  
`rviz`  
