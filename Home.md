# Welcome to the uav_comm wiki!

## What is this?

The aim of the `uav_comm` template is to standardize the interface to low-level UAV control boards, running the low-level attitude, or rate, and thrust controllers. It will also act as a channel for sensor data from the control board to ROS, presenting it in a familiar format.

The template is made to receive and send out `sensor_msgs` and `mav_msgs` messages even though other formats of messages and topics are used in the actual low-level control calculations. This means that even though the calculations may be user defined this template can be applied to ensure that any standard (sensor_msgs/mav_msgs) topics can be used with the controller.

## How to use this?

There are two implementations currently:

1. Is the template that exists to just be filled out.
2. Is a full implementation for the [KFly UAV Control System](https://github.com/korken89/kfly_firmware)

The description of this can be found in [What to implement](What-to-implement).