# Audio Recordings

**Revision:** R01  
**Revision date:** 18 December 2026

## Overview

This project uses locally stored WAV recordings to reproduce the sound of a traditional mechanical clock through Home Assistant Connect AUX-2.

Rather than repeatedly issuing individual playback commands, each hourly chime uses a prepared recording containing the required number of strikes.

This approach simplifies the automation and provides consistent timing between strikes.

## Required Directory Structure

The following directory structure is used within the Home Assistant media directory:

```text
/media/
└── clock_chimes/
    ├── clock_01.wav
    ├── clock_02.wav
    ├── clock_03.wav
    ├── clock_04.wav
    ├── clock_05.wav
    ├── clock_06.wav
    ├── clock_07.wav
    ├── clock_08.wav
    ├── clock_09.wav
    ├── clock_10.wav
    ├── clock_11.wav
    ├── clock_12.wav
    └── original/
        └── clock_03_preview.wav
```

## Recording Requirements

| Recording | Purpose |
|---|---|
| `clock_01.wav` | One o'clock and half-hour chimes |
| `clock_02.wav` to `clock_12.wav` | Corresponding hourly strike counts |
| `clock_03_preview.wav` | Manual speaker testing |

The initial recordings were prepared using the following audio specifications:

- WAV audio format.
- 48 kHz sample rate.
- 24-bit audio.
- Approximately three seconds between strikes.
- Natural resonance following the final strike.

These specifications describe the initial implementation rather than mandatory AUX-2 hardware requirements.

## Playback Example

The following Home Assistant action plays the single-strike recording:

```yaml
action: media_player.play_media
target:
  entity_id: media_player.office_aux_2
data:
  media_content_id: "media-source://media_source/local/clock_chimes/clock_01.wav"
  media_content_type: audio/wav
```

Replace the media player entity ID with the entity assigned to your own speaker.

## Customising the Clock Sound

Users may replace the supplied recording design with their preferred clock sound.

Provided the filenames and corresponding strike counts remain consistent, the scheduling automation does not require modification.

Audio files can be managed using the Home Assistant media browser or an appropriately configured Samba share.

## Original Audio Source

The initial clock sound was based on:

- **Recording:** Antique Clock 1x Gong
- **Creator:** Jay_You
- **Source:** [Freesound — Recording 384089](https://freesound.org/s/384089/)

Audio recordings are not currently distributed with this repository.

The original recording licence and any redistribution requirements must be verified before publishing original or modified audio files. The repository's software licence does not automatically apply to third-party audio recordings.

## Future Development

A separate media directory will be introduced for doorbell recordings when doorbell playback is implemented.

Clock and doorbell sounds will share the same speaker volume, master enable control and automated operating hours, while retaining independent enable controls.
