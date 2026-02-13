# Table of Contents

1. [Overview](#overview)
2. [Design](#design)
3. [Testing](#testing)
4. [Final Schematics](#final-schematics)

# Overview

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/8370ebb1-42a7-44a8-a9e3-777aac949e6c">
    <img alt="Version 3 flow chart" src="https://github.com/user-attachments/assets/ce4b78ec-8717-4e1c-bd08-1ef36374cff3">
  </picture>
  <br>
  Figure 1: RX Path v3 Flowchart
</p>

The major changes in this revision were:
- T/R signal control of amplifiers was removed - amplifiers will stay on 100% of the time
- A second RF switch was added for increased circuit suppression during TX mode
- Replaced variable attenuator with fixed attenuator, removed control circuitry for variable attenuator
- Added additional RF limiter at the output of the circuit for protection of subsequent devices (USRPs)
- Designed the board to fit within an enclosure ([AN-2813-AB](https://www.digikey.ca/en/products/detail/bud-industries/AN-2813-AB/5775319))

Testing was generally successful, and the board worked as expected. The gain of the whole circuit is +39 dB, and the suppression is more than 100 dB. The main issue that arose from testing was the circuit's switching ability under high input power. The issue was resolved by moving one of the two RF switches to the front of the circuit. 

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="render_v3_front" 
         src="https://github.com/user-attachments/assets/d2415be0-e0f2-49c9-aa0e-da143e54b23d" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="render_v3_back" 
         src="https://github.com/user-attachments/assets/b53af616-1f4c-4929-86b8-2a08a2c6e2a6" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 2:</b> RX Path v3.0 Board Renders
  </div>
</p>

**Circuit Schematic:** [receive_path_schematic_v3.0.pdf](https://github.com/SuperDARNCanada/pcb_front_end/blob/v3.0/receive_path_schematic_v3.0.pdf)

**KiCad Project:** [v3.0](https://github.com/SuperDARNCanada/pcb_front_end/tree/v3.0)

# Design
## Component changes
The main circuit schematic changes are as follows:
- The low-noise amplifiers are no longer turned on/off with the enable pin of the amplifier - they will stay powered on 100% of the time. The !TR signal generation circuitry was thus removed. The amplifier component was kept the same ([TSS-13LN+](https://www.minicircuits.com/pdfs/TSS-13LN+.pdf)) as extras were on hand.
- A second, identical RF switch was added to the RF path right after the first switch
- The variable attenuator and related control circuitry were removed. In its place, a fixed, passive attenuator was added. The attenuator chosen was a 5 dB passive attenuator [QAT-5+](https://www.minicircuits.com/pdfs/QAT-5+.pdf). This attenuator was placed after the pair of amplifiers.
- A second RF limiter was added to the output of the circuit. The goal was to keep the circuit output < 10 dBm at all times, to protect the N200s connected to it. The selected limiter was [RLM-33-2W+](https://www.minicircuits.com/pdfs/RLM-33-2W+.pdf)

## Circuit Protection Analysis
Once concern of any receive path circuitry is the protection of the devices both within the circuitry and after the output of the board (i.e. the N200s). The v2.3 design only has a single limiter on the input, with no circuit protection anywhere else along the RF path. The low-noise amplifiers may output a signal that could damage subsequent components, which is undesired. To prevent this, an in-depth analysis of the RF power at each point along the RX path was done. 

First, the following measurements of each RF component must be determined from their respective datasheets:
- Insertion loss in both RX and TX modes (i.e. gain and isolation)
- The max power input a component can operate at.
- The max power a component will output. If a component is outputting anything higher than this power, it indicates that distortion/clipping is occurring to the signal. We want the circuit to operate well away from this situation.

The power level after each component is calculated in one of two ways:
1. Adding the insertion loss of the component to the input power, or
2. Measuring the output power from the datasheet if the input power puts the component in the regime where distortion could occur.

This calculation is done for several different input power levels, showing for what input power levels the circuit will operate correctly. For the limiters, input powers within their limiting region were taken from the datasheet.

This analysis was first done for the v2.3 components, shown below. The boxes highlighted in yellow indicate components operating past its regular operating levels, indicating that distortion/compression of the output would likely occur.

<p align="center">
  <img alt="v2.3 power analysis" src="https://github.com/user-attachments/assets/e572c525-f557-46a9-84f4-5d65048818c2" />
  <br>
  Figure 3: Circuit power analysis for v2.3 board
</p>

For the v2.3 RF components, the following issues arise:
- The output power for all input levels is above 10 dBm, and thus above the operating input power of the N200s
- Additionally, the first RF switch is outputting its maximum operating power, indicating that distortion would occur. 

To improve upon this, two components were added:
- A limiter on the output of the circuit to keep the output of the circuit within the 10 dBm limit of the N200s. The device chosen was [RLM-33-2W+](https://www.minicircuits.com/pdfs/RLM-33-2W+.pdf?srsltid=AfmBOopENgJt5_2VIyuMFYTHtZuxuOqBmkww32RQXLM11-taPFvuVR92)
- An attenuator was added after the amplification stage to reduce the power level at the input of the RF switches. A fixed 5 dB attenuator was chosen ([QAT-5+](https://www.minicircuits.com/WebStore/dashboard.html?model=QAT-5%2B))

Using the two extra components, the power analysis was done again:

<p align="center">
  <img alt="v3 power analysis" src="https://github.com/user-attachments/assets/6f2f292d-bfbb-44fb-8211-527e3fdbfc63" />
  <br>
  Figure 4: Circuit power analysis for v3.0 board
</p>

The analysis shows that for typical input power levels of ionospheric echos (-35 dBm), there is no compression or distortion of the signal (theoretically). Additionally, the power levels at all points in the circuit are below the maximum operating range for each RF component.

## Board design
The PCB was designed to fit within the [AN-2813-AB](https://www.digikey.ca/en/products/detail/bud-industries/AN-2813-AB/5775319) box enclosure. The enclosure has mount points where the PCB would attach with some machine screws. To interface with the new enclosure, the I/O connections of the board were changed as follows:
- RF input and output ports now use a Hirose U.FL miniature RF connector on the board. A U.FL to SMA-F bulkhead short cable connects the exterior of the enclosure to the board.
- Power, ground, and differential TR signals all use the same 2.54 mm standard pins. This enclosure is a prototype, so no refined enclosure bulkhead connector was used - just jumper cables through a hole drilled into the enclosure side
- The SMA TR signal is mounted the same as the RF input/output 

The PCB was also designed to use a 4-layer board instead of the 2-layer boards used previously. Benefits of this change:
- Power and ground can both have their own layers internally. Power routing will be much easier
- The 50&Omega; trace width for our signal changed from 2.7 mm to 0.41 mm, which is much easier to implement. All RF traces are now much closer to 50&Omega;

New board stackup:
- Top layer: Components, RF signals, TR signal
- In1 layer: Ground
- In2 layer: DC voltages
- Bottom layer: Nothing

# Testing
<p align="center">
  <img width="800" alt="v3 assembled" src="https://github.com/user-attachments/assets/aa79858c-8df4-422b-86c4-fd58a9196916" />
  <br>
  Figure 5: Assembled v3.0 board
</p>

The PCB was purchased from OshPark and assembled by hand. There were a few issues that arose while assembling:
- D2 and D3 have swapped pads
- RF switches are missing vias on their ground paddles
- PCB was slightly too big for the enclosure and had to be sanded down to fit
- Bulkhead SMA connectors are a bit too short for the thickness of the enclosure
- U3 enable pin is set low, so ISL3283EFHZ-T must be used instead

The board was also assembled using an 8 dB attenuator (instead of 5 dB).

## VNA testing
Using a Copper Mountain TRVNA, the RF characteristics of the whole circuit and each component were measured. Overall results for the entire circuit:
- Gain: 39 dB
- Suppression: -110 dB
- Individual amplifier gain: 24 dB
- Individual switch suppression: -60 dB
- Fixed attenuator attenuation: -8.2 dB

## Oscilloscope Testing
### Signal Shape
Using an oscilloscope, the shape of the RF signal throughout the circuit at different input powers was measured. The circuit was tested for input power levels between -35 dBm (10 mVpp) and -25 dBm (30 mVpp), with observations taken at the following points in the circuit:
- After the dual amplifier and attenuator stage
- After the dual switches
- At the output of the entire circuit

Screenshots of these observations are available here: [testing/v3.0/oscilloscope/signal_shape_tests/](https://drive.google.com/drive/folders/1inZ-ggTDTetICsdRpZ1MES6wKk10nxvX?usp=sharing)

These tests showed that for the overall circuit,  the highest input power level where there is clearly no distortion or clipping is -32.5 dBm (15 mVpp). This is with an 8 dB attenuator, so for an unattenuated circuit, the max input power would be -40.5 dBm. As we receive signals stronger than this, we need to reduce the amplification so that regular ionospheric echo signals are not distorted.

### Circuit Protection
The circuit was also tested at higher input powers to see what sort of characteristics it shows in the compression range. At all steps, the power doesn’t increase much once compression occurs - the waveform caps out and becomes more and more distorted as the input power increases. The highest power measured was 7.84 Vpp (22 dBm or 160 mW) in between the amplifier and attenuator stage, after setting a 40 mVpp input signal. Thus, the components within our circuit (after our first limiter/filter) don’t need to have a very high power rating - as long as they can handle ~250 mW, they should be fine.

### Switching Time
Using the same test setup as previous versions, the switching time between TX and RX mode was measured. Both TR input methods (differential signal and SMA) were tested and verified to work. The timing results are:
- SMA TR input: 10 ns for both TX to RX and RX to TX
- Differential TR input: 30 ns for both TX to RX and RX to TX

## Testing at Site
The v3.0 boards were tested at the Saskatoon radar site on July 8th, 2024. The goal of these tests was to verify that the circuit 
a) amplifies the received signal at least as well as the existing pre-amps
b) suppressed the transmit pulse more than the existing design, and
c) switches between TX and RX modes fast enough.

### Power measurement
Before testing the board, the RF power on the receive path of both the main and interferometer arrays was measured using a spectrum analyzer. The radar was running twofsound at the time, so two different power measurements were recorded:
- Main array: Max power -29 dBm and -40 dBm
- Interferometer array: Max power +8 dBm and +4 dBm

The difference in power between the two arrays is because the interferometer array has no high- or low-power switches suppressing the transmitted pulse, so it receives the main array's backlobe without any protection.

### RawRF data analysis
To get some detailed plots on the switching time of the RF signal and TX pulse suppression, the radar was run in engineering debug mode to collect some raw RF samples. 

A comparison between RX paths before and after installing the v3.0 board is shown below. The top plots show voltage samples, and the bottom plots show received power. 

#### Main array
The left plot is from a main array RX path with the old pre-amp, the right is from an RX path with the v3.0 board installed. 

<p align="center">
  <img alt="v3 assembled" src="https://github.com/user-attachments/assets/3d7f23f5-b99e-4fd7-aff2-47b173f099ca" />
  <br>
  Figure 6: v3.0 main array rawrf comparison. 
</p>

These plots show that the v3.0 board works correctly for the main array.
- Switching time is very similar before and after
- The transmit pulse is noticeably reduced by ~10 dB

#### Interferometer array
The left plot is from an interferometer array RX path with the old pre-amp, the right is from an RX path with the v3.0 board installed. 

<p align="center">
  <img alt="v3 assembled" src="https://github.com/user-attachments/assets/27d22383-5145-42a2-aa58-20a5767c2819" />
  <br>
  Figure 7: v3.0 interferometer array rawrf comparison. 
</p>

These plots show that the v3.0 board does **not** work correctly for the interferometer array.
- RX to TX switching time looks okay, but TX to RX switching is very bad. It looks similar to the v2.3 design when the amplifier was turned off/on. This should not be happening, and it is an error in the circuit.
- The transmit pulse is suppressed properly

**Note:** The left plot above is from an interferometer receive path where the pre-amp was not working, hence the very low power levels.

## Investigating interferometer switching issue
The v3.0 circuit has a very slow turn-on time (TX to RX) when connected to the interferometer, but not when connected to the main array. The differences between the interferometer and the main array receive paths:
- How the TR signal is input (SMA cable vs differential)
- The main array has switches ahead of the RX circuit; the interferometer doesn't. As a result, the maximum input power to the interferometer was +8 dBm, while for the main array it was -29 dBm.

The goal is to replicate this issue in the lab so it is visible on the oscilloscope. Once this is done, a solution can be developed. 

To replicate realistic high-power input levels, the output of the TX signal directly from the N200 was used. This signal was chosen for two reasons:
- It was measured to be +3 dBm, which is close to the measured +4 dBm and +8 dBm for the interferometer array at the Saskatoon site. 
- The signal is +3 dBm only during the TX mode, so it accurately simulates a TX pulse seen from the interferometer array (at least power-wise)

Using this signal as the input to the RX path circuit, and replicating the circuit setup used for previous timing tests, we got the result in Figure 8. Yellow is the circuit output, blue is the TR signal.

<p align="center">
  <img alt="v3 high power test" src="https://github.com/user-attachments/assets/3bf5bcc7-c303-47f9-9978-be32634f14ef" />
  <br>
  Figure 8: High input power switching test 
</p>

This is the same behaviour that was shown during the site test. To determine what caused the issue, the following modifications to the circuit were made. These modifications were done using two RF test point probes to add extra RF components in series along the RF path. After each modification, the output was measured using the same setup as above to see if the slow off-on switching issue was fixed.
- Modification 1: Removing the second amplifier. In this system, the overall circuit amplification goes from 39 dB to 16 dB.
   - This change fixed the issue - switching speed was identical to the low-input power test case
- Modification 2: Add a 12 dB attenuator between the first and second low-noise amplifier to reduce power into the second amp.
   - This change reduced the problem, but it was still present. The RX mode waveform looked worse after switching from TX to RX.
- Modification 3: Add a switch to the front of the RX path circuit, emulating what the low-power TR switch does for the main array receive paths. The switch added was ZYSWA-2-50DR.
   - This change fixed the issue, even with the circuit providing the original 39 dB of gain. See Figure 9 below showing the switching time for this modified circuit.

<p align="center">
  <img alt="v3 high power test fixed" src="https://github.com/user-attachments/assets/99f56115-45d2-4dbd-ad0a-bba3fc950499" />
  <br>
  Figure 8: High input power switching test after modification
</p>

**Conclusion:** The problem was caused by the second amplifier operating with too high an input power. It seems that the second amplifier turned itself off to protect itself, thus the slow turn-on time. To fix this issue, the RF switches can be re-ordered so one of them is ahead of the amplifiers. This way, during TX mode, the input signal to the amplifiers will always be at a low enough level.

# Final Schematics

![receive_path_schematic_v3 0_page-0001](https://github.com/user-attachments/assets/d2094c40-ad3a-4826-b757-e7bb621b8d15)
![receive_path_schematic_v3 0_page-0002](https://github.com/user-attachments/assets/8aadfacb-7142-4f1d-8d75-e9def1504788)

