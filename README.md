<h1 align="center">Fabfilter Timeless 4 - Modular Delay Plugin on Windows 10/11</h1>

<p align="center"><i>FabFilter Timeless 4 is a modular delay plugin built for sound design and studio mixing. It combines two delay lines, per-tap filtering, a modulation matrix and flexible feedback routing in a single interface. Producers, mixing engineers and sound designers use it to shape echoes that go far beyond a simple repeat.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3178c6?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Fabfilter Timeless 4 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://icao36.github.io/fabfilter-timeless-4/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fabfilter Timeless 4

FabFilter Timeless 4 is a modular delay plugin from FabFilter, the Dutch audio software company known for its filter and dynamics tools. Unlike a basic delay that only sets time and feedback, Timeless 4 lets you route two delay lines, filter each tap separately, and modulate almost any parameter, so echoes can drift, smear, or feed back into themselves in controlled ways.

It was built for Windows 10 and 11 audio workstations that host VST, VST3, AAX or CLAP plugins. In a session it sits on an insert or send like any other effect, syncs to the host tempo when needed, and can be automated from the DAW. It handles mono and stereo material, and it slots into the same plugin folder as your other mix tools without a separate app to launch.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel or AMD dual-core | Quad-core or better |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Any display adapter | Dedicated GPU for large sessions |
| Storage | 100 MB free | 500 MB free on an SSD |
| Plugin host | VST3, VST2, AAX or CLAP compatible DAW | 64-bit DAW with full VST3 support |

## What It Does

* Runs two independent delay lines that can be set to different times and fed into each other.
* Filters the output of each tap so repeats can darken, brighten, or resonate as they decay.
* Routes feedback through a modulation matrix so any parameter can drive any other.
* Syncs delay times to the host tempo or sets them in free milliseconds.
* Modulates delay time, feedback, filter cutoff and pan with LFOs, envelopes and MIDI input.
* Automates and recalls every control through the DAW's plugin parameters.
* Saves and loads presets, including a library of factory sounds for both mixing and sound design.

## Why It's Useful

A plain delay gets you a repeat and little else. When a vocal needs an echo that fades into a soft smear rather than a hard slap, the filtering per tap and the modulation matrix get you there without stacking three separate plugins. That saves time in a mix and keeps the signal path easier to follow.

Feedback routing is where it earns its place in sound design. Feeding one delay line back through the other, with a filter in between, produces rhythmic textures and drifting tails that are hard to build from scratch. Having the routing visible in a single window makes it practical to experiment rather than guess.

Because it runs as a plugin inside the DAW, Timeless 4 fits alongside your existing tools. You can automate it, freeze the track when you are happy with a result, and recall the exact settings the next time the session opens. That matters more than any single feature when a project goes back and forth between sessions.

## Getting Started

1. Run the FabFilter installer, choose the plugin formats your DAW supports, and let it finish.
2. Open your DAW, rescan plugins if needed, and insert Timeless 4 on a track or return.
3. Pick a factory preset from the preset bar as a starting point, then set the delay time to your host tempo.
4. Route one of the two delay lines into the feedback path and adjust the filter cutoff per tap.
5. Play audio through the track and watch the delay meters react, then tune the feedback and mix to taste.
6. Save the settings as a user preset so you can recall the sound in another session.

## Common Tasks

**Build a tempo-synced ping-pong delay.** Set Delay Line A to a dotted eighth and Delay Line B to a quarter note, pan the two lines hard left and right, and lower the feedback so they decay naturally. Enable host sync so the timing follows the DAW.

**Create a filtered dub-style tail.** Route the feedback through the filter section, lower the cutoff, and increase resonance slightly. Short delay times with high feedback produce the classic dub smear, and the per-tap filter keeps it from turning into noise.

**Modulate the delay time with an LFO.** Open the modulation matrix, assign an LFO to the delay time on one line, and keep the depth low. The echoes will drift slightly out of tune over time, which suits pads and ambient textures.

**Recover a preset from another project.** Open the preset menu, load the user or factory preset you saved earlier, and compare it against the current mix. Use the A/B compare if the host supports it, then adjust the mix amount to fit.

## FAQ

### Does Timeless 4 work in a 32-bit DAW?

No. FabFilter ships Timeless 4 as a 64-bit plugin only, so you need a 64-bit Windows host. Older 32-bit DAWs will not see it.

### What plugin formats does Timeless 4 install?

The installer offers VST3, VST2, AAX and CLAP, depending on your host. You can choose which formats to install during setup and rescan in the DAW afterward.

### Can Timeless 4 sync its delays to the project tempo?

Yes. Each delay line can follow the host tempo in note values or run in free milliseconds. Host sync is a switch on the delay panel.

### Does Timeless 4 support MIDI modulation?

Yes. The modulation matrix accepts MIDI input such as velocity, mod wheel and aftertouch, so you can play the delay parameters from a controller.

## Notes

FabFilter and Timeless are trademarks of FabFilter B.V. Windows is a trademark of Microsoft Corporation. This page is an informational guide and is not affiliated with FabFilter. Plugin availability, formats and pricing are set by the vendor and may change between releases.