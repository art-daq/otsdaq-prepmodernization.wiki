# Configuring the NIMPlus

## First Time Setup

Upon a fresh installation, You should be able to open up the NIMPlus
webapp via the “NIMPlus” icon on the OTSDAQ desktop.  
![](FindNimConfig.png)  
There will be example configuration data loaded into this page, but it
is **<u>not</u>** sufficient to correctly run the NIMPlus. In order to
fully setup the NIMPlus, changes must be made in the following section:

**Connection Configuration**  
Here you must setup the connection information for your NIMPlus, the
only fields you need to change are the following:

\* **NIMPlus IP Address**  
The IP Address of your NIMPlus, By default should be 192.168.133.112 on
the board and in the configuration, but must be changed if set
differently within the NIMPlus

\* **Host IP Address**  
This is the IP Address of the host machine/ethernet adapter that you’re
using to talk to the NIMPlus. **This must be set correctly for
everything to work**

After these changes are made, you should be able to successfully
communicate with the NIMPlus. You will still need to go through the
controls overview below and modify those that you see fit in order to
get the device operating to your desired specifications.

------------------------------------------------------------------------

## Full Controls overview/explanation

**<u>Connection Configuration:</u>**

-   **NIMPlus IP Address**  
    The IP Address of your NIMPlus, By default should be 192.168.133.112
    on the board and in the configuration, but must be changed if set
    differently within the NIMPlus
-   **NIMPlus Port**  
    The Port the NIMPlus is using, default 2001
-   **Host IP Address**  
    This is the IP Address of the host machine/ethernet adapter that
    you’re using to talk to the NIMPlus. **This must be set correctly
    for everything to work**
-   **Host Port**  
    Outgoing port from the host machine, default 5101

**<u>Input Channel Enable Control</u>**

-   **Enable Channel X?**  
    Enables input on selected channel, It’s recommended to leave any
    unused channels disabled to reduce noise and interference.
-   **Invert Input?**  
    Inverts the input signal before the NIMPlus processes it

<!-- -->

-   **Use External Clock?**  
    When enabled, will use the clock from an external input instead of
    the internally generated clock, CMS/Testbeam Specific Feature.

<!-- -->

-   **Source for X**  
    Allows you to select the input into the specified channels
    Delay/Width and Veto/Prescaler processor, where you can use the
    output of the selection logic (SigLog) to make the specified channel
    behave as like an independently configured SigNorm, or you can use
    the output of SigNorm, to essentially “chain” two Delay/Width and
    Veto/Prescaler processors together (SigNorm and the Specified
    Channel’s, both configured separately).

**<u>DAC Threshold Configuration</u>**  
**DAC Configuration Note:**  
The DAC on the input NIMPlus ranges from 0-3.3V, represented in a value
from 0-4095. All the configuration options here modify the same value,
but are  
provided to give more precise control if desired/necessary.

-   **CH X Dac Steps (Slider)**  
    A Slider ranging from 0-4095 to set the DAC Value, updates the “CH X
    Dac Steps (Text Field)” and “CH X Dac Voltage” fields when modified

<!-- -->

-   **CH X Dac Steps (Text Field)**  
    A Text box to set the DAC Value, accepts values from 0-4095, updates
    the “CH X Dac Steps (Slider)” and “CH X Dac Voltage” fields when
    modified

<!-- -->

-   **CH X Dac Voltage**  
    A Field you can enter a voltage ranging from 0-3.3V to set the DAC
    Value, will automatically coerce value to nearest acceptable
    increment, updates the “CH X Dac Steps (Slider)” and “CH X Dac Steps
    (Text Field)” fields when modified.

**<u>Delay/Width Configuration</u>**  
**Delay/Width Configuration Note:**  
Below is a diagram of the internal channel structure of the NIMPlus. All
four input’s are independently delayed/widened before the selection
logic occurs, and all 3 output signals are independently delayed/widened
before the output muxes/physical outputs.  
![](Channel-Map-v2.png)

-   **X Delay/Width Config**
    -   **Delay (Clock Periods)**  
        A Field you can enter a whole number of clock periods into to
        specify the amount of delay of a signal being output by this
        channel/stage, with the minimum value allowed being 0. 1 Clock
        period is equal to 6ns on the (CAPTAN+ Based) NIMPlus, and 3ns
        on the (CAPTAN+X Based) \<NIMPlusX?\>.
    -   **Width (Clock Periods)**  
        A Field you can enter a whole number of clock periods into to
        specify the width of a signal being output by this
        channel/stage, with the minimum allowed value being 1. 1 Clock
        period is equal to 6ns on the (CAPTAN+ Based) NIMPlus, and 3ns
        on the (CAPTAN+X Based) \<NIMPlusX?\>.

**<u>Output Mux Control</u>**  
**Output Mux Note:** The NIMPlus has four outputs, all of which are
connected to muxes that allow for a number of different signals to be
mapped to the physical outputs. Output A has a more expanded selection
of signals than Output B,C, and D, which otherwise all share the same
selection of signals. Output A’s expanded selection of signals is
intended for use in debugging, so not all signals or sets of signals
available on it will necessarily be useful or comprehensive.
Additionally, some signals may mention features that are either
incomplete or otherwise non-working at this point in time.

-   **Output A (TestMux)**  
    Allows for a selection of signals to be output on the CH A Output.
    It’s selection is larger than the other muxes and includes the
    following signals:

**SigNorm**  
This is the same as SigCMS, the delay/width processed output of the
input selection logic, optionally with a time based veto or prescaler
specific to this  
signal enabled.  
**CH X Raw**  
The raw input of a physical channel, affected by the input inversion
option.  
**CH X Modified**  
The Delay/Width processed input of a physical channel  
**SigLog**  
The raw output of the input selection logic, note that this is not a
“raw” signal in terms of the selection logic using the raw input, as the
selection logic takes in the Delay/Width modified input signals, but is
“raw” due to the fact that the output of the selection logic itself has
not been delay/width processed  
**SigCMS1**  
The delay/width processed output of the input selection logic,
optionally with a time based veto or prescaler specific to this  
signal enabled.  
**SigCMS2**  
The delay/width processed output of the input selection logic,
optionally with a time based veto or prescaler specific to this  
signal enabled.  
**Veto Out n1**  
The time veto signal of SigCMS1, vetoing when low  
**Veto Out n2**  
The time veto signal of SigCMS2, vetoing when low  
**Backpressure Out**  
The backpressure veto signal, vetoing when high, the OR’d together of
the two Backpressure Veto inputs (A and B)  
**Backpressure A**  
The input from the first backpressure veto, OR’d with backpressure B  
**Backpressure B**  
The input from the second backpressure veto, OR’d with backpressure A  
**Out Event Counter**  
Last bit of the Out event counter, used for debugging  
**In Event Counter 1**  
Last bit of In event counter 1, used for debugging  
**In Event Counter 2**  
Last bit of In event counter 2, used for debugging  
**b_wr_out_b**  
“Block write enable” signal, high when writing to a register, used for
debugging  
**Clock 40DCM**  
40Mhz clock used to sync with an output  
**Sync W/ 40Mhz**  
Signal used to sync a selected portion of the output with a 40Mhz
clock  
**Signal gen p Out**  
Output of the internal signal generator  
**Muxout Ch B**  
Output of the Ch B Output mux  
**Muxout Ch C**  
Output of the Ch C Output mux  
**Muxout Ch D**  
Output of the Ch D Output mux  
**N/A**  
Disables output on selected channel

-   **Output B-D**  
    Standard selection of signals for outputs B, C, and D.

**SigCMS**  
This is the same as SigNorm, the delay/width processed output of the
input selection logic, optionally with a time based veto or prescaler
specific to  
this signal enabled.  
**SigCMS1**  
The delay/width processed output of the input selection logic,
optionally with a time based veto or prescaler specific to this  
signal enabled.  
**SigCMS2**  
The delay/width processed output of the input selection logic,
optionally with a time based veto or prescaler specific to this  
signal enabled.  
**Clock 40DCM**  
40Mhz clock used to sync with an output  
**Signal gen p Out**  
Output of the internal signal generator  
**N/A**  
Disables output on selected channel

-   **Invert Ch X Output?**  
    Inverts the output of the specified channel, inversion takes place
    after the mux’s output

**<u>40Mhz Sync Control</u>**  
CMS/Test beam specific feature

**<u>Veto(s) Control</u>**

-   **X Veto Count:**  
    The count of clock periods after outputting a pulse to veto for on
    this specific signal. Note that on the (Captan+ Based) NIMPlus each
    clock period is equal to 6ns, on the (Captan+X Based) \<NIMPlusX?\>
    each clock period is equal to 3ns. So if you would want to block for
    300ns after a pulse, for example, the count you would use would be
    50 on the NIMPlus and 100 on the \<NIMPlusX?\>.

<!-- -->

-   **Veto Source for X**  
    Allows you to select a physical input channel as an external veto
    source, works in conjunction with the prescaler/time veto. External
    veto is OR’d with the prescaler and time veto signals so that either
    will cause the output to stop.

**<u>Prescaler(s) Control</u>**

-   **X Prescaler Count:**  
    The prescaler will let 1 in N input pulses produce an output on this
    specific signal, where N is the count here.

**<u>Selection Logic Control</u>**

Allows you to select what cases of input coincidence you want to trigger
an output pulse. Selections are formatted in the order of ABCD, with T
or F denoting the corresponding channel to be high or low. All selected
cases are OR’d together and will trigger an output.

**<u>Back Pressure Control</u>**

-   **Enable Backpressure Veto X?**  
    Enables the specified backpressure veto input, leave disabled if not
    in use.

**<u>Signal Generator Control</u>**

-   **Output Pulse Count (0 for continuous):**  
    The number of pulses that you want the pulse generator to output
    when first enabled. Set to 0 for continuous output
-   **High Period(s)**  
    The number of clock periods you want the signal generator to output
    high (note that on the (Captan+ Based) NIMPlus each clock period is
    equal to 6ns, on the (Captan+X Based) \<NIMPlusX?\> each clock
    period is equal to 3ns.)
-   **Low Periods(s)**  
    The number of clock periods you want the signal generator to output
    low (note that on the (Captan+ Based) NIMPlus each clock period is
    equal to 6ns, on the (Captan+X Based) \<NIMPlusX?\> each clock
    period is equal to 3ns.)
-   **Enable Signal Generator?**  
    Enables the signal generator’s output
-   **Invert Signal Generator Output?**  
    Inverts the signal generator’s output
