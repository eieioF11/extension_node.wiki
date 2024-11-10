# Time Synchronization
Time synchronization function between nodes using topics.
## Time publish side
Clock topic publish setting.
```c++
publish_clock("topic name", Publish Cycle,QoS Settings);
```
### Example
```c++
#pragma once
#include <iostream>
#include "extension_node/extension_node.hpp"

using namespace std::chrono_literals;
class ExampleNode : public ext_rclcpp::ExtensionNode
{
public:
	ExampleNode(const rclcpp::NodeOptions &options) : ExampleNode("", options) {}
	ExampleNode(const std::string &name_space = "", const rclcpp::NodeOptions &options = rclcpp::NodeOptions()) : ext_rclcpp::ExtensionNode("example_node", name_space, options), tf_buffer_(this->get_clock()), listener_(tf_buffer_)
	{
		RCLCPP_INFO(this->get_logger(), "start node");
		//  Time Publish Settings
		publish_clock("/example_clock", 1ms,rclcpp::QoS(10).reliable()); 
	}
};
```
## Time acquisition side
Clock topic acquisition settings.
``` c++
set_time_sync("topic name", QoS Settings);
```
Time acquisition.
``` c++
auto t = this->get_now();
```
### Example
```c++
#pragma once
#include <iostream>
#include "extension_node/extension_node.hpp"

using namespace std::chrono_literals;
class ExampleNode : public ext_rclcpp::ExtensionNode
{
public:
	ExampleNode(const rclcpp::NodeOptions &options) : ExampleNode("", options) {}
	ExampleNode(const std::string &name_space = "", const rclcpp::NodeOptions &options = rclcpp::NodeOptions()) : ext_rclcpp::ExtensionNode("example_node", name_space, options), tf_buffer_(this->get_clock()), listener_(tf_buffer_)
	{
		RCLCPP_INFO(this->get_logger(), "start node");
		// Time Synchronization Settings
		set_time_sync("/example_clock", rclcpp::QoS(10).reliable());
		︙
		// Synchronized time acquisition
		auto t = this->get_now();
	}
};
```
