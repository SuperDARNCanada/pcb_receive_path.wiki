# SuperDARN Canada Receive Path

Welcome to the documentation for the SuperDARN Canada Receive Path board. 

<p align="center">
  <picture>
    <img width="600" alt="Version 4 3D render" src="https://github.com/user-attachments/assets/1a7b6c2b-c217-4a5b-9a29-72836734576a">
  </picture>
</p>

Please see the following sections for detailed information on all aspects of this project. 

**SuperDARN 2025 Workshop Presentation:** [kolkman_rxpath_presentation_sdw2025.pptx](https://docs.google.com/presentation/d/1dFieE0gRA7-cn4ZedRP-8KaIQRg_5bFM/edit?usp=sharing&ouid=101048880437370869531&rtpof=true&sd=true)

## [Usage](Usage)
Datasheet specifications of the receive path circuit and instructions for assembly and installation of the board.

1. [Datasheet](Usage#datasheet)
    1. [Overview](Usage#overview)
    2. [Inputs/Outputs](Usage#inputsoutputs)
    3. [Electrical Specifications](Usage#electrical-specifications)
    4. [RF Characteristic Plots](Usage#rf-characteristic-plots)
2. [Assembly](Usage#assembly)
    1. [Assembling the PCB](Usage#assembling-the-pcb)
    2. [Enclosure and Peripherals](Usage#enclosure-and-peripherals)
    3. [Testing](Usage#testing)
3. [Installation](Usage#installation)
    1. [Within transmitter](Usage#within-transmitter)
    2. [Outside transmitter](Usage#outside-transmitter)

## [Background](Background)
Background on the existing receive path solution and motivations for the new design.

1. [Existing RX Path](Background#existing-rx-path)
2. [Motivations](Background#motivations)
3. [Transmitter Interfacing](Background#transmitter-interfacing)
    1. [RF Power](Background#rf-power)
    2. [T/R Switching](Background#tr-switching)

## [Design](Design)
Detailed design breakdown of each component within the receive path circuit.

1. [RF Components](Design#rf-components)
    1. [Limiter](Design#limiter)
    2. [Low-pass Filter](Design#lowpass-filter)
    3. [RF Switch](Design#rf-switch)
    4. [Amplifier](Design#amplifier)
    5. [Attenuator](Design#attenuator)
    6. [RF Test Points](Design#rf-test-points)
2. [Other Integrated Circuits](Design#other-integrated-circuits)
    1. [Voltage regulator](Design#voltage-regulator)
    2. [Voltage inverter](Design#voltage-inverter)
    3. [TR Input](Design#tr-input)
3. [Other Circuit Design](Design#other-circuit-design)
    1. [Circuit Protection](Design#circuit-protection)
    2. [Debugging Assistance](Design#debugging-assistance)
    3. [Other](Design#other)

## History
### [Version 0](Version-0)

1. [Design](Version-1#design)
2. [Testing](Version-1#testing)

### [Version 1](Version-1)

1. [Overview](Version-1#overview)
2. [Design](Version-1#design)
3. [Testing](Version-1#testing)
4. [Final Schematics](Version-1#final-schematics)

### [Version 2](Version-2)

1. [Overview](Version-2#overview)
2. [Version 2.1](Version-2#version-21)
    1. [Design](Version-2#design)
    2. [Testing](Version-2#testing)
3. [Version 2.2](Version-2#version-22)
    1. [Design](Version-2#design-1)
    2. [Testing](Version-2#testing-1)
4. [Version 2.3](Version-2#version-23)
    1. [Design](Version-2#design-2)
    2. [Testing](Version-2#testing-2)
5. [Final Schematics](Version-2#final-schematics)

### [Version 3](Version-3)

1. [Overview](Version-3#overview)
2. [Design](Version-3#design)
3. [Testing](Version-3#testing)
4. [Final Schematics](Version-3#final-schematics)

### [Version 4](Version-4)

1. [Overview](Version-4#overview)
2. [Version 4.0](Version-4#version-40)
    1. [Design](Version-4#design)
    2. [Testing](Version-4#testing)
3. [Version 4.1](Version-4#version-41)
    1. [Design](Version-4#design-1)
    2. [Testing](Version-4#testing-1)
4. [Version 4.2](Version-4#version-42)
    1. [Design](Version-4#design-2)
    2. [Testing](Version-4#testing-2)
5. [Final Schematics](Version-4#final-schematics)
