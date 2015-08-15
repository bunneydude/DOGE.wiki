The below assumes an environment variable named $DOGE_ROOT that points to the 'DOGE' folder of the repo. The packages used (git, pip) come from the opkg repo set up following the steps [here](alextgalileo.altervista.org/edison-package-repo-configuration-instructions.html).


Setup Webserver
===============
The currently installed modules are located at `$DOGE_ROOT/linux/webserver/node_modules`. You will require the following:

   `angular`
   `vis`
   `express`
   `ionic`
   `socket.io`
   `request`

The `angular` library is already part of the repo. 

The `vis` module is part of the repo as a submodule. If you didn't clone the DOGE repo w/ --recursive, the directory will be empty. If so, do the following:

   `cd $DOGE_ROOT/linux/webserver/node_modules/vis`

   `git submodule init`

   `git submodule update`

You should see git fetch the files. If you get the following error:

   `git: 'submodule' is not a git command. See 'git --help'`

Then your git does not have the submodule command. For a workaround you can still install vis through the nodejs package manager in the next step.

Now we can install the rest of the modules via the nodejs package manager. They are large packages, so don't be alarmed if it takes a few minutes.

   `cd $DOGE_ROOT/linux/webserver`

   `npm install express ionic socket.io request`

If you weren't able to set up the vis submodule above, run the following (also executed from the `$DOGE_ROOT/linux/webserver` directory):

   `npm install vis`

Finally, we need to install the Python module for socketIO using pip.

If you don't have it installed already, you can get pip with:

  `opkg install python-pip`

Install the module:

   `pip install socketIO_client`

If you get the error:

   `ImportError: No module named pkg_resources`

Run the following (taken from this [community post](https://communities.intel.com/thread/55692?start=105&tstart=0))

   `curl https://bootstrap.pypa.io/ez_setup.py | python`


###Running websever-only test

Start the server. Note, the name of the nodeJS binary is not the same for all systems. On Yocto (default of Edison) it's called 'node' but on Ubuntu you might see it as 'nodejs'.

   `cd $DOGE_ROOT/linux/webserver/js`

   `node server.js &`

Launch python script:

   `cd $DOGE_ROOT/linux`

   `python -m doge.scripts.doge_test &`

There should be a series of prints ending with "Successfully send network load message". Open an Internet browser and go to http://\<Edison's ip address>:8000

You should now see the Doge UI web page. The Network Graph view is available as one of the views controllable via the view select button at the top-right of the web page. 

When you're done, enter the following to stop the scripts

   `fg`

   \<ctrl-c>

Once for the python and again for the server.


Setup Edison for talking to nodes
=================================

Launch Arduino sketch:

* Copy radio_proxy.cpp.elf to /sketch
* `chmod a+x radio_proxy.cpp.elf`
* `./radio_proxy.cpp.elf /dev/null /dev/ttyGS0`

Install python module sysv_ipc:

* Follow the steps under /doge/libs/sysv_ipc.txt.

Build shared library for protocol code:

* run the script setup_protocol.sh located in /linux/doge/core

DOGE webserver access on a private LAN
=================================
When the Edison is on a private local area network, internet traffic trying to reach DOGE webserver port 8000 is typically blocked by the router firewall.  To work around this and enable DOGE webserver access externally, create a port forwarding rule from router port range 8000 to the Edison’s local IP, port 8000.  With this port forwarding rule in place, you should be able to access the webserver by entering the external IP address of your router(issued by your ISP) followed by :8000 e.g.  (http://184.196.235.197:8000).  On some router models, it isn’t clearly visible what your public IP address actually is, and if that’s the case a fast way to find this IP address is simply entering the search term “my IP address” into Google (Google Search has a dedicated feature just for this search term). 

Note that if you want to run DOGE python scripts from the internet you could also set up a port forwarding rule for SSH port 22, but this is not a good idea unless you disable password authentication and use something more secure like private/public key authentication instead.

Code compilation
================
##MSP430 BoosterPack
1. Download Energia from http://energia.nu/download/

2. Extract Energia to any location of your choosing.

3. In the DOGE root directory, open "setup_msp430.sh" and change the ENERGIA_LIB_DIRECTORY variable to point to the Energia libraries directory. 

4. Clean any symlinked files using "./setup_msp430.sh clean"

5. Symlink files in DOGE to a nodeCtrl project using "./setup_msp430.sh"

6. Launch Energia

7. Open nodeCtrl.ino in your Energia libraries directory.

8. Click File->Preferences, and check "Use external editor". This step will prevent Energia from undoing or modifying the changes made in a normal text editor/IDE.

9. Finally, click "Sketch->Verify /Compile".

##LPC Leaf Node Compilation

1. Download LPC Xpresso

2. Launch LPC Xpresso

3. In the Quickstart Panel, Click "Import Project(s)"

4. Under "Project archive (zip)", click "Browse…"

5. In the "Select the archive containing the projects to import" window, open the CMSIS_CORE folder and select the "CMSIS_CORE_Latest.zip" file.

6. Click "Next" to continue.

7. Select "CMSIS_CORE_LPC8xx", and click "Finish".

8. Right Click inside the Project Explorer window and select "New Project"

9. Expand the "C/C++" options and select "LPCXpresso C Project." Click "Next" to continue.

10. Expand the LPC8xx options and Select "LPC81x -> C Project". Click "Next" to continue.

11. Name the project "lpc812_nodeCtrl". Click "Next" to continue.

12. Select the "LPC812" MCU target under "LPC8xx". Click "Next" to continue.

13. On the CMSIS Library Project Selection, under "CMSIS Core Library", select "CMSIS_CORE_LPC8xx". Click "Next" until you reach the MTB Options page.

14. Uncheck "Enable definition of buffer array for MTB". Click "Next" to continue.

15. On the "Other Options" page, uncheck "Enable Linker Support for CRP".

16. Click "Next" and Finish.

17. In the setup_lpc812.sh script, change the XPRESSO_LIB_DIR to match the lpc812_nodeCtrl workspace directory.

18. Run setup_lpc812.sh script to symlink all the files in nodeCtrl to your LPC Xpresso project

19. In LPCXpresso, Press "F5" to refresh the Project Explorer Window.

20. Delete "lpc812_nodeCtrl.c" added as part of the new project wizard. 

##GCC Tools for ARM Embedded Processors

1. Install [GNU C (GNU Tools for ARM Embedded Processors)](https://launchpad.net/gcc-arm-embedded/+download)

2. Add GNU C (GNU Tools for ARM Embedded Processors) bin directory to your PATH

    export PATH=$PATH:/c/Program\ Files\ \(x86\)/GNU\ Tools\ ARM\ Embedded/4.9\ 2014q4/bin
