Here we examine:

* Configurations that cause 802.11 ack to fail: size of packet, number of Tap devices.
* Operational scenarios, e.g. telemetry and video data.
* Operating at simtime where simtime is slower than wall time.  This may need subscriptions to wait on simtime before transmitting periodic messages.

# Examination of ACK
Start with 5 Tap devices:

    cd ~/gits/ns3_testbed/scripts/
    sudo ./nns_setup.py setup -c 5

Start ns-3 with default fixed antenna positions:

    cd ~/gits/ns3_testbed/ns3_programs/build
    ./ns3_mobility -c 5

Using `example_keep_last_5.csv`:

    Publish,,,,,,,
    Node,Subscription,Frequency,Size,History,Depth,Reliability,Durability
    R1,odometry,2,10,keep_last,5,best_effort,volatile
    ,,,,,,,
    Subscribe,,,,,,,
    Node,Subscription,History,Depth,Reliability,Durability,,
    R2-5,odometry,keep_last,5,best_effort,volatile,,

start robots with one talker and four listeners:

    sudo /bin/bash
    cd ~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner
    ./testbed_runner -c 5 -i example_keep_last_5.csv -n -v