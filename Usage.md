# Datasheet
## Overview
The SuperDARN Canada receive path amplification circuitry. This device is used to condition the received signal from the antenna by amplifying and filtering the signal. The circuit is designed to work with the pulsed radar system, where the received signal is only amplified when the radar is receiving (RX mode), and suppress the signal when the radar is transmitting (TX mode). Additionally, circuitry protects the circuit against high-power inputs and ensures devices operate within their limits.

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
  <br>
  Figure 1: RX path v4.2 flow chart
</p>

## Inputs/Outputs

<p align="center">
  <picture>
    <img width="600" alt="v4.0 enclosure face" src="https://github.com/user-attachments/assets/d64d77cb-d149-4e44-b09f-76d7bf671ae7">
  </picture>
  <br>
  Figure 2: RX path enclosure plate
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
  Figure 3: S11 and S21 measurements during RX mode
</p>

<p align="center">
  <picture>
    <img width="600" alt="rxpath_vna_TXmode_mean" src="https://github.com/user-attachments/assets/cc22aa09-bf12-4011-9928-3f95c1231e4e">
  </picture>
  <br>
  Figure 4: S11 and S21 measurements during TX mode
</p>


# Assembly
## Assembling the PCB
Parts list: [digikey_component_list.csv](https://github.com/SuperDARNCanada/pcb_front_end/blob/v4.2/digikey_component_list.csv)

Circuit KiCad project: [receive_path](https://github.com/SuperDARNCanada/pcb_front_end/tree/v4.2/receive_path)

There are two options for assembling the receive path board:

1. Order a bare PCB, order components (i.e. from Digikey), and populate the board by hand (either soldering or reflow oven)
2. Order a PCB and assembly together (i.e. from Elecrow), where the assembly company sources all components and populates the surface-mount parts. Through-hole components are populated by hand soldering

The cost breakdown for these two options is shown below. This breakdown is for a 50-count order, with factory assembly costs based on an Elecrow quote from 2024.

| Cost per board (x50 assemblies) | Hand assembly | Factory assembly |
|---------------------------------|---------------|------------------|
| PCB + Assembly                  | $5.05         | $9.25            |
| Components                      | $130.43       | $103.51          |
| Enclosure, connectors, cables   | $47.06        | $47.06           |
| **Total**                       | **$182.54**   | **$159.81**      |

Despite the extra cost to assemble the PCBs, factory assembly is cheaper as Elecrow is able to source components at a better cost than available on Digikey. Additionally, having a factory assemble the PCBs is much faster and of higher quality than hand assembly.

<p align="center">
  <picture>
    <img alt="assembled_pcb" width="600" src="https://github.com/user-attachments/assets/deb4b41b-9163-417f-bc6b-074345eac15e">
  </picture>
  <br>
  Figure 5: Populated RX path PCB
</p>

## Enclosure and Peripherals

<p align="center">
  <picture>
    <img alt="assembled_pcb" width="600" src="https://github.com/user-attachments/assets/b10532c6-aa63-435c-a0f0-872f46a38f43">
  </picture>
  <br>
  Figure 6: Assembled RX path boards
</p>

## Testing
To check that the boards are working correctly, using a VNA, verify the following:
- During RX mode, S21 Log Mag (Gain) is ~30 dB
- During TX mode, S21 Log Mag (Isolation) is <-60 dB
- Check that the board can switch between TX and RX mode using the selected TR input

It is possible to minimize the phase difference between a selected set of RX path boards. This is useful if a large order of RX path boards is being assembled at the same time for multiple radar sites. To do this:
- Measure the S21 Phase of all RX path boards
- Collect the data for all boards and sort the boards by their phase value at a specific frequency (i.e. 12 MHz)
- Group RX path boards with similar phase values 

Using this method, the phase variance of a set of 20 RX path boards (taken from a larger group of 50) can be reduced to 1°-2°.



# Installation