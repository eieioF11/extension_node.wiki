# data_logger
[data_logger](https://github.com/eieioF11/data_logger)
## Initialization
Set column names as an array of strings.
```c++
log_.init_data_logger({"column1", "column2", "column3"});
```
## Set data
Set the value by specifying the column name that is initially set.
```c++
log_.set("column1", value1);
```
## Log Publish
The following command is used to publish the logs that are kept.
```c++
log_.publish();
```
## Example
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
		//Initialization of data_logger
		log_.init_data_logger({"column1", "column2", "column3"});
		︙
		//data set
    log_.set("column1", value1);
    log_.set("column2", value2);
    log_.set("column3", value3);
		//log publish
		log_.publish();
	}
};
```