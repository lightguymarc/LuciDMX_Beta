# LuciDMX benchtest

30 December 2026 · Windows and macOS release inventory · Apple M1 software benchmark

The development build processed four overlapping playback layers across 1,024 channels in 1.123 ms at the median. Its slowest iteration took 19.242 ms. All 4,096 frame pairs matched the expected output. No iteration exceeded 25 ms.

## Release history

These grades measure package completeness. They do not rate playback speed. The original timing logs were unavailable for most releases, so the only comparable check across every public version was the GitHub asset inventory.

| Beta tag | Windows ZIP (MB) | Mac ZIP (MB) | Mac DMG (MB) | Package score | Grade |
|---|---:|---:|---:|---:|:---:|
| [v0.1.4Beta](https://github.com/lightguymarc/LumiDMX_Beta/releases/tag/v0.1.4Beta) | 42.27 | 22.48 | 23.38 | 85/100 | B |
| [v0.1.6-beta](https://github.com/lightguymarc/LumiDMX_Beta/releases/tag/v0.1.6-beta) | 56.62 | 36.85 | 37.76 | 85/100 | B |
| [v0.1.7-beta](https://github.com/lightguymarc/LumiDMX_Beta/releases/tag/v0.1.7-beta) | 55.90 | 35.86 | 36.81 | 85/100 | B |
| [v0.1.8.2-beta](https://github.com/lightguymarc/LumiDMX_Beta/releases/tag/v0.1.8.2-beta) | 55.89 | 35.87 | 36.83 | 100/100 | A |
| [v0.2.0.1-beta](https://github.com/lightguymarc/LumiDMX_Beta/releases/tag/v0.2.0.1-beta) | 56.71 | 36.71 | 37.67 | 100/100 | A |
| [v0.2.1-beta](https://github.com/lightguymarc/LumiDMX_Beta/releases/tag/v0.2.1-beta) | 57.20 | 37.19 | 38.03 | 85/100 | B |
| [v0.2.1.2-beta](https://github.com/lightguymarc/LumiDMX_Beta/releases/tag/v0.2.1.2-beta) | 55.81 | 36.17 | 36.99 | 100/100 | A |
| [v0.2.1.3-beta](https://github.com/lightguymarc/LuciDMX_Beta/releases/tag/v0.2.1.3-beta) | 62.26 | 41.50 | 42.37 | 100/100 | A |

Each uploaded, nonempty platform package earns 20 points. GitHub SHA-256 metadata for all three earns 15, release notes earn 10, and the paired update manifest and signature earn 15. A starts at 90, B at 80, C at 70, D at 60. Lower scores receive F. This retrospective checklist applies the same criteria even before signed updates existed. It checks published metadata only. It does not authenticate files or test installation. Sizes use decimal MB. The rename release uses the LuciDMX assets only.

## Playback benchmark

The archived 0.2.0 Beta source and the working development copy were run separately on macOS 15.7.5, Apple M1, Python 3.13.7. The development copy still carries the 0.2.1.3 version string but includes unreleased changes. These timings do not describe the published binaries.

| Source | Active channels | Median ms | p95 ms | p99 ms | Worst ms | Over 25 ms | Save / load ms |
|---|---:|---:|---:|---:|---:|---:|---:|
| Archived 0.2.0 | 512 | 0.847 | 0.867 | 0.884 | 2.857 | 0 | 136.25 / 40.32 |
| Development | 512 | 0.595 | 0.952 | 1.119 | 5.882 | 0 | 147.14 / 46.25 |
| Archived 0.2.0 | 1,024 | 1.605 | 1.660 | 1.748 | 4.759 | 0 | 210.08 / 75.21 |
| Development | 1,024 | 1.123 | 1.200 | 1.338 | 19.242 | 0 | 130.04 / 44.39 |

At full channel load the development median was 30% faster. Its worst iteration was about four times longer. At half load the median improved but the 95th and 99th percentiles regressed. Repeat longer runs before drawing conclusions about timing consistency.

Development software score — 100/100 (A). Four checks worth 25 points each passed. The unit suite passed 78/78, both show round trips preserved palette values, cue data and fixture counts, every output byte matched, and every iteration stayed below the 25 ms processing budget. The archive also passed these four checks with its own 30/30 unit suite. This is a separate pass/fail score from the release table.

### Workload

Each run patched 512 or 1,024 one-channel dimmers, generated 256 palettes and 2,048 cues, then saved and reopened one temporary show. Each iteration read four consecutive cue palettes with wraparound, built four layers, ran the application HTP mixer at full master and built two 513-byte frames. Each active channel used the palette index plus zero-based channel index modulo 256. An independent maximum across layers checked both frames, including start codes and inactive slots, outside the timer.

Each row represents one unpaced run of 2,048 iterations. The 25 ms threshold represents a 40 Hz processing budget. No UI, physical output timing, USB jitter, camera, audio, fade scheduling or network transport was measured in this loop.

## Other retained test evidence

- 0.1.8 series — simulated two-universe operation, full-load and half-load comparisons. The reported Mac update reached 0.1.8.2 on Apple silicon. Original stress timings and exact test builds were not retained.
- 0.2.0 series — simulated dual-interface operation. The archived source rerun above is separate from the 0.2.0.1 release tag.
- 0.2.1 — localhost sACN multicast and two-universe unicast, blackout and disconnect checks. Physical nodes remained unverified.
- 0.2.1.2 — reported Windows launch, upgrade and application rename. SmartScreen appeared during installation. A separate Avast report remains unresolved.
- 0.2.1.3 — successful user-reported update. No retained timing distribution for the published package.
- Development — simulated beam acquisition, reversed pan, static-background rejection, motion recovery, fader control, grid coverage and saved aim recall. Physical accuracy remains unverified.

No recoverable numeric runtime records were found for the other tags. Retagged releases are listed under the tag visible on GitHub at review time.

## After the timed run

The catalog expansion added 2,010 profiles. The expanded suite passed 80/80 tests, including patch validation for all 6,932 modes on both universes. This verifies software structure only. It does not verify channel functions against physical fixtures.
