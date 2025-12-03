# RF Components
Give logic around why RF path is what it is. Show block diagram

List all components with each:
- Link to datasheet
- Screencap of the circuit diagram
- Explanation of the circuit diagram
- List alternative parts

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/ee0bfcd7-c6c5-4265-9041-123a5bb4aaa8">
    <img alt="Version 4.2 flow chart" src="https://github.com/user-attachments/assets/2ee7dd1c-f054-40e4-9f2c-8b5bec5de569">
  </picture>
  <br>
  Figure 1: RX Path v4.2 Flowchart
</p>

## Limiter
### Input Limiter

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="lim1_schematic" 
         src="https://github.com/user-attachments/assets/598b3dec-cb24-4739-ac7a-af476884327c" 
         height="214" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="lim1_pcb" 
         src="https://github.com/user-attachments/assets/80dbf5b0-b76f-4520-ba4f-8dce78a9dbd1" 
         height="214" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 2: Input Limiter
  </div>
</p>

Limiter selected: [SMP1330-005LF](https://d1ehax0mqsd4rz.cloudfront.net/-/media/SkyWorks/Documents/Products/101-200/SMP1330_Series_200050N.pdf)

**Purpose:** Limit the circuit RF input to a safe level for all devices. Protects the circuit against up to 1 W of continuous wave (CW) power.

**Design:** A detailed comparison of several limiters was done here: [Version 4.2 § Limiter Testing](Version-4#limiter-testing)

Previous devices:

| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1 - v3 | [RLM-521+](https://www.minicircuits.com/pdfs/RLM-521-2WL+.pdf)      | Worked well, but quite expensive       |
| v4.0    | [CLA4610-085LF](https://www.skyworksinc.com/-/media/SkyWorks/Documents/Products/1901-2000/CLA4610_085LF_203116D.pdf) | Failed to protect interferometer circuits |
| v4.2    | [SMP1330-005LF](https://d1ehax0mqsd4rz.cloudfront.net/-/media/SkyWorks/Documents/Products/101-200/SMP1330_Series_200050N.pdf) | Present device |

### Output Limiter
<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="lim2_schematic" 
         src="https://github.com/user-attachments/assets/41604e18-3122-4f08-9e2e-9d90c1dd53a6" 
         height="232" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="lim2_pcb" 
         src="https://github.com/user-attachments/assets/bf82f712-a61f-4b04-9956-37dd54d8d3a4" 
         height="232" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 3: Output Limiter
  </div>
</p>

Limiter selected: [SMP1330-005LF](https://d1ehax0mqsd4rz.cloudfront.net/-/media/SkyWorks/Documents/Products/101-200/SMP1330_Series_200050N.pdf?rev=8e98cebb3ceb48c6a8b76b74d3bd10d8)

Factors:
- Limits the output of the circuit to safe level for N200s 
- Given the max output of pre-amps and switches, the max output of this limiter will be < 10 dBm

Previous devices:

| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1 - v2 |            | No output limiter                         |
| v3      | [RLM-33+](https://www.minicircuits.com/pdfs/RLM-33+.pdf) | Worked well, but quite expensive |
| v4      | [SMP1330-005LF](https://d1ehax0mqsd4rz.cloudfront.net/-/media/SkyWorks/Documents/Products/101-200/SMP1330_Series_200050N.pdf) | Present device |

## Low-pass Filter

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="lpf_schematic" 
         src="https://github.com/user-attachments/assets/f59a219e-0638-4165-8090-e1ce1517e6df" 
         height="218" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="lpf_pcb" 
         src="https://github.com/user-attachments/assets/f010e78f-ddc3-415e-8bd0-9e0412b8715c" 
         height="218" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 4: Low-pass Filter
  </div>
</p>

Filter selected: [SCLF-21.4+](https://www.minicircuits.com/pdfs/SCLF-21.4.pdf)

**Purpose:** Filter all received signals above the operating range of the radar, including the FM radio band. An equivalent component was present in the pre-existing transmitter receive path.

Design factors:
- Frequency range: DC to 22 MHz filter
- Power rating: rated for 0.5 W
- Low insertion loss

| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1 - v4 | [SCLF-21.4+](https://www.minicircuits.com/pdfs/SCLF-21.4.pdf) | Present device |

## RF Switch

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="switch_schematic" 
         src="https://github.com/user-attachments/assets/66a477f7-97f2-4ab3-8dec-04ec3eedb925" 
         height="326" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="switch_pcb" 
         src="https://github.com/user-attachments/assets/12d12112-cb5c-443c-8afe-b36395149970" 
         height="326" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 5: RF Switch
  </div>
</p>

Switch selected: [M3SWA2-63DRC+](https://www.minicircuits.com/pdfs/M3SWA2-63DRC+.pdf)

**Purpose:** Block signals from passing through the circuit when the transmitters are actively transmitting (TX mode), and let them through at all other times (RX mode). Blocking signals during transmit mode protects circuitry from high-power signals and improves the received data by suppressing the transmit pulse. The switch operates using the same transmit/receive (TR) signal that controls the transmitters.

**Design:** The circuit schematic is the recommended application circuit from the switch's datasheet. Two switches were added to maximize the overall signal suppression during TX mode, accounting for additional gain from the two amplifiers. One switch was placed ahead of the amplifiers to ensure that the signal power during TX mode is low enough for proper operation of the amplifiers. Tests were completed to ensure that video leakage from the switches would not affect the received signal - the results are available here: [Version 4.0 § Switching noise investigation](Version-4#switching-noise-investigation)

Design factors:
- Switching time: as quickly as possible
- Isolation: 80 dB suppression per switch
- Simple to use: Only needs positive logic to operate
- Absorptive switch
- SPDT switches are commonly available and easy to use

| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1 - v4 | [M3SWA2-63DRC+](https://www.minicircuits.com/pdfs/M3SWA2-63DRC+.pdf) | Present device |

## Amplifier
### Low-noise Amplifier

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="amp1_schematic" 
         src="https://github.com/user-attachments/assets/aeff2fec-76a6-41b7-bc03-70357d1c3a86" 
         height="328" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="amp1_pcb" 
         src="https://github.com/user-attachments/assets/31b2a49a-c82d-4bfc-b0b0-cfc2b0850f24" 
         height="328" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 6: Low-noise Amplifier
  </div>
</p>

Low-noise amplifier selected: [LHA-13LN+](https://www.minicircuits.com/pdfs/LHA-13LN+.pdf)

**Purpose:** The low-noise amplifier (LNA) amplifies the received signal (together with the second amplifier) above the noise floor so that the software-defined radios connected to the circuit's output can properly measure the real received data. The amplifier must be low-noise (have a low noise figure characteristic) so that the amplifier doesn't introduce noise relative to the signal's strength.

**Design:** The LNA circuit is the recommended application circuit shown in the datasheet. In version 2, a LNA with turn on/off capabilities was used in an attempt to increase the isolation/suppression of the circuit during TX mode. However, the turn-on time of the amplifier is quite slow (>100 &mu;s) and didn't work, so the LNAs were set to always on starting in version 3. When testing version 3, it was found that if the input power to the LNA was too high, the device would turn off momentarily. This resulted in slow TX-RX turn-on times for the circuit. To fix this, an RF switch was placed ahead of the amplifiers.

Design factors:
- Frequency range: 1 MHz to 1 GHz
- High gain, 24 dB at 12 MHz
- 5 V supply voltage
- Low noise figure
- High linearity (P1dB 22 dBm)

Previous devices:

| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1      | [LHA-13HLN+](https://www.minicircuits.com/pdfs/LHA-13HLN+.pdf) | 8V powered version of present device |
| v2 - v3 | [TSS-13LN+](https://www.minicircuits.com/pdfs/TSS-13LN+.pdf)   | Power-on capability, similar to present device |
| v4      | [LHA-13LN+](https://www.minicircuits.com/pdfs/LHA-13LN+.pdf)   | Present device | 

### Gain-Block Amplifier

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="amp2_schematic" 
         src="https://github.com/user-attachments/assets/1fb7bb2a-ad6e-4207-aeb9-4caff33cd572" 
         height="281" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="amp2_pcb" 
         src="https://github.com/user-attachments/assets/f5d34209-ce46-4e8e-a372-cf98fafd0b64" 
         height="281" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 7: Gain-Block Amplifier
  </div>
</p>

Amp selected: [GALI-4+](https://www.minicircuits.com/pdfs/GALI-4+.pdf)

**Purpose:** To amplify the received signal following the LNA to the desired level. 

**Design:** The amplifier circuitry was based off the recommended application circuit shown in the datasheet. The same components as the LNA circuitry were used to reduce the overall number of components in the circuit. This amplifier doesn't need to be a LNA, as the signal-to-noise ratio following the LNA is high enough that any noise introduced would not affect the already-amplified signal. To verify this, a calculation of the effective noise figure for cascading amplifiers was done here: [Version 4.0 § Noise figure analysis](Version-4#noise-figure-analysis).

Design factors:
- Enough gain to reach desired level - 14 dB gain at 12 MHz
- Cheaper than LNA
- Noise figure not a concern


| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1      |            | No second amplifier |
| v2 - v3 | [TSS-13LN+](https://www.minicircuits.com/pdfs/TSS-13LN+.pdf)   | LNA, same as amplifier 1. Overkill for the application. |
| v4      | [GALI-4+](https://www.minicircuits.com/pdfs/GALI-4+.pdf)       | Present device | 


## Attenuator

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="atten_schematic" 
         src="https://github.com/user-attachments/assets/00b9031f-c223-4df1-93e6-995b3ce2bf73" 
         height="217" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="atten_pcb" 
         src="https://github.com/user-attachments/assets/fbdc54fb-400d-48cf-baec-78cb0c84b015" 
         height="217" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 8:</b> Fixed Attenuator
  </div>
</p>

Attenuator selected: [GAT-8+](https://www.minicircuits.com/pdfs/GAT-8+.pdf)

**Purpose:** Modify the gain of the circuit to the desired level.

**Design:** The attenuator is passive and simple to use, providing a specified amount of attenuation to the received signal so that the output of the circuit is as the desired level (~30 dB for version 4). If a different circuit gain is desired, a different attenuation value can be used. The attenuator is placed between the amplifiers so that the power level into the second amplifier is lower. At this point in the circuit, the power into the attenuator is less than 500 mW, so a high-power (and more expensive) attenuator is not required.

Factors:
- Attenuates the signal by a fixed amount (8 dB for version 4)
- Rated for 0.5W, cheaper than higher power attenuators
- Passive component, simple design
- Frequency: DC to 8 GHz

Previous devices:

| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1      |            | No attenuator                             |
| v2      | [DAT-31R5A-PP+](https://www.minicircuits.com/pdfs/DAT-31R5A-PP+.pdf)   | Variable attenuator, didn't work properly. |
| v3      | [QAT-8+](https://www.minicircuits.com/pdfs/QAT-8+.pdf) | Higher-power version of present device |
| v4      | [GAT-8+](https://www.minicircuits.com/pdfs/GAT-8+.pdf) | Present device | 


## RF probes

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="probe_schematic" 
         src="https://github.com/user-attachments/assets/f5f1fc42-19b9-4726-805a-c171fdb297ab" 
         height="236" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="probe_pcb" 
         src="https://github.com/user-attachments/assets/02cd62e9-f0fb-4c97-b8fe-2804eecb6856" 
         height="236" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 9:</b> RF probes
  </div>
</p>



# Other Integrated Circuits
## Voltage regulator

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="5vreg_schematic" 
         src="https://github.com/user-attachments/assets/83f7739f-d1f1-42b6-a6d8-e0ed892486b5" 
         height="273" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="5vreg_pcb" 
         src="https://github.com/user-attachments/assets/b2338254-def6-4216-8e9e-e2bc6a844105" 
         height="273" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure 10:</b> 5V regulator
  </div>
</p>


## Voltage inverter

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="5vinv_schematic" 
         src="https://github.com/user-attachments/assets/6eb68df3-c1f6-4ee1-8a35-6e1a698645e9" 
         height="232" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="5vinv_pcb" 
         src="https://github.com/user-attachments/assets/e4dffef1-b9c3-493f-869e-4917233a4ef6" 
         height="232" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure ??:</b> -5V inverter
  </div>
</p>

## TR Input

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="tr_schematic" 
         src="https://github.com/user-attachments/assets/d2f2808d-a2a9-48fd-9698-cc6aef09fdd7" 
         height="192" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="tr_pcb" 
         src="https://github.com/user-attachments/assets/761d73c5-bd07-496e-aaef-9ab5d34300ee" 
         height="192" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure ??:</b> TR input 
  </div>
</p>

Mention TR select pins also

# Other Circuit Design
## Circuit Protection

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="pwrin_schematic" 
         src="https://github.com/user-attachments/assets/23da1a2e-5200-45df-8a9b-aeb3d9f16378" 
         height="240" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="pwrin_pcb" 
         src="https://github.com/user-attachments/assets/cd9184b7-f8e0-48a5-b18c-8185a443274c" 
         height="240" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    <b>Figure ??:</b> -5V inverter
  </div>
</p>

## LEDs

## Capacitors
- DC blocking caps on the RF path
- Bypass caps on the voltage lines

## Debugging Stuff
- Test points
- Short-circuit resistor pads, zero-ohm resistors
- TR select jumper

# Connectors
- SMA conns
- Differential signal Molex connector
- Power input
- 