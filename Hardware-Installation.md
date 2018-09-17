1). format SD card

2).burn the image
https://www.ev3dev.org/docs/tutorials/writing-sd-card-image-ubuntu-disk-image-writer/
Login in: -account: ubuntu
	  -password: ubuntu

3).setup pi
	1. resize patition
	2. add swap space
	3. wifi set up (pi3 build-in XDD)
	    $ source duckiebot_wifi_install.h
	4. change host name
            $ sudo nano /etc/hosts
			        sunnybot
	    $ sudo nano /etc/hostname 
				sunnybot