# How to use extension_node
## Dependence
- [data_logger](https://github.com/eieioF11/data_logger)
## Install
### Installation with apt
Go to the following site to add a repository \
※Installation by rosdep is also possible by adding a repository. \

https://eieiof11.github.io/ppa/

Execute the following command to install
```bash
sudo apt install ros-$ROS_DISTRO-data-logger ros-$ROS_DISTRO-extension-node
```
### Build Manually
```bash
cd ros2_ws/src
git clone https://github.com/eieioF11/data_logger.git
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

## Examples showing the use
```c++
#pragma once
#include <iostream>
#include "extension_node/extension_node.hpp"

using namespace std::chrono_literals;
class ExampleNode : public ext_rclcpp::ExtensionNode
{
public:
	ExampleNode(const rclcpp::NodeOptions &options) : ExampleNode("", options) {}
	ExampleNode(const std::string &name_space = "", const rclcpp::NodeOptions &options = rclcpp::NodeOptions()) : ext_rclcpp::ExtensionNode("example_node", name_space, options)
	{
	︙
	}
︙
};
```