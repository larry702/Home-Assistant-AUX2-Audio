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

## Audio Sources and Licensing

The reference installation uses recordings obtained from Freesound.

### Clock recording

- Title: antique clock 1x gong
- Creator: Jay_You
- Source: https://freesound.org/people/Jay_You/sounds/384089/
- Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- Modifications: Adapted into twelve recordings containing between one and twelve clock strikes.

### Doorbell recording

- Title: large_doorbell.wav
- Creator: gregswinford
- Source: https://freesound.org/people/gregswinford/sounds/70102/
- Original recording: TwoToneDoorbell by acclivity.
- Licence: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- Modifications: Renamed for production use and adapted into repeated doorbell recordings for playback testing.

### Distribution

The audio recordings are not included in this repository.

The repository's MIT licence does not replace or override the Creative Commons licences applicable to the original audio recordings.

Readers should obtain the recordings from their original sources and comply with the applicable licence requirements.

Licence information verified against the Freesound source pages on 19 December 2026.

## Future Development

A separate media directory will be introduced for doorbell recordings when doorbell playback is implemented.

Clock and doorbell sounds will share the same speaker volume, master enable control and automated operating hours, while retaining independent enable controls.
