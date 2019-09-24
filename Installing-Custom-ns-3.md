# Install Custom ns-3
We use the ns-3 Network Simulator to simulate Wifi communication between network namespaces.  Your robots will run within these network namespaces.

* Download ns-3.29 into `~/repos` using Mercurial (hg):

      sudo apt-get install mercurial
      mkdir ~/repos
      cd ~/repos
      hg clone http://code.nsnam.org/ns-3-allinone
      cd ns-3-allinone
      ./download.py -n ns-3.29

* Fix ns-3.29 sudo bug: In file `~/repos/ns-3-allinone/ns-3.29/wscript` change line `program.create_task("SuidBuild")` to `program.create_task("SuidBuild_task")`.

* Copy ns-3 to a work area where we will customize it:

      cp -r ~/repos/ns-3-allinone ~/repos/ns-3-custom

* Customize our new ns-3 copy to warn instead of fail when ns-3 cannot keep up and accuracy jitter exceeds 100 ms.  Replace two files with files in the repository that have been modified to do this:

      cp ~/gits/ns3_testbed/ns3_mobility/ns_3_29_warn_mode/realtime-simulator-impl.cc ~/repos/ns-3-custom/ns-3.29/src/core/model
      cp ~/gits/ns3_testbed/ns3_mobility/ns_3_29_warn_mode/realtime-simulator-impl.h ~/repos/ns-3-custom/ns-3.29/src/core/model

* Now configure and build the custom ns-3 using the ns-3 `waf` build tool:

      cd ~/repos/ns-3-custom/ns-3.29
      ./waf configure --enable-sudo
      ./waf build
