In [[Example Scenarios 4]] we examined inconsistency in latency.  Here we show that our latency is impacted by 802.11 management and control.  Specifically, when an 802.11 package is transmitted, the sender must receive an 802.11 ACK or the package will be considered lost.

We can observe  802.11 MAC packets by capturing all ns-3 packets.  We cannot observe 802.11 MAC packets using Wireshark.  Here are some Wirshark Wifi links: https://wiki.wireshark.org/Wi-Fi and https://wiki.wireshark.org/CaptureSetup/WLAN.

# Examining 802.11 ACK
The "Capture All" feature in ns-3 shows that 802.11 ack packets are returned when a packet is received.  This happens in the MAC layer below IP, and is not captured by Wireshark.  When the sender does not receive an 802.11 ack, it retransmits.  This happens 8 times, then gives up.  When the sender receives an ack, the transmission is considered received.  This explains why there is typically either a 2 ms delay (802.11 ack came back) or a 16 ms delay (8 transmits were sent).  This behavior can be manipulated by adjusting the number of Tap devices.  When there are only five Tap devices, I have observed a 2 ms delay on the first transmit, then a 16 ms delay on the second, third, and fourth transmits.  When there are more Tap devices, I have observed a 2 ms delay on two transmits and a 16 ms delay on the other two transmits.  After adding network ports and restarting the ns-3 program, I have observed a 2 ms delay on all four transmits, which is what we expected in the first place.

The problem is that 802.11 ack packets are not being sent back.  Whether 802.11 ack packets are sent seems to depend on the number of network Tap devices configured for the system.  Here is an example capture of latency where more network Tap devices are added (increased from 5 to 13) during the capture:

![latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/z191126_latency.png)

Here are example latency values, in seconds, captured at R1 using ns-3.  These values correspond to timing at the right of the graph:

    .003311 (R5)
    .003527
    .003806
    .004913
    .006821
    .009530
    .009732
    .011042

    .011249 (R4)
    .011337 ack

    .011380 (R3)
    .011468 ack

    .011610 (R2)
    .011698 ack

Latency values for R2 are the same as those for R1 except their values are 44 microseconds longer and except for the final ack timing, which does not make sense.  For R1, the final ack, .011670, happens before its transmit time, .011698, which is impossible.  For R3, R4, and R5, the final ack time is the same as the ack transmit time at R1, .011698.

# Sim time vs Wall time
After restoring our network back to 5 network devices, where we do not see 802.11 ack responses and we see everything being transmitted 8 times, we compare sim time performance vs. wall time performance.  Here is the plot:

![simtime latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/z191126b_latency.png)

The left side is timing with running ns-3 in simulation time.  The right side is timing with ns-3 synchronized to wall time.  Every 0.5 seconds wall-time, the ROS2 thread issues a DDS transmit from R1 to R2, R3, R4, and R5.  In simulation time, ns-3 simulates the 48 ms of wall-time activity in about 17 ms.  ns-3 pcap inspection verifies that in both sim time and wall time, packets are being resent 8 times and no 802.11 ack responses are being sent.  Given this plot, it is evident that running ns-3 in sim time does not make the 802.11 ack responses show up.  802.11 ack responses show up by adding more network devices.

# Remove the ACK
Above, we identified:

* Receiving Wifi nodes may or may not return an 802.11 ack response.
* The message is transmitted eight times when the 802.11 ack is not received.
* Adding network devices to the OS helps nodes respond with 802.11 ack, reason not identified.

Now we examine performance when the retry count is 0.  Specifically, we set the maximum number of retransmission attempts for RTS and DATA packets to 0.  Using ns-3 file `~/repos/ns-allinone-3.30.1/ns-3.30.1/src/wifi/examples/wifi-manager-example.cc` as an example, we add this configuration to our ns-3 program:

    ns3::Config::SetDefault ("ns3::WifiRemoteStationManager::MaxSlrc", ns3::UintegerValue (0));
    ns3::Config::SetDefault ("ns3::WifiRemoteStationManager::MaxSsrc", ns3::UintegerValue (0));

The left side of this plot shows the result of removing retries:

![no ack latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/z191127b_latency.png)

A pcap analysis of ns-3 traffic shows that no 802.11 ack packets are sent.

The right side of the plot above shows timing when the system is reconfigured to enable retries and to send 802.11 ack signals.  Latency increases in response to the 802.11 ack packets being sent.

# Conclusions

* There may be a timing bug in how ns-3 manages 802.11 ack responses, which we might want to report.
* We have a workaround: ns-3 correctly manages 802.11 ack responses when we add additional unused network devices to the OS.

# Comments
* The Ad hoc Wifi and DDS protocols both try to manage dynamic network configuration, resulting in network traffic that burdens any existing load.  I might recommend that they are not used together when scalability of swarm size might be an issue.