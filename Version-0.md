# Version 0 - Pre-amp Plate

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/2737e184-7b3a-4e6e-b0da-a3d7c889ed84">
  <img alt="Full radar site block diagram" src="https://github.com/user-attachments/assets/f0884d1a-21ae-400d-bae4-066e7a71ab9f">
</picture>
  <br>
  Figure 1: Interferometer Pre-amp Plate Block Diagram
</p>

## Design

In an attempt to fix the issue of failing interferometer pre-amps outlined in [Background § Motivations](Background#motivations), Adam Lozinsky designed a new interferometer pre-amp plate in 2022. This plate used macro SMA-connector RF Mini-Circuits components. The components used were:
- [SLP-21-4+](https://www.minicircuits.com/pdfs/SLP-21.4.pdf) Low-pass Filter: Existing low-pass filter used in all receive paths.
- [VLM-52-S+](https://www.minicircuits.com/pdfs/VLM-52-S+.pdf) Limiter: **New component.** This component allows signals below a certain threshold, while limiting all higher power signals to a specified power level. This component should protect the switch and pre-amp.
- [ZFL-500LN+](https://www.minicircuits.com/pdfs/ZFL-500LN.pdf) Low-noise Amplifier: Existing pre-amplifier used in all receive paths. Amplifies the received signal by 30 dB.
- [ZYSWA-2-50DR](https://www.minicircuits.com/pdfs/ZYSWA-2-50DR.pdf) RF Switch: **New component.** A single-pole dual-terminal (SPDT) switch used to provide extra isolation from the transmitted pulses. It was positioned after the pre-amp to prevent amplifying any switching noise (video leakage) coming from the switch. A TTL T/R signal from the back of the N200s (via SMA cable) controls the switch.

This pre-amp plate replaced the existing interferometer pre-amp plate, keeping the band-pass filter, low-pass filter, and pre-amp already in use. An assembled pre-amp plate is shown below in Figure 2. This pre-amp plate was installed at Prince George and Clyde River during site trips in 2022.

<p align="center">
<picture>
  <img width="500px" alt="Pre-am plate photo" src="https://github.com/user-attachments/assets/3e23cb2a-7d9d-4e6f-a7fa-be89c1d8b629">
</picture>
  <br>
  Figure 2: Interferometer Pre-amp Plate assembled for Prince George
</p>

A modified version of the pre-amp plate (missing the limiter) was installed at Rankin Inlet and Inuvik during site trips in 2023 using spare parts at the site.

## Testing
Using a VNA and oscilloscope, various characteristics of the pre-amp plate receive path were measured for comparison with new designs. 

RF characteristics:
- Gain (S21 during RX mode): 30 dB
- Isolation (S21 during TX mode): -50 dB

Signal shape:
- Very little noise introduced by the amplifier
- Up to 120 mVpp input there is no clipping/distortion. At 120 mVpp the signal distorts, and no more amplification occurs.

Switching time:
- RX to TX mode: 10 ns
- TX to RX mode: 10 ns


 