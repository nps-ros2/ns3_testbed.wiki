In [[Example Scenarios 5]] we found that ns-3 is failing to send ACK signals.  Here we examine conditions that cause ACK failure.  Examination includes:

* Increasing the number of Network devices.
* Increasing the size of the network.
* Adding ns-3 packet captures.
* Adding ns-3 Wifi diagnostic logging.

Findings:

* Maximum stable network size is 3 or 4 nodes.
* Adding ns-3 diagnostics degrades performance.
* Removing and adding network devices without rebooting degrades performance.
* ns-3 diagnostics are available.  ns-3 pcap reveals 802.11 MAC packets.  ns-3 Wifi logs create thousands of entries that map closely to ns-3 Wifi code.
* As node size increases to 5 or 6, DDS setup time takes several minutes.  Setup time increases when adding ns-3 diagnostics.
* There is no difference in performance between running ns-3 in wall-time mode and sim-time mode.

# Example Setup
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

