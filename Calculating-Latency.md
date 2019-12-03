Network information used by `plot_latency.py` is made by running `testbed_runner` in verbose mode or by running the `testbed_runner` in pipe mode (`-p`) in tandem with the testbed GUI.  This network information consists of:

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
* When robots send data, they also send information receive data, they send a receipt event to a named Linux pipe.  This event includes the robot name, subscription name, data size, and latency.  The pipe is locked when writing to it to avoid collisions.
