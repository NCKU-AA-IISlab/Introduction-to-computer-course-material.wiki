
#### 8) connect Laptop to raspi
    Laptop $ ssh ubuntu@192.168.xx.xx 
	open another terminal
	  Laptop $ cd ~/duckietown
      Laptop $ source environment,sh
	  Laptop $ source set_ros_master.sh <VehName>

#### 9) Camera Calibraion
    I. Intrinsic
  	    1. open camera
		$ roslaunch duckietown camaera.launch veh:=<VehName> raw:=true
  	    2. launch calibration node
        	Laptop $ roslaunch duckietown intrinsic_calibration.launch veh:=<VehName>
	    3. Automatically save to the right place.
		(extra from /tmp/cameracalibration.tar.gz to raspi
		$scp ost.yaml ubuntu@192.168.xx.xx:/home/ubuntu/duckietown/catkin_ws/src/00-infrastructure/duckietown/config/baseline/calibration/camera_intrinsic/sunnybot.yaml)
	    4. TEST
		$ roslaunch duckietown camera.launch veh:=sunnybot raw:=true
		$ roslaunch duckietown camera.launch veh:=sunnybot raw:=true
		Laptop$ rviz
    II. Extrinsic
	    1. $ roslaunch duckietown camaera.launch veh:=<VehName> raw:=true
        2. Laptop $ roslaunch ground_projection ground_projection.launch veh:=sunnybot local:=1
	    3. Laptop $ rosservice call /<vehName>/ground_projection/estimate_homography 
