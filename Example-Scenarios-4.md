# Inconsistency in Latency
Here we document inconsistency in latency given the same robot configuration.  As part of this study, we simplified, standardized, and upgraded our testbed setup as follows:

* We removed the Linux Pipe.  Although tests show that using this does not impact measurements, removal simplifies the testbed.
* We now log using the ROS2 logger.  The ROS2 logger is the standard ROS2 provision for logging.
* We removed the testbed monitor GUI.  Although only coupled by the Linux pipe, removal simplifies the testbed.  Our post-processing is now compatible with ROS2 log syntax.  The GUI can still be used if the Linux pipe is enabled via the `-p` option.
* We now use standard ns-3.  Although latency detection does not impact performance, it is cleaner to say that we use the standard ns-3 configuration.  Latency detection is useful for identifying when ns-3 cannot keep up.  
* We use the latest ns-3.  We upgraded from ns-3.29 to ns-3.30.1.

Note that we must use network namespaces.  Here is an article about network namespace scalability: https://netdevconf.info/1.2/papers/pj-netdev-1.2.pdf.

Start the ns3-simulator with five nodes in range, one center node and four nodes one meter out:

    cd ~/gits/ns3_testbed/ns3_programs/build
    ./ns3_mobility -s ns3_defaults.csv -c 5

Start the robots in Root with one talker and four listeners with `best_effort` QoS:

    sudo /bin/bash
    cd ~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner
    ./testbed_runner -c 5 -i example_keep_last_5.csv -n -v

Latency appears to vary.  Here is the robot configuration on 11/4:

![1.5ms latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/1_to_4_1_meter_latency.png)

Here is the robot configuration on 11/5:

![12 ms latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/12_ms_delays_latency.png)

Here is the robot configuration on 11/5 with ns-3 upgraded to v3.30.1:

![new ns3 latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/new_ns3_latency.png)

Here is the same plot as above but with ns-3 running CSMA Wired for the last few minutes:

![new ns3 latency plus](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/new_ns3_plus_latency.png)

Here is the latency point plot after running for about 20 hours.  Points for CSMA Wired are included, then Wifi was resumed.  Note that over time, some listeners stopped working.  R1 to R3 and R1 to R5 stopped and resumed twice.

![new ns3 latency long](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/new_ns3_long_latency_points.png)

Here is the latency point plot measured the next day:

![new ns3 latency point plot later](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/latency_191107_latency_points.png)

and its associated averaged graph:

![new ns3 latency plot later](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/latency_191107_latency.png)