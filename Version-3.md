# Version 3

- [Overview](#overview)
- [Design](#design)
- [Testing](#testing)
- [Final Schematics](#final-schematics)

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
- Added additional RF limiter at output of circuit for protection of subsequent devices (USRPs)
- Designed the board to fit within an enclosure ([AN-2813-AB](https://www.digikey.ca/en/products/detail/bud-industries/AN-2813-AB/5775319))

Testing was generally successful, and the board worked as expected. The gain of the whole circuit was +39 dB, and the suppressionwas more than 100 dB. The main issue that arose from testing was the circuit's switching ability under high input power. The issue was resolved by moving one of the two RF switches to the front of the circuit. 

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
- The variable attenuator and related control circuitry was removed. In its place, a fixed, passive attenuator was added. The attenuator chosen was a 5 dB passive attenuator [QAT-5+](https://www.minicircuits.com/pdfs/QAT-5+.pdf)
- A second RF limiter was added to the output of the circuit. The goal was to keep the circuit output < 10 dBm at all times, to protect the N200s connected to it. The selected limiter was [RLM-33-2W+](https://www.minicircuits.com/pdfs/RLM-33-2W+.pdf)

## Circuit Protection Analysis


# Testing

# Final Schematics

![receive_path_schematic_v3 0_page-0001](https://github.com/user-attachments/assets/d2094c40-ad3a-4826-b757-e7bb621b8d15)
![receive_path_schematic_v3 0_page-0002](https://github.com/user-attachments/assets/8aadfacb-7142-4f1d-8d75-e9def1504788)

