Below, the README is updated with your suggested content, formatted in Markdown, and integrated with references to your existing project structure.


# Thermostat Quickstart Demo for SAMA7D Curiosity Board

---

**MPLAB Harmony Graphics Quickstart** | SAMA7D Curiosity | WQVGA Display

---

## Hardware Requirements

- **Development Board:** [EV56T44A – SAMA7D Curiosity Board](https://www.microchip.com/en-us/development-tool/ev56t44a)
- **Display Module:** [AC320005-4 – WQVGA Display](https://www.microchip.com/en-us/development-tool/AC320005-4)

## Project Structure

| Folder/File                               | Description                                              |
|-------------------------------------------|----------------------------------------------------------|
| curiosity_ac69t88a/                       | Project root for SAMA7D Curiosity board                  |
| src/                                      | Application source and event logic                       |
| mcc_generated_files/                      | MCC auto-generated peripheral/device files               |
| build/, out/                              | Build results and binary outputs                         |
| .vscode/                                  | VSCode workspace configs and settings                    |
| .vscode/mgs_qs_cz_ca70_wqvga.mplab.json   | MPLAB project settings (do not delete)                   |
| README.md                                 | This project information file                            |

## Build Instructions

1. Open this folder in MPLAB X IDE or Visual Studio Code with MPLAB Extension.
2. Install and set up MCC plugin, MPLAB Harmony Graphics Suite, and toolchain.
3. Use MCC to configure peripherals and display. Regenerate code if settings change.
4. Build the project (supports ICE 4, ICD 5, PICkit 5 for programming/debug).
5. Program the device and connect the display as described in hardware user guides.

## References and Links

- [EV56T44A – SAMA7D Curiosity Board](https://www.microchip.com/en-us/development-tool/ev56t44a)
- [AC320005-4 – WQVGA Display Module](https://www.microchip.com/en-us/development-tool/AC320005-4)
- [Microchip MPLAB Harmony Graphics Suite](https://www.microchip.com/en-us/development-tool/harmony-gfx)

## Notes

- Edit application logic in `src/`. Do NOT modify `mcc_generated_files` by hand.
- For wiring and setup details, refer to Microchip’s official user guides.
