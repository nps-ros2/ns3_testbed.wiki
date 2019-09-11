This demo shows setup and operations for performing network analysis using the NPS-ROS2 ns-3 testbed.

# Setup

## Install the ROS2 Environment
Install the ROS2 environment, see https://github.com/nps-ros2/nps-ros2-examples/wiki/Installing-the-ROS2-Environment.
## Install ns-3
Download, customize, and build the ns-3 network simulator customized to indicate when ns-3 cannot keep up, see [[Installing ns-3]].
## Make ns-3 visible
Set library and path variables so your environment can find ns-3.  Put this in your `~/.bashrc` file:

    # ns-3-custom compatibility
    export LD_LIBRARY_PATH=~/repos/ns-3-custom/ns-3.29/build/lib:$LD_LIBRARY_PATH
    export PATH=$HOME/repos/ns-3-custom/ns-3.29/build/src/fd-net-device:$HOME/repos/ns-3-custom/ns-3.29/build/src/tap-bridge:$PATH

## Build the ns-3 Wifi Emulator program
Build the Wifi emulator program.  It will flow Wifi traffic between robot nodes based on Wifi simulation parameters such as the specific Wifi protocol, the antenna strength, and the antenna mobility model.

    cd ~/gits/ns3_testbed/ns3_mobility
    mkdir build
    cd build
    ../cmake
    make

## Build the Testbed Runner
Build the C++ program that runs the ROS2 nodes:

    cd ~/gits/ns3_testbed/cpp_testbed_runner
    colcon build

This will create program `testbed_runner` at `~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner/testbed_runner` and will also copy `example1.csv` from `~/gits/ns3_testbed/csv_setup` to `~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner`.  You may want to copy `example1.csv` to another file and modify it to evaluate the performance of your own robot scenario.

## Create your Robot Scenario
If you want to design your own robot scenario instead of using the default of `example1.csv`, see [[Defining your Robot Scenario]].

# Run
## Start Wireshark
Although not required, it may be useful to start Wireshark, if just to see the real-time network load on the various Tap devices:

    sudo wireshark

## Start the Testbed GUI
The testbed GUI provides these services:

* A table of received subscriptions shows network traffic and latency in real-time, updated once per second.  Internally, this works as follows:
  * All transmitted data is timestamped before it is sent.
  * Latency is calculated for all received data by subtracting receipt time from transmit time.
  * When robots receive data, they send a receipt event to a named Linux pipe.  This event includes the robot name, subscription name, data size, and latency.  The pipe is locked when writing to it to avoid collisions.
* A row of ten odometry latency values is printed to stdout in sorted order, once per second.

Start the testbed GUI in its own command window:

    cd  ~/gits/ns3_testbed/ns3_testbed_gui
    ./tg.py

It is good to have the testbed GUI running before running the robots because the robots will block if the named Linux pipe, which the testbed GUI drains, fills up.

## Start the ns-3 Wifi Simulator Program
Start the ns-3 Wifi simulator in its own command window.  Select the count and range length, in this example 10 and 2.  If the count is less than the number of robots you start, the extra robots will do nothing because their network devices will not be serviced.

    cd ~/gits/ns3_testbed/ns3_mobility/build
    ./ns3_mobility -c 10 -l 2

## Start the Robots
The testbed runner starts the robots, each in its own thread and in its own network namespace.  For example Robot `R1` starts in network namespace `nn1`.  Start the robots from root since root permission is required for assigning network namespaces.  Select to enable pipes and network namespaces and select your robot count.  Do this in its own command window:

    sudo /bin/bash
    cd ~/gits/ns3_gazebo/ns3_testbed_simtime/cpp_testbed_runner/build/cpp_testbed_runner
    ./testbed_runner -p -n -c 10
