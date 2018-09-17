#### 1). format SD card

#### 2).burn the image
https://www.ev3dev.org/docs/tutorials/writing-sd-card-image-ubuntu-disk-image-writer/
- Login in: 
account: ubuntu
password: ubuntu

#### 3).setup pi

	1. resize patition
	2. add swap space
	3. wifi set up (pi3 build-in XDD)
	       $ source duckiebot_wifi_install.h
	4. change host name
           $ sudo nano /etc/hosts
				 sunnybot
	       $ sudo nano /etc/hostname 
				sunnybot
                
#### 4). ssh to pi
    1. $ ifconfig
	   if "wlan0 inet address" has ip, like 192.16.8.xx.xx, it mean you sucessful connect to the   wifi. Remeber the ip, it would be the same if next time you connect to the same router.
	2. make sure your computer is under the same network as pi,Then,
	   $ ssh ubuntu@192.168.xx.xx 
	   Now you don't need a monitor!!

#### 5). Test camera
	$ raspistill -o image.png
	$ ls
        you will see image.png here. scp to you local computer, you will see the image on desktop by the following command.
	Laptop $ scp ubuntu@192.168.xx.xx:~/image.png ~/Desktop 


