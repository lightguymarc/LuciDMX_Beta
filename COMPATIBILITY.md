# LuciDMX compatibility

Applies to [v0.2.1.3 Beta](https://github.com/lightguymarc/LuciDMX_Beta/releases/tag/v0.2.1.3-beta). These are the available builds and output modes. Individual combinations of computer, driver, interface and firmware may vary.

## Computers

| Platform | Availability | Installation |
| --- | --- | --- |
| macOS on Apple Silicon | Published arm64 build | Open `LuciDMX-macOS.dmg`, drag LuciDMX into Applications and launch that copy. |
| Windows x64 | Published x64 build | Extract `LuciDMX-Windows-x64.zip` to a writable folder. Open `LuciDMX-Windows-x64.exe`. |
| Intel Mac, Windows on ARM, Linux, iPhone, iPad and Android | No dedicated build in this release | No native package is listed for these platforms. |

The Windows build may require the [Microsoft Visual C++ x64 Redistributable](https://aka.ms/vc14/vc_redist.x64.exe). Minimum operating system versions have not been established here.

## Lighting outputs

LuciDMX supports two independently configured universes of 512 channels each. In an open show, select Settings → DMX Outputs. Match each software universe to its physical output or network destination.

| Output mode | Status | Setup |
| --- | --- | --- |
| Open DMX USB | Available | Select the connected interface’s port. Use a separate interface for each USB universe. |
| ENTTEC DMXIS (Pro RX/TX) | Experimental | Select the DMXIS protocol and its port. Verify output on a test fixture before relying on it. |
| Art-Net | Available over IPv4 | Enter the node’s IP address and Art-Net address from 0 to 32767. Check how your node numbers its first universe. |
| sACN | Available over IPv4 | Enter universe 1 to 63999. Leave the IP field blank for multicast or enter a receiver address for unicast. |

You can combine USB and network output in one show. A USB device appearing in the port list only confirms that the operating system can see the port. Check the actual protocol before assuming a different USB model will work.

## Fixtures, audio and shows

- Choose a fixture profile and mode that match the physical fixture. Check its manual against Channel Info. A 7-channel fixture starting at 003 occupies 003 through 009 on that universe.
- MP3 playback supports buttons, faders, knobs and links to cue lists. The Grandmaster changes lighting intensity independently of audio.
- Current shows use `.lucidmx`. Older `.lumidmx` shows can still be opened or imported. Use Export Show to transfer the show and music together. Check output assignments on the destination computer.
- MIDI Learn, camera tracking and the browser remote are outside the scope of this release.

## Report a hardware result

[Contact support](SECURITY.md) with the interface manufacturer, exact model, firmware if known, operating system, LuciDMX version, selected protocol and what the fixture did. Mention whether you tested one or both universes.
