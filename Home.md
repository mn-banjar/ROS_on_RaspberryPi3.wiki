# ROS on Raspberry Pi 3, systems and alternatives

This content will focus on the pros and cons of using various Linux based systems to set up ROS (Robot Operating System), using Raspberry Pi 4 is better and mostly you can install the Ubuntu Desktop directly

I prefer to use ROS kinetic


## 1) Raspberry Pi OS (previously called Raspbian)
This is the official operating system for Raspberry Pi. If you prefer to use the GPIO while running ROS, you can install the ROS melodic from its source.

Notice that you have to install the system from its source, this means you can't use the binaries for installation and you have to compile all the packages 

ROS kinetic is no longer used in Raspberry Pi OS


### How to install 
Follow these steps:

https://www.hackster.io/dmitrywat/ros-melodic-on-raspberry-pi-4-debian-buster-rplidar-a1m8-0d63d1

#### Solved issues 
- another version of assimp

https://github.com/assimp/assimp/releases/tag/v4.1.0/

- increasing the swap size

by changing the CONF_SWAPSIZE parameter in /etc/dphys-swapfile followed by a reboot


### Unsolved issues
- I tried to install the simulation tool Gazebo in this version but I faced a lot of issues 
- Also I couldn't install the Moveit from the source 



## 2) Ubuntu mate
This is a bit light Ubuntu distribution suitable for embedded computers, as on Ubuntu the best version for ROS kinetic is 16.04 but in this situation, it is better to install 16.04.2 the reason is 16.04.2 has automatic boot partition resizing

Fortunately, you can install the ROS packages from binaries and the system works even faster than using Ubuntu in virtual box. You can run the master node! 


### How to install 
you can install the desktop image from the archive files 

https://releases.ubuntu-mate.org/archived/xenial/armhf/

Or directly by using this link 

https://releases.ubuntu-mate.org/archived/xenial/armhf/ubuntu-mate-16.04.2-desktop-armhf-raspberry-pi.img.xz


Follow the regular installation steps to install ROS kinetic

http://wiki.ros.org/kinetic/Installation/Ubuntu


This article is also helpful

https://www.intorobotics.com/how-to-install-ros-kinetic-on-raspberry-pi-3-ubuntu-mate/


### Unsolved issues
Rviz crashes when loading stl files, I published this question on ROS answer 

https://answers.ros.org/question/367554/rviz-crashes-when-loading-stl-files-on-ubuntu-mate/



## 3) Ubiquity 
This system is based on Ubuntu 16.04 and has a built-in ROS. It is an easy solution but you can't run the master node

### How to install 
you can install the Raspberry Pi image from the official website 
 
https://downloads.ubiquityrobotics.com/pi.html


### Unsolved issues
- As on Ubuntu mate the Rviz crashes when loading stl files
- In addition, I couldn't initialize an empty world in Gazebo 



## To conclude 
I prefer using Ubuntu mate to set up ROS kinetic, but if you need a fast solution and using the Raspberry Pi as a secondary device it is better to use Ubiquity


