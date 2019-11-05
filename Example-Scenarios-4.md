# Inconsistency in Latency
Here we document inconsistency in latency given the same configuration.

Running with the testbed monitor is optional.  We can perform post-processing from logs captured from the Linux pipe (`-p` option) or from verbose output (`-v` option).

Start the ns3-simulator with five nodes in range, one center node and four nodes one meter out:

    cd ~/gits/ns3_testbed/ns3_programs/build
    ./ns3_mobility -s ns3_defaults.csv -c 5

Start the robots in root with one talker and four listeners with `best_effort` QoS:

    sudo /bin/bash
    cd ~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner
    ./testbed_runner -c 5 -i example_keep_last_5.csv -n -v

Latency appears to vary.  Here is the same "configuration" on different days:

![1.5ms latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/1_to_4_1_meter_latency.png)

![12 ms latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/12_ms_delays_latency.png)
