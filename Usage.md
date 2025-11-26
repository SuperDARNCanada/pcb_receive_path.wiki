# Datasheet
## Overview
The SuperDARN Receive Path board 

Features:
- Frequency range: 2 - 22 MHz
- Internal 22 MHz low-pass filter
- Gain during RX mode: 30 dB
- Isolation during TX mode: -80 dB
- Switching time between TX and RX modes: 30 ns
- Internal circuit protection via pin-diode limiters
- TX/RX mode switching via two different input options

## Inputs/Outputs




## Electrical Specifications

<p align="center">
  <picture>
    <img width="912" alt="electrical_specs" src="https://github.com/user-attachments/assets/51303c56-96d3-48fa-ab2f-7e2edc175ffa" />
  </picture>
</p>

<p align="center">
  <picture>
    <img width="380" alt="device_limits" src="https://github.com/user-attachments/assets/b402711f-14b6-40c2-91b2-03c78a7b4895" />
  </picture>
</p>

## Plots
The following plots are the average of 20x assembled v4.2 boards measured with a VNA. Notable plots:
- S21 Log Mag: Gain/Isolation of the circuit
- S11 SWR: Input VSWR of the circuit

<p align="center">
  <picture>
    <img width="600" alt="rxpath_vna_RXmode_mean" src="https://github.com/user-attachments/assets/439fec30-7ba9-4208-8ab7-8e1f8da2cda9">
  </picture>
  <br>
  Figure 2: S11 and S21 measurements during RX mode
</p>

<p align="center">
  <picture>
    <img width="600" alt="rxpath_vna_TXmode_mean" src="https://github.com/user-attachments/assets/cc22aa09-bf12-4011-9928-3f95c1231e4e">
  </picture>
  <br>
  Figure 2: S11 and S21 measurements during TX mode
</p>


# Assembly instructions
- List of digikey parts
- Highlight cost?
- Photos etc of when I assembled it
- How to test and select RX boards to minimize circuit differences