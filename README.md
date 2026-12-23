# Display User Panel -Switches LEDs MicroSD

<!-- ditronix-project-overview -->
DitroniX Display User Panels provide a compact user interface for compatible development boards, bringing display, controls and expansion connections together.
<!-- /ditronix-project-overview -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/display-panels/) · [Code docs](https://docs.ditronix.net/code/Display-User-Panel-Switches-LEDs-MicroSD/) · [Board devices](https://docs.ditronix.net/projects/display-panels/Board-Devices-and-Functions) · [Schematics](https://docs.ditronix.net/projects/display-panels/Schematic-Diagrams) · [Board updates](https://docs.ditronix.net/projects/display-panels/Updates) · [Discussions](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/discussions)
<!-- /ditronix-guide-links -->

<!-- ditronix-project-at-a-glance -->
## Board at a glance

| What it offers | Details |
| --- | --- |
| Variants | VG-GR34 and VG-GR35; use the pinout for the fitted panel. |
| Display | I²C OLED connection. |
| Interfaces | Expansion connector for GPIO and I²C; SPI connector for microSD. |
| Integration | Designed for compatible 3.3 V MCU and single-board-computer projects. |
| Mounting | Reverse-mount arrangement keeps components and connectors behind the fascia. |
<!-- /ditronix-project-at-a-glance -->

**Supporting STEM Electronic Internet of Things & Home Automation Technology for Smart Energy Monitoring**




![Display User Panel](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/blob/main/Datasheets%20and%20Information/Display%20User%20Panel%20-%20Features.png)

## Welcome to Display User Panel

The new **Display User Panel** is a STEM board which allows input and output from SDKs.

Display suitable for most 3V3 Arduino, MCU, FPGA, DSP,  ESP, STM, PIC or Raspberry Pi based projects.

## Display User Panel Variants

### VG34

-   Designed to fit into a Vange VG-GR34 DIN Enclosure (90x71x57mm)
-   Panel Size 67 x 58mm
-   Buttons, LEDs and MicroSD are reverse mounted
-   Connectors, 12W JST 1mm SH and 6W JST 1mm SH

### VG35

-   Designed to fit into a Vange VG-GR35 DIN Enclosure (90x84x57mm)
-   Panel Size 79.25 x 58.1mm
-   Buttons, LEDs and MicroSD are reverse mounted
-   Connectors, 12W JST 1mm SH and 6W JST 1mm SH

## Features

**Display User Panel** is a single small board, with two interface connectors.

The board has been designed to be reverse mounted, so hiding all the SMT and connections from the facia.


### Features

-   Front Facing Panel
-   Tactile Buttons (Rear Mounted)
-   LED (Rear Mounted)
-   RGB LED - WS2812 Compatible (Rear Mounted)
-   MicroSD Card Holder
-   Type C USB Port
-   OLED I2C Port
-   Expansion Interface (12 way JST 1mm )
-   SPI Interface (6 way JST 1mm )
-   VG34 PCB Size 67 x 58mm
-   VG35 PCB Size 79.25 x 58.1mm
-   Fits DIN Enclosure VG-GR35 (90x84x57)
-   Fits DIN Enclosure VG-GR34 (90x71x57)

### Concept and User Applications

The **Display User Panel** was originally designed as a display panel for the [ESPKnack](https://github.com/DitroniX/ESPKnack-LoRa-Isolated-I-Os-RS485-5-60V-4-20mA-Relays-DIN),  and then subsequently for the [IPEM Plus](https://github.com/DitroniX/IPEM-Plus-ESP32-C5-LoRa-LoRaWAN-IoT-Mains-Power-Energy-Monitor).

The concept was to allow easy interfacing to an existing SDK boards, with LEDs and Tactile Buttons, plus a MicroSD Card holder.

Suitable also for ESP SDKs, Arduino Boards, Raspberry Pi's, STM Boards etc.

### Interfaces

Two interfaces are provided.  
-   Expansion Interface.  This providing all the GPIO s for the User Interface, including I2C. 
	- This includes3V3 and 5V Power
-   SPI Interface.  This providing the SPI interface for the MicroSD Card.
	- This includes 3V3  Power
- OLED Interface. This has two positions but using the same connections.
	- 0.96" OLED
	- 1.1" OLED

Pin assignments can be found in the [Wiki](https://ditronix.github.io/projects/display-panels/) Pages.

### Mechanical

The board is designed to fit/clip into the top of a Vange DIN Enclosure.
It does not require any screws or clips, as the enclosure facilitates the board to be clipped in to the molding.

Further details can be found in the [Wiki](https://ditronix.github.io/projects/display-panels/) Pages.
![Display User Panel Proto in DIn Enclosure](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/blob/main/Datasheets%20and%20Information/IPEM%20Plus%20in%20DIN%20Enclosure%20%28Accessories%29.png)


## Purchase

Shop for GR34 and GR35 display boards and compatible DIN enclosures directly from DitroniX. Match the panel to the enclosure and main board before ordering. Check the eBay store for current listings.

<p align="center"><a href="https://ditronix.net/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/DitroniX%20Shop.png" alt="DitroniX Shop" width="49%"></a> <a href="https://www.ebay.co.uk/usr/ditronixuk"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/eBay%20Shop.png" alt="DitroniX eBay Store" width="49%"></a></p>

## Updates

-   26-05-20 - Both Versions of the User Display (VG34 and VG35), are now is stock.
-   26-04-08 - Production Boards in Test
-   26-03-15 - Pre-Production
-   26-02-22 - Preview Overview Released
-   26-02-18 - Pre-Production boards in SMT fabrication, for final testing.
-   26-12-30 - Beta Development Complete
-   26-12-15 - In Beta Development 
-   25-12-01 - Project Launched

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](Code/) for firmware and sketches | [Discussions](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/discussions) for questions and feedback |
| [Datasheets and information](Datasheets%20and%20Information/) for hardware documentation | [Issues](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/issues) for bug reports and fixes |
| [Certification](Certification/) for project and component records | [Contact DitroniX](https://ditronix.net/contact/) |
| [Project wiki](https://ditronix.github.io/projects/display-panels/) for setup and technical guidance | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-root-tree -->
## Firmware and code tree

```text
Code/
├── GP14_Mixed_Mode_GPIO_Test/
├── GP2_Mixed_Mode_GPIO_Test/
├── MicroSD_Test/
├── Panel_Test_ESPKnack/
├── Panel_Test_IPEM_Plus/
```

See `Code/` for the complete firmware and example sources.
<!-- /codex-root-tree -->
