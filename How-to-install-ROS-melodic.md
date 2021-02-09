# On Raspberry Pi 3 & 4

1- download ubuntu mate image version 18.04

https://releases.ubuntu-mate.org/archived/bionic/armhf/

![](https://github.com/mn-banjar/ROS_on_RaspberryPi3/blob/main/ubuntu_mate.png)

2- install Raspberry Pi image

https://www.raspberrypi.org/software/

3- write the ubuntu mate image on SD card, I use 32 GB

![](https://github.com/mn-banjar/ROS_on_RaspberryPi3/blob/main/raspberry_pi_image.png)

4- plug the SD card in your Raspberry Pi and install ubuntu mate, follow the installation steps it is straightforward

![](https://github.com/mn-banjar/ROS_on_RaspberryPi3/blob/main/install_ubuntu_mate.png)

5- prepare the ubuntu mate system

Step 1: Go to System -> Administration -> Software & Updates

Step 2: Check the checkboxes to repositories to allow "restricted," "universe," and "multiverse."

![](https://github.com/mn-banjar/ROS_on_RaspberryPi3/blob/main/ubuntu_software.png)

6- install ROS melodic, copy the instructions and paste on the terminal window

http://wiki.ros.org/melodic/Installation/Ubuntu

![](https://github.com/mn-banjar/ROS_on_RaspberryPi3/blob/main/ubunut_mate_terminal.png)



# On Virtualbox 

1- download VirtualBox

https://www.virtualbox.org/wiki/Downloads

2- download Ubuntu 18.04 desktop image

* Ubuntu (64 bit)

https://releases.ubuntu.com/bionic/

* Ubuntu mate (64 bit)

https://ubuntu-mate.org/download/amd64/bionic/

3- create the virtual machine

see the system requirements 

https://help.ubuntu.com/community/Installation/SystemRequirements

https://ubuntu-mate.org/about/requirements/

4- install ROS melodic, copy the instructions and paste on the terminal window

http://wiki.ros.org/melodic/Installation/Ubuntu