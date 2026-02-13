# Table of Contents
1. [Datasheet](#datasheet)
    1. [Overview](#overview)
    2. [Inputs/Outputs](#inputsoutputs)
    3. [Electrical Specifications](#electrical-specifications)
    4. [RF Characteristic Plots](#rf-characteristic-plots)
2. [Assembly](#assembly)
    1. [Assembling the PCB](#assembling-the-pcb)
    2. [Enclosure and Peripherals](#enclosure-and-peripherals)
    3. [Testing](#testing)
3. [Installation](#installation)
    1. [Within transmitter](#within-transmitter)
    2. [Outside transmitter](#outside-transmitter)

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

### Enclosure
The enclosures required some minor preparation ahead of use:
- The extruded enclosure isn't pre-threaded, so the provided screws were used with a drill to thread the screw holes
- The enclosure sizes vary slightly, so the PCBs all needed to be sanded down slightly on the sides to fit them in nicely to the enclosure
- The front enclosure face PCB's mounting holes were drilled with a 82° countersink to better fit the screws

### Cables
The following cables were used for the Clyde River and Rankin Inlet installations. 

**Power:** 20AWG red/black dual hook-up strand

**Differential TR Signal:** 20AWG green and white hook-up strand. Spun them together using a drill to make the cable twisted-pair. The colours were chosed for consistency with the TR cabling within the transmitters.

**RF:** Used the existing SMA cables at site

### Connectors
**Power:** Power Plug: [KLDX-PA-0202-A-LT](https://www.digikey.ca/en/products/detail/kycon-inc/KLDX-PA-0202-A-LT/9990091). The center conductor is soldered to the red wire of the power cable. A small piece of heat-shrink insulation is sealed around that connection before the black wire is soldered to the outer conductor of the power connector. Heat shrink insulation is used to cover up the connector fully. The black plastic sheath that comes with the power connector was not used.

**Differential TR:** Molex connector: [1053071202](https://www.digikey.ca/en/products/detail/molex/1053071202/6131600). 20-22 AWG socket contacts were used with this connector. The were attached to the green/white twister-pair cable using the [Engineer PA-09 Connector Crimping Pliers](https://www.engineertools-jp.com/product-page/pa-09-connector-crimping-pliers) after stripping the cable. Special care was made that all connectors had the same colour on the same side of the connector.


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
## Within transmitter
For the main array antennas, the receive path enclosures were all installed within their own respective transmitter. The connections for the receive path were as follows:
- Power: connected to internal 15V rails of transmitter
- TR: differential signal connected to internal TR contacts
- RF in/out: replaced existing pre-amp connections

For the SuperDARN Canada radar sites, we have two distinct models of transmitter: cabinet-style, and rackmount-style (drawer-style). Clyde River's transmitters are rackmount, and the installation is shown below in Figure 7.

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="cly_rxpath" 
         src="https://github.com/user-attachments/assets/7d89f474-c956-44de-b42e-1e3bae83164f" 
         height="500" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="cly_rxpath_2" 
         src="https://github.com/user-attachments/assets/d3fd4383-c0b7-42be-a53f-76aadefbf1c1" 
         height="500" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 7: Clyde River rackmount installation
  </div>
</p>

Rankin Inlet's transmitters are cabinet-style, installation shown below in Figure 8.

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="rkn_rxpath" 
         src="https://github.com/user-attachments/assets/985a37bb-15ac-4a72-9e4b-b169a564c9af" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="rkn_rxpath_2" 
         src="https://github.com/user-attachments/assets/6f4d3b3e-7c9b-407a-8524-d9bd145888b5" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 8: Rankin Inlet cabinet installation
  </div>
</p>

## Outside transmitter
For the interferometer antennas, the receive path enclosures are installed on their own dedicated rackmount plate. They replaced the existing pre-amp design. The connections for the receive path are as follows:
- Power: 15V DC power supply on the rackmount plate
- TR: SMA connection from back of N200s
- RF in/out: replaced existing pre-amp connections

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="intf_rxpath" 
         src="https://github.com/user-attachments/assets/c44340aa-d743-46d8-8394-0ed41b4dcd65" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="intf_rxpath_2" 
         src="https://github.com/user-attachments/assets/840c8149-b600-4c83-9e4a-da480cb05407" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 9: Interferometer pre-amp plate before/after
  </div>
</p>
