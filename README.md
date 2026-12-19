# Home Assistant Connect AUX-2 — Audio

**Connecting conventional powered speakers to Home Assistant using Music Assistant and Sendspin.**

## Overview

This project demonstrates how to connect powered desktop speakers to Home Assistant using the Home Assistant Connect AUX-2.

The objective is to establish a simple, reliable audio playback system that can be controlled by Home Assistant automations without requiring commercial music subscriptions or additional remote access services.

The installation uses existing network infrastructure and readily available audio equipment.

## Office Speaker Controls

The dashboard provides a single location for managing clock chimes, doorbell playback, operating hours, speaker volume and manual audio testing.

The example uses native Home Assistant dashboard components and requires no additional custom frontend cards.

<img src="images/office_speaker_dashboard.png" alt="Office Speaker dashboard controls" width="350">

*Figure 1 — Office Speaker controls using native Home Assistant dashboard components.*

The complete dashboard configuration is available in [office_speaker_card.yaml](dashboard/office_speaker_card.yaml).

## What This Project Covers

- Installing and configuring the Home Assistant Connect AUX-2.
- Powering the AUX-2 using Power over Ethernet (PoE).
- Installing and configuring Music Assistant.
- Discovering audio players using Sendspin.
- Connecting conventional powered speakers.
- Testing and verifying audio playback.
- Using Home Assistant automations for scheduled audio playback.

## Hardware Used

| Component | Description |
|---|---|
| Home Assistant Connect AUX-2 | Network-connected audio player |
| PoE network switch | Provides network connectivity and power |
| Creative Pebble V3 | USB-powered 2.0 desktop speakers |
| 3.5 mm stereo audio cable | Connects the AUX-2 to the speakers |
| USB mains power adapter | Powers the speakers |
| Ethernet cable | Connects the AUX-2 to the network |

## System Architecture

```mermaid
flowchart TD
    HA["Home Assistant / Music Assistant"]
    SW["PoE Network Switch"]
    AUX["Home Assistant Connect AUX-2"]
    SP["Creative Pebble V3 Speakers"]
    USB["USB Mains Power Adapter"]

    HA -->|Local Network| SW
    SW -->|Ethernet - Data and Power| AUX
    AUX -->|3.5 mm Stereo Audio| SP
    USB -->|USB Power| SP
```

## Practical Applications

Once configured, the audio system provides a foundation for applications such as:

- Hourly and half-hourly clock chimes.
- Audible Home Assistant notifications.
- Doorbell sounds.
- Scheduled audio announcements.

The first planned application is a traditional clock chime played automatically on the hour and half-hour.

## Documentation

An illustrated User Manual is being prepared and will be available in the `documentation` directory.

The manual will provide step-by-step installation instructions, hardware connection diagrams, configuration screenshots and practical verification procedures.

It is intended for readers who may have little or no previous experience with Music Assistant or Sendspin.

## Project Status

| Milestone | Status |
|---|---|
| AUX-2 installation | Complete |
| Music Assistant installation | Complete |
| Sendspin player discovery | Verified |
| Physical speaker connection | Verified |
| Audio playback | Verified |
| Speaker standby testing | In progress |
| Automated clock chimes | Planned |
| Illustrated User Manual | In development |

## Design Principles

- Keep the installation simple.
- Use existing infrastructure wherever practical.
- Avoid unnecessary subscriptions and external services.
- Verify functionality before introducing automation.
- Document the installation so others can reproduce it.

## Useful Resources

- [Home Assistant](https://www.home-assistant.io/)
- [Music Assistant](https://www.music-assistant.io/)
- [Creative Pebble V3](https://uk.creative.com/p/speakers/creative-pebble-v3)

---

Developed and tested in a working Home Assistant environment.
