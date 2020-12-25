This content will focus on the pros and cons of using various Linux based systems to set up ROS (Robot Operating System) and installing the melodic disto.

# 1) Raspberry Pi OS (previously called Raspbian)

This is the official operating system for Raspberry Pi. If you prefer to use the GPIO while running ROS, you can install the ROS melodic from its source.

Notice that you have to install the system from its source, this means you can't use the binaries for installation and you have to compile all the packages 

## How to install 
Follow these steps:

https://www.hackster.io/dmitrywat/ros-melodic-on-raspberry-pi-4-debian-buster-rplidar-a1m8-0d63d1

### Solved issues 
- another version of assimp

https://github.com/assimp/assimp/releases/tag/v4.1.0/

- increasing the swap size

by changing the CONF_SWAPSIZE parameter in /etc/dphys-swapfile followed by a reboot


## Unsolved issues
- I tried to install the simulation tool Gazebo in this version but I faced a lot of issues 
- Also I couldn't install the Moveit from the source 



# 2) Ubuntu mate

As on Ubuntu the best version for ROS melodic is 18.04, I didn't realize any issues while using this version except that it is much heavier than Ubuntu mate 16.04  

## Solved issues 
The crashes on Rviz while loading STL files is no longer exist 

## How to install
Install the beta 1 version of bionic distribution

https://releases.ubuntu-mate.org/archived/bionic/armhf/

Or directly by using this link

https://releases.ubuntu-mate.org/archived/bionic/armhf/ubuntu-mate-18.04.2-beta1-desktop-armhf%2Braspi-ext4.img.xz


# To conclude
Using Ubuntu mate is satisfying and it is working as desired. 