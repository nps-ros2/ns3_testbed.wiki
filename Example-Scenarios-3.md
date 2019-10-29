# Infrastructure vs. Wireshark
This section examines latency captured using our testbed infrastructure and variance observed in Wireshark timestamps.

## Setup
Setup consists of Robot R1 talking to robots R2, R3, R4, R5.

`example_keep_last_5.csv`:

    Publish,,,,,,,
    Node,Subscription,Frequency,Size,History,Depth,Reliability,Durability
    R1,odometry,2,10,keep_last,5,best_effort,volatile
    ,,,,,,,
    Subscribe,,,,,,,
    Node,Subscription,History,Depth,Reliability,Durability,,
    R2-5,odometry,keep_last,5,best_effort,volatile,,

`ns3_defaults.csv`:

    mobility,,,
    Node,X,Y,Walks
    R1,0,0,false
    R2,1,0,false
    R3,0,1,false
    R4,-1,0,false
    R5,0,-1,false

## Run

* Start the Testbed Monitor, specifying to write output to file `sensor.csv`:

      cd ~/gits/ns3_testbed/testbed_monitor
      ./testbed_monitor.py -o 1_to_4.csv

* Start the ns-3 simulator program, providing setup file `ns3_25_7.csv`:

      cd ~/gits/ns3_testbed/ns3_programs/build
      ./ns3_mobility -s ns3_defaults.csv -c 5

* Start the robots, providing setup file `example_keep_last_5.csv`:

      sudo /bin/bash
      cd ~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner
      ./testbed_runner -c 5 -i example_keep_last_5.csv -n -p

* Allow the simulation to run for a few minutes, then stop the started programs.

## Analysis
We post-process `1_to_4.csv` to obtain graphs:

      cd ~/gits/ns3_testbed/testbed_monitor
      ./plot_analytics.py 1_to_4.csv "1_to_4 1 meter spacing", -m 30 -w 1_to_4

Here are the results:

Latency point plot:

![Latency point plot](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/1_to_4_1_meter_latency_points.png)

Latency:

![Latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/1_to_4_1_meter_latency.png)
