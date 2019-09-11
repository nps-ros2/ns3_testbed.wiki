This demo shows setup and operations for performing network analysis using the NPS-ROS2 ns-3 testbed.

# Setup

## Install the ROS2 Environment
Install the ROS2 environment, see [[Installing-the-ROS2-Environment]].
## Install ns-3
Download the ns-3 network simulator, see [[Installing ns-3]].

Customize ns-3 by changing code so that it prints warnings when it cannot keep up:

* Copy `~/repos/ns-3-allinone/` to `~/repos/ns-3-custom`:

      cp -r ~/repos/ns-3-allinone ~/repos/ns-3-custom

* Change code to warn instead of fail when ns-3 cannot keep up:

      cp ~/gits/ns3_testbed/ns3_mobility/ns_3_29_warn_mode/realtime-simulator-impl.cc ~/repos/ns-3-custom/ns-3.29/src/core/model
      cp ~/gits/ns3_testbed/ns3_mobility/ns_3_29_warn_mode/realtime-simulator-impl.h ~/repos/ns-3-custom/ns-3.29/src/core/model


## Build the ns-3 Wifi Emulator program
Build the Wifi emulator program.  It will flow Wifi traffic between robot nodes using simulation parameters including the specific Wifi protocol, the antenna strength, and the mobility model.

    cd ~/gits/ns3_testbed/ns3_mobility
    mkdir build
    cd build
    ../cmake
    make

## 
