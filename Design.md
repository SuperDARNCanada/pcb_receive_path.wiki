# Table of Contents

1. [RF Components](#rf-components)
    1. [Limiter](#limiter)
    2. [Low-pass Filter](#low-pass-filter)
    3. [RF Switch](#rf-switch)
    4. [Amplifier](#amplifier)
    5. [Attenuator](#attenuator)
    6. [RF Test Points](#rf-test-points)
2. [Other Integrated Circuits](#other-integrated-circuits)
    1. [Voltage regulator](#voltage-regulator)
    2. [Voltage inverter](#voltage-inverter)
    3. [TR Input](#tr-input)
3. [Other Circuit Design](#other-circuit-design)
    1. [Circuit Protection](#circuit-protection)
    2. [Debugging Assistance](#debugging-assistance)
    3. [Other](#other)


# RF Components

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
    Figure 8: Fixed Attenuator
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


## RF Test Points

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
    Figure 9: RF probes
  </div>
</p>

The RF test points are testing switches used to measure the RF signal at different points in the circuit. The device is a switch that redirects the RF signal through an RF probe when the probe is attached. The test points are mono-directional, so two devices are needed to measure the RF signal in both directions.

Using these test points the RF characteristics of each individual device can be measured, allowing for easy circuit debugging.

The probe required to use these test points is [MXHS83QE3000](https://www.digikey.ca/en/products/detail/murata-electronics/MXHS83QE3000/1775923).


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
    Figure 10: 5V regulator
  </div>
</p>

**Purpose:** Convert the input 15V DC voltage to a usable 5V for the circuit devices.

**Design:** A switching-mode voltage regulator was chosen as it is the most efficient option (as compared to linear voltage regulators). A detailed power budget was done before Version 2 to ensure this voltage regulator would provide enough power for the circuit: [Version 2.1 § Power Budget](Version-2#power-budget). The circuit schematic surrounding the voltage regulator is the typical application circuit described in the device's datasheet. Component values were selected following the design procedures outlined in the datasheet.


Previous devices:

| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1      | [uA7808, uA7805](https://www.ti.com/lit/ds/slvs056p/slvs056p.pdf)      | Linear regulator, inefficient |
| v2 - v4 | [LM2597HVM-5.0/NOPB](https://www.ti.com/lit/ds/symlink/lm2597hv.pdf)   | Present device |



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
    Figure 11: -5V inverter
  </div>
</p>

**Purpose:** Provide -5V supply voltage for RF switch.

**Design:** Circuit layout and component selection was based on guidelines within the device's datasheet.

Previous devices:

| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1 - v4 | [MAX871EUK+T](https://www.analog.com/media/en/technical-documentation/data-sheets/MAX870-MAX871.pdf) | Present device |

## TR Input

<p align="center">
  <div align="center" style="display: inline-block; text-align: center;">
    <img alt="tr_schematic" 
         src="https://github.com/user-attachments/assets/d2f2808d-a2a9-48fd-9698-cc6aef09fdd7" 
         height="192" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <img alt="tr_pcb" 
         src="https://github.com/user-attachments/assets/255460cc-39eb-4708-b9b0-ddda30165b58" 
         height="192" 
         style="max-width: 100%; height: auto; vertical-align: top; margin: 5px;">
    <br>
    Figure 12: TR input 
  </div>
</p>

**Purpose:** Convert input differential logic signal to a single-ended signal used to control the RF switches.

**Design:** Differential input is one of two options for TR signal input. If differential input is used, the TR select jumper must be set appropriately. The device has built-in ESD protection.

Previous devices:

| Version |   Device   | Notes                                     |
|---------|------------|-------------------------------------------|
| v1 - v2 | [SN75182D](https://www.ti.com/lit/ds/symlink/sn75182.pdf) | Deprecated |
| v3 - v4 | [ISL3283EFHZ-T](https://www.renesas.com/en/document/dst/isl3280e-isl3281e-isl3282e-isl3283e-isl3284e-isl3285e-datasheet) | Present device |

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
    Figure 13: Circuit protection
  </div>
</p>

The following devices were added to protect the circuit at the DC power input:
- 500 mA fuse (F1): Protects against short circuits
- TVS diode (D3): Protects against electrostatic discharge (ESD)
- Mosfet (Q2): Protects against incorrect polarity connection of power and ground

## Debugging Assistance
### LEDs
On the PCB, there are two LED indicators for the state of the TR signal: one LED for TX mode, and one LED for RX mode.

On the front panel of the enclosure, there are two LED indicators for the status of both +5 and -5 voltage supplies.

### Test points
There are DC test points to easily measure the DC voltage supplies and the TR logic signal.

### Zero &Omega; resistors
Zero &Omega; resistors are used in the circuit for two reasons:
- Circuit isolation: zero &Omega; resistors on the RF path can be desoldered to easily isolate a section of the circuit from the rest of the RF path. These pads have reference Z?.
- RF component bypassing: zero &Omega; resistor pads are present but unpopulated for all RF components (pads with S? reference). By adding a zero &Omega; resistor, specific RF components can be effectively removed from the RF path.

### Manual TR select
A TR override jumper allows the user to manually fix the TR logic (and state of the board) to either RX or TX mode. This is done by shorting the centre pin of the "TR Override" jumper to +5V or GND. This is useful for debugging, but the jumper must remain un-shorted for regular operation of the board.

## Other
- 2.2 &mu;F DC blocking capacitors, removing DC voltage from the RF path
- 0.1 &mu;F bypass capacitor, removing AC transients from DC voltage supply lines