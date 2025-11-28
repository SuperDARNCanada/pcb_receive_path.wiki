# Datasheet
## Overview
The SuperDARN Canada receive path amplification circuitry. This device is used to condition the received signal from the antenna by amplifying and filtering the signal. The circuit is designed to work with the pulsed radar system, where the received signal is only amplified when the radar is receiving (RX mode), and suppress the signal when the radar is transmitting (TX mode). Additionaly circuitry protects the circuit against high-power inputs and ensures devices operate within their limits.

Features:
- Frequency range: 2 - 22 MHz
- Internal 22 MHz low-pass filter
- Gain during RX mode: 30 dB
- Isolation during TX mode: -80 dB
- Switching time between TX and RX modes: 30 ns
- Internal circuit protection via pin-diode limiters
- TX/RX mode switching via two different input options
- Circuit protected against up to 1 W input power

A simplified block diagram of the RF devices contained within the circuit is shown below.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/5549c4cd-a66b-4527-8327-a5702898f905">
    <img alt="Version 4 flow chart" src="https://github.com/user-attachments/assets/4e611c68-f381-4e85-a0ca-f87c4124bc11">
  </picture>
</p>

## Inputs/Outputs

<p align="center">
  <picture>
    <img width="600" alt="v4.0 enclosure face" src="https://github.com/user-attachments/assets/d64d77cb-d149-4e44-b09f-76d7bf671ae7">
  </picture>
</p>

<div align="center">

| Input/Output | Connector          | Description                                       |
|--------------|--------------------|---------------------------------------------------|
| RF In        | SMA-F              | RF input to the circuit.                          |
| RF Out       | SMA-F              | RF output from the circuit.                       |
| TR In        | Molex Nano / SMA-F | Differential / Single-ended TX/RX control signal  |
| PWR In       | 2mm Barrel Jack    | DC power input to the circuit.                    |

</div>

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
       hspace="50"
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
  <img alt="tr_logic" 
       src="https://github.com/user-attachments/assets/ff27f387-9094-4997-9efc-813a42721ca1" 
       width="282" 
       hspace="50"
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
Parts list: [digikey_component_list.csv](https://github.com/SuperDARNCanada/pcb_front_end/blob/v4.2/digikey_component_list.csv)

Circuit KiCad project: [receive_path](https://github.com/SuperDARNCanada/pcb_front_end/tree/v4.2/receive_path)

Enclosure: 

Cost breakdown:

| Cost per board (x50 assemblies) | Hand assembly | Factory assembly |
|---------------------------------|---------------|------------------|
| PCB + Assembly                  | $5.05         | $9.25            |
| Components                      | $130.43       | $103.51          |
| Enclosure, connectors, cables   | $47.06        | $47.06           |
| **Total**                       | **$182.54**   | **$159.81**      |

- List of digikey parts
- Highlight cost?
- Photos etc of when I assembled it
- How to test and select RX boards to minimize circuit differences