# Stagger initialization
We have two goals:

1) Reduce initialization overload: start robots at intervals instead of all at once.
1) Determine whether ns-3 can keep up once the ad hoc infrastructure is established and stable.

## Stagger start times

* Change `src/testbed_runner.cpp` to sleep after starting each robot thread, ref. https://stackoverflow.com/questions/4184468/sleep-for-milliseconds.
* Rebuild:

      cd ~/gits/ns3_gazebo/ns3_testbed/cpp_testbed_runner
      colcon build

## Know when ns-3 Cannot Keep Up
Here we change ns-3's fail code to instead print a warning.  Ref. https://github.com/nps-ros2/ns3_gazebo/wiki/Installing-ns-3

* Change `~/repos/ns-3-allinone/ns-3.29/src/core/model/realtime-simulator-impl.cc` line 378 to `std::cerr << "Hard real-time limit exceeded" << std::endl;` instead of fail.
* Rebuild:

      cd ~/repos/ns-3-allinone/ns-3.29
      ./waf build

## Run

* Start ns-3

      cd ~/gits/ns3_gazebo/ns3_testbed/ns3_mobility/build
      ./ns3_mobility -c 10

* Start GUI

      cd ~/gits/ns3_gazebo/ns3_testbed/ns3_testbed_gui
      ./tg.py

* Start System Monitor and/or Wireshark

* Start robots, pick robot configuration file

      sudo /bin/bash
      cd ~/gits/ns3_gazebo/ns3_testbed/csv_setup
      ros2 run cpp_testbed_runner testbed_runner -c 10 -s ex1sec.csv -n -p

## Results

* Robots initialize at 1 second intervals.
* ns-3 prints a warning when ns-3 cannot keep up, but does not warn faster than 10Hz.
* Nine robots transmit at 1Hz.
* Robots start at 1 sec. intervals.  ns-3 gets behind after 2 or 3 robots get started.
* It takes perhaps 80 seconds for traffic to stabilize.
* Usually ns-3 keeps up within 100ms but occasionally gets momentarily behind.

## Todo
* ns-3 prints coordinates to stdout using multiple `<<` calls.  This should be optimized to make just one `<<` call.  Then remeasure.
