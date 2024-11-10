# How to use extension_node
## Install
### Installation with apt
Go to the following site to add a repository \
※Installation by rosdep is also possible by adding a repository. \

https://eieiof11.github.io/ppa/

Execute the following command to install
```bash
sudo apt install ros-$ROS_DISTRO-extension-node
```
### Build Manually
```bash
cd ros2_ws/src
git clone https://github.com/eieioF11/extension_node.git
cd ../
colcon build --symlink-install
```

## package.xml settings
Add the following to package.xml
```xml
  <depend>extension_node</depend>
```
## Include 
```c++
#include "extension_node/extension_node.hpp"
```
