# NXP Holding Cabinet

Research and development project to evaluate the NXP MCX N947T microcontroller as the basis for a custom industrial hot food holding cabinet.

The cabinet needs temperature control, humidity control, a wired network connection, and communication with other embedded controllers.

## Evaluation Phases

| Phase | Subject | Status |
|---|---|---|
| 1 | Ethernet communication on a Local Area Network (LAN) | In progress |
| 2 | Controller Area Network (CAN) bus communication | Not started |
| 3 | Embedded artificial intelligence (AI) on the Neural Processing Unit (NPU) | To be determined |

## Hardware

- NXP FRDM-MCXN947T development board

## Development Environment

- C and C++
- FreeRTOS
- lwIP network stack
- VS Code with the MCUXpresso extension
- MCUXpresso Software Development Kit (SDK) 26.12.0
- Arm GNU Toolchain 14.2.Rel1
- SEGGER J-Link firmware on the board's MCU-Link debug probe
- Wireshark for network validation

The SDK is not included in this repository. Install it separately to build the project.

## Documentation

- `Docs/REQUIREMENTS.md`: System Requirements Specification (SyRS)

## Credits

Based on the NXP MCUXpresso SDK example `lwip_ping_freertos`. NXP source files keep their original copyright notices and BSD-3-Clause license.