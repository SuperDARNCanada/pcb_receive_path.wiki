# Version 2

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/c6f472f2-30f1-438d-9bab-a23f0d37a403">
    <img alt="Version 2 flow chart" src="https://github.com/user-attachments/assets/5ea7aa9f-0fba-48e6-87e5-cbfd415c9a68">
  </picture>
  <br>
  Figure 1: RX Path v2 Flowchart
</p>


# Renders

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
    <b>Figure 3:</b> RX Path v2.2 Board Renders
  </div>
</p>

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
    <b>Figure 4:</b> RX Path v2.3 Board Renders
  </div>
</p>


# Design
The second version added two more RF components, new power regulator chips, and several other small changes, resulting in a much more complex circuit than the previous version. The major changes introduced in the second version are:
- A second low-noise amplifier to increase the overall gain of the circuit. Changed to amplifiers using 5V power to simplify power regulation 
- A variable attenuator to modify the gain of the circuit and the required supporting logic circuitry to control the attenuator
- A switching power regulator, replacing the old linear regulators
- RF test points, allowing for VNA measurements of individual components on the RF path
- Circuit protection against ESD and reverse polarity power input

This version had difficulties in the board layout, requiring several revisions of the board layout before the circuit worked as expected. Each revision made slight changes to the circuit schematics and board layout in an attempt to make a working design. Each revision will be discussed in detail below, going into the design and then testing for each one.

## Version 2.1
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
  Figure 5: RF test point diagram
</p>

Since the test points are directional, each RF device that you probe requires one test point on each end (input and output). This wasn't known until following revisions, so for v2.1 there is only one RF test point between each RF device. v2.2 and later all include the correct orientation of test points. Documentation is available [here](https://media.digikey.com/pdf/Data%20Sheets/Hirose%20PDFs/MS-156C.pdf).

### Power
A power budget was completed for version 2 to select the best possible power supply circuitry. Version 1 used linear voltage regulators to convert the 15V input voltage to 8V and 5V rails. This method works, but with the change to the amplifiers no longer requiring an 8V power rail, a more efficient system was needed. 

For analysis and comparison purposes, a fixed 5V switching-mode power supply was selected: [LM2597HVM-5.0/NOPB](https://www.ti.com/lit/ds/symlink/lm2597hv.pdf). The following devices were compared for efficiency:
- Fixed 8V linear regulator (from v1 board)
- Fixed 5V linear regulator (from v1 board)
- Switching-mode 5V to -5V regulator (from v1 board)
- Fixed 3V linear regulator (for new buffer circuit in v2)
- Fixed 5V switching mode power supply (new to v2 board)

The comparison is shown below in Figure 6:

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/2365afd4-5564-4c47-ae97-21e20fe2f2fa" />
  <br>
  Figure 6: Power Budget - Efficiency
</p>

The main attributes compared are:
- Efficiency: For linear regulators, this is calculated as $&eta; = \frac{V_{out}}{V_{in}}$. For switching regulators, the efficiency is listed in their respective datasheets
- Max Power Produced: This is how much power the device would produce when generating the maximum output current. For linear regulators, this is calculated as $P=(V_{in}-V_{out}) \cdot I_{out} $. For switching regulators, this is $P=V_{out} \cdot I_{out} \cdot &eta;$. 
- Max Power Dissipated: This is how much power the device can handle during regular operation. Each device has a different thermal constant, determining how well it dissipates power. The final value is calculated assuming the device must be cooled from the maximum operating temperature to room temperature.

For efficiency, it is clear that the switching mode supplies are much more efficient than the linear power supplies. The calculations of power produced and power dissipated confirm that all devices can operate properly in the circuit.

The next analysis done was a current production budget. Each power regulator has a certain amount of current it can supply to powered devices. Before selecting a regulator, it must be confirmed that the regulator can supply enough current to the circuit for proper operation. The current consumption budget is shown below in Figure 7.

<p align="center">
  <img alt="image" src="https://github.com/user-attachments/assets/70b0739f-fe00-4866-98c7-a516214acbd6" />
  <br>
  Figure 7: Power Budget - Current Supply
</p>

All current consumption/production values were gathered from the respective datasheets. The current supply budget shows that the current draw from devices on each voltage line is well below the maximum supplied from each regulator. The low-noise amplifiers are the largest current draw, pulling 150 mA each in peak operation, but this is well below the 500 mA supplied by the 5V fixed switching-mode voltage regulator. **Note:** In regular operation, the current draw will likely be much lower than the listed maximum values.

Following the power budget analysis, the following voltage regulator devices were selected:
- [LM2597HVM-5.0/NOPB](https://www.ti.com/lit/ds/symlink/lm2597hv.pdf) 5V fixed output switching mode voltage regulator. Design decisions:
  - FLAG and DELAY ports left unconnected
  - Shutdown/soft-start pin fixed to 3.7V following datasheet suggestion
  - Selected C_IN, C_OUT, Output diode, and inductor following the datasheet design guide
- 

# Schematics
![receive_path_schematic_v2 3_page-0001](https://github.com/user-attachments/assets/a185eadd-4bea-4928-bff2-a6962f2c9374)
![receive_path_schematic_v2 3_page-0002](https://github.com/user-attachments/assets/dc51f09b-6a8c-4202-8a81-0cb43edd0ac4)
![receive_path_schematic_v2 3_page-0003](https://github.com/user-attachments/assets/67d443ca-c4f9-4943-8b4b-dfa3da706d48)

