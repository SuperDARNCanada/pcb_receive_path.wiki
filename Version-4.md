# Version 4

- [Overview](#overview)
- [Version 4.0](#version-40)
- [Version 4.1](#version-41)
- [Version 4.2](#version-42)
- [Final Schematics](#final-schematics)


# Overview
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/427f2b1d-0441-44d9-b42d-815ee6c4e45d">
    <img alt="Version 4 flow chart" src="https://github.com/user-attachments/assets/dcc7c87f-7fb4-4b26-a16b-2dd23f95cffb">
  </picture>
  <br>
  Figure 1: RX Path v4 Flowchart
</p>

The fourth revision of the RX path circuitry is mostly a refinement of the previous revision. The overall RF path remained very similar, with slight changes in components and ordering. The enclosure selected for this design resulted in a smaller and easier to use board than revision 3. The major changes introduced in this fourth revision are:
- RF component ordering was modified so the first RF switch is ahead of the amplifiers. This is to ensure the signal amplified is always low enough that the amplifiers operate safely.
- Several components were swapped out for equivalent components that were more affordable and more suited for this application. The limiters were changed to pin diodes, the attenuator was changed to a lower-power model, and the second amplifier was changed to a cheaper gain-block amplifier (instead of a low-noise amplifier).
- LED indicators of power levels and TR logic state were added
- Designed to fit within a smaller extruded enclosure, with all I/O connections interfaced through the edge of the board

Testing of the circuit was generally successful and the circuit worked as expected. The only issue that arose was regarding the input limiter - the selected limiter didn't clamp the input power to a low enough level to protect the circuit. Changing the input limiter to the same as the output limiter solved this issue.

Following successful testing, v4.2 boards were installed at the Saskatoon radar site for all receive paths.


# Version 4.0

<p align="center">
  <picture>
    <img width="800" alt="Version 4 3D render" src="https://github.com/user-attachments/assets/1a7b6c2b-c217-4a5b-9a29-72836734576a">
  </picture>
  <br>
  Figure 2: RX Path v4.0 3D Render
</p>


<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="render_v4.0_front" 
         src="https://github.com/user-attachments/assets/34ba4af0-1523-495c-b219-cc419e103b57" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="render_v4.0_back" 
         src="https://github.com/user-attachments/assets/30c2bd34-1b1d-4638-ba13-cdf891e915f7" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 3:</b> RX Path v4.0 Board Renders
  </div>
</p>

<p align="center">
  <picture>
    <img width="600" alt="v4.0 enclosure face" src="https://github.com/user-attachments/assets/d64d77cb-d149-4e44-b09f-76d7bf671ae7">
  </picture>
  <br>
  Figure 4: RX Path v4.0 Enclosure Front Panel
</p>


**Circuit Schematic:** [receive_path_schematic_v4.0.pdf](https://github.com/SuperDARNCanada/pcb_front_end/blob/v4.0/receive_path_schematic_v4.0.pdf)

**KiCad Project:** [v4.0](https://github.com/SuperDARNCanada/pcb_front_end/tree/v4.0)

## Design


## Testing




# Version 4.1

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="render_v4.1_front" 
         src="https://github.com/user-attachments/assets/54a644cf-d33f-4818-974e-4149d473f6cb" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="render_v4.1_back" 
         src="https://github.com/user-attachments/assets/c424adae-26f3-4329-b20a-beae972f4b40" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 4:</b> RX Path v4.1 Board Renders
  </div>
</p>

**Circuit Schematic:** [receive_path_schematic_v4.1.pdf](https://github.com/SuperDARNCanada/pcb_front_end/blob/v4.1/receive_path_schematic_v4.1.pdf)

**KiCad Project:** [v4.1](https://github.com/SuperDARNCanada/pcb_front_end/tree/v4.1)

# Version 4.2

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="render_v4.2_front" 
         src="https://github.com/user-attachments/assets/da1e999a-8ab7-4352-bc65-db59037f4615" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="render_v4.1_back" 
         src="https://github.com/user-attachments/assets/81c670c0-8859-4d37-992c-4df3691cbfc6" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 5:</b> RX Path v4.2 Board Renders
  </div>
</p>

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="render_v4.2 enclosure diff" 
         src="https://github.com/user-attachments/assets/c4b728a0-f425-45f1-9dfa-b9d2ade4e21a" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="render_v4.2 enclosure SMA" 
         src="https://github.com/user-attachments/assets/2f339667-0909-4914-8af8-04ad6f50df24" 
         width="400" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 5:</b> RX Path v4.2 Enclosure Front Panel
  </div>
</p>


**Circuit Schematic:** [receive_path_schematic_v4.2.pdf](https://github.com/SuperDARNCanada/pcb_front_end/blob/v4.2/receive_path_schematic.pdf)

**KiCad Project:** [v4.0](https://github.com/SuperDARNCanada/pcb_front_end/tree/v4.2)

## Final Schematics

![receive_path_schematic_page-0001](https://github.com/user-attachments/assets/b89f9ddd-950c-4b6d-8fa0-a19a49783ebf)
![receive_path_schematic_page-0002](https://github.com/user-attachments/assets/98c00016-8000-4d5e-82af-bba33d744fa6)

