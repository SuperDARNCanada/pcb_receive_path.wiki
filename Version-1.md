# Table of Contents

1. [Overview](#overview)
2. [Design](#design)
3. [Testing](#testing)
4. [Final Schematics](#final-schematics)

# Overview
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/a5fdbb09-49d9-4da9-a930-bdcdcd23c973">
    <img alt="Version 1 flow chart" src="https://github.com/user-attachments/assets/54af7563-b32f-45a1-a52d-842a252ee412">
  </picture>
  <br>
  Figure 1: RX Path v1 Flowchart
</p>

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="render_v1_front" 
         src="https://github.com/user-attachments/assets/582dfb4a-2611-45d5-bbc1-410a5f01a61b" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="render_v1_back" 
         src="https://github.com/user-attachments/assets/23df8d03-ed48-4223-8cda-2e8681032159" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 2:</b> RX Path v1 Board Renders
  </div>
</p>

# Design
The first iteration of the receive path board was designed in April 2023. The purpose of this board was to replicate the function of the pre-amp plate circuitry within a printed circuit board (PCB). 

## RF Components

The RF components of this board are: 
- **Limiter**: [RLM-521-2WL+](https://www.minicircuits.com/pdfs/RLM-521-2WL+.pdf)
- **Low-pass Filter**: [SCLF-21.4+](https://www.minicircuits.com/pdfs/SCLF-21.4.pdf?srsltid=AfmBOoq_VFz_Vxd8SpmG5kGegOvximUuBHyQhKxWs3CCYJ6hHr1EzSgv)
- **Low-noise Amplifier**: [LHA-13HLN+](https://www.minicircuits.com/pdfs/LHA-13HLN+.pdf)
  - Circuit layout surrounding the chip is the suggested circuit from the datasheet.
- **SPDT Switch**: [M3SWA2-63DRC+](https://www.minicircuits.com/pdfs/M3SWA2-63DRC+.pdf?srsltid=AfmBOooX4xnGs8Z0QQZAFtAyUYMGZ85SGDXYpNcIsePDnQw5qNWBxnlk)
  - Circuit layout surrounding the chip is the suggested circuit from the datasheet. A 50&Omega; terminating resistor was added to the unused terminal of the SPDT switch.

All of these components are basically surface-mount equivalents of the individual components on the pre-amp plate. 

## Power Supply
Since the RX boxes will likely be placed within the transmitters, it is convenient to use the transmitters' 15 V power rails. To do this, a voltage regulator is required to drop the 15 V to a usable 8 V and 5 V. For this initial revision, two linear voltage regulators were selected:
- A fixed 8 V linear regulator, converting the 15 V input to 8 V. Powers the low-noise amplifier.
- A fixed 5 V linear regulator, converting the 8 V input to 5 V. Powers the differential receiver and switch.

Both regulators were within specifications for power dissipation. The 8 V linear regulator would dissipate 3.5 W at maximum, corresponding to an operating temperature of 105 °C. 

The RF switch requires +5 V and -5 V to operate. To get a -5 V line, a [MAX871EUK-T](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX870-MAX871.pdf) charge pump switching power supply was selected. 

All capacitors surrounding the power supply chips were selected based on the respective chip datasheets.

## T/R Input
To receive a differential T/R signal input for controlling the RF switch, the SN75182D differential receiver was used. This is the same chip used to input the T/R signal on the AGC board within the transmitter. The circuitry surrounding the chip was copied from the AGC board schematics. 

## Circuit Protection
A 500 mA fuse was added to the 15 V input to the board.

## Board Layout
The PCB was laid out so the RF components and power/signal components were separated as much as possible. The two sections were divided with a via fence to minimize noise travelling between the two sides.

The board was designed for the 2-layer prototype board from Osh-park. For this board, the signal and ground plane separation is small, so the 50&Omega; trace width is 2.7 mm. This is very wide, so to connect to the small pads, tapering was done as best as possible. 

Notes on the design:
- The top copper layer was not filled with a ground plane, so the via fencing doesn't do anything. The top and bottom layers need to be ground to effectively use via fencing to block RF noise. 
- Placing ground vias directly on pads makes it very slow to heat up these pads, as they are directly connected to the bottom ground plane (a very large heat sink)
- The I/O pin holes selected were too small - they should have been the 2.54 mm standard pin holes. 

# Testing

<p align="center">
  <img width="600" alt="RX Path v1 assembled" src="https://github.com/user-attachments/assets/fbf06a84-3989-42a7-89d3-57a4ceb6635f">
  <br>
  Figure 3: RX Path v1 Assembled
</p>

Testing of this circuit confirmed the following basic operation: 
- The circuit can switch between two modes of operation: amplification of the input signal, and suppression (isolation) of the input signal

Overall testing results:
- Circuit amplification during RX mode: 23 dB
- Circuit isolation during TX mode: -58 dB
- VSWR < 1.4 
- Switching time between TX and RX modes: 1 &mu;s

Testing photos and data are available here: [rxpath_design/v1.1/](https://drive.google.com/drive/folders/1ZVrZsCS5s_R6b58bAq49WH6KnkWJjXdE?usp=sharing)

## Testing steps
Specific testing steps taken:
- All components were hand-soldered onto the board. Thus, as each of the smallest components was soldered on, each connection was tested and verified using a multimeter.
- Power regulators and differential signal inputs were tested first using the test points. If they didn't work, the soldering was inspected, and any issues were fixed. 
- Using an oscilloscope, the TX and RX switching of the board was tested:
  - The TR+ and TR- inputs of the board were connected to the differential T/R outputs of an N200. RF output from an N200 was connected to the input of the board, and the output to the oscilloscope. Power was provided by a bench-top power supply.
  - The oscilloscope was triggered externally from the T/R signal from an N200 in our lab setup. Borealis was turned on so the T/R signals from the N200s would trigger.
  - Using the oscilloscope, the following was verified:
    - The T/R signal input to the board was converted to a TTL logic signal correctly, as shown by the TR test point
    - The transmitted signal input to the board is suppressed correctly during TX mode, and the signal during RX mode is amplified
    - The switching time between RX and TX modes was fast (measured 1 &mu;s)
    - Verified the sinusoid shape is clean, with no distortion or artifacts
- Using a vector network analyzer (VNA), the RF characteristics of the circuit were measured:
  - Amplification: ~23 dB
  - Isolation: ~58 dB
  - VSWR: < 1.4

# Final Schematics

![receive_path_schematic_v1 1_page-0001](https://github.com/user-attachments/assets/af205935-9eb5-42c1-8db9-214f326f8e86)

