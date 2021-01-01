This repository provides a testbed simulation infrastructure for examining network load across ROS2 robot nodes using the ns-3 network simulator.

Follow these steps to model network flows in your robot scenario:

1) Define your network traffic by defining your publishers, subscribers, publisher frequency, QoS and Security policies, see [[Designing your Robot Scenario]].
1) Define Wifi attributes such as the Wifi protocol, the robot mobility range, and antenna strength, see [[Configuring ns 3 Behavior]].
1) Run your scenario on the testbed, observing network latency and loss rates, see [[Example Scenarios]].

See [[Example Scenarios 4]] and other Wiki pages for topics describing issues and other details about using ns-3.

# Download
For consistency with documentation, we suggest cloning under `~/gits`:

    mkdir ~/gits
    cd gits
    git clone https://github.com/nps-ros2/ns3_testbed.git

Developers that have RSA keys installed may prefer to clone using `git clone git@github.com:nps-ros2/ns3_testbed.git`.

# Setup
Install ROS2, ns-3, network namespaces, and network ports, see [[Workflow]].

# Overview
Testbed modules allow us to perform network analysis on a variety of robot swarms using one computer.  The testbed consists of the robot swarm (light green) and the ns-3 Wifi network simulation (light yellow):

![Module overview](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/drawings/log_overview.png)

Here are the steps for using this testbed:

* Run the testbed runner program to launch the robot swarm.  Robots in this swarm transmit and receive network data and write network flow information to the network flow log.
* Run the ns-3 Wifi simulator program to flow Wifi network traffic between ROS2 nodes using your Wifi network configuration and antenna mobility model.
* Perform QoS analysis to identify network latency and loss.
* Perform packet analysis to observe actual network packet flows.

The testbed runner and the Wifi simulator programs use configuration parameters to define the robot scenario and the Wifi configuration:

![Modules](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/drawings/log_modules.png)