# Version 1

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/a5fdbb09-49d9-4da9-a930-bdcdcd23c973">
    <img alt="Version 1 flow chart" src="https://github.com/user-attachments/assets/54af7563-b32f-45a1-a52d-842a252ee412">
  </picture>
  <br>
  Figure 1: RX Path v1 Flowchart
</p>

## Renders
<div style="display: flex; align-items: flex-start; gap: 50px;">
  <img alt="render_v1_front" src="https://github.com/user-attachments/assets/582dfb4a-2611-45d5-bbc1-410a5f01a61b" height="400">
  <img alt="render_v1_back" src="https://github.com/user-attachments/assets/23df8d03-ed48-4223-8cda-2e8681032159" height="400">
</div>

## Design
The first iteration of the receive path board was designed in April 2023. The purpose of this board was to replicate the function of the pre-amp plate circuitry within a printed circuit board (PCB). 

### RF Components

The RF components of this board are: 
- **Limiter**: RLN-521-2WL+
- **Low-pass Filter**: SCLF-21.4+
- **Low-noise Amplifier**: LHA-13HLN+
  - Circuit layout surrounding the chip is the suggested circuit from the datasheet.
- **SPDT Switch**: M3SWA2-63DRC+
  - Circuit layout surrounding the chip is the suggested circuit from the datasheet. A 50&Omega; terminating resistor was added to the unused terminal of the SPDT switch.

All of these components are basically surface-mount equivalents of the individual components on the pre-amp plate. 

### Power Supply
Since the RX boxes will likely be placed within the transmitters, it is convenient to use the 15 V power rails within the transmitters. To do this, a voltage regulator is required to drop the 15 V to a usable 8 V and 5 V. For this initial revision, two linear voltage regulators were selected:
- A fixed 8 V linear regulator, converting the 15 V input to 8 V. Powers the low-noise amplifier.
- A fixed 5 V linear regulator, converting the 8 V input to 5 V. Powers the differential receiver and switch.

Both regulators were within specifications for power dissipation. The 8 V linear regulator would dissipate 3.5 W at maximum, corresponding to an operating temperature of 105 °C. 

The RF switch requires +5 V and -5 V to operate. To get a -5 V line, a [MAX871EUK-T](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX870-MAX871.pdf) charge pump switching power supply was selected. 

All capacitors surrounding the power supply chips were selected based on the respective chip datasheets.

### T/R Input
To receive a differential T/R signal input for controlling the RF switch, the SN75182D differential receiver was used. This is the same chip used to input the T/R signal on the AGC board within the transmitter. The circuitry surrounding the chip was copied from the AGC board schematics. 

### Circuit Protection
A 500 mA fuse was added to the 15 V input to the board.

### Board Layout
The PCB was laid out so the RF components and power/signal components were separated as much as possible. The two sections were divided with a via fence to minimize noise travelling between the two sides.

For the 2-layer prototype board from Osh-park, the signal and ground plane separation is small so the 50&Omega; trace width is 2.7 mm. This is very wide, so to connect to the small pads tapering was done as best as possible. 

Notes on the design:
- The top copper layer was not filled with a ground plane, so the via fencing doesn't do anything. The top and bottom layers need to be ground to effectively use via fencing to block RF noise. 
- Placing ground vias directly on pads makes it very slow to heat up these pads, as they are directly connected to the bottom ground plane (a very large heat sink)
- The I/O pin holes selected were too small - they should have been the 2.54 mm standard pin holes. 

## Testing
