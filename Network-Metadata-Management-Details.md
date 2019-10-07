Robots transmit and receive subscription data.  We track network metadata so we can perform network flow analytics.  Here is how we manage network metadata:

* Define our scenario:
  First, we define our robot scenario and network characteristics.  The values we select define what subscriptions will travel between what robots, at what rate, with what QoS and Security profiles, using what Wifi network configuration, and with what type of robot mobility.  These settings can easily cause network saturation and data loss.  We want to know latency and loss for the scenarios we define.
* Prepare transmission data:
  Robots transmit subscription data based on scenario settings defined in the scenario configuration file.  Before transmitting this data, however, we wrap it in a ROS2 msg data structure (see https://index.ros.org//doc/ros2/Tutorials/Rosidl-Tutorial/ and https://github.com/nps-ros2/ns3_testbed/blob/master/cpp_testbed_runner/msg/TestbedMessage.msg) and add information about the transmission that we will need for reporting about network latency and loss.  Here is the packet data we prepare for transmission:
  * Timestamp in nanoseconds.
  * The name of the robot transmitting the subscription
  * The name of the subscription
  * The count of how many times this robot sent this subscription.
  * The actual message, where its length is the length defined in the scenario file and where its value is the byte used as the first letter of the subscription name.
* Transmit data
  Transmit the prepared data using the frequency and QoS parameters defined in the scenario configuration file and any security settings defined for the subscriptions.
* Receive data
  Robots configured to receive subscription All robots configured to receive 

generating our network metadata
when subscription names and QoS and Security