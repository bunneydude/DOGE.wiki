Describes how to get a network up and running.


Setup Info
==========
###Setup Edison for talking to nodes
(required files are currently on the develop branch, not master)

Launch Arduino sketch:

* Copy radio_proxy.cpp.elf to /sketch
* chmod a+x radio_proxy.cpp.elf
* ./radio_proxy.cpp.elf /dev/null /dev/ttyGS0

Install python module sysv_ipc:

* Follow the steps under /doge/libs/sysv_ipc.txt.

Build shared library for protocol code:

* run the script setup_protocol.py located in /linux/doge/core


##LPC Leaf Node Compilation

##Cygwin
1 Install [GNU C (GNU Tools for ARM Embedded Processors)](https://launchpad.net/gcc-arm-embedded/+download)

2 Add GNU C (GNU Tools for ARM Embedded Processors) bin directory to your PATH

    export PATH=$PATH:/c/Program\ Files\ \(x86\)/GNU\ Tools\ ARM\ Embedded/4.9\ 2014q4/bin
