See [[Workflow]] for details on setting up and running these examples.

# R1 to R2
This example shows latency over about 15 minutes for 500 byte traffic from R1 to R2 transmitted at 10 Hz.

## Setup
Prepare scenario CSV file `scenario1.csv` in `cd ~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner` as follows:

    Publish,,,,,,,
    Node,Subscription,Frequency,Size,History,Depth,Reliability,Durability
    R1,odometry,10,500,keep_last,0,reliable,volatile
    ,,,,,,,
    Subscribe,,,,,,,
    Node,Subscription,History,Depth,Reliability,Durability,,
    R2,odometry,keep_last,0,reliable,volatile,,

## Run

* Start the Testbed GUI:

      cd ~/gits/ns3_testbed/ns3_testbed_gui
      ./tg.py -o scenario1_data.csv

* Start ns-3 to support two robots:

      cd ~/gits/ns3_testbed/ns3_mobility/build
      ./ns3_mobility -c 10 -l 2

* Start the two robots given the `scenario1.csv` scenario:

      sudo /bin/bash
      cd ~/gits/ns3_testbed/cpp_testbed_runner/build/cpp_testbed_runner
      ./testbed_runner -c 2 -i scenario1.csv -n -p

* Allow the simulation to run, then stop the started programs.

## Analysis
Create the plot from the generated `scenario1_data.csv` file:

    cd ~/gits/ns3_testbed/py_plot
    ./plot_latency.py -i ../ns3_testbed_gui/scenario1_data.csv -m 3 -w "Scenario 1"

Here is the output:

https://github.com/nps-ros2/ns3_testbed/blob/master/doc/plots/large_dataset.csv.pdf

In looking at this, we make some observations:

* Average latency is about 1 ms.
* There appear to be three popular latency values: 0.7 ms, 0.9 ms, 1.1 ms.
* There is jitter.
* There is periodicity, possibly caused by active background processes running in the background at scheduled intervals.

# One Robot Talking to Four
Scenario file:

    Publish,,,,,,,
    Node,Subscription,Frequency,Size,History,Depth,Reliability,Durability
    R1,odometry,10,500,keep_last,0,reliable,volatile
    ,,,,,,,
    Subscribe,,,,,,,
    Node,Subscription,History,Depth,Reliability,Durability,,
    R2-5,odometry,keep_last,0,reliable,volatile,,

