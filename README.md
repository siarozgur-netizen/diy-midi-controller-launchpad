<div align="center">

# DIY MIDI Controller

### From a key matrix to a playable custom instrument

![Arduino](https://img.shields.io/badge/Controller-Arduino%20UNO-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![MIDI](https://img.shields.io/badge/Output-MIDI-7c3aed?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Prototype%20In%20Progress-f59e0b?style=for-the-badge)

**Matrix scanning · Python MIDI bridge · Logic Pro · TFT visual experiments**

</div>

---

![DIY MIDI controller signal path](docs/images/midi-signal-path.svg)

> Eight switches were identified; complete MIDI behavior is still in progress.

## Overview

This project turns a salvaged keyboard matrix into a custom MIDI controller, with a longer-term direction toward a compact launchpad with its own visual identity.

The first milestone focuses on reliably detecting keys with an Arduino UNO. A computer-side bridge can translate serial events into MIDI messages for use in Logic Pro. TFT-based 8-bit visuals are a planned extension to the controller concept.

## Signal path

~~~mermaid
flowchart LR
    A["Keyboard switch matrix"] --> B["Arduino UNO scan"]
    B --> C["Serial key events"]
    C --> D["Python MIDI bridge"]
    D --> E["Logic Pro"]
    F["TFT visual layer"] -. "planned" .-> B
~~~

## What has been explored

- Scanning an existing keyboard matrix and identifying switch pairs.
- Bringing a subset of keys into a repeatable input map.
- Setting up a Python environment with serial and MIDI libraries.
- Planning a mapping from physical keys to MIDI notes.
- Exploring a TFT display for a future performance-oriented interface.

The working input map and final note assignments will be documented alongside the verified firmware.

## Planned software stack

| Layer | Direction |
| --- | --- |
| Key scanning | Arduino UNO firmware |
| Host connection | USB serial |
| MIDI translation | Python, mido, and python-rtmidi |
| Instrument and loops | Logic Pro |
| Visual extension | TFT display with custom 8-bit graphics |

## Current status

**Input prototype.** A subset of matrix switches has been identified and read by the Arduino. The complete note map, reliable note-on/note-off bridge, enclosure, and TFT integration remain to be finished and tested.

## Roadmap

- [ ] Publish the verified switch-matrix map.
- [ ] Implement debouncing and stable press/release events.
- [ ] Add configurable key-to-note mapping.
- [ ] Send MIDI note-on and note-off events through the host bridge.
- [ ] Test latency and stuck-note recovery in Logic Pro.
- [ ] Prototype a playable pad layout and TFT visual layer.

## Repository structure

Planned folders: firmware for Arduino code, host-bridge for Python MIDI translation, and docs for the matrix map and wiring notes.

## Engineering notes

- [Matrix and MIDI plan](docs/matrix-and-midi-plan.md): current switch evidence, matrix documentation template, host software path, and reliability requirements.

## About

A hands-on music-technology project connecting reverse-engineered hardware, microcontroller firmware, MIDI, and a DAW workflow.
