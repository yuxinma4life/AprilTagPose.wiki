
Setting up usb_cam on odroid: odroid has webcam on /dev/video6 for some reason
http://wiki.ros.org/usb_cam

rosparam set /usb_cam/pixel_format yuyv

rosparam set /usb_cam/video_device /dev/video6


Calibrate camera with ros calibration
http://wiki.ros.org/camera_calibration/Tutorials/MonocularCalibration

Rectify camera image with ros image_proc

ROS_NAMESPACE=my_camera rosrun image_proc image_proc

If you have AF_NET issue with transmission, do sudo service avahi-daemon restart

