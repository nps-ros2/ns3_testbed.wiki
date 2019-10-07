Welcome to the ns3_testbed wiki!

This repository provides a testbed simulation infrastructure for examining network load across ROS2 robot nodes.

Follow these steps to model network flows in your robot scenario:

1) Define your network traffic by defining your publishers, subscribers, publisher frequency, QoS and Security policies.
1) Define Wifi attributes such as the Wifi protocol, the robot mobility range, and antenna strength.
1) Run your scenario on the testbed, observing network latency and loss rates.

See [[Workflow]] and [[Example Scenarios]] for usage and examples.

# Download
For consistency with documentation, we suggest cloning under `~/gits`:

    mkdir ~/gits
    cd gits
    git clone https://github.com/nps-ros2/ns3_testbed.git

Developers that have RSA keys installed may prefer to clone using `git clone git@github.com:nps-ros2/ns3_testbed.git`.

# Setup
Install ROS2, ns-3, network namespaces, and network ports, see [[Workflow]].

# Overview
Testbed modules consist of the robot swarm (light green), Wifi network simulation (light yellow), and the testbed monitor (light blue).  Network metadata flows are managed by the operating system using a named pipe as described in [[Network Metadata Management Details]].

![Module overview](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/drawings/overview.png)

* Run the testbed runner program to launch the robot swarm.  Robots in this swarm generate and receive network traffic and write network flow information to the network flow log.
* Run the ns-3 Wifi simulator program to flow Wifi network traffic between ROS2 nodes using your Wifi network configuration and antenna mobility model.
* Run the testbed monitor program to capture network metadata and to see realtime flow.  Also run analytics to create latency and loss graphs.
* Wireshark may also be used to observe network flows.

The testbed runner and the Wifi simulator take configuration parameters to define the robot scenario and the Wifi configuration.  The testbed monitor and Wireshark provide network analytics.  Here is a graphic of these four components:

![Modules](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/drawings/modules.png)