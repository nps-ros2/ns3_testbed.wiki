In [[Example Scenarios 4]] we examined inconsistency in latency.  Here we show that our latency is impacted by 802.11 management and control, https://wiki.wireshark.org/Wi-Fi and https://wiki.wireshark.org/CaptureSetup/WLAN.

# Examining 802.11 ACK
The "Capture All" feature in ns-3 shows that 802.11 ack packets are returned when a packet is received.  This happens in the MAC layer below IP, and is not captured in the default Wireshark configuration.  When the sender does not receive an 802.11 ack, it retransmits.  This happens 8 times, then gives up.  When the sender receives an ack, which happens on the first try, if it happens, the sender moves on.  This explains why there is typically either a 2 ms delay or a 16 ms delay.  After reboot, I have observed a 2 ms delay on the first transmit, then a 16 ms delay on the second, third, and fourth transmits.  I have observed a 2 ms delay on 2 transmits and a 16 ms delay on 2 transmits.  After adding network ports and restarting the ns-3 program, I have observed a 2 ms delay on all 4 transmits, which is what we expected in the first place.

The problem is that 802.11 ack data is not being sent back.  The amount of failure seems to be affected by network device settings.  Here is an example capture of latency where more network devices are added (increased from 5 to 13) during the capture:

![latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/z191126_latency.png)

Here are example ns-3 pcap capture times at R1, where time is in seconds:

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

Capture times at R2 are all 44 microseconds later except the final ack, whose receipt time, .011670, happens before its transmit time, .011698, which is impossible.  The final ack receipt time for R3, R4, and R5 is equal to the ack transmit time at R1, .011698.

What is happening is that packets are transmitted eight times, incurring an eight-transmission delay, or are transmitted once, satisfied by an 802.11 ack.

# Sim time vs Wall time
After restoring our network back to 5 network devices, where we do not see 802.11 ack responses and we see everything being transmitted 8 times, we compare sim time performance vs. wall time performance.  Here is the plot:

![simtime latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/z191126b_latency.png)

The left side is timing with running ns-3 in simulation time.  The right side is timing with ns-3 synchronized to wall time.  Every 0.5 seconds wall-time, the ROS2 thread issues a DDS transmit from R1 to R2, R3, R4, and R5.  In simulation time, you see that ns-3 simulates the 48 ms of wall-time activity in about 17 ms.  ns-3 pcap inspection verifies that in both sim time and wall time, packets are being resent 8 times and no 802.11 ack responses are being sent.  The results of this plot show that running ns-3 in sim time does not make the 802.11 ack responses show up.  So far, the only control identified for making 802.11 ack responses show up is adding more network devices.
