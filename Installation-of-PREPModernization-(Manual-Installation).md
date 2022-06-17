# Installation of PREPModernization (Manual Installation)

## Manual/Custom Install Instructions:

**These Instructions are for if you’re using a custom/manual
installation of OTSDAQ**  
**If you are using the virtual machine, use the guide on the page
“[[Installation of PREPModernization]]” to setup prepmodernization
for your OTSDAQ Install**

If you want to setup OTSDAQ on your own linux environment and/or
customize it more to your use case, use the instructions listed
[**here**](https://cdcvs.fnal.gov/redmine/projects/otsdaq/wiki) for
installing the core OTS-DAQ packages. **This must be done first!** Once
the OTSDAQ core dependencies are set up, the PREP Modernization
repository can be installed.

***Note:*** mrb and git must be installed/configured for these commands
to work correctly, **For each new terminal window/session that you
intend to run OTS or MRB from**, make sure that in the install
directory, you’ve run

    source setup_ots.sh

  
to setup the paths needed for MRB and OTS to work correctly.

### Download PREPModernization:

For write access to the repository, If you are one of the project
managers and plan on making modifications to the code, you can checkout
the repository doing the following assuming you have valid kerberos
credentials,

    cd $MRB_SOURCE # this is the 'srcs' directory that will be set in the course of setting up OTS-DAQ
    mrb gitCheckout -d otsdaq_prepmodernization ssh://p-prepmodernization@cdcvs.fnal.gov/cvs/projects/prepmodernization

Otherwise, you can just clone the directory using the http sever,

    cd $MRB_SOURCE # this is the srcs directory that will be set in the course of setting up OTS-DAQ
    mrb gitCheckout -d otsdaq_prepmodernization http://cdcvs.fnal.gov/projects/prepmodernization

<u>**This guide assumes that you OTSDAQ install is not a default
installation, and therefor any commands here will have to be edited to
match your configuration**</u>

### Copy the PREPModernization Databases:

The first thing you need to do is copy the required databases, they are
locaed within the Data/ConfigurationInfo folder within the
osdaq_prepmodernization directory:

        cp <Your OTS Install Directory>/srcs/otsdaq_prepmodernization/Data/ConfigurationInfo/FENIMPlusInterfaceConfigurationInfo.xml <Your OTS User Data Directory>/ConfigurationInfo/FENIMPlusInterfaceConfigurationInfo.xml
        cp <Your OTS Install Directory>/srcs/otsdaq_prepmodernization/Data/ConfigurationInfo/FENIMPlusInterfaceOptionalConfigurationInfo.xml <Your OTS User Data Directory>/ConfigurationInfo/FENIMPlusInterfaceOptionalConfigurationInfo.xml 

Next, copy the example data:

        cp <Your OTS Install Directory>/srcs/otsdaq_prepmodernization/Databases/FENIMPlusInterfaceConfiguration/* <Your OTS User Database Diectory>/FENIMPlusInterfaceConfiguration/
        cp <Your OTS Install Directory>/srcs/otsdaq_prepmodernization/Databases/FENIMPlusInterfaceOptionalConfiguration/* <Your OTS User Database Diectory>/FENIMPlusInterfaceOptionalConfiguration/

### Setup configuration webapp:

To setup the webapp, you will need to setup a symlink that’s required
for it to work:

    ln -sfn <Your OTS Install Directory>/srcs/otsdaq_prepmodernization/UserWebGUI <Your OTS Install Directory>/srcs/otsdaq_utilities/WebGUI/NimPlusWebPath

You will also need to create an entry within OTSDAQ for the NIM+ Icon to
show up on it’s desktop

To do this, on the OTSDAQ desktop, open the “Configure” app, then select
testContext (or whatever context you want the icon to be present in) \>
DesktopIcon \> (Current Version: x), and in the bottom lefthand corner,
hit the “+” to add a new row to the table. Populate the table as
Follows:

|              |            |               |                   |                          |                             |              |                                               |                                    |                            |
|--------------|------------|---------------|-------------------|--------------------------|-----------------------------|--------------|-----------------------------------------------|------------------------------------|----------------------------|
| **IconName** | **Status** | **Caption**   | **AlternateText** | **ForceOnlyOneInstance** | **RequiredPermissionLevel** | **ImageURL** | **WindowContentURL**                          | **LinkToApplicationConfiguration** | **LinkToApplicationUID**   |
| NIMPlus      | On         | NimPlusConfig | NIM+              | False                    | 1                           | 0            | /WebPath/NimPlusWebPath/html/NimPlus_app.html | XDAQApplicationConfiguration       | ConfigurationGUISupervisor |

If a field is not mentioned above, leave it at it’s default value
(Usually DEFAULT or NO_LINK). When complete, be sure to save the table
via the “Save Changes as a new version” button towards the top.

Next, you’ll need to add an entry for the NIMPlus in the FEInterface
table. To do this, on the OTSDAQ desktop, open the “Configure” app, then
select defaultConfig (or whatever configuration you want to use the
NIMPlus in) \> FEInterface \> (Current Version: x), and in the bottom
lefthand corner, hit the “+” to add a new row to the table. Populate the
table as Follows:

|                        |                    |            |                           |                                 |                     |                             |
|------------------------|--------------------|------------|---------------------------|---------------------------------|---------------------|-----------------------------|
| **FEInterfaceGroupID** | **FEInterfaceUID** | **Status** | **FEInterfacePluginName** | **LinkToFETypeConfiguration**   | **LinktoFETypeUID** | **CommentDescription**      |
| FEGroup0               | NimPlus0           | On         | FENimPlusInterface        | FENIMPlusInterfaceConfiguration | NimPlus0            | Front End NIMPlus interface |

Note that the LinktoFETypeUID MUST match the UID of a NIMPlus entry in
the FENIMPlusInterface/FENIMPlusInterfaceOptional tables, and that it’s
reccomended to use the same UID as your FEInterfaceUID. Along with this,
your FEInterfaceGroupID must also be present in the FESupervisor table.
FEGroup0 should be the default group present, but if you would like to
use a different group, you must add it to the table first. The above
examples are designed to work with the example configurations provided,
but as long as these requirements are met, any UID will work. You will
also have to add an entry in this table for each NIMPlus you are using,
along with corresponding entries in the
FENIMPlusInterface/FENIMPlusInterfaceOptional tables (if not using the
“Add new NIMPlus…” option in the webapp).

Finally, you will need to add/modify some paths that are in your
setup_ots.sh file, this is located within the root directory of of your
OTS Install directory. Open it with your favorite text editor (nano is
recommended if you don’t have one) and add the following lines:

    export USER_WEB_PATH="<Your OTSDAQ Install Directory>/srcs/otsdaq_prepmodernization/UserWebGUI"  
    echo "Your User Web Path is now USER_WEB_PATH = ${USER_WEB_PATH}"

Once done with that, re-run setup_ots.sh and rebuild OTSDAQ:

    unsetup_all   #unsetup everything
    source setup_ots.sh
    mrb b #recompile  (may need to use mrb z to clean all)

PREPModernization is now successfully installed! To confirm that
everthing works, you should be able to open up the NIMPlus webapp via
the “NIM+” icon on the OTSDAQ Desktop, and if you copied the example
data, see the fields populated with example data.

**NOTE: The NIMPlus <u>must</u> be configured correctly before
attempting to use it, the example configuration is not fit to be used
out of the box! Follow the guide on this page: [[Configuring the
NIMPlus]] for first time setup!**
