# Installation of PREPModernization

## Quickstart (Virtual Machine) instructions:

\*These Instructions are for if you’re using the OTSDAQ Virtual Machine,
found
[here\*](http://otsdaq.fnal.gov/tutorials/first_demo/container.html?index=0)  
**If you are NOT using the virtual machine, use the guide on the page
“[[Installation of PREPModernization (Manual Installation)]]” to
setup prepmodernization for your OTSDAQ Install**

First, Download, install and start the OTSDAQ Virtual Machine from
[here](http://otsdaq.fnal.gov/tutorials/first_demo/container.html?index=0)
if you haven’t done so already.

**Ensure that, as the install instructions for the VM say, you have set
the VM’s CPU Cores/RAM to an amount that your computer can handle, if
you don’t, the installation of PREPModernization can crash/fail.**

Once the VM is running, on it’s desktop, open the folder “Links for
otsdaq”

![](FindFolder.png)

and run the “install ots repo” script.

![](FindScript.png)

When prompted for what repository to install, type “prep” (no
quotations),

![](TypeRepo.PNG)

hit enter, and confirm that you want to install the repository.

![](ConfirmInstall.PNG)

The repository will install and build the new additions, this might take
some time.

![](BuildingRepo.PNG)

You will get a message once the installation process is complete.

![](InstallComplete.PNG)

Next, Select the “Start OTS” icon on the desktop,

![](FindStartOTS.png)

and launch in “normal mode”.

![](StartOTS.PNG)

PREPModernization is now successfully installed and you’re ready to use
the NIMPlus with OTSDAQ! To confirm that everthing works, you should be
able to open up the NIMPlus webapp via the “NIM+” icon on the OTSDAQ
Desktop and see the fields populated with example data.

![](FindNimConfig.png)

**NOTE: The NIMPlus <u>must</u> be configured correctly before
attempting to use it, the example configuration is not fit to be used
out of the box! Follow the guide on this page: [[Configuring the
NIMPlus]] for first time setup!**
