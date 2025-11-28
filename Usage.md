# # Datasheet
## Overview
The SuperDARN Canada receive path amplification circuitry. This device is used to condition the received signal from the antenna and pre-amplify and filter the signal. The circuit is designed to work with the pulsed radar system, where the received signal is only amplified when the radar is receiving (RX mode), and suppress the signal when the radar is transmitting (TX mode). Additionaly circuitry protects the circuit from high power events...

Features:
- Frequency range: 2 - 22 MHz
- Internal 22 MHz low-pass filter
- Gain during RX mode: 30 dB
- Isolation during TX mode: -80 dB
- Switching time between TX and RX modes: 30 ns
- Internal circuit protection via pin-diode limiters
- TX/RX mode switching via two different input options

## Inputs/Outputs

<p align="center">
  <picture>
    <img width="600" alt="v4.0 enclosure face" src="https://github.com/user-attachments/assets/d64d77cb-d149-4e44-b09f-76d7bf671ae7">
  </picture>
</p>

| Input/Output | Connector          | Description                                       |
|--------------|--------------------|---------------------------------------------------|
| RF In        | SMA-F              | RF input to the circuit.                          |
| RF Out       | SMA-F              | RF output from the circuit.                       |
| TR In        | Molex Nano / SMA-F | Differential / Single-ended TX/RX control signal  |
| PWR In       | 2mm Barrel Jack    | DC power input to the circuit.                    |


## Electrical Specifications

<p align="center">
  <picture>
    <img width="800" alt="electrical_specs" src="https://github.com/user-attachments/assets/9630f267-f769-45ee-a3b9-51425a781294" />
  </picture>
</p>

<div align="center" style="display: inline-block; text-align: center;">
  <img alt="device_limits" 
       src="https://github.com/user-attachments/assets/b402711f-14b6-40c2-91b2-03c78a7b4895" 
       width="333" 
       hspace="80"
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
  <img alt="tr_logic" 
       src="https://github.com/user-attachments/assets/ff27f387-9094-4997-9efc-813a42721ca1" 
       width="282" 
       hspace="80"
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
</div>

## RF Characteristic Plots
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