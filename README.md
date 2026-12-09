# B777 Real Gate ACARS — X-Plane 12

**Version 1.0.0 RC2 · Windows x64**

Native plugin for X-Plane 12 and the FlightFactor 777v2 family: B772, B773 and B77L/B777F. The plugin retrieves real-world stand/gate observations for passenger and cargo flights, shows airline and callsign information, and sends expected-gate ACARS TELEX messages through Hoppie.

## Features

- Separate passenger and cargo gate databases, with cargo gates used for cargo callsigns.
- SimBrief flight plan loaded by default and used to schedule an in-flight expected-gate request at planned SimBrief flight duration minus 30 minutes, measured from simulated takeoff.
- Ground expected-gate lookup, multiline TELEX formatting, sender identification and automatic retry on send failures.
- Settings stored in the X-Plane 12 `Output` folder.

## Download

- [Complete compiled plugin package (ZIP)](releases/v1.0.0-rc2/B777_Real_Gate_ACARS_XP12_v1.0.0_RC2.zip) — plugin, passenger/cargo databases, fonts and French installation notes.
- [Compiled X-Plane plugin (.xpl)](releases/v1.0.0-rc2/win_x64/B777RealGateACARS.xpl) — binary only; use the complete package for installation.

## Installation

Download and extract the complete ZIP into `X-Plane 12/Resources/plugins/`, then launch X-Plane with a supported FlightFactor 777v2 variant. Open **Plugins → B777 Real Gate ACARS** and configure SimBrief and Hoppie in Settings.

The repository contains compiled release files only. The project source is maintained in a separate private repository.
