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
Build the Wifi emulator program.  It will flow Wifi traffic between robot nodes using simulation parameters including the specific Wifi protocol, the antenna strength, and the mobility model.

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

