# Kobuki

<img src="https://github.com/UARK-AICV/UARK-AICV.github.io/assets/39104615/29938ce9-b987-4f37-84e8-cfbd70afa429" width="300">


### Power Unit Setting

You can find the connector on the bottom side of the robot.
| voltage | current | 
| --- | --- | 
| 14.4 V| 2.3 A|

## Setup

### Software Installation 
> for setting up on Raspberry Pi, follow this [setup](https://kobuki.readthedocs.io/en/devel/software.html)

```bash 
mkdir kobuki && cd kobuki
mkdir src && cd src

# Build tools
git clone --branch foxy https://github.com/ament/ament_cmake.git
git clone --branch foxy https://github.com/ros2/ament_cmake_ros.git
git clone --branch foxy https://github.com/ament/ament_lint.git
git clone --branch foxy https://github.com/ament/ament_package.git

# Kobuki dependencies
git clone -b 3.3 https://gitlab.com/libeigen/eigen.git
git clone -b release/1.2.x https://github.com/stonier/sophus.git
git clone -b release/1.0.x https://github.com/stonier/ecl_tools.git
git clone -b release/1.1.x https://github.com/stonier/ecl_lite.git
git clone -b release/1.2.x https://github.com/stonier/ecl_core.git

# Kobuki
git clone -b release/1.3.x https://github.com/kobuki-base/kobuki_core.git
```

```bash 
conda create -n kobuki python==3.8
conda activate kobuki
pip install wheel setuptools vcstool colcon-common-extensions

colcon build --merge-install --cmake-args -DBUILD_TESTING=OFF
```

The resulting headers, libraries and resources can be found under `./install`.

Add following to `/etc/udev/rules.d` as `60-kobuki.rules` (`sudo cp 60-kobuki.rules /etc/udev/rules.d`)
```bash
# On precise, for some reason, USER and GROUP are getting ignored.
# So setting mode = 0666 for now.
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="kobuki*", ATTR{device/latency_timer}="1", MODE:="0666", GROUP:="dialout", SYMLINK+="kobuki"
# Bluetooth module (currently not supported and may have problems)
# SUBSYSTEM=="tty", ATTRS{address}=="00:00:00:41:48:22", MODE:="0666", GROUP:="dialout", SYMLINK+="kobuki"
```

Then, you can connect the robot via USB and run the following. You’ll find your Kobuki appear at `/dev/kobuki` as soon as you connect and turn on the robot. 
```bash
sudo service udev reload
sudo service udev restart
```

### Checking the Version Info

```bash 
source ./install/setup.bash
kobuki-version-info
```

### Test Drive from Keyboard

```bash
source ./install/setup.bash
# take kobuki for a test drive
kobuki-simple-keyop
```

## Operation
Put battery or provide 14.4 V, 2.3 A to the robot. Then turn on by the side switch. 


## Reference
1. [Devel Doc](https://kobuki.readthedocs.io/en/devel/index.html)
1. [User Guide](https://github.com/UARK-AICV/UARK-AICV.github.io/blob/main/documents/Kobuki%20-%20User%20Guide-1.pdf)