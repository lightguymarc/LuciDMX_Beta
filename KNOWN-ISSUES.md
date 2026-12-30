# Known issues and troubleshooting

For LuciDMX 0.2.1.3 Beta. Older reports are labeled separately so you can tell which symptoms were seen on previous builds.

## Installation and updates

### Windows shows an unknown publisher warning

Microsoft Defender SmartScreen displayed an unrecognized-app warning in Windows testing. Record the exact filename and publisher shown. If you are unsure about the file, stop and [contact support](SECURITY.md). A successful launch alone cannot establish that a file is safe.

### Avast quarantined an earlier Windows executable

An earlier report involved an executable under the previous LumiDMX name. The cause remains unconfirmed. The report does not identify a verified detection in 0.2.1.3 Beta. Leave quarantined files in place and send the alert, download link and version to support. Do not disable protection.

### An older installation cannot find the new release

Older builds may check only the previous release repository. Back up your show. If needed, use the [0.2.1.2 transition release](https://github.com/lightguymarc/LumiDMX_Beta/releases/tag/v0.2.1.2-beta), then run Settings → Check for Updates again. Windows shortcuts may still point to the old executable after the rename.

### A Mac update fails or reopens the old copy

Quit LuciDMX. Check that you are launching the copy in Applications and that the installer disk image has been ejected. Confirm the running version before retrying. If the update fails verification, stop and report the exact message.

## Hardware limitations

ENTTEC DMXIS support is experimental. A port can appear connected without producing the expected fixture response. Check the selected protocol and test one known fixture first. See the [compatibility table](COMPATIBILITY.md).

## Playback checks

These behaviors can look like faults during rehearsal.

| Symptom | First check |
| --- | --- |
| Show Window buttons do nothing | Exit layout editing and press green Play to enter Show Mode. |
| A cue waits indefinitely | An empty Hold displays ∞. Press GO or enter a positive hold time. |
| Two controls cancel each other | Clear a shared radio group if they should run together. |
| Music drifts away from the cues | Master BPM changes lighting timing while the MP3 keeps its speed. Restore 120 BPM for cues programmed at the default tempo. |
| Multiple lists start out of sync | Put the audio-linked control first among controls sharing a shortcut. |
| A fixture stays dark | Check B/O, Grandmaster, dimmer, shutter and color. Match the fixture’s universe, address and channel mode. |

If the issue remains, see [the illustrated guide](USER-GUIDE.pdf) or [send a report](SECURITY.md).
