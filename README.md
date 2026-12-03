<h1 align="center">Xfer Nerve - Modulation and Routing Plugin on Windows 10/11</h1>

<p align="center"><i>Xfer Nerve is a modulation and routing plugin that generates movement inside a synth or effect rather than asking you to draw every automation curve by hand. It is made for electronic music producers and sound designers who want LFOs, step patterns, and envelope followers to talk to each other inside a single instance.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ea580c?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Xfer Nerve on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://ilhamonline.github.io/xfer-nerve/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Xfer Nerve

Xfer Nerve is a modulation and routing plugin, built by Xfer Records, that sits inside a DAW and drives parameters in the instruments and effects around it. What separates it from a plain LFO tool is the routing layer: any modulation source can be pointed at any destination, and drag-and-drop assignment means you do not have to menu-dive to build a chain.

It was made for people working on electronic music in Windows-based studios, where a session typically holds several soft synths, a drum machine, and a rack of effects that all need to move together. Nerve lives as an insert on those tracks, and its saved presets travel with the project so a patch opens the same way on the next machine.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU or network | No GPU requirement, internet for activation | Internet connection for license activation |
| Storage | 200 MB free | 500 MB free on a fast drive |
| Host | VST3 or VST2 compatible DAW | 64-bit DAW with VST3 support |

## What It Does

* Generates low-frequency oscillator shapes that sweep a target parameter over time.
* Runs step sequencer patterns that hold a value for each step and clock from the host tempo.
* Tracks the amplitude of incoming audio with an envelope follower and turns it into a control signal.
* Routes any modulation source to any destination through drag-and-drop assignment on the routing panel.
* Scales, offsets, and inverts each routing connection so the same source can drive two targets differently.
* Syncs oscillator and step timing to the host transport so patterns stay locked to the project tempo.
* Saves and recalls whole modulation setups as presets that load inside the plugin.

## Why It's Useful

A synth patch that sounds static is often just missing movement, and drawing automation lanes by hand for every parameter is slow. Nerve lets you set one oscillator loose on the filter cutoff, a second on the oscillator pitch, and a step pattern on the pan, then leave them running. The patch breathes without a single automation point in the arrangement.

Envelope following solves a different problem: getting one track to react to another. If you want a pad to duck under a kick, or a filter to open when a vocal gets loud, an envelope follower turns that audio into a signal Nerve can route. It is the kind of thing that normally needs a sidechain compressor and a lot of setup, and here it is one routing cable.

The routing panel also makes experimentation cheap. You can try a modulation idea, hear it, and rewire it in seconds, which means more of the sound design happens by ear instead of by looking at a grid. Projects stay readable too, because all the movement for a track lives in one plugin instance instead of scattered across a dozen automation lanes.

## Getting Started

1. Run the Xfer Nerve installer and choose the VST3 folder your DAW scans on startup.
2. Open your DAW, rescan plugins if needed, and load Xfer Nerve as an insert on the track you want to modulate.
3. Click the plus icon in the routing panel to add your first oscillator, then pick a waveform and set the rate in hertz or sync it to tempo.
4. Drag from the oscillator's output dot onto a parameter in the destination list to create the first routing connection.
5. Play the project and watch the modulation meter move, then adjust the depth slider until the amount of movement sounds right.

## Common Tasks

**Make a filter wobble in time with the track.** Add an LFO, set its rate to sync mode and choose a division such as 1/4, then drag its output onto the filter cutoff and raise the depth. Turn the phase control if you want the sweep to start on the downbeat.

**Duck a pad under a kick drum.** Add an envelope follower on the pad's Nerve instance, route the kick's audio track into its sidechain input, and point the follower at the pad's volume. Set the release so the pad recovers between hits.

**Build a stepped pitch sequence.** Add a step sequencer, draw the pitch values you want on each step, and route the output to oscillator pitch with a small depth. Sync the step clock to the host and change the step count to get odd rhythms.

**Copy a modulation setup to another track.** Save the current routing as a preset from the plugin's preset menu, then load that preset on the second track's Nerve instance and re-point the destinations.

## FAQ

### Can Xfer Nerve modulate plugins from other vendors?

Yes. Nerve routes to any parameter that the host exposes in its automation list, so third-party synths and effects show up as destinations alongside Xfer's own plugins.

### Does Nerve need the transport running to work?

Oscillators and step patterns can run freely or follow the host transport. If you want movement to stop when playback stops, switch the timing mode to sync; free mode keeps running on its own clock.

### How many modulation sources can run at once?

A single instance supports several oscillators, a step sequencer, and envelope followers together, and each source can feed more than one destination. The limit is set by your CPU, not by the plugin's design.

### Will my Nerve presets open on another computer?

Presets are saved as files you can copy between machines, and projects store their Nerve settings inside the session. Install the same version on the second machine and either approach will restore the patch.

## Notes

Xfer Nerve and Xfer Records are trademarks of their respective owner. This page describes the Windows release of the plugin for reference and download purposes. Feature availability may differ between plugin versions and host applications.