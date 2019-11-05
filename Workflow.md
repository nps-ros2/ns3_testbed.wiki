This demo shows setup and operations for performing network analysis using the NPS-ROS2 ns-3 testbed.

# Setup

## Install the ROS2 Environment
Install the ROS2 environment, see https://github.com/nps-ros2/nps-ros2-examples/wiki/Installing-the-ROS2-Environment.
## Install the ns3_testbed repository
Install the ns3_testbed repository which contains support scripts and code, see Download in [[Home]].
## Install Network Namespaces and the Network Topology
Install the network namespaces and network topology allowing robot network connectivity to be simulated on one machine, see [[Installing Network Namespaces and Network Topology]].
## Install ns-3
Download, customize, and build the ns-3 network simulator customized to indicate when ns-3 cannot keep up, see [[Installing Custom ns-3]].
## Make ns-3 visible
Set library and path variables so your environment can find ns-3.  Put this in your `~/.bashrc` file:

    # ns-3-custom compatibility
    export LD_LIBRARY_PATH=~/repos/ns-3-custom/ns-3.29/build/lib:$LD_LIBRARY_PATH
    export PATH=$HOME/repos/ns-3-custom/ns-3.29/build/src/fd-net-device:$HOME/repos/ns-3-custom/ns-3.29/build/src/tap-bridge:$PATH

## Build the ns-3 Network Simulator programs
Build the network simulator programs.  For example the `ns3_mobility` program flows Wifi traffic between robot nodes based on Wifi simulation parameters such as the specific Wifi protocol, the antenna strength, and the antenna mobility model.

    cd ~/gits/ns3_testbed/ns3_programs
    mkdir build
    cd build
    cmake ..
    make

## Configure ns-3 Behavior
Configure the mobility model and other ns-3 network simulator attributes, see [[Configuring ns-3 behavior]].

## Build the Testbed Runner
Build the C++ program that runs the ROS2 nodes:

    cd ~/gits/ns3_testbed/cpp_testbed_runner
    colcon build

This will create program `testbed_runner` at `~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner/testbed_runner` and will also copy scenario file `example1.csv` from `~/gits/ns3_testbed/csv_setup` to `~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner`.

## Design your Robot Scenario
If you want to design your own robot scenario instead of using the default of `example1.csv`, see [[Designing your Robot Scenario]].

# Run
## Start Wireshark
Although not required, it may be useful to start Wireshark, if just to see the real-time network load on the various Tap devices:

    sudo wireshark

## Start the Testbed Monitor
Start the testbed monitor GUI in its own command window, selecting the filename to output to (`[-o <output file>]`), see [[Running the Testbed Monitor]]:

    cd  ~/gits/ns3_testbed/testbed_monitor
    ./testbed_monitor.py [-o <output file>]

## Start the ns-3 Wifi Simulator Program
Start the ns-3 Wifi simulator in its own command window.  Select the robot count (`[-c <count>]`) and range length (`[-l <length>]`).  Start only the number of robots you need.  Robots not participating in traffic but in range will receive traffic, consuming network bandwidth.

    cd ~/gits/ns3_testbed/ns3_programs/build
    ./ns3_mobility [-c <count>] [-l <length>]

## Start the Robots
The testbed runner starts the robots, each in its own thread and in its own network namespace.  For example Robot `R1` starts in network namespace `nn1`.  Start the robots from root since root permission is required for assigning network namespaces.  Select to enable pipes (`[-p]`) and to use network namespaces (`[-n]`).  Select your robot count (`[-c <count>]`).  Select the CSV input file (`[-i <input setup file>]`.  If desired, stagger the start time of your robots (`[-s]`) at 88 ms intervals.  Do this in a separate command window:

    sudo /bin/bash
    cd ~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner
    ./testbed_runner [-p] [-n] [-c <count>] [-i <input setup CSV file>] [-s]

## Plot Results
Graph the latency from data captured in the output file by the Testbed GUI by running the `plot_latency.py` program.  Specify the input data file (`[-i <input file>]`, the maximum latency value for the graph (`[-m <max latency in ms>]`), whether to write output to PDF (`[-w]`), and the name of the graph (`<dataset name>`):

    cd ~/gits/ns3_testbed/py_plot
    ./plot_latency.py <input file> <dataset name> [-m <max latency>] [-b <bar period>] [-w] <dataset name>
