# ROS1
There are two kinds of ROS: ROS1 and ROS2. In this wiki, we use ROS1, which is easier to modify. ROS1 and ROS2 do NOT have compatibility.

## Distribution

|Name\Ubuntu|      20.04      |      18.04      | [Tuturtle](http://wiki.ros.org/Distributions) |
|:---------:|:---------------:|:---------------:|---|
| Code Name |   Focal Fossa   |  Bionic Beaver  |![](https://raw.githubusercontent.com/ros/ros_tutorials/noetic-devel/turtlesim/images/noetic.png)|
|  ROS Name | Noetic Ninjemys | [Melodic Morenia](#install-ros1-melodic) |![](https://raw.githubusercontent.com/ros/ros_tutorials/melodic-devel/turtlesim/images/melodic.png)|


## Install ROS1 (Melodic)
<details open>

In short, simply follow the [official tutorial](http://wiki.ros.org/melodic/Installation/Ubuntu).

The following is codes from the official tutorial.
```bash
# Setup your sources.list
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

# Set up your keys
sudo apt install curl # if you haven't already installed curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -

# Install (Desktop-Full). Install for other libraries see the official tutorial)
sudo apt update

# Environment setup
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc

# Dependencies for building packages
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential python-rosdep
sudo rosdep init
rosdep update
```
</details>

## Install ROS1 (Noetic)
<details open>

In short, simply follow the [official tutorial](http://wiki.ros.org/melodic/Installation/Ubuntu).

The following is codes from the official tutorial.
```bash
# Setup your sources.list
sudo sh -c 'echo "deb http://packages.ros.org/ros/ubuntu $(lsb_release -sc) main" > /etc/apt/sources.list.d/ros-latest.list'

# Set up your keys
sudo apt install curl # if you haven't already installed curl
curl -s https://raw.githubusercontent.com/ros/rosdistro/master/ros.asc | sudo apt-key add -

# Install (Desktop-Full). Install for other libraries see the official tutorial)
sudo apt update

# Environment setup
echo "source /opt/ros/melodic/setup.bash" >> ~/.bashrc
source ~/.bashrc

# Dependencies for building packages
sudo apt install python-rosdep python-rosinstall python-rosinstall-generator python-wstool build-essential python-rosdep
sudo rosdep init
rosdep update
```
</details>
