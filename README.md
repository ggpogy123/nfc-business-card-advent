# Hack Club NFC Business Card PCB

A credit card sized (85 x 54 mm) NFC business card PCB made in EasyEDA Standard that needs no battery. Tap it on a phone and the built in antenna powers an NXP NT3H2111 NFC chip so it lights up a yellow 0805 LED and shares whatever link or info you write to it.

## How It Works
- **NFC Power:** The rectangular PCB spiral antenna (U2) picks up power from a phone's 13.56 MHz NFC signal through pins LA and LB on the NT3H2111 chip (U1).
- **LED Circuit:** The chip sends power out on VOUT (wired to VCC) with a 220 nF capacitor (C1) across VOUT and VSS to keep it steady. That power runs a yellow 0805 LED (LED1) through a 47 ohm resistor (R1).
- **Routing:** The inner end of the spiral antenna goes to the bottom layer through a via so it can pass under the coil without shorting. Traces around the tiny XQFN8 chip use 0.127 mm (5 mil) width and spacing so JLCPCB can make it cleanly on a normal 2 layer board.

## Specs
- **Board Size:** 85 x 54 mm rounded rectangle with a 4 mm top keyring hole (2 layer FR4 / blue soldermask / white silkscreen)
- **NFC Chip:** NXP NT3H2111W0FHKH (XQFN8 / 1.6 x 1.6 mm / 0.5 mm pitch)
- **LED & Passives:** 0805 yellow LED (17-21SUYC/TR8) / 0603 47 ohm resistor / 0603 220 nF capacitor
- **Antenna:** Built in 13.56 MHz rectangular PCB spiral coil

## Screenshots

![](images/schematic.png)

![](images/pcb-2d.png)

![](images/pcb-3d-front.png)

![](images/pcb-3d-back.png)
