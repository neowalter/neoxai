---
schema: 1
repo: Thempra/overmind-ng
summary:
  en: "Local-first EEG party game and science bench for NeuroSky MindWave: 1v1 attention battle, 512 Hz RAW, own PSD, EDF+ export."
tasks:
  - acquisition-streaming
  - signal-processing
  - neurofeedback
modalities:
  - eeg
tags:
  - eeg
  - neurosky
  - mindwave
  - thinkgear
  - ble
  - flutter
  - local-first
  - neurofeedback
  - edf-plus
status: beta
version: "1.3.0"
stack:
  frameworks:
    - name: Flutter
    - name: FLAME
      version: "1.18.0"
    - name: flutter_blue_plus
      version: "1.32.0"
  devices:
    - name: NeuroSky MindWave Mobile 2
      url: https://developer.neurosky.com/
install:
  - label: Clone the repository
    command: git clone https://code.thempra.net/apps/overmind-ng.git
  - label: Fetch dependencies
    command: cd overmind-ng && flutter pub get
  - label: Run the test suite
    command: cd overmind-ng && flutter test
  - label: Run on Linux desktop (demo mode, no headset)
    command: cd overmind-ng && flutter run -d linux
run:
  demo: https://thempra.github.io/overmind-ng/
limitations:
  - Single-channel consumer headset (Fp1); no impedance check and a vendor 3-100 Hz band, so it is not a research-grade amplifier.
  - Two power sources are selectable (eSense and ASIC band powers); the own Welch PSD pipeline is benchmarked on synthetic signals only.
  - RAW_WAVE (0x80, 512 Hz) is decoded and covered by tests, but the exact rate of the MindWave Mobile 2 firmware over BLE is still unverified on hardware.
  - "No cloud, no accounts: sessions stay on the device as CSV, JSON and EDF+ files."
blockers:
  - The Play signing certificate for the old package id was lost; the current APK is distributed as a direct download only.
roadmap:
  - item: Verify RAW_WAVE (0x80) rate over BLE on hardware
    state: in-progress
  - item: Own spectral pipeline (Welch PSD) alongside the ASIC bands
    state: done
  - item: EDF+ export with BIDS-friendly naming
    state: done
citation:
  cff: true
contributing:
  guide: https://code.thempra.net/apps/overmind-ng
maintainers:
  - github: Thempra
    role: maintainer
changelog:
  - version: "1.3.0"
    date: "2026-10-03"
    summary: "Two selectable power sources (eSense and raw band powers), local session export (CSV/JSON), spectral pipeline and EDF+ export."
seo:
  title: "overmind-ng: local-first EEG game + science bench"
  description: "Local-first EEG game and science bench for the NeuroSky MindWave Mobile 2, written in Flutter with BLE, RAW capture and EDF+ export."
---

## Overview

Overmind NG is a local-first EEG platform for the **NeuroSky MindWave Mobile 2**: a
two-player "tug-of-war" party game driven by **attention + meditation**, plus a
portable neuroscience bench (charts, 8 EEG band bars, signal quality, session
recorder). No cloud, no accounts, no telemetry: everything runs on the device.

## What it does

- **Party game (1v1)**: two headsets over BLE, FLAME game engine, the bar moves
  with the difference in engagement.
- **Analyzers**: attention/meditation line charts and 8 band bars
  (delta, theta, high/low alpha, high/low beta, high/low gamma).
- **Two power sources** (Settings → Signal source): eSense (ASIC) or raw band
  powers with `ENG = beta/(alpha+theta)` (Pope 1995), log-scaled and normalised
  against a 20-sample baseline.
- **RAW_WAVE (0x80, 512 Hz)** decoded from the ThinkGear stream with a ring buffer.
- **Own spectral pipeline** (Welch PSD, band integration) benchmarked against a
  synthetic reference, and **EDF+ export** (`sub-<pseudonym>_task-overmind_eeg.edf`)
  next to CSV/JSON, so MNE reads a session directly.

## Stack

Flutter (Android, iOS, Linux desktop), FLAME 1.18, flutter_blue_plus 1.32,
fl_chart, provider. Pure Dart ThinkGear parser (also MIT-licensed) with unit
tests for fragmented BLE notifications.

## License

Split by component: app code GPL-3.0-or-later, ThinkGear parser and BLE
transports MIT, docs CC BY-SA 4.0, generated art CC0 1.0.

## Links

- Source and issues: https://code.thempra.net/apps/overmind-ng
- GitHub mirror: https://github.com/Thempra/overmind-ng
- Web: https://thempra.github.io/overmind-ng/
