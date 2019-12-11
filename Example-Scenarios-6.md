Here we examine:

* Configurations that cause 802.11 ack to fail: size of packet, number of Tap devices.
* Operational scenarios, e.g. telemetry and video data.
* Operating at simtime where simtime is slower than wall time.  This may need subscriptions to wait on simtime before transmitting periodic messages.

# ACK Failure
ACK fails when there are more than 5 nodes.  ACK has been observed to work for a while then fail when there are 4 nodes.

Using 4 nodes, simtime, I was able to start a run that provided one ACK and missed the other three.  From there, I was able to leave the DDS side running, quickly stop ns-3, recompile to generate full Wifi diagnostics, then re-start ns-3 to capture network traffic and Wifi diagnostics.

Comments about using 4 nodes:

* When ns-3 prints Wifi diagnostics, performance degrades.

Here are setup steps:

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

Start Wireshark for performing packet analysis on pcap files created by ns-3 by running `ns3_mobility`:

    wireshark

Look at one of the generated pcap files, for example `~/gits/ns3_testbed/ns3_programs/build/ns3_mobility_capture-0-0.pcap`.  Do this in Wireshark using menu File | Open.  Scroll down to pass DDS and ad hoc setup.  Here we see the expected transmits consisting of 4 messages by 8 repeats each.  Increasing packet size does not cause ack to show up.  Increasing packet size to 10,000 bytes causes packet fragmentation, multiple re-sends on each fragment, no ack.

Set up with 6 Tap devices:

    sudo ./nns_setup.py setup -c 6

Now acks work fine.  Increasing packet size to 10,000 bytes fragments as expected, ack works fine.

Running 6 Tap devices, 6 robots has ack on first four, missing ack on fifth.  Same with 7 and 8 Tap devices.

Deleting and then reinstalling Tap devices produces a different setup because device indexes are not re-used.  Reboot is required to recreate initial conditions.

