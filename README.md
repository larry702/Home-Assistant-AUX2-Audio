# Home Assistant Connect AUX-2 — Audio

**Connecting conventional powered speakers to Home Assistant using Music Assistant and Sendspin.**

## Overview

This project demonstrates how to connect powered desktop speakers to Home Assistant using the Home Assistant Connect AUX-2.

The objective is to establish a simple, reliable audio playback system that can be controlled by Home Assistant automations without requiring commercial music subscriptions or additional remote access services.

The installation uses existing network infrastructure and readily available audio equipment.

## System Architecture

The system accepts audio requests from three independent sources. They are scheduled clock chimes, the front doorbell and manual playback testing.

The Office Speaker package manages shared operating controls, volume and playback priority. Doorbell audio takes priority over clock chimes and manual test playback, while the existing doorbell notification automation remains unchanged.

<img src="images/aux2_functional_architecture.png" alt="AUX-2 functional architecture" width="600">

*Figure 1 — Functional architecture and audio playback control.*

## Hardware Connections

The reference installation uses Power over Ethernet (PoE) to provide network connectivity and power to the Home Assistant Connect AUX-2. Audio is delivered through a 3.5 mm stereo cable to independently powered Creative Pebble V3 speakers.

<img src="images/aux2_hardware_connections.png" alt="AUX-2 hardware connections" width="500">

*Figure 2 — Physical connections and audio delivery.*

## Office Speaker Controls

The dashboard provides a single location for managing clock chimes, doorbell playback, operating hours, speaker volume and manual audio testing.

The example uses native Home Assistant dashboard components and requires no additional custom frontend cards.

<img src="images/office_speaker_dashboard.png" alt="Office Speaker dashboard controls" width="350">

*Figure 3 — Office Speaker controls using native Home Assistant dashboard components.*

The complete dashboard configuration is available in [office_speaker_card.yaml](dashboard/office_speaker_card.yaml).

## What This Project Covers

- Installing and configuring the Home Assistant Connect AUX-2.
- Powering the AUX-2 using Power over Ethernet (PoE).
- Installing and configuring Music Assistant.
- Discovering audio players using Sendspin.
- Connecting conventional powered speakers.
- Preparing and storing local audio recordings.
- Testing and verifying audio playback.
- Using Home Assistant automations for scheduled clock chimes and doorbell sounds.
- Managing operating hours, shared volume and playback priority.
- Building a dashboard using native Home Assistant components.

## Hardware Used

| Component | Description |
|---|---|
| Home Assistant Connect AUX-2 | Network-connected audio player |
| PoE network switch | Provides network connectivity and power |
| Creative Pebble V3 | USB-powered 2.0 desktop speakers |
| 3.5 mm stereo audio cable | Connects the AUX-2 to the speakers |
| USB mains power adapter | Powers the speakers |
| Ethernet cable | Connects the AUX-2 to the network |

## Implemented Features

- Traditional hourly clock chimes, with the number of strikes corresponding to the hour.
- A single clock strike on the half-hour.
- Audible front doorbell notifications.
- Independent clock and doorbell enable controls.
- Configurable operating hours.
- Shared speaker volume.
- Master speaker control with immediate playback cancellation.
- Doorbell priority over clock chimes and manual test playback.
- Manual selection and playback of test recordings.

## Configuration Files

| File | Purpose | Revision |
|---|---|---|
| [office_speaker.yaml](packages/office_speaker.yaml) | Complete Home Assistant speaker package | R06 |
| [office_speaker_card.yaml](dashboard/office_speaker_card.yaml) | Standalone native dashboard configuration | R02 |
| [Audio preparation guide](audio/README.md) | Audio file preparation, directory structure and source references | R01 |

The audio recordings are not distributed with this repository. Readers can prepare their own recordings using the supplied guidance.

## Practical Applications

The audio system also provides a foundation for future applications such as:

- Audible Home Assistant notifications.
- Scheduled audio announcements.
- Additional room-based audio players.
- Other event-driven sound effects.

The above list provides examples of how the system could be extended in the future. They have not been implemented or tested as part of this project.

## Documentation
 
An illustrated Installation and User Guide is available to help readers install, configure, test and maintain the audio system. **[Download the Illustrated Installation and User Guide — P04 (PDF)](documentation/Home_Assistant_AUX2_User_Manual_P04.pdf)**

The guide provides:

- Hardware and functional architecture diagrams.
- Step-by-step installation instructions.
- Practical YAML examples with explanations.
- Expected results and verification procedures.
- Dashboard configuration and operation.
- Troubleshooting and maintenance guidance.

The published PDF will be available in the `documentation` directory.

## Project Status

| Milestone | Status |
|---|---|
| AUX-2 installation | Complete |
| Music Assistant installation | Complete |
| Sendspin player discovery | Verified |
| Physical speaker connection | Verified |
| Local audio playback | Verified |
| Speaker playback after inactivity | Initial test passed |
| Automated clock chimes | Verified |
| Doorbell audio automation | Controlled tests passed |
| Doorbell playback priority | Controlled tests passed |
| Master speaker control | Verified |
| Manual recording selection | Verified |
| Office Speaker package R06 | Complete |
| Standalone dashboard R02 | Complete |
| Illustrated User Manual P04 | Complete |
| Extended operational acceptance | Outstanding |
| Final privacy and audio licensing review | Pending |

The essential audio functions have been demonstrated in the reference installation. Physical doorbell end-to-end testing and remaining operating-hour boundary tests are outstanding.

## Design Principles

- Keep the installation simple.
- Use existing infrastructure wherever practical.
- Avoid unnecessary subscriptions and external services.
- Maintain a single authoritative control package for each room's speaker.
- Preserve existing working automations.
- Verify functionality before introducing additional automation.
- Distinguish demonstrated results from untested behaviour.
- Document the installation so others can reproduce, understand and maintain it.

## Useful Resources

- [Home Assistant](https://www.home-assistant.io/)
- [Music Assistant](https://www.music-assistant.io/)
- [Creative Pebble V3](https://uk.creative.com/p/speakers/creative-pebble-v3)
- [Home Assistant OS — Common tasks and Samba access](https://www.home-assistant.io/common-tasks/os/)

---

Developed and tested in a working Home Assistant environment.
