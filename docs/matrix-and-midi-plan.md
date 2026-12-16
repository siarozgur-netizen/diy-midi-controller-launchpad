# DIY MIDI Controller — Matrix and Host Plan

## Project goal

Convert a salvaged keyboard matrix into a playable MIDI controller, then explore a compact launchpad-style layout with a TFT visual layer.

## Current input evidence

An Arduino UNO was used to scan switch pairs from the keyboard matrix. Eight switches were reported as working during the initial input checks: S3, S4, S7, S8, S11, S12, S15, and S16.

The exact row/column map and final note mapping should be published only after a repeatable test. The serial output previously showed pin-pair activity; the mapping belongs in the table below once rechecked.

## Signal path

~~~mermaid
flowchart LR
    A["Keyboard matrix"] --> B["Arduino UNO scan"]
    B --> C["Debounce and key events"]
    C --> D["USB serial"]
    D --> E["Python MIDI bridge"]
    E --> F["Logic Pro"]
    G["TFT graphics"] -. "later milestone" .-> B
~~~

## Matrix documentation template

| Switch | Row pin | Column pin | Press event stable? | Release event stable? | MIDI note |
| --- | --- | --- | --- | --- | --- |
| S3 | TBD | TBD | TBD | TBD | TBD |
| S4 | TBD | TBD | TBD | TBD | TBD |
| S7 | TBD | TBD | TBD | TBD | TBD |
| S8 | TBD | TBD | TBD | TBD | TBD |
| S11 | TBD | TBD | TBD | TBD | TBD |
| S12 | TBD | TBD | TBD | TBD | TBD |
| S15 | TBD | TBD | TBD | TBD | TBD |
| S16 | TBD | TBD | TBD | TBD | TBD |

## Host software direction

The development environment was prepared with Python, pyserial, mido, and python-rtmidi. The intended bridge reads serial key events and emits MIDI note-on and note-off messages to a selected MIDI port.

The serial message format, note map, and MIDI output behavior still need to be implemented and documented in the repository.

## Reliability requirements

- Debounce switch transitions.
- Emit one note-on per press and one note-off per release.
- Recover cleanly if the serial connection drops.
- Prevent stuck notes after disconnect or application exit.
- Make the switch-to-note mapping configurable.
- Measure end-to-end latency under the actual Logic Pro setup.

## Roadmap

- [ ] Recheck and publish row/column pairs for all eight switches.
- [ ] Implement stable press and release events on the UNO.
- [ ] Define a compact serial protocol.
- [ ] Add the host MIDI bridge and configurable note map.
- [ ] Verify note-off and reconnect behavior in Logic Pro.
- [ ] Design the launchpad layout and TFT visual layer.

## Current status

A subset of matrix switches was identified in the initial hardware work. The complete matrix map and a verified end-to-end MIDI path remain to be added.
