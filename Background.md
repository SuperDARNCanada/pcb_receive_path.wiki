# Table of Contents
1. [Existing RX Path](#existing-rx-path)
2. [Motivations](#motivations)
3. [Transmitter Interfacing](#transmitter-interfacing)
    1. [RF Power](#rf-power)
    2. [T/R Switching](#tr-switching)

# Existing RX Path
The receive path circuitry used at all SuperDARN Canada sites as of 2023 is shown below. This circuitry was installed alongside Borealis at all sites from 2019 to 2021. 

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/931a6efe-e528-4448-9f55-ca932887db11">
    <img alt="Old main array RX path" src="https://github.com/user-attachments/assets/5de13444-3a14-4300-bd58-89fb148d94df">
  </picture>
  <br>
  Figure 1: Main array receive path
</p>

The receive path for the main array passes through the transmitters - specifically the high-power transmit/receive (HPTR) switch and low-power transmit/receive (LPTR) switch. The remaining components are the same as the interferometer receive path, shown below.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/3981bde0-ca2e-446c-acd9-d581adaecd6e">
    <img alt="Old intf array RX path" src="https://github.com/user-attachments/assets/170d8bc3-6b13-43b2-804b-d3fa09b08c39">
  </picture>
  <br>
  Figure 2: Interferometer array receive path
</p>

The interferometer receive path does not go through any transmitter box; it instead goes directly from the antenna to the low-noise amplifier.

Both main and interferometer receive paths have the following components:
- [Mini-Circuits SLP-21.4+](https://www.minicircuits.com/pdfs/SLP-21.4.pdf): DC - 22 MHz low-pass filter. Filters out the FM radio band and other high-frequency signals.
- [KR Electronics 3066](https://krfilters.com/filter-docs/3066.pdf): 8 - 20 MHz band pass filter. Filters out the AM radio band and other low-frequency signals.
- [Mini-Circuits ZFL-500LN](https://www.minicircuits.com/pdfs/ZFL-500LN.pdf): 24 dB low-noise amplifier. Amplifies the very low-power received signals to a level that the software-defined radios can detect.

The difference between the main and interferometer receive paths is the inclusion of the HTPR and LPTR switches for the main array. These two switches provide isolation and protection to the low-noise amplifier from the transmission pulses. These are required for the transmitters, as the TX pulse is very large. These switches were not installed for the interferometer receive paths, as the TX pulse is not directly connected to the interferometer RX path.

As a result of this difference, the interferometer pre-amps receive much higher power levels than the main array, potentially leading to damage to the pre-amps



# Motivations
The existing receive path has continually failed across many sites since its installation. The most common issue is pre-amps on the interferometer receive chain failing (likely due to overly high input power). A list of recent pre-amp failures is shown below:

| Site |      Date      | RX Paths Replaced |
|:----:|---------------:|-------------------|
|  SAS |   October 2023 | Intf 0            |
|      |       May 2024 | Intf 0, 1         |
|      |      June 2024 | Intf 0, 1, 2, 3   |
|  PGR |      June 2022 | Intf 0, 1, 2      |
|      |  November 2022 | Intf 1, 2         |
|      |           2026 | Intf 2            |
|  INV | September 2023 | Intf 0, 3         |
|      |           2026 | Intf 1, 3         |

These failures do not occur on the main array receive paths, so the problem is believed to stem from the differences between the two sets of receive paths. The problem causes can be summarized as follows:
- The lack of isolation during the transmit pulses (provided to the main array pre-amps via the HPTR and LPTR) leads to the interferometer pre-amps taking an input of up to +3 dBm during transmit mode, directly from the backlobe of the main array.
- This power level is within the operating range of the pre-amps, so under normal operating conditions, everything works fine. However, in conditions where there is higher noise, lots of ionospheric scatter, etc., the power received by the pre-amps will be higher than it’s designed for, after which it fails.
- The conditions at each site vary significantly - different levels of noise, lightning, etc., explaining why certain sites don’t fail when others fail so often.

A solution will require additional circuit protection to ensure extreme conditions (lightning storms) do not overload the sensitive RF components in the receive path.



# Transmitter Interfacing
## RF Power
In regular operation, the transmitters are calibrated to output an RF signal at 560 Vpp (~800 W or 59 dBm) from the transmitter. These 59 dBm pulses are directed via the HTPR and LPTR switches in the transmitter. When the transmitter is in transmit mode, the pulse is directed to the antenna, and when the transmitter is in receive mode, no pulse is sent, and the amplified noise is sent to a 50&Omega; load. 

During transmit mode, some of the amplified pulses leak through both the HPTR and LPTR switches to the receive path. These switches provide approximately 80 dB of isolation, so of the 59 dBm pulse, only around -20 dBm of power is seen at the receive path input. Thus, the maximum power at the input of the receive path for the main array is -20 dBm.

For the interferometer array, there is no HPTR or LPTR to provide protection from the transmitted pulse; however, the transmitted pulse is also not within the same RF circuitry as the interferometer's low-noise amplifiers. In this case, with no HTPR or LPTR for isolation, during transmission, the maximum power at input of the receive path for the interferometer array is +3 dBm. This power is due to direct transmission from the main array to the interferometer array.


## T/R Switching
Switching between transmit and receive mode is controlled by a transmit/receive (T/R) signal generated from the N200s. This signal is sent to the transmitters via a dual-line differential signal.

The N200s also generate a single-ended T/R signal accessible via an SMA connection on the rear of the N200.
