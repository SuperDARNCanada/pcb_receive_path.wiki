# Table of Contents

1. [Overview](#overview)
2. [Version 2.1](#version-21)
    1. [Design](#design)
    2. [Testing](#testing)
3. [Version 2.2](#version-22)
    1. [Design](#design-1)
    2. [Testing](#testing-1)
4. [Version 2.3](#version-23)
    1. [Design](#design-2)
    2. [Testing](#testing-2)
5. [Final Schematics](#final-schematics)

# Overview
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/c6f472f2-30f1-438d-9bab-a23f0d37a403">
    <img alt="Version 2 flow chart" src="https://github.com/user-attachments/assets/5ea7aa9f-0fba-48e6-87e5-cbfd415c9a68">
  </picture>
  <br>
  Figure 1: RX Path v2 Flowchart
</p>

The second version added two more RF components, new power regulator chips, and several other small changes, resulting in a much more complex circuit than the previous version. The major changes introduced in the second version are:
- A second low-noise amplifier to increase the overall gain of the circuit. Changed to amplifiers using 5V power to simplify power regulation 
- A variable attenuator to modify the gain of the circuit and the required supporting logic circuitry to control the attenuator
- A switching power regulator, replacing the old linear regulators
- RF test points, allowing for VNA measurements of individual components on the RF path
- Circuit protection against ESD and reverse polarity power input

This version had difficulties with the board layout, requiring several revisions before the circuit worked as expected. Each revision made slight changes to the circuit schematics and board layout in an attempt to create a working design. Below is a summary of the testing results:
- Some components introduce signal distortion above a certain power level. Special consideration should be taken in future designs to ensure regular operation does not introduce distortion.
- The low-noise amplifier selected did not have fast enough on/off switching capabilities, so future designs will not use an amp that can turn on/off
- Since the amplifiers cannot turn off, a second switch was added in testing to provide the required circuit suppression in TX mode. Future designs should include this second switch.
- The variable attenuator seemed to limit the gain of each low-noise amplifier - once removing the attenuator from the circuit, each amplifier increased its respective gain by 2-3 dB. Future designs should use a simple fixed attenuator instead, as the variable attenuator greatly increased the complexity of the circuit.
- The overall gain of the circuit without the attenuator is >45 dB. This is much higher than the existing system - future designs should limit the gain to 35 dB

Each revision will be discussed in detail below, going into the design and testing for each one.




# Version 2.1
<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="render_v2.1_front" 
         src="https://github.com/user-attachments/assets/6981754b-d640-4791-85bf-28083ccc717a" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="render_v2.1_back" 
         src="https://github.com/user-attachments/assets/6ebc32c7-efaa-4030-9f4c-6ff834f60523" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 2:</b> RX Path v2.1 Board Renders
  </div>
</p>

**Circuit Schematic:** [receive_path_schematic_v2.1.pdf](https://github.com/SuperDARNCanada/pcb_front_end/blob/v2.1/receive_path_schematic_v2.1.pdf)

**KiCad Project:** [v2.1](https://github.com/SuperDARNCanada/pcb_front_end/tree/v2.1)

## Design
### RF Components
Low-noise amplifier was changed to [TSS-13LN+](https://www.minicircuits.com/pdfs/TSS-13LN+.pdf) for following reasons:
- TSS-13LN+ has on/off control capabilities. The idea is to turn the amplifier off during TX mode to increase the isolation of the circuit and suppress the TX pulse further
- Only requires a 5V power supply, the same as other components on the board. Removes the need for an 8V power supply. 

To increase the overall circuit amplification, a second amplifier was added, along with a variable attenuator, to tweak the output amplification level. 

The attenuator selected was [DAT-31R5A-PP+](https://www.minicircuits.com/pdfs/DAT-31R5A-PP+.pdf). This attenuator features configurable attenuation via multiple control signals. To control the attenuator, a DIP switch is used alongside an analog-digital buffer.

Finally, RF test points were added to assist with circuit debugging. These "test points" are directional RF switches that direct the RF signal to a special probe when used, as shown below:

<p align="center">
  <img width="300" alt="image" src="https://github.com/user-attachments/assets/c1ea9495-ab37-4085-83fa-250700d52b9f" />
  <br>
  Figure 3: RF test point diagram
</p>

Since the test points are directional, each RF device that you probe requires one test point on each end (input and output). This wasn't known until following revisions, so for v2.1 there is only one RF test point between each RF device. v2.2 and later all include the correct orientation of test points. Documentation is available [here](https://media.digikey.com/pdf/Data%20Sheets/Hirose%20PDFs/MS-156C.pdf).


### Power Budget
A power budget was completed for version 2 to select the best possible power supply circuitry. Version 1 used linear voltage regulators to convert the 15V input voltage to 8V and 5V rails. This method works, but with the change to the amplifiers no longer requiring an 8V power rail, a more efficient system was needed. 

For analysis and comparison purposes, a fixed 5V switching-mode power supply was selected: [LM2597HVM-5.0/NOPB](https://www.ti.com/lit/ds/symlink/lm2597hv.pdf). The following devices were compared for efficiency:
- Fixed 8V linear regulator (from v1 board)
- Fixed 5V linear regulator (from v1 board)
- Switching-mode 5V to -5V inverter (from v1 board)
- Fixed 3V linear regulator (for new buffer circuit in v2)
- Fixed 5V switching mode power supply (new to v2 board)

The comparison is shown below in Figure 4:

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/2365afd4-5564-4c47-ae97-21e20fe2f2fa" />
  <br>
  Figure 4: Power Budget - Efficiency
</p>

The main attributes compared are:
- Efficiency: For linear regulators, this is calculated as $&eta; = \frac{V_{out}}{V_{in}}$. For switching regulators, the efficiency is listed in their respective datasheets
- Max Power Produced: This is how much power the device would produce when generating the maximum output current. For linear regulators, this is calculated as $P=(V_{in}-V_{out}) \cdot I_{out} $. For switching regulators, this is $P=V_{out} \cdot I_{out} \cdot &eta;$. 
- Max Power Dissipated: This is how much power the device can handle during regular operation. Each device has a different thermal constant, determining how well it dissipates power. The final value is calculated assuming the device must be cooled from the maximum operating temperature to room temperature.

For efficiency, it is clear that the switching-mode supplies are much more efficient than the linear power supplies. The calculations of power produced and power dissipated confirm that all devices can operate properly in the circuit.

The next analysis done was a current production budget. Each power regulator has a certain amount of current it can supply to powered devices. Before selecting a regulator, it must be confirmed that the regulator can supply enough current to the circuit for proper operation. The current consumption budget is shown below in Figure 5.

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/70b0739f-fe00-4866-98c7-a516214acbd6" />
  <br>
  Figure 5: Power Budget - Current Supply
</p>

All current consumption/production values were gathered from the respective datasheets. The current supply budget shows that the current draw from devices on each voltage line is well below the maximum supplied from each regulator. The low-noise amplifiers are the largest current draw, pulling 150 mA each in peak operation, but this is well below the 500 mA supplied by the 5V fixed switching-mode voltage regulator. **Note:** In regular operation, the current draw will likely be much lower than the listed maximum values.

Following the power budget analysis, the following voltage regulator devices were selected:
- [LM2597HVM-5.0/NOPB](https://www.ti.com/lit/ds/symlink/lm2597hv.pdf) 5V fixed output switching mode voltage regulator. Design decisions:
  - FLAG and DELAY ports left unconnected
  - Shutdown/soft-start pin fixed to 3.7V following datasheet suggestion
  - Selected C_IN, C_OUT, Output diode, and inductor following the datasheet design guide
- [MCP1700T-300](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP1700-Data-Sheet-20001826F.pdf) 3V fixed output linear regulator. Used for the newly added logic buffer circuit. Since the voltage drop is only 2V, efficiency isn't as much of a problem.
- [MAX871EUK+T](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX870-MAX871.pdf) Switching-mode voltage inverter. Used for RF switch, same as v1.


### RF Circuit Characteristics
Using information from the RF components' datasheets, various RF characteristics of the circuit as a whole were calculated. These characteristics are:
- Input Return Loss and VSWR
- Output Return Loss and VSWR
- Insertion Loss / Gain (S21 during RX mode)
- Isolation (S21 during TX mode)
- Noise Figure
- Attenuation

These calculations are shown below in Figure 6.

<p align="center">
  <img alt="rf_characteristics" src="https://github.com/user-attachments/assets/d71195b1-062a-45a9-af06-8f1bda3692c5" />
  <br>
  Figure 6: RF Circuit Characteristics
</p>

The calculations were done with the Low-Power T/R (LPTR) switch, as it is part of the overall receive path. Summary:
- Gain range: 14.1 dB to 45.6 dB
- Isolation: 202 dB
- VSWR: 1.74
- Noise Figure: 1.1 dB


### Other circuit changes
- 0.1 uF bypass capacitors were added near the DC power input of several chips on the board.
- Changes some capacitor values of circuit components that were similar to reduce the part count


### Board Layout
The PCB was designed with the same principles as the v1 board. The main change is that a ground fill was added to the top layer of the board, so via stitching would work properly to reduce EMI.


## Testing
The more complex circuit led to some difficulties with soldering and assembly. Issues that arose with assembly:
- Tantalum capacitors were soldered with incorrect polarity. These capacitors and the diodes all have markings indicating the cathode, and must be placed in the correct orientation. Because of the issue, the 500 mA fuse blew.
- RF test points are mono-directional. They must be oriented a specific way for the RF test probe to work correctly.
- Some small form factor chips were difficult to solder correctly, with pins shorting together initially. 

After verifying that the circuit was assembled correctly, the power regulation system was tested and verified to work with a multimeter. Next, the gain of the circuit was measured with a VNA to check that the amplifiers were working correctly. They were not. 

The gain of the whole circuit was measured to be only 10 dB (the expected gain is closer to 50 dB). Measuring the amplifiers individually, it was found that they only had 5 dB of gain. The following testing attempts were made:
- The individual amplifier chips were replaced, and the amplifier was swapped into a v1 board to verify that the amplifier itself was not faulty. 
- Modifying the attenuator worked correctly - the gain at max attenuation was -18 dB, min attenuation was +10 dB, giving a full range of 28 dB attenuation.
- Rebuilt the circuit on a second PCB to verify that manufacturing defects were not the issue.
- Built a modified subsection of the circuit, only assembling the individual amplifier circuits on the PCB. All other components were left off the board, even the power regulators. Power was provided to the amplifiers via the +5V test point, and the circuit was measured with a VNA using the test points surrounding the amplifiers. The results showed that both the first and second amplifier PCB traces gave the same results, with the amplifiers only providing 10 dB gain, when 24 dB is expected for each.
- Tested the circuit as a whole again, this time with an oscilloscope. A 25 mVpp 12 MHz signal was input into the circuit, and a separate high voltage probe was used to probe the circuit at various spots. The goal was to find any spurious signals in the TR signal or DC lines. This test didn't find anything immediately wrong with the circuit.

Following these tests, the issue was believed to be in the circuit layout of the PCB, not the components themselves. The next step was to redesign the PCB and hopefully eliminate the issues.




# Version 2.2
<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="render_v2.2_front" 
         src="https://github.com/user-attachments/assets/36151e27-effd-4acb-afbb-309486a923e5" 
         width="400"  
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="render_v2.2_back" 
         src="https://github.com/user-attachments/assets/d4358265-d12b-40c0-aa71-55859b494fba" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 7:</b> RX Path v2.2 Board Renders
  </div>
</p>


**Circuit Schematic:** [receive_path_schematic_v2.2.pdf](https://github.com/SuperDARNCanada/pcb_front_end/blob/v2.2/receive_path_schematic_v2.2.pdf)

**KiCad Project:** [v2.2](https://github.com/SuperDARNCanada/pcb_front_end/tree/v2.2)


## Design
This revision was very similar to the previous one. The changes to the circuit were:
- Additional RF test points were added so each RF component could be probed properly (test points are not bi-directional)
- A TVS diode was added to the input pins to protect against ESD
- A MOSFET chip was added to protect against incorrect polarity of the power and ground input pins (i.e. if power was connected to ground and vice versa)

The PCB layout was different than version 2.1, but not significantly. The only real change was the positioning of each component. The hope was that by positioning the components differently, the issue with the amplifiers would sort itself out.

## Testing 
The same tests as version 2.1 were conducted, and the result was the same. The version 2.2 board also did not work as expected, and had the same issues with each amplifier not amplifying to the required level. 

Next steps would need to make more deliberate changes to the circuit to fix this circuit.




# Version 2.3
<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="render_v2.3_front" 
         src="https://github.com/user-attachments/assets/f87527ba-3ca2-44b7-b50d-2293c0671d37" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="render_v2.3_back" 
         src="https://github.com/user-attachments/assets/e39ccd1d-c62c-4a0e-9388-2b6c924677d0" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 8:</b> RX Path v2.3 Board Renders
  </div>
</p>

**Circuit Schematic:** [receive_path_schematic_v2.3.pdf](https://github.com/SuperDARNCanada/pcb_front_end/blob/v2.3/receive_path_schematic_v2.3.pdf)

**KiCad Project:** [v2.3](https://github.com/SuperDARNCanada/pcb_front_end/tree/v2.3)

## Design
The goal for this revision was to make a circuit that is easily debuggable, while incorporating improvements suggested by people who were consulted. Design changes made are detailed below.

### T/R signal receiver
The previous differential signal receiver, the sn25182D chip, is at its end-of-life, and needed to be replaced. The replacement selected is the [AM26LS32A](https://www.ti.com/lit/ds/symlink/am26ls32a.pdf) quad differential receiver. The circuit diagram is shown below:

<p align="center">
  <img width="600" alt="differential receiver circuit" src="https://github.com/user-attachments/assets/1938e2c7-af01-458a-b0f7-8ec10c5bc327" />
  <br>
  Figure 9: Differential Signal Receiver
</p>

Design decisions:
- 50&Omega; resistor added to T/R input as termination for the twisted pair cable input into the board. This was calculated using measurements of the typical twisted pair cable we use.
- 0.1 &mu;F de-coupling capacitor added to DC power input
- Receiver set to active high
- The !TR logic is created by swapping the TR+ and TR- inputs to the receiver - no need for an inverter circuit anymore.

### Power regulator noise
An optional post-ripple filter was added to the output of the 5V switching-mode regulator. This filter will hopefully remove any noise that might have been in the 5V voltage rails. The circuitry for this was based on the datasheet of the regulator.

### Debugging improvements
The following small changes were added to the circuit to make it easier to debug and modify the circuit while testing:
- Test point pads for all attenuator control signals
- Optional short circuit paths around each RF component. In regular operation these are left open, but they can be short-circuited by using a 0&Omega; resistor.
- Added 0&Omega; resistors to the RF path between each RF component. These resistors can be removed to isolate components during testing. In these cases, the components can be measured using their respective RF test points.

### Board layout changes
- The board was made larger to allow for more space between components for easier soldering
- The switching-mode voltage regulator is now located ~30 board widths away from the RF path traces
- No logic signals cross the RF path traces
- Increased trace width across the board
- Increased the number of vias connecting the top and bottom ground planes
- Limited the number of via signal crossovers as much as possible
- Added extra +5V and !TR test points close to amplifiers to monitor signal noise near the chips


## Testing
The board was assembled by hand, and all electrical connections were tested using a multimeter. Once the board assembly was verified, the following comprehensive tests were completed.

<p align="center">
  <img alt="differential receiver circuit" src="https://github.com/user-attachments/assets/fef7e424-5a9f-46b6-8cc2-79678b1b9fe7" />
  <br>
  Figure 10: Assembled v2.3 board
</p>

### VNA Testing
The RF characteristics of the circuit were measured using a Copper Mountain TRVNA. Additionally, each RF component was measured individually using the RF test points. A screenshot of the TRVNA software is shown below in Figure 11, other testing screenshots are available here: [rxpath_project/testing/v2.3/VNA/](https://drive.google.com/drive/folders/1ZDps4qkrDMmOjEdfEmOfPHPLI3c1FCV3?usp=drive_link)

<p align="center">
  <img alt="differential receiver circuit" src="https://github.com/user-attachments/assets/66180e47-9f12-439c-bf5b-8624da1870f2" />
  <br>
  Figure 11: TRVNA Screenshot
</p>

The results of this test showed the amplifiers working better than previous revisions. Test results:
- Gain: +34 dB (no attenuation from attenuator) to +2.5 dB (full attenuation)
- Isolation: -110 dB (measured with max +3dBm input from VNA)
- First amplifier gain: +21.5 dB
- Second amplifier gain: +22.5 dB
- Attenuator attenuation: -7 dB to -38 dB

Overall, the VNA testing shows all RF components working as expected. The low-noise amplifiers are amplifying a little less than expected (expected to be +24 dB), but otherwise everything else seems good.

### Oscilloscope Testing - Signal Shape
The goal of these tests is to investigate the shape of an RF signal as it passes through the circuit and ensure no distortion occurs. The oscilloscope is set up as follows:
- Port 1: 12 MHz 100 mVpp signal generated by Oscolloscope tee’d to the input of the rx path circuit
- Port 2: Output of the rx path circuit
- Common ground between circuit and oscilloscope

With the 100 mVpp input signal, the signal shape at the output of each RF component in the circuit was measured and observed. Each individual component looked fine on their own - little noise and no distortion was shown over each component on their own. However, when measuring the circuit as a whole the output signal was greatly distorted. This is shown below in Figure 12, where yellow is the input signal and blue is the distorted output signal.


<p align="center">
  <img alt="v2.3 circuit distortion" src="https://github.com/user-attachments/assets/601eb18b-6d61-40a1-aed4-b039d153a225" />
  <br>
  Figure 12: Oscilloscope screenshot showing signal distortion.
</p>

The distortion was discovered to be caused by the RF switch - when removing the switch from the RF path the distortion went away. When measured on its own, the switch didn't show any signal distortion, but when a higher power signal (i.e. at the amplifier output) is input to the switch distortion occurs. 

An input of 100 mVpp (-15 dBm) is much higher power than we would typically see on the receive path from the antenna. When inputting a more realistic power level, the distortion in the circuit went away. Input vs output signal shape for three different input powers (25 mVpp, 50 mVpp, 100 mVpp) is shown below in Figure 13, showing how distortion occurs at higher input powers.

<p align="center">
  <img alt="v2.3 circuit distortion, comparison" src="https://github.com/user-attachments/assets/67a3ab35-fef4-475c-85d4-9a96c5efa604" />
  <br>
  Figure 13: Signal distortion at varying input levels.
</p>

**Note:** The noise in the output signal is likely due to the scale (vertical scale is zoomed out) and noise in the room while testing.

**Note:** The signal shape changes quite a bit immediately after powering on the circuit. Right after powering the circuit, the circuit output appears distorted or clipped. This clipping goes away gradually over approximately 10 seconds. This distortion is caused by the RF switch, but only occurs when the switch is powered on/off. This shouldn't be an issue for regular operation, as the circuit should remain powered on at all times.


### Oscilloscope Testing - Switching Time
The goal of these tests is to verify that the circuit switches between RX mode (when the signal is amplified) and TX mode (when the signal is suppressed) fast enough (within 60 &mu;s). The test setup is as follows:
- Function generator of oscilloscope creates a 12 MHz, 30 mVpp signal. Signal is tee'd to port 1 of oscilloscope and input of RX path circuit
- Output of RX path circuit connected to port 2 of oscilloscope
- T/R signal connected to port 3 of oscilloscope. T/R signal is produced by an N200 from our lab Borealis setup while Borealis is running normalscan

The results of this test are shown below in Figure 14. Here, yellow is the RX circuit input signal, blue is the output signal, and purple is the T/R signal.

<p align="center">
  <img alt="v2.3 circuit timing, with amp" src="https://github.com/user-attachments/assets/73b3ccef-14d7-4a28-9a93-5ccf985fa324" />
  <br>
  Figure 14: RX circuit switching time between RX and TX mode
</p>

The timing results are:
- RX to TX mode: 50 ns
- TX to RX mode: 400 &mu;s, plus longer to get to full power

This is much worse performance than the v1.1 circuit board. The issue is likely due to powering the low-noise amplifiers on/off via the T/R signal. 

To test this, the circuit was modified so the amplifiers stayed on always, and only the RF switch switched the circuit between TX and RX mode. These results are shown below in Figure 15.

<p align="center">
  <img alt="v2.3 circuit timing, without amp" src="https://github.com/user-attachments/assets/ff70b494-073a-4f67-ad87-0bf4dc11672b" />
  <br>
  Figure 15: RX circuit switching time, without powering off amps
</p>

Results:
- RX to TX: 10 ns
- TX to RX: 10 ns

This is much better performance. The off/on time of the low-noise amplifiers is much too slow for our operation, so they must remain powered on at all times. The fast RF switches will be the only devices used for switching between RX and TX modes.

### Design modifications
**Change 1: Adding a second switch**

A second switch could be added to the circuit to increase the isolation, matching up with two low-noise amplifiers. To test this, an external [ZYSWA-2-50DR+](https://www.minicircuits.com/pdfs/ZYSWA-2-50DR+.pdf?srsltid=AfmBOorrkgiPsFK4qoWMqTkrgc9xaSzA3nJKpEcSkJ4PBO5Z1TvXuP5s) switch was added to the RF path after the output of the RX path circuit board. This second switch was controlled with the same TR signal as the circuit board.

Oscilloscope timing results:
- RX to TX: 10 ns
- TX to RX: 40 ns

**Change 2: Removing the attenuator**

The variable attenuator added 7 dB of through loss (much more than the datasheet suggests it should), so it was removed to see how much gain could be produced. To test this, the variable attenuator chip was removed from the PCB, and the short-circuit connection was installed, bypassing the attenuator circuitry.

Testing results with a VNA:
- Gain: 47 dB
- Isolation (single switch): -24 dB
- Isolation (double switches): -74 dB

Removing the attenuator improved the performance of both amplifiers - the gain of both individual amplifiers increased by 2-3 dB, respectively. There may have been some noise or interference with the attenuator circuit that went away when it was removed.

The isolation is much better with two switches compared to one. If two switches don’t give any further problems (switching noise, video leakage, etc), then we should use two to get the desired isolation.


### At-site testing
The goal of this final test is to verify that antennas_iq data received with the v2.3 RX path circuitry is at least as good as the existing circuitry. This test was conducted at the Saskatoon radar site on April 15, 2024. The test setup was as follows:
- The RX path circuitry tested was the v2.3 board with an additional RF switch and no attenuator (2 amps and 2 switches in total)
- New RX circuitry was tested on the receive path of transmitter #4. 
- Power and T/R input were both provided from terminals within the transmitter

Before the test, the receive path power level from the antenna was measured to be approximately -35 dBm at the peak. With the new board providing ~45 dB of amplification, the output of the circuit would be ~10 dBm to the N200s (close to the max rating for the N200 daughterboards). Future designs should amplify less than 45 dB.

The results of the test are shown below in an antennas_iq plot in Figure 16. The old RX path is shown from sequences 0-1000, and the new RX path from sequences 3000-6000.

<p align="center">
  <img alt="v2.3 site test" src="https://github.com/user-attachments/assets/9e7b88ac-c955-4f43-a887-527ddd043e26" />
  <br>
  Figure 16: antennas_iq data before/after installing new RX circuitry
</p>

The new circuitry clearly amplifies more, and data looks similar. The board appears to be doing at least as good as before, although the slightly decreased SNR is not ideal. Result: the board is working as expected.

# Final Schematics
![receive_path_schematic_v2 3_page-0001](https://github.com/user-attachments/assets/a185eadd-4bea-4928-bff2-a6962f2c9374)
![receive_path_schematic_v2 3_page-0002](https://github.com/user-attachments/assets/dc51f09b-6a8c-4202-8a81-0cb43edd0ac4)
![receive_path_schematic_v2 3_page-0003](https://github.com/user-attachments/assets/67d443ca-c4f9-4943-8b4b-dfa3da706d48)

