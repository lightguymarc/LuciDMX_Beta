# LuciDMX roadmap

[Download the current beta](https://github.com/lightguymarc/LuciDMX_Beta/releases) · [View v0.2.1.3 Beta](https://github.com/lightguymarc/LuciDMX_Beta/releases/tag/v0.2.1.3-beta)

## v0.3.0 Beta · In development

The next beta focuses on running a show from wherever you need to be. Walk the room with a phone, use physical faders at the desk, or try a camera-controlled followspot during rehearsal.

The features below are in the development build. Hardware testing is still underway, and the final release may change.

### Control the show from a phone or tablet

Open Remote Control beside Help, start the remote and scan the QR code or enter the local address. Pair with the six-digit PIN on the host computer. Both devices need to be on the same trusted local network.

- Choose buttons, faders and knobs from the existing Show Window and add them to a touch-friendly grid.
- See active controls and levels update as another operator works at the desk.
- Trust a device for a particular show, remove it later, or enable automatic remote startup for that show.
- Bookmark the remote and reconnect after the phone wakes without rebuilding the grid.

The computer runs playback and sends DMX. The browser controls the show while Show Mode is active. Keep the remote on a private network.

### Map a MIDI controller

In an open show, go to Settings → MIDI → Devices & MIDI Learn. Connect an input, select a row and click Learn. Press a pad or move a physical fader or knob. You can also right-click a Show Window control to start learning.

| Control | What you can map |
| --- | --- |
| Show Window | Toggle buttons, adjust knobs and faders, and control assigned audio |
| Cue players | GO, pause or resume, and stop an individual cue list |
| Master controls | Play, Stop, Blackout, Grandmaster, Master BPM, Tap tempo and clock triggers |
| Facial Tracking | Toggle tracking and adjust intensity |

Mappings travel with the show. You choose the hardware ports on the computer running it. An optional output sends MIDI Note and Control Change values back to compatible LEDs, level indicators and motorized faders. Some controllers require their own feedback protocols.

### Try live spotlight tracking

Add a Facial Tracking control to the Show Window. Choose a camera and compatible pan-and-tilt fixtures, then set a starting aim, color and intensity. The resizable tile combines a camera preview, a Track button and an intensity fader.

Select a face in the preview or enable automatic lock. While tracking is active, it takes priority over the channels it controls. Operators can still change intensity from the tile.

**Experimental.** Camera placement, room lighting and fixture movement affect accuracy. Rehearse at low intensity and check how the rig responds when the performer leaves the frame before using tracking live.

### Choose an appearance

Switch themes in Settings and preview the change immediately. The computer remembers the selection. Themes extend to the Show Window, custom controls, pop-out panels, in-app warnings and the browser remote.

| Theme | Look |
| --- | --- |
| Luci Classic | Original dark console with mint accents |
| Midnight | Deep black surfaces and subdued highlights |
| Vintage | Warm colors and hardware-style controls |
| Daylight | Light panels with high-contrast labels |
| Synthwave | Neon pink and purple accents |
| Liquid | Rounded, glass-inspired controls |
| Windows 95 | Raised buttons and classic gray panels |

### More room for show controls

Window tabs move beside the navigation icons when space allows. The clock sits under the LuciDMX name, and Master BPM and Tap sit next to zoom. A slimmer Grandmaster and fewer instruction bars leave more space for controls.

There are also hidden animations, milestones and a small arcade surprise to discover. They leave show data and DMX output alone.

## What we want to verify before release

- Test MIDI Learn, feedback and reconnection with physical controllers on macOS and Windows.
- Check spotlight movement, dimmer output, target loss and reacquisition on real fixtures.
- Test remote reconnection after screen lock and confirm that removing trust requires pairing again.
- Check theme readability on smaller displays, in Show Mode and in detached windows.
- Open shows saved in v0.2.1.3 Beta, check playback across both universes and test packaged updates on both platforms.

## Ideas for future versions

These are possibilities for discussion. They have no assigned release date.

| Idea | How it could help |
| --- | --- |
| Guided Setup Mode | Walk a new operator from connecting an interface to triggering a first cue, with a check at each step. |
| Interactive demo | Let people practice patching, palette creation and cue timing on a virtual rig without connecting lights. |
| MIDI controller profiles | Offer reusable starting layouts for popular desks, LED pads and encoder banks. |
| Remote permissions | Give a volunteer access to selected controls while the lead operator manages the full show. |
| Output diagnostics | Show frame timing, connection status and interruptions separately for each universe. |
| Tracking calibration | Save stage boundaries and per-fixture aiming adjustments for a venue. |
| Native iPad app | Explore a dedicated tablet workspace for programming and playback. |

## Help shape the next beta

When reporting a problem, include your LuciDMX version, operating system, device model, steps to reproduce it and what you expected to happen. For a feature idea, describe the moment in rehearsal or performance when it would help. Keep PINs and private camera footage out of public reports.
