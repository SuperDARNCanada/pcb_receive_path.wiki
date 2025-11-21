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


<div align="center" style="display: inline-block; text-align: center;">
  <img alt="render_v4.0_front" 
       src="https://github.com/user-attachments/assets/34ba4af0-1523-495c-b219-cc419e103b57" 
       width="400" 
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
  <img alt="render_v4.0_back" 
       src="https://github.com/user-attachments/assets/30c2bd34-1b1d-4638-ba13-cdf891e915f7" 
       width="400" 
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
</div>
<p align="center" style="margin-bottom: 20px;">
  Figure 3: RX Path v4.0 Board Renders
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

### Noise figure analysis
Noise figure (NF) is the measure of how much a device degrades the signal-to-noise ratio (SNR). Low-noise amplifiers typically have a NF value close to 1.0 dB, while other amplifiers may have NF values greater than 4.0 dB. To determine how important the NF value of each amplifier is to the overall NF of the circuit, the following equation was used ([Friis' formula](https://en.wikipedia.org/wiki/Friis_formulas_for_noise)):

```math
F = F_1 + \frac{F_2 - 1}{G_1}
```

where $F_1$ and $F_2$ are the NF values for the first and second amplifiers, respectively, and $G_1$ is the gain of the first amplifier (linear, not dB). The following amplifiers were used for test calculations:

- [LHA-13LN+](https://www.minicircuits.com/pdfs/LHA-13LN+.pdf) (LNA): 24 db (x251.19) gain, 1.1 dB NF
- [GALI-4+](https://www.minicircuits.com/pdfs/GALI-4+.pdf) (non-LNA): 15 dB (x31.62) gain, 4.0 dB NF

Three different amplifier configurations were tested:

- Case 1: Both amplifiers LNAs:
   - Overall NF: 1.10 dB
- Case 2: LNA first, non-LNA second:
   - Overall NF: 1.11 dB
- Case 3: non-LNA first, LNA second:
   - Overall NF: 4.00 dB

The first amplifier has the greatest impact on the overall noise factor of the circuit. Since a high-quality low-noise amplifier is pricier than a regular amplifier, we can save a bit of money by using only one low-noise amplifier per circuit. 

**Design change:** the second amplifier was changed from the LHA-13LN+ low-noise amplifier to the GALI-4+ gain block amplifier. This reduced the overall gain from the pair of amplifiers from 48 dB to 39 dB. With a fixed attenuator, the gain can be reduced to ~30 dB - same as the previous system. The price reduction is also significant - from ~$20 CAD down to ~$4 CAD.


### Economical component changes
Some cheaper alternative components were found for the limiters and attenuator. These alternatives perform just as well for our application, the price difference is just due to either lower power specifications or different manufacturers.

**Input limiter**: The [RLM-521+](https://www.minicircuits.com/pdfs/RLM-521-2WL+.pdf) limiter from Mini-Circuits was replaced with the [CLA4610-085LF](https://www.skyworksinc.com/-/media/SkyWorks/Documents/Products/1901-2000/CLA4610_085LF_203116D.pdf) PIN diode limiter. The limiter was selected to limit the circuit's input power to similar levels as the original limiter. The cost decreased from ~$40 CAD down to ~$3 CAD.

**Output limiter:** The [RLM-33+](https://www.minicircuits.com/pdfs/RLM-33+.pdf) limiter from Mini-Circuits was replaced with the [SMP1330-005LF](https://www.skyworksinc.com/-/media/SkyWorks/Documents/Products/101-200/SMP1330_Series_200050N.pdf) PIN diode limiter. The limiter was selected to ensure output power from the circuit was within the specifications for the N200s. The cost decreased from ~$25 CAD down to ~$1 CAD.

**Attenuator:** The [QAT-8+](https://www.minicircuits.com/pdfs/QAT-8+.pdf) attenuator was replaced with the [GAT-8+](https://www.minicircuits.com/pdfs/GAT-8+.pdf). The main difference between the two devices is power rating - QAT-8+ was rated for 1.4 W, while the max power the attenuator would see within the circuit is only 250 mW. The GAT-8+ attenuator is rated for 500 mW, instead. The cost decreased from ~$20 CAD down to ~$6 CAD.


### Switching noise investigation
Since an RF switch will be placed ahead of the amplifiers in the v4.0, a proper investigation to determine how video leakage (i.e. switching noise) from the RF switch will impact the circuit. Video leakage is a listed on the datasheet for RF switches - for the M3SWA-2-50DR switch used in v4.0 the video leakage is specified as 42.5 mVpp (-23.4 dBm in a 50&Omega; system).

**Test Setup:** To test a switch at the front of the RX path circuit, the ZYSWA-2-50DR SMA-packaged switch was used with the v3.0 circuit - same setup as the last test of the v3.0 board. In this test, we are measuring the video leakage of the ZYSWA switch instead of the M3SWA switch. The video leakage of the ZYSWA switch is specified as 30 mVpp, while the leakage measured with the oscilloscope is shown below in Figure 5. The switch was controlled using the TR signal from an N200 during normalsound operation.

<div align="center" style="display: inline-block; text-align: center;">
  <img alt="leakage_sw_on" 
       src="https://github.com/user-attachments/assets/5d49748f-ddb5-4f40-9b58-28ecf5a5068a"
       width="400" 
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
  <img alt="leakage_sw_off" 
       src="https://github.com/user-attachments/assets/3c324a05-632e-43a9-8865-b7cf5975d18d"
       width="400" 
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
</div>
<p align="center" style="margin-bottom: 20px;">
  Figure 5: Video leakage measurements
</p>


The left image shows the leakage when the switch goes from on (no signal suppresion) to off (full signal suppresion), while the right image shows the switch going from off to on. The characteristics for both cases are as follows:

- Switch On side: 
   - Video leakage has amplitude of 11.2 mVpp. After both amplifiers the leakage is amplified to 1.80 Vpp (or +9 dBm in 50&Omega; system).
   - All video leakage and transients fade away within 300 ns. Largest spike fades within 100 ns.
- Switch Off side:
   - Video leakage amplitude varies between 10 mVpp and 50 mVpp, and fades away after 15 &mu;s.
   - After both amplifiers the leakage is amplified to 6.0 Vpp (or +20 dBm in 50&Omega; system). Peak leakage fades within 2.5 &mu;s.

The switch-off leakage occurs within the transmit window, so won't affect the received data. The switch-on leakage would affect the data, but the spikes fade very quickly so its impact should be small. To see how the video leakage would appear at the output of the circuit, the signal was measured with a test RF signal input of 10 mVpp (-36 dBm) at 12 MHz, shown below in Figure 6.

<div align="center" style="display: inline-block; text-align: center;">
  <img alt="leakage_sw_on_rf" 
       src="https://github.com/user-attachments/assets/e54243f7-e142-45e0-b043-ee12ade3ce27"
       width="400" 
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
  <img alt="leakage_sw_off_rf" 
       src="https://github.com/user-attachments/assets/18ca6da0-d693-4d44-9cca-254c7096a377"
       width="400" 
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
</div>
<p align="center" style="margin-bottom: 20px;">
  Figure 6: Video leakage observations at the circuit output within typical RF waveform
</p>

The left image shows leakage within a received RF signal on the switch-on side, while the right image shows the switch-off side. As expected, the video leakage is only visible on the switch-on side (evident by the single spike), while for the switch-off side the leakage is suppressed by the second RF switch. Thus, video leakage only affects the first 100 ns of the received signal when the RX path switches from TX to RX mode.

**Conclusion:** Video leakage has minimal effects on the received data. The bigger concern would be potential damage to RF components after the video leakage is amplified by the two stages of amplification. From the measurements, this leakage is amplified to a max of +20 dBm right before the final RF switch. Since the RF switches are rated for +30 dBm input, no damage should occur. Thus, the RF switch video leakage is not a concern for this design.


### Other circuit changes
**LED Indicators:** The following LED indicators were added to the circuit.

- Two LED indicators for the +/- 5V power rails were added to be visible outside the enclosure. The following board-mounted LEDs were chosen, which mount a typical PIN-diode LED at a right-angle: [WP934EB/2SURDK](https://www.digikey.ca/en/products/detail/kingbright/WP934EB-2SURDK/16602195)
- Two surface-mount LEDs indicators showing the TR signal state. These LEDs will only be visible when the enclosure is open, and will be used for testing/debugging. The colours are blue for TX mode, and green for RX mode.

The resistors to modify the LED brightness would be determined during testing.

**Jumpers:** The following 2.54 mm pin jumpers were added to modify the TR signal input. The jumpers are 3 vertical pins where the centre pin is shorted to one of the outer pins to select the state.

- One jumper selects what source the TR comes from - either SMA or differential input. This allows components for both options to be populated on the board. In regular operation a jumper must be installed to select one of the two inputs.
- The other jumper allows TR to be manually fixed high or low (TX or RX mode). This jumper is only for debugging, and should be left unconnected during regular operation.

A pull-up resistor was added to the TR signal as well, so the circuit is pulled into RX mode by default.


### Enclosure
For v4.0, a different enclosure was selected: [**1455L801BK**](https://www.digikey.ca/en/products/detail/hammond-manufacturing/1455L801BK/9655828). 

<p align="center">
  <picture>
    <img width="400" alt="v4.0 enclosure" src="https://github.com/user-attachments/assets/be2b11b9-f877-4f09-9890-4d3db5c56fb5">
  </picture>
  <br>
  Figure 7: RX path v4.0 enclosure
</p>

This enclosure has several advantages over the box + lid enclosure chosen for v3.0:
- The extruded enclosure design allows the PCB to slide into the enclosure and fit snugly, allowing for a smaller enclosure
- This design also allows for easy input/output interfacing with the edge of the PCB
- The enclosure also has a removable top panel, allowing the circuit to be seen while it is mounted within the enclosure.

To interface the I/O of the circuit with the enclosure, the following changes were made:
- SMA connections: extra long through-hole right-angle SMA connector
- Differential TR signal: 2-element Molex Nano fit connector. This ensures polarity isn't flipped accidentally, and clips into place.
- Power input: Barrel jack with a locking mechanism. Barrel jack ensures power input isn't shorted, and locking plug ensures connector doesn't fall out.

A custom front enclosure face was created as a PCB (see Figure 4).


## Testing
### Assembly

<div align="center" style="display: inline-block; text-align: center;">
  <img alt="v4.0_assembled_pcb" 
       src="https://github.com/user-attachments/assets/84f16936-ed41-43f5-9df3-ed3295dfb0d0"
       height="300" 
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
  <img alt="v4.0_assembled_enclosure" 
       src="https://github.com/user-attachments/assets/5e7f743d-8931-4551-9206-e6d63ffbe371"
       height="300" 
       style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
</div>
<p align="center" style="margin-bottom: 20px;">
  Figure 8: Assembled v4.0 board
</p>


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

