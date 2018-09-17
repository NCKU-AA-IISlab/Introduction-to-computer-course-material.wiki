#### 6)   ROS 
	1. Merge with Duckieware

		$ git clone https://github.com/duckietown/Software.git duckietown
		$ git clone https://github.com/duckietown/duckiefleet.git

		--Do in First Time---------------------------------
		$ cd duckietown
		$ source dependencies_for_duckiebot.sh	#(if terminal shutdown, $ sudo apt-get install python-pip )
              	$ rosrun duckieteam create-machines      #(networkx)  
		$ cd catkin_ws
		$ catkin_make
		--Do in Every Time---------------------(or add to .bashrc)------------
		$ cd ~/duckietown 
		$ source environment.sh

	2.
	edit ~/duckietown/catkin_ws/src/00-infrastructure/duckietown/machines 
	    <launch>
	    <arg name="env_script_path" default="~/duckietown/environment.sh"/>
	   <machine name="gzbbot"  address="gzbbot.local" user="room5909" env-loader="$(arg env_script_path)"/>
	</launch>
    