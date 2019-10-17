The testbed monitor consists of the testbed monitor GUI and a post-processing program for producing plots.
The testbed monitor captures information about packet flow between robots and 1) displays this information in a real-time table and 2) saves the packet flow log to a file so flow plots may be generated.

# Running the Testbed monitor
Start the testbed monitor GUI in its own command window:

    cd  ~/gits/ns3_testbed/testbed_monitor
    ./testbed_monitor.py [-o <output file>]

The optional output file defaults to `_output_file`.

Stop the testbed monitor by closing the GUI window and then pressing `Ctrl-C` in the window it was launched from.

It is good to have the testbed monitor running before running the robots because the robots will block if the named Linux pipe, which the testbed GUI drains, fills up.  Also, this allows the output file to capture all packets.

When working smoothly, latency variance in the GUI table will stabilize and the message index will increment at a consistent rate.  The ns-3 program will say "Hard real-time limit exceeded" if it is unable to keep up with the network traffic load.

# Plotting flow analytics
Plot latency and loss analytics by running `plot_analytics.py`, specifying the input file, maximum latency, and whether to write the plots to .png files:

    cd ~/gits/ns3_testbed/testbed_monitor
    ./plot_analytics.py <input file> <"title"> [-m <max latency>] [-b <bar period>] [-w <outfile prefix>]

# Details
The testbed GUI captures information about all messages sent between robots.  This information consists of:

* Source and destination robots participating in the flow.
* Subscription name.
* Payload size.
* Transmission nunber.
* Epoc time of the transmission, in nanoseconds.
* Latency between transmission from source to destination, in milliseconds.

The testbed GUI presents this information two ways:

* In a table, refreshed once per second.
* In the output file in CSV format.  Use `testbed_monitor/plot_analytics.py` to plot statistics about the information flows.

Internally, network metadata is managed as follows:

* All transmitted data is timestamped before it is sent.
* Latency is calculated for all received data by subtracting receipt time from transmit time.
* When robots receive data, they send a receipt event to a named Linux pipe.  This event includes the robot name, subscription name, data size, and latency.  The pipe is locked when writing to it to avoid collisions.
