# Project overview — ICSim virtual vehicle simulation

This repository documents a hands-on ICSim experiment in Kali Linux using a virtual CAN interface (`vcan0`). The work explores the instrument cluster, controller interface, CAN traffic observation, manual CAN-frame transmission, and recording/reviewing CAN traffic.

## Screenshot reading order

Begin with screenshots 10, 11, and 12: clone the upstream ICSim repository, install SDL2/CAN dependencies, and retry setup/build. Then review screenshots 1–9 for launching the instrument cluster and controls, observing CAN traffic, and comparing controller activity with dashboard behaviour. Finish with screenshots 13–14 for the CAN-frame transmission and capture demonstrations.

## Recorded CAN traffic

The captured session uses `candump -l vcan0` to write a timestamped log. Open the generated file in Mousepad using `mousepad <generated-log-filename>`; the README includes the example filename visible in the screenshot.

## Scope and safety

All demonstrations are confined to the virtual `vcan0` interface. The speedometer value shown (approximately 260) is a simulated display value, not a real vehicle speed. No real vehicle was connected or controlled.

## Attribution

Original project: https://github.com/zombieCraig/ICSim

This repository contains personal screenshots and explanatory notes, not a claim of authorship of ICSim.
