# Constellation MissionControl — Web Interface

> A browser-based control and monitoring dashboard for the [Constellation](https://constellation.pages.desy.de/) HEP experiment framework, built as a GSoC evaluation task.

![SvelteKit](https://img.shields.io/badge/SvelteKit-2.x-FF3E00?style=flat-square&logo=svelte)
![Vite](https://img.shields.io/badge/Vite-5.x-646CFF?style=flat-square&logo=vite)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![Node](https://img.shields.io/badge/Node-%3E%3D18-brightgreen?style=flat-square&logo=node.js)

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running the Dev Server](#running-the-dev-server)
  - [Building for Production](#building-for-production)
- [Usage Guide](#usage-guide)
  - [Step 1 — Load a Configuration](#step-1--load-a-configuration)
  - [Step 2 — Initialize the Constellation](#step-2--initialize-the-constellation)
  - [Step 3 — Launch to Orbit](#step-3--launch-to-orbit)
  - [Step 4 — Start a Run](#step-4--start-a-run)
  - [Step 5 — Monitor the Run](#step-5--monitor-the-run)
  - [Step 6 — Stop and Land](#step-6--stop-and-land)
  - [Step 7 — Shutdown](#step-7--shutdown)
- [Architecture](#architecture)
- [Acknowledgements](#acknowledgements)

---

## Overview

Constellation is a framework used for lab setups and small-scale experiments in High Energy Physics (HEP). Setups consist of multiple components — called **satellites** — distributed across computers on a local network. Currently, controlling and monitoring these setups requires installing Qt-based desktop software on every machine.

This project is a web-based alternative. It runs in any browser on the local network, requires no installation on the client side, and communicates with Constellation's backend libraries over a WebSocket. This repository contains a **fully interactive frontend prototype** built with SvelteKit, with simulated satellite behavior to demonstrate the complete user flow.

---

## Features

| Feature | Description |
|---|---|
| **State Machine Visualization** | Color-coded display of the NEW → INIT → ORBIT → RUN lifecycle with per-state satellite counts |
| **Transition Controls** | Initialize, Launch, Land, Start, Stop, and Shutdown buttons that enable and disable automatically based on the current state |
| **Configuration Management** | Load a `.toml` config file or deduce the current configuration directly from the running constellation |
| **Run Management** | Named run identifiers with auto-incrementing sequence numbers and a live elapsed timer |
| **Satellite Table** | Per-satellite state badges, animated heartbeat indicators, last message display, and lives counter |
| **Live Charts** | Real-time data rate (MB/s) and events-per-second graphs rendered on HTML5 Canvas |
| **Telemetry Grid** | Running totals for events, data written, average event size, CPU load, memory usage, and network Rx |
| **System Log** | Timestamped, filterable log (ALL / INFO / WARN / ERROR) showing all satellite and controller events |
| **Toast Notifications** | Non-blocking status feedback for every user action |
| **Error Simulation** | First-run initialization replicates the real `EudaqNativeWriter._data.receive_from` error from the Constellation docs |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | [SvelteKit](https://kit.svelte.dev/) 2.x |
| Build Tool | [Vite](https://vitejs.dev/) 5.x |
| State Management | Svelte stores (`writable`, `derived`) |
| Charts | HTML5 Canvas via Svelte `afterUpdate` lifecycle |
| Styling | Scoped `<style>` blocks per component + CSS custom properties |
| Typography | [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) + [Orbitron](https://fonts.google.com/specimen/Orbitron) (Google Fonts) |
| Adapter | `@sveltejs/adapter-static` (deployable as a static site) |

---

## Project Structure

```
constellation-missioncontrol-ui/
├── src/
│   ├── app.html
│   ├── routes/
│   │   └── +page.svelte
│   └── lib/
│       ├── store.js
│       └── components/
│           ├── Header.svelte
│           ├── ControlPanel.svelte
│           ├── SatelliteTable.svelte
│           ├── LineChart.svelte
│           ├── Telemetry.svelte
│           ├── LogPanel.svelte
│           └── Toasts.svelte
├── svelte.config.js
├── vite.config.mjs
├── package.json
└── README.md
```

---

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) **v18 or higher**
- npm **v9 or higher**

Verify your versions:

```bash
node --version
npm --version
```

### Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/Abhay-Varnekar/constellation-missioncontrol-ui.git
cd constellation-missioncontrol-ui
npm install
```

### Running the Dev Server

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser. The app supports hot module replacement — changes to any `.svelte` file reflect instantly without a page reload.

### Building for Production

```bash
npm run build
npm run preview   # preview the production build locally
```

The output is a static site in `build/` that can be served from any web server or CDN.

---

## Usage Guide

The following section walks through the complete workflow from a fresh page load to a finished data-taking run. This mirrors the real Constellation operational sequence.

---

### Step 1 — Load a Configuration

When the page loads, the **Configuration** field in the left control panel shows `Configuration file not set` highlighted in red. No transitions can be performed without a configuration.

1. Click **▶ Select** to load a configuration file.  
   _(In this prototype, a `.toml` filename is simulated. In the full implementation, this opens a file picker or a WebSocket-based config browser.)_
2. The field turns green and displays the chosen filename.
3. A confirmation entry appears in the **System Log** at the bottom of the page.

> **Alternative — Deduce:** If the constellation is already running (i.e., not in the `NEW` state), you can click **⟳ Deduce** to reconstruct the active configuration directly from the satellites' current parameters. This is useful when reconnecting to an already-running setup.

---

### Step 2 — Initialize the Constellation

With a config loaded, click **Initialize**.

- Each satellite transitions from `NEW` → `INIT` one by one. You can watch their state badges update in the **Satellite Connections** table.
- The **State Machine** panel on the left updates its counts in real time.
- The **System Log** records an entry for every satellite transition.

> **Note on errors:** On the first initialization, `EudaqNativeWriter.Receiver` intentionally fails with a `Critical failure: Value of key _data.receive_from is not valid` error. This replicates a real Constellation behavior documented in the [MissionControl tutorial](https://constellation.pages.desy.de/operator_guide/tutorials/missioncontrol.html). To recover, fix the configuration and click **Initialize** again — subsequent runs will succeed.

The global state shown in the header will read `INIT` once all satellites have transitioned successfully.

---

### Step 3 — Launch to Orbit

Click **Launch** to move the constellation from `INIT` → `ORBIT`.

- In `ORBIT`, satellites have fully applied their configuration and are ready for immediate data taking.
- The **Satellite table** shows all entries with an `ORBIT` badge and a green "Ready for data taking" last message.
- The **Launch** button disables and **⬇ Land** becomes available.

---

### Step 4 — Start a Run

Before starting, optionally customize the **Run Identifier** field (default: `run`). The sequence number shown next to it (starting at `0`) is appended automatically, so your first run will be `run_0`.

Click **▶ Start** to begin data taking.

- The constellation transitions to `RUN` state.
- The **Run ID** in the header updates to show the active run identifier.
- The **Duration** timer in the top-right begins counting elapsed time.
- All satellite last messages update to "Recording data".

---

### Step 5 — Monitor the Run

While a run is active, the following panels update every second with live (simulated) data:

**Data Rate chart** — shows MB/s throughput over the last 40 seconds.  
**Events/second chart** — shows trigger rate in Hz over the last 40 seconds.  
**Telemetry grid** — tracks:
  - Total events recorded
  - Total data written (MB)
  - Average event size (kB)
  - CPU load (%)
  - Memory usage (MB)
  - Network Rx (MB/s)

**System Log** — continues to receive periodic messages from individual satellites (heartbeats, buffer warnings, trigger acknowledgements).

The controller can be closed and reopened at any time during a run without interrupting data taking, since satellites operate autonomously.

---

### Step 6 — Stop and Land

Click **■ Stop** to end the current run.

- The run timer freezes and clears.
- The sequence counter increments (e.g., `run_0` → next run will be `run_1`).
- Live charts and telemetry reset.
- Satellites return to `ORBIT` state, ready to start another run immediately.

To change configuration or reconfigure satellites, click **⬇ Land** to return to `INIT` state.

---

### Step 7 — Shutdown

Click **✕ Shutdown** to terminate all satellites and return to `NEW` state.

- All satellites show a `NEW` badge.
- The run ID clears from the header.
- The system is ready to be reconfigured for a new experiment.

---

## Architecture

State is managed centrally in `src/lib/store.js` using Svelte's built-in reactive stores. Components subscribe to stores directly — there is no prop-drilling or external state library.

```
store.js
  ├── satellites       (writable)  — array of satellite objects
  ├── constellationState (writable) — global FSM state string
  ├── logEntries       (writable)  — append-only log array
  ├── telemetry        (writable)  — live metrics object
  ├── dataRateHistory  (writable)  — rolling 40-point array for chart
  ├── eventsHistory    (writable)  — rolling 40-point array for chart
  ├── toasts           (writable)  — active toast notifications
  └── stateCounts      (derived)   — computed counts per state from satellites
```

The `ControlPanel` component owns all transition logic and timer/telemetry lifecycle. All other components are purely presentational — they read from stores and render reactively.

---

## Acknowledgements

- [Constellation Framework](https://constellation.pages.desy.de/) — DESY and the Constellation authors
- [MissionControl documentation](https://constellation.pages.desy.de/operator_guide/tutorials/missioncontrol.html) — inspiration for UI layout and state machine behavior
- [Observatory documentation](https://constellation.pages.desy.de/operator_guide/tutorials/observatory.html) — inspiration for the telemetry and log panels
- Built as part of a GSoC 2026 evaluation task for the *Web Interface for Controlling and Monitoring Experimental Setups* project
