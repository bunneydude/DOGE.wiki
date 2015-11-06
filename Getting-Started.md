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

Finally, we need to install the Python modules for socketIO, Python IPC, and cobs libraries using pip.

If you don't have it installed already, you can get pip with:

  `opkg install python-pip`

Install the modules:

   `pip install socketIO_client sysv_ipc cobs`

If you get the error:

   `ImportError: No module named pkg_resources`

Run the following (taken from this [community post](https://communities.intel.com/thread/55692?start=105&tstart=0))

   `curl https://bootstrap.pypa.io/ez_setup.py | python`

Switch into the $DOGE_ROOT/linux/doge/core directory and modify the setup_protocol.sh DOGE_DIR to point to your $DOGE_ROOT. Then run setup_protocol.sh.

   `./setup_protocol.sh`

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

**WARNING: Do not open the *.ino files in the local DOGE git workspace. nodeCtrl FW cannot be compiled this way.**

4. Clean any symlinked files using "./setup_msp430.sh clean"

5. Symlink files in DOGE to a nodeCtrl project using "./setup_msp430.sh"

6. Launch Energia

7. Open nodeCtrl.ino in your Energia libraries directory.

8. Click File->Preferences, and check "Use external editor". This step will prevent Energia from undoing or modifying the changes made in a normal text editor/IDE.

9. Finally, click "Sketch->Verify /Compile".

##LPC Leaf Node Compilation

Compiling FW for the LPC Leaf Nodes requires the LPC Xpresso IDE and its supplied libraries.

###LPC Xpresso Installation Steps

1. Download and install LPC Xpresso from https://www.lpcware.com/lpcxpresso/download.

2. Launch LPC Xpresso.

3. In the Quickstart Panel, Click "Import Project(s)"

4. Under "Project archive (zip)", click "Browse…"

5. In the "Select the archive containing the projects to import" window, open the CMSIS_CORE folder and select the "CMSIS_CORE_Latest.zip" file.

6. Click "Next" to continue.

7. Select "CMSIS_CORE_LPC8xx", and click "Finish".

###Setup LPC812 nodeCtrl project in Xpresso
1. Right Click inside the Project Explorer window and select "New Project".

2. Expand the "C/C++" options and select "LPCXpresso C Project." Click "Next" to continue.

3. Expand the LPC8xx options and Select "LPC81x -> C Project". Click "Next" to continue.

4. Name the project "lpc812_nodeCtrl". Click "Next" to continue.

5. Select the "LPC812" MCU target under "LPC8xx". Click "Next" to continue.

6. On the CMSIS Library Project Selection page, under "CMSIS Core Library", select "CMSIS_CORE_LPC8xx". Click "Next" until you reach the MTB Options page.

7. Uncheck "Enable definition of buffer array for MTB". Click "Next" to continue.

8. On the "Other Options" page, uncheck "Enable Linker Support for CRP".

9. Click "Next" and Finish.

10. In the setup_lpc812.sh script, change the XPRESSO_LIB_DIR to match the lpc812_nodeCtrl workspace irectory.

11. Run setup_lpc812.sh script to symlink all the files in nodeCtrl to your LPC Xpresso project

12. In LPCXpresso, Press "F5" to refresh the Project Explorer Window.

13. Delete "lpc812_nodeCtrl.c" added as part of the new project wizard. 

14. Right click on the "lpc812_nodeCtrl" folder and click "Properties".

15. In the C/C++ Build->Settings page, click on the "Tool Settings" tab.

16. Click on the + Icon (Add…) under MCU Compiler Options->Includes to add all the folders under the workspace src directory.

17. Then click on the "Build Steps" tab.

18. Click "Edit…" in the Post-build steps and remove the "# " from these two commands to uncomment them: 

    `# arm-none-eabi-objcopy -v -O binary "${BuildArtifactFileName}" "${BuildArtifactFileBaseName}.bin"`

    `# checksum -p ${TargetChip} -d "${BuildArtifactFileBaseName}.bin"`

19. Then add this command after the checksum:

    `arm-none-eabi-objcopy -I binary "${BuildArtifactFileBaseName}.bin" -O ihex "${BuildArtifactFileBaseName}.hex"`

20. Click "OK".

###Flashing the Leaf Nodes (Windows)

1. Download and install Flash Magic from http://www.flashmagictool.com/.

2. Run Flash Magic.

3. In the "Step 1 - Communications" box:
    
    a. Select "LPC812M101JD20".
		
    b. Select the COM Port for your serial cable.
    
    c. Select None(ISP) under "Interface".
    
    d. Enter 14.746 under "Oscillator(MHz)".

4. In the "Step 3 - Hex File" box, browse to your hex file in the build output directory of your LPC Xpresso workspace (e.g. workspace\lpc812_nodeCtrl\Debug\lpc812_nodeCtrl.hex).

5. In the "Step 4 - Options" box, select "Verify after programming".

6. Connect the TX pin on your serial cable to the RX pin on the leaf node.

7. Connect the RX pin on your serial cable to the TX pin on the leaf node.

8. Pull the ISP pin on the LPC812 low.

9. Pull the Reset pin on the LPC812 low briefly and then leave it disconnected.

10. In "Step 5 - Start!", click the Start button.

##GCC Tools for ARM Embedded Processors

1. Install [GNU C (GNU Tools for ARM Embedded Processors)](https://launchpad.net/gcc-arm-embedded/+download)

2. Add GNU C (GNU Tools for ARM Embedded Processors) bin directory to your PATH

    export PATH=$PATH:/c/Program\ Files\ \(x86\)/GNU\ Tools\ ARM\ Embedded/4.9\ 2014q4/bin
