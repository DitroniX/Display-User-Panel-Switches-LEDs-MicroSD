**Arduino IDE board** · For `Panel_Test_IPEM_Plus`, select **ESP32C5 Dev Module**. For `Panel_Test_ESPKnack`, select **ESP32C6 Dev Module**. For the other sketches, follow the hardware notes in the sketch. Open the example sketch and select the connected port.

<!-- ditronix-code-index -->
## Example index

\r\n### Getting started\r\n\r\nOpen the selected example folder, review its README and configuration, then select the matching board, libraries, port and serial settings before uploading.\r\n\r\n\r\n### Getting started\r\n\r\nOpen the selected example folder, review its README and configuration, then select the matching board, libraries, port and serial settings before uploading.\r\n\r\nRead the chosen example’s README, configuration and source header before building or flashing. Match its board or hardware revision, dependencies, upload port and serial settings to your setup.

<!-- ditronix-code-introduction -->
Use this folder to explore the code and firmware for **GR34 and GR35 Display Panels**. Choose an example for your hardware, read its README, and check its dependencies and configuration before building or uploading.
<!-- /ditronix-code-introduction -->

<!-- ditronix-guide-links -->
## Find a guide

[Project overview](https://docs.ditronix.net/projects/display-panels/) · [Board devices](https://docs.ditronix.net/projects/display-panels/Board-Devices-and-Functions) · [Schematics](https://docs.ditronix.net/projects/display-panels/Schematic-Diagrams) · [Board updates](https://docs.ditronix.net/projects/display-panels/Updates) · [Discussions](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/discussions)
<!-- /ditronix-guide-links -->

### Inputs, outputs and I²C peripherals

| Example or folder | What it provides |
| --- | --- |
| [GP14 Mixed Mode GPIO Test](GP14_Mixed_Mode_GPIO_Test/) | Exercise a GPIO as both an input and an output. |
| [GP2 Mixed Mode GPIO Test](GP2_Mixed_Mode_GPIO_Test/) | Exercise a GPIO as both an input and an output. |

### Display and storage

| Example or folder | What it provides |
| --- | --- |
| [MicroSD Test](MicroSD_Test/) | Exercise microSD file operations. Use a test card for write tests. |
| [Panel Test ESPKnack](Panel_Test_ESPKnack/) | Check the display panel and its controls. |
| [Panel Test IPEM Plus](Panel_Test_IPEM_Plus/) | Check the display panel and its controls. |
<!-- /ditronix-code-index -->

** Display User Panel -Switches LEDs MicroSD **

------------

This folder contains Example Source Code.

  The purpose of the test code is to cycle through the various main functions of the board, as shown below, as part of board bring up testing.

  PlatformIO code will automatically load required libraries and configure board.   See platformio.ini for information,

  Remember!  If ESP32-C3 based:

  - You may set the BAUD rate to 921600 to speed up flashing.
  - The SDK does NOT need external power to flash and will take Power from the USB 5V.
  
  This test code is OPEN SOURCE and formatted for easier viewing.  Although is is not intended for real world use, it may be freely used, or modified as needed.
  It is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

[Project README](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD#readme)

## Further information

| Project resources | Community and support |
| --- | --- |
| [Code examples](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/tree/main/Code) for firmware and sketches | [Discussions](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/discussions) for questions and feedback |
| [Datasheets and information](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/tree/main/Datasheets%20and%20Information) for hardware documentation | [Issues](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/issues) for bug reports and fixes |
| [Certification](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/tree/main/Certification) for project and component records | [Contact DitroniX](https://ditronix.net/pages/contact) |
| [Project documentation](https://ditronix.github.io/projects/display-panels/) · [Product brochure](https://ditronix.github.io/projects/display-panels/brochure/) | [Other DitroniX projects](https://github.com/DitroniX?tab=repositories) |

[Hackster](https://www.hackster.io/DitroniX) · [X / Twitter](https://twitter.com/DitroniX) · [LinkedIn](https://www.linkedin.com/in/g8puo/) · [Support the STEM projects](https://www.buymeacoffee.com/DitroniX)

**Dave Williams · Maidstone, UK**

Electronics engineer, software developer, R&D support, RF engineering, product certification and testing, and STEM ambassador.

## STEM

**Supporting [STEM Learning](https://www.stem.org.uk/)**

Life is one long exciting learning curve, help others by setting the seed to knowledge.

<p align="center"><a href="https://www.stem.org.uk/"><img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Learning.png" alt="DitroniX supporting STEM Learning" width="49%"></a> <img src="https://raw.githubusercontent.com/DitroniX/DitroniX/main/Files/STEM%20Ambassadors%20Volunteer.png" alt="STEM Ambassadors Volunteer" width="49%"></p>

<!-- codex-code-tree -->
## Code tree

```text
Code/
├── GP14_Mixed_Mode_GPIO_Test/
├── GP2_Mixed_Mode_GPIO_Test/
├── MicroSD_Test/
├── Panel_Test_ESPKnack/
├── Panel_Test_IPEM_Plus/
```

This tree lists the firmware and example areas in this repository.
<!-- /codex-code-tree -->


## Firmware tree

```text
Code/
├── GP14_Mixed_Mode_GPIO_Test/
├── GP2_Mixed_Mode_GPIO_Test/
├── MicroSD_Test/
├── Panel_Test_ESPKnack/
├── Panel_Test_IPEM_Plus/
```

## Reference documents

- [Board devices and functions](https://github.com/DitroniX/Display-User-Panel-Switches-LEDs-MicroSD/wiki/Board-Devices-and-Functions)
