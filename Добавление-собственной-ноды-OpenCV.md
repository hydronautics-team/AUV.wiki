1. Install and set up your cameras ([full tutorial](http://wiki.ros.org/libuvc_camera)).  
Based on:  
[ROS Publisher Tutorial](http://wiki.ros.org/ROS/Tutorials/WritingPublisherSubscriber%28c%2B%2B%29)  
[ROS OpenCV Camera](http://wiki.ros.org/cv_camera)  
[ROS OpenCV Integration](http://wiki.ros.org/opencv3?distro=lunar)￼  
2. Download this repo  
3. Copy or modify existing "vision" file under auv_vision package:  
  
Insert your code between:  
`cv_bridge::CvImagePtr cv_ptr;`  
and  
`cv::circle(cv_ptr->image, cv::Point(50, 50), 10, CV_RGB(255,0,0));`  
Change cv::Point(50, 50) to cv::Point(x, y), where x, y are coordinates of the object of interest.  