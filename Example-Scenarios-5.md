In [[Example Scenarios 4]] we examined inconsistency in latency.  Here we show 802.11 management and control, https://wiki.wireshark.org/Wi-Fi and https://wiki.wireshark.org/CaptureSetup/WLAN.

The "Capture All" feature in ns-3 shows that 802.11 ack packets are returned when a packet is received.  This happens in the MAC layer below IP, and is not captured in the default Wireshark configuration.  When the sender does not receive an 802.11 ack, it retransmits.  This happens 8 times, then gives up.  When the sender receives an ack, which happens on the first try, if it happens, the sender moves on.  This explains why there is typically either a 2 ms delay or a 16 ms delay.  After reboot, I have observed a 2 ms delay on the first transmit, then a 16 ms delay on the second, third, and fourth transmits.  I have observed a 2 ms delay on 2 transmits and a 16 ms delay on 2 transmits.  After adding network ports and restarting the ns-3 program, I have observed a 2 ms delay on all 4 transmits, which is what we expected in the first place.

The problem is that 802.11 ack data is not being sent back.  The amount of failure seems to be affected by network device settings.  Here is an example capture of latency where more network devices are added (increased from 5 to 13) during the capture:

![latency](https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/z191126_latency.png)

Here are example ns-3 pcap capture times at R1:

    03311 (R5)
    03527
    03806
    04913
    06821
    09530
    09732
    11042

    11249 (R4)
    11337 ack

    11380 (R3)
    11468 ack

    11610 (R2)
    11698 ack

Capture times at R2 are all 44 microseconds later except the final ack, whose receipt time, 11670, happens before its transmit time, 11698, which is impossible.  The final ack receipt time for R3, R4, and R5 is equal to the ack transmit time at R1, 11698.

What is happening is that packets are transmitted eight times, incurring an eight-transmission delay, or are transmitted once, satisfied by an 802.11 ack.
    