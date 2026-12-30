# ICSim – Virtual Vehicle Control & CAN Bus Simulation

A hands-on learning project exploring a virtual vehicle instrument cluster, joystick/gamepad-style controls, and CAN (Controller Area Network) message activity using **ICSim**.

> **Attribution:** This project uses the open-source ICSim project by OpenGarages / zombieCraig. This repository is a personal learning record containing screenshots and explanatory notes; it is not a fork or a claim of authorship of the original ICSim software.

**Original project:** https://github.com/zombieCraig/ICSim

## Project goals

- Explore a virtual vehicle instrument cluster and its speedometer display.
- Operate the simulated controls using the available controller interface.
- Understand how user input can be represented as CAN messages.
- Observe CAN traffic on a virtual CAN interface.
- Build familiarity with Linux SocketCAN tooling and automotive cybersecurity concepts.

## What is ICSim?

ICSim is an instrument-cluster simulator intended for learning and experimentation with CAN communication. It is commonly used with a virtual CAN interface so that the simulator and its control application can exchange CAN frames without connecting to a real vehicle.

The two main visible parts are:

- **Instrument cluster (`icsim`)** – displays simulated vehicle information, including the speedometer and indicators.
- **Controls (`controls`)** – provides an interface for interacting with the simulated vehicle.

## How the demonstration works

Conceptual data flow:

```text
Keyboard / Joystick input
          |
          v
     ICSim controls
          |
          v
      CAN frames
          |
          v
 Virtual CAN interface (vcan0)
          |
          v
 Instrument cluster (icsim)
          |
          v
 Dashboard / speedometer response
```

This is a virtual demonstration. It does not control or communicate with a real vehicle.

## Environment and tools

The screenshots document work in a Kali Linux environment. The project is based on:

- ICSim
- Linux
- SocketCAN / virtual CAN (`vcan`)
- `can-utils` (for observing CAN traffic)
- Keyboard or supported joystick/game controller

## Step-by-step practical walkthrough

> **Reading order:** Start with screenshots **10, 11, and 12**. They show the initial clone, dependency installation, and build/setup attempts. Then continue with screenshots **1–9** to follow the running simulation and CAN observation. Finish with screenshots **13 and 14**, which show CAN message transmission and capture/recording.

### Part A — Initial setup (screenshots 10 → 11 → 12)

**Step 1 — Clone ICSim (screenshot 10)**

Open a terminal and clone the upstream repository:

```bash
git clone https://github.com/zombieCraig/ICSim.git
cd ICSim
```

The screenshot shows the repository being cloned and the project files becoming available locally. The screenshot also records an initial build attempt that failed because SDL2 headers were not installed yet.

**Step 2 — Install the required packages (screenshot 11)**

Install the SDL2 development libraries and CAN utilities:

```bash
sudo apt-get update
sudo apt-get install libsdl2-dev libsdl2-image-dev can-utils
```

These packages provide the SDL2 headers/libraries needed by the graphical simulator and `can-utils` for observing CAN traffic.

**Step 3 — Configure/build the project (screenshot 12)**

The screenshots show the setup/build process being retried after installing dependencies. From the project directory, follow the current upstream build instructions. The repository includes a Makefile; the captured session uses:

```bash
sudo ./setup_vcan.sh
sudo make
```

If the build succeeds, the `icsim` and `controls` executables should be available in the project directory. If your environment differs, follow the current upstream README rather than assuming the screenshot's commands apply unchanged.

### Part B — Start and explore the simulator (screenshots 1 → 9)

**Step 4 — Start the virtual vehicle applications (screenshot 1)**

The captured terminal shows the two applications being launched against the same virtual CAN interface:

```bash
./icsim vcan0
./controls vcan0
```

Run them in separate terminal windows/tabs. The first opens the instrument cluster; the second opens the controller panel. The screenshot reports that no joystick was connected, so the control panel can also be explored with its supported keyboard controls.

**Step 5 — Observe CAN traffic (screenshots 2 → 3)**

Use the CAN utilities to inspect traffic on the virtual interface:

```bash
candump vcan0
```

The screenshots also show `cansniffer` being used to display changing CAN data:

```bash
cansniffer -c vcan0
```

As the simulated controls are used, observe how CAN identifiers and data bytes change. Do not assume a CAN identifier or payload has the same meaning on a different simulator/version without validating it.

**Step 6 — Compare controller input with dashboard response (screenshots 4 → 9)**

Keep the instrument cluster and controls visible. Use the controller/keyboard interface and watch the dashboard. The screenshots document the controller view, instrument cluster, terminal output, and changes during the simulation. This demonstrates the relationship between a simulated input, CAN traffic on `vcan0`, and the displayed dashboard state.

### Part C — CAN message experiments (screenshots 13 → 14)

**Step 7 — Send a CAN frame in the virtual lab (screenshot 13)**

The screenshot shows the `cansend` syntax/help and a manually transmitted frame. The captured example is:

```bash
cansend vcan0 19B#000000000000
```

This sends a data frame with CAN ID `19B` and the displayed payload on the virtual interface. The effect of a frame depends on the ICSim version and its message mapping; treat this as a lab-specific example, not a universal vehicle command.

**Step 8 — Experiment with the speedometer (screenshot 14)**

The screenshot records frames sent using CAN ID `244`, including the following payload examples:

```bash
cansend vcan0 244#000000000000
cansend vcan0 244#00000FFFFF
```

In this captured simulation, changing the payload changes the displayed speedometer value, with the demonstration reaching approximately **260** on the cluster. This is a simulated dashboard value only; it does not represent a real vehicle speed or a real-world control instruction.

**Step 9 — Observe the door indicator**

The dashboard screenshots show the vehicle/door status graphic changing during the experiment. Use the visual indicator as the evidence of the simulated state. The screenshots do not provide enough verified information to establish a universal CAN payload for opening every door, so no additional door-control payload is asserted here. Keep any further frame testing confined to this isolated `vcan0` lab.

### Part D — Record and review CAN traffic

**Step 10 — Record the CAN traffic**

Start a log capture in a terminal:

```bash
candump -l vcan0
```

`candump -l` writes the received CAN frames to a timestamped log file (the captured session creates a file similar to `candump-YYYY-MM-DD_HHMMSS.log`). Leave it running while you perform the simulation, then stop it with `Ctrl+C` when you have finished capturing.

**Step 11 — Open the recorded log (final command shown in the screenshots)**

Use the actual filename printed by your terminal. For example:

```bash
mousepad candump-2026-12-30_014026.log
```

Replace the example filename with the filename generated on your system. The log can then be reviewed to inspect timestamps, the CAN interface, identifiers, and data payloads recorded during the session. The screenshots also show the log being opened in Mousepad.

## Screenshot index

The filenames are retained for traceability. Follow the reading order described above, not the numeric filename order:

| Reading order | Screenshot file | What it documents |
|---:|---|---|
| 1 | `10-can-interface-commands.png` | Initial repository clone and first setup/build attempt. |
| 2 | `11-can-traffic-output.png` | Installing SDL2 development packages and CAN utilities. |
| 3 | `12-can-traffic-review.png` | Retrying project setup/build after dependency installation. |
| 4 | `01-simulation-and-control-layout.png` | Starting the simulator and controls applications. |
| 5 | `02-virtual-can-interface-check.png` | CAN traffic observation with `cansniffer`. |
| 6 | `03-can-traffic-monitoring.png` | Further CAN traffic output. |
| 7 | `04-dashboard-and-controller-running.png` | Dashboard and controller running together. |
| 8 | `05-can-message-observation.png` | CAN traffic recorded during interaction. |
| 9 | `06-joystick-controller-view.png` | Controller interface and instrument cluster. |
| 10 | `07-dashboard-control-state.png` | Dashboard state during the simulation. |
| 11 | `08-instrument-cluster-view.png` | Instrument cluster view. |
| 12 | `09-simulation-terminal-and-dashboard.png` | Terminal and dashboard during the experiment. |
| 13 | `13-can-message-transmission.png` | Manual CAN frame transmission. |
| 14 | `14-can-message-capture.png` | CAN frame capture and speedometer experiment. |

## Key learning points

1. A virtual CAN interface provides a safe, software-based environment for CAN experimentation.
2. A simulator can represent vehicle controls and instrument-cluster behaviour without using a physical vehicle.
3. CAN utilities can help observe frames exchanged on a CAN interface.
4. Connecting control input, CAN traffic, and dashboard response helps illustrate the relationship between vehicle interfaces and in-vehicle communication.

## Reproducing the lab

Follow the installation and usage instructions in the upstream project, as build requirements and commands may change:

https://github.com/zombieCraig/ICSim

At a high level, the workflow is:

1. Install the dependencies specified by the upstream README.
2. Clone and build ICSim using the upstream instructions.
3. Create and bring up a virtual CAN interface such as `vcan0`.
4. Start the instrument-cluster application against that interface.
5. Start the controls application against the same interface.
6. Use the supported keyboard/controller input and observe the dashboard and CAN traffic.

Example virtual CAN setup on Linux (run only in your own lab):

```bash
sudo modprobe can
sudo modprobe vcan
sudo ip link add dev vcan0 type vcan
sudo ip link set up vcan0
ip link show vcan0
```

To inspect traffic, `can-utils` includes `candump`:

```bash
candump vcan0
```

The exact application build/run commands should be taken from the current upstream README.

## Automotive cybersecurity relevance

Modern vehicles contain electronic control units (ECUs) that exchange information over in-vehicle networks. CAN is an important protocol in this area. Learning to observe CAN frames and understand how simulated controls relate to dashboard behaviour provides a foundation for further study of:

- CAN frame structure and identifiers
- ECU communication
- Network monitoring and anomaly detection
- Message validation and authentication limitations
- Automotive security testing in authorized environments

## Safety and ethics

All work documented here was performed in a virtual lab. Do not connect experimental tools or generated CAN messages to a real vehicle or any system you do not own or have explicit permission to test.

## Credits

- Original ICSim project: https://github.com/zombieCraig/ICSim
- OpenGarages project contributors

This repository contains my screenshots and learning documentation. Please refer to the upstream repository for the original source code, licensing terms, and complete project instructions.
