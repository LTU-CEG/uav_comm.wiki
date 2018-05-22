## TL;DR  - example implementation

Here you can find a fully functional [example implementation for the KFly UAV Control System](https://github.com/korken89/uav_comm/tree/kfly_support).

# Subscribers To Implement

There are several topics that can be used to send control signals to a UAV. Here is an example of how a subscriber is created:

```c++
rpyrt_sub_ = public_nh_.subscribe(
      mav_msgs::default_topics::COMMAND_ROLL_PITCH_YAWRATE_THRUST, 5,
      &uav_communication::callback_roll_pitch_yawrate_thrust, this,
      ros::TransportHints().tcpNoDelay());
```

The two vital peices of information in the above subscription are the topic name, i.e.

```c++
mav_msgs::default_topics::COMMAND_ROLL_PITCH_YAWRATE_THRUST
```

and the TransportHints command,

```c++
ros::TransportHints().tcpNoDelay()
```

that ensures that time delays are minimized, for more info go to the [ROS wiki](wiki.ros.org/roscpp/Overview/Publishers%20and%20Subscribers).

All subscribers are declared in the [header file](https://github.com/korken89/uav_comm/blob/master/include/uav_comm/uav_comm_template.hpp), and the callback functions that need to be implemented are in the [template file](https://github.com/korken89/uav_comm/blob/master/src/uav_comm_template.cpp).

## Required Subscribers

The following subscriber MUST be filled in, as it is the most used form of controlling a UAV. 

### Roll, Pitch, Yaw Rate, Thrust Command

The topic used for this command is

```c++
mav_msgs::default_topics::COMMAND_ROLL_PITCH_YAWRATE_THRUST
```

In this template the subscriber is named

```c++
ros::Subscriber rpyrt_sub_;
```



## Optional Subscribers

The following subscribers are optional, as they are useful control methods but not vital if the above subscriber is filled in.

### Direct Motor Command

The topic used for this command is

```c++
mav_msgs::default_topics::COMMAND_ACTUATORS
```

In this template the subscriber is named

```c++
ros::Subscriber actuator_sub_;
```

### Roll Rate, Pitch Rate, Yaw Rate, Thrust Command

The topic used for this command is

```c++
mav_msgs::default_topics::COMMAND_RATE_THRUST
```

In this template the subscriber is named

```c++
ros::Subscriber ratethrust_sub_;
```


---

# Publishers To Implement

To be able to correctly control a UAV, certain feedback information is required. The following publishers ensure that all vital information is accessible and is published by the node.

All publishers are declared in the [header file](https://github.com/korken89/uav_comm/blob/master/include/uav_comm/uav_comm_template.hpp), and the functions that need to be completed are in the [template file](https://github.com/korken89/uav_comm/blob/master/src/uav_comm_template.cpp).

## Required Publishers

### System Status

This message is necessary to check the running status of the IMU.

The publisher is named

```c++
ros::Publisher status_pub_;
```

and is implemented through the following topic.

```c++
status_pub_ =
 public_nh_.advertise< mav_msgs::Status >(mav_msgs::default_topics::STATUS, 1);
```

### IMU Data

IMU data is probably the most vital topic, since without this information there can be no feedback to the controller.

The publisher is named

```c++
ros::Publisher imu_pub_;
```

and is implemented through the following topic.

```c++
imu_pub_ =
 public_nh_.advertise< sensor_msgs::Imu >(mav_msgs::default_topics::IMU, 1);
```

### Radio Control (RC) Signals

To know exactly what control signals are being received by the IMU, an RC signal topic is required.

The publisher is named

```c++
ros::Publisher rc_pub_;
```

and is implemented through the following topic.

```c++
rc_pub_ =
 public_nh_.advertise< sensor_msgs::Joy >(mav_msgs::default_topics::RC, 1);

```

## Optional Publishers

### Raw IMU Data

In some cases it is desirable to receive raw data from the IMU, and this can be achieved through the following lines.

The publisher is named

```c++
ros::Publisher raw_imu_pub_;
```

and is implemented through the following topic.

```c++
raw_imu_pub_ = public_nh_.advertise< sensor_msgs::Imu >
 (std::string(mav_msgs::default_topics::IMU) + "_raw", 1);

```