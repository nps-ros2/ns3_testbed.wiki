ns-3 network simulator programs exist in the `~/gits/ns3_testbed/ns3_programs` directory.  More may readily be added.
# `ns3_mobility`
The `ns3_mobility` program models a Wifi ad hoc network where the first node is stationary and the remaining nodes move using the random walk mobility model: https://www.nsnam.org/docs/models/html/wifi.html.  Also see wifi-module-doc-5.pdf.

Here is our default configuration:

    // Wifi settings
    ns3::WifiHelper wifi;
    wifi.SetStandard(ns3::WIFI_PHY_STANDARD_80211a);
    wifi.SetRemoteStationManager("ns3::ConstantRateWifiManager",
                            "DataMode", ns3::StringValue("OfdmRate54Mbps"));
  
    // physical layer
    ns3::YansWifiChannelHelper wifiChannel(ns3::YansWifiChannelHelper::Default());
    ns3::YansWifiPhyHelper wifiPhy(ns3::YansWifiPhyHelper::Default());
    float p=16.0206; // default
    wifiPhy.Set("TxPowerStart", ns3::DoubleValue(p));
    wifiPhy.Set("TxPowerEnd", ns3::DoubleValue(p));
    wifiPhy.SetChannel(wifiChannel.Create());
  
    // ad-hoc Wifi network
    ns3::WifiMacHelper wifiMac;
    wifiMac.SetType("ns3::AdhocWifiMac");

This sets the following:

* 802.11 physical layer model to 802.11a.
* Data mode to `OfdmRate54Mbps`.
* Physical layer implementation to `YansWifi` with default power values.
* Network mode to `AdhocWifiMac`.

# `ns3_csma`
This program uses default CSMA (wired) settings:

    // install the CSMA devices onto our ns3_nodes
    ns3::CsmaHelper csma;
    ns3::NetDeviceContainer devices = csma.Install(ns3_nodes);

# Creating Other ns-3 Programs
To create other ns-3 programs: update `CMakeLists.txt`, run `cmake`, run `make`.