# PREP Modernization

\< Under Construction \>

Welcome to the PREP Modernization project pages.

The goal of our PREP Modernization work is to provide modern
replacements for some of our older PREP modules. In this development,
the use of general-purpose FPGA cards, mezzanine cards for specific
interface functionality, and flexible firmware allows us to provide the
traditional functionality of these modules while also providing more
modern features, like remote control. This development is part of our
off-the-shelf DAQ work, which seeks to provide ready-to-use data
acquisition solutions for users.

The first module that we have developed is a NIM coincidence module that
is also easily used as a trigger module. It consists of a NIM+ mezzanine
card that accepts 4 input signals and a CAPTAN+ general-purpose FPGA
board, all of this packaged in a NIM box housing. We refer to this
integrated package as a NIMPlus module, and it has the following
features:

-   4 Channels of NIM inputs with software adjustable DACs (LEMO
    connector interfaces).
    -   In addition, there are 4 LVDS input pairs available on a 10 pin
        header. These are unused in the current firmware load but they
        could be enabled to give up to 8 independent inputs on a single
        NIM Module. The logic tree would need to be expanded to make
        them available on the coincidence logic.
-   The ability to suppress triggers via several methods:
    -   Time based veto (once started, a counter based on a fixed clock
        period will inhibit further trigger outputs until the counter
        has reached a programmed count)
    -   Pre-scaler veto (once started, subsequent events that would have
        created a trigger actually do not until a programmed count of
        input events is reached)
    -   External input (an external input can suppress the output of
        triggers based on a logic level)
-   The 4 NIM channel inputs are available now for a sum of products
    representation of signal combinations. This yields up to 16 input
    patterns that can be selected to generate a trigger. 8 inputs would
    support up to 256 such terms.
-   4 NIM functional outputs are available. Additionally, so are LVDS
    and TTL versions of the same signal (you get more than 4 connections
    but only 4 functional outputs). The outputs can support multiple
    functional outputs if they are not needed simultaneously (the
    outputs all have a mux on them to select different output
    definitions and are also used for debugging).
-   Depending on the different outputs needed, you could use one of the
    4 output channels to send a busy signal.
-   We believe that the set of inputs contributing to a trigger decision
    are captured and can be read out. If not, this can be developed.

At the moment, the software that is used to configure the NIM+ module
and run stand-alone tests is based on our *otsdaq* software. This
software is part of the *otsdaq* project mentioned earlier, and it can
be installed and run on Linux computers with certain versions of the
operating system or on a wider set of computers through the use of a
virtual machine. At the moment, our recommendation is that users take
advantage of the virtual machine option, and the instructions for doing
that are here:

-   Download and install the virtual machine via the instuctions
    [**here**](http://otsdaq.fnal.gov/tutorials/first_demo/container.html?index=0)
-   Once the virtual machine is downloaded and installed, proceed to
    [[Installation of PREPModernization]]

Users who need additional functionality or already have an existing
OTSDAQ installation may install the PREP Modernization software
directly, and instructions for doing so can be found here:
[[Installation of PREPModernization (Manual Installation)]]

Once you have installed the OTSDAQ and PREP Modernization software,
you’ll be ready to communicate with the NIM+ module, and the
instructions to do that are here: [[Configuring the NIMPlus]].

## Useful links

Wiki syntax
[**Here**](https://cdcvs.fnal.gov/redmine/projects/fermi-redmine/wiki/RedmineWikiFormatting)  
OTSDAQ Project
[**Here**](https://cdcvs.fnal.gov/redmine/projects/otsdaq)  
Instructions for setting up main version of OTSDAQ using MRB:
[**Off-the-Shelf
DAQ**](https://cdcvs.fnal.gov/redmine/projects/otsdaq/wiki/Instructions_for_using_MRB_with_OTSDAQ)
