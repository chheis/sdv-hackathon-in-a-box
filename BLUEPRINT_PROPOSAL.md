# SDV Blueprint Proposal: Hackathon-in-a-Box

> **Status:** Revised December 2026 to match the `score-middleware-integration` branch (state of 20 Nov 2026).
> The reference implementation runs on two Raspberry Pi 5 boards and integrates Eclipse S-CORE, Eclipse KUKSA, Eclipse Velocitas and the Eclipse AutoWRX SDV Runtime / digital.auto Playground.

## Overview

We propose a new Eclipse SDV Blueprint named "Hackathon-in-a-Box". It lets local communities, meetup organizers and Eclipse SDV member teams set up and run Software Defined Vehicle (SDV) hackathons with little effort and a shared technical baseline.

The goal is a lightweight, reusable environment where participants can explore SDV concepts, write small vehicle applications and validate ideas on a realistic but approachable setup. The blueprint is modular, so it fits educational meetups as well as larger technology or fair demonstrations.

This blueprint should serve as a practical foundation for:

- local community meetups
- university or regional SDV workshops
- community-organized hackathons
- member-led demo events
- contributions to larger fairs and technology showcases within Eclipse SDV

## Motivation

The SDV ecosystem keeps growing, but hands-on access to realistic, end-to-end examples is still one of the biggest barriers for new contributors, students and local communities. Many groups want to run technical events but lack:

- a ready-to-use SDV environment that spans cloud/browser, vehicle middleware and real hardware
- simple, affordable demo hardware
- onboarding guidance for non-experts
- a curated set of sample applications and tasks
- a reproducible architecture that different organizations can adapt

"Hackathon-in-a-Box" closes this gap. It packages a working reference architecture, example apps, a configurable signal catalogue, communication patterns, demo flows and documented build and deployment steps.

## Intent and Goals

The blueprint should make SDV experimentation approachable, collaborative and scalable.

### Primary goals

- Provide a ready-to-run SDV hackathon stack built from Eclipse SDV projects
- Let participants write vehicle apps in the browser (digital.auto Playground / Velocitas) and see them act on real hardware
- Lower the barrier for local communities and meetup organizers
- Support hands-on community events without a large upfront investment (two Raspberry Pi 5 boards, an LED and a switch)
- Teach core SDV concepts (VSS, vehicle data broker, service-oriented middleware, SOME/IP) through realistic use cases
- Create reusable demo components for fairs and technology showcases
- Encourage collaboration between Eclipse SDV members and the wider ecosystem

## Scope

This blueprint includes:

- a small reference SDV architecture from vehicle app to remote hardware
- a VSS-based vehicle data layer (Eclipse KUKSA Databroker, VAL v1 and VAL v2)
- service-oriented in-vehicle communication with Eclipse S-CORE (`mw::com` / LoLa shared memory, SOME/IP gateway)
- communication between vehicle-side and remote-side components over the network
- a browser-based app development path via the SDV Runtime and digital.auto Playground
- a catalogue of more than 40 configurable VSS signals with a code generator for adding new ones
- example apps, demo scenarios and hackathon task ideas
- documentation for setup, build, deployment, customization and troubleshooting

The blueprint can be used as:

- a standalone local meetup package
- a reusable demonstrator for member showcases and fairs

## Proposed Use Cases

### 1. Local Meetup Support

- Short workshops introducing SDV concepts (VSS, data broker, middleware, SOME/IP)
- Hands-on exercises: write a Velocitas app in the Playground and watch an LED react on real hardware
- Easy onboarding for developers, students and open-source contributors

### 2. Community Hackathons

- Challenge tracks such as body control (lights, doors, wipers), vehicle dynamics, telemetry, remote control, edge logic or app integration
- Teams build on a shared reference implementation and an existing signal catalogue instead of starting from scratch
- Advanced teams can add new signals or services through the signal manifest and code generator
- Results are shown in a common, reproducible environment

### 3. Eclipse SDV Member Demonstrations

- Reuse the blueprint as a building block in larger fair demonstrations
- Show a modular, realistic SDV system that connects browser, vehicle middleware and physical hardware
- Combine the blueprint with other SDV technologies and use cases

### 4. Technology Demos and Community Events

- Give visitors and decision-makers a compact, understandable SDV scenario
- Show the ecosystem in a concrete, practical and interactive form

## Technical Concept

The blueprint focuses on a practical, illustrative SDV setup rather than a full production stack. It reflects a realistic architecture but needs no heavy infrastructure.

### Hardware baseline

| Unit | Role | Hardware |
| --- | --- | --- |
| HW-1 (RPi-1) | Vehicle computer: SDV Runtime container, KUKSA Databroker with `mw::com` provider, S-CORE middleware (`gatewayd`, `someipd`), UDP bridge, `score_app` | Raspberry Pi 5, 64-bit Linux |
| HW-2 (RPi-2) | Remote "sensor / ECU": publishes SOME/IP-equivalent events over UDP, drives GPIO | Raspberry Pi 5, LED (BCM GPIO 27, pin 13), switch (BCM GPIO 17, pin 11) |
| Host machine | Cross-build (Bazel, Rust, Docker Buildx) and packaging | x86-64 Debian/Ubuntu |

### Core elements

- **Vehicle apps:** a Python Velocitas app running in the SDV Runtime (developed in the digital.auto Playground) and a native `score_app` vehicle menu for testing
- **Vehicle data layer:** the KUKSA Databroker exposes VSS signals through KUKSA VAL v1 and VAL v2 gRPC APIs
- **Databroker-to-middleware provider:** `databroker-mw-com` (from KUKSA incubation) maps actuator targets to S-CORE `mw::com` events and middleware feedback to Databroker current values
- **Service-oriented middleware:** S-CORE `mw::com` / LoLa shared memory, `gatewayd` (generic proxy / skeleton, serialization) and `someipd` (SOME/IP binding)
- **Network bridge:** `udp_bridge` relays local SOME/IP events to and from the remote device over UDP
- **Remote app:** receives state, drives GPIO, offers a menu for publishing test values and sends feedback
- **Signal configuration:** a JSON manifest plus generators that keep gateway, LoLa, vsomeip, route and provider configuration consistent

This keeps the system understandable while still showing key SDV concepts:

- separation of actuator targets (commands) and current values (state)
- communication between vehicle domains and across network boundaries
- remote interaction and control
- data-oriented application patterns based on VSS
- modular architecture and deployment flexibility (native services plus containers)
- realistic integration challenges (serialization, ID mapping, version pinning)

## Reference Architecture

```mermaid
flowchart LR
    P["digital.auto Playground\n(browser)"] <--> RT["SDV Runtime container\nVelocitas app"]
    RT <-->|KUKSA VAL v2 gRPC| DB["KUKSA Databroker\n+ mw::com provider\n(databroker-mw-com)"]
    APP["score_app\nvehicle menu"] -->|private mw::com command ingress| DB
    DB <-->|mw::com / LoLa\nshared memory| GW["gatewayd\nGenericProxy / GenericSkeleton\nserializer"]
    GW <-->|SOCom IPC| SI["someipd\nSOME/IP binding"]
    SI <-->|local vsomeip events| BR["udp_bridge"]
    BR <-->|UDP 35000 / 35001| RA["Remote app (HW-2)\nGPIO LED / switch / menu"]

    subgraph HW1["HW-1 (RPi-1): vehicle"]
        RT
        DB
        APP
        GW
        SI
        BR
    end
    subgraph HW2["HW-2 (RPi-2): remote"]
        RA
    end
```

### Component roles

- **digital.auto Playground / SDV Runtime:** participants write and start Velocitas apps in the browser. The SDV Runtime container on HW-1 (registered in the Playground, e.g. as `sdv-hackathon`) runs the app and connects to the Databroker. The runtime is based on Eclipse AutoWRX `sdv-runtime`, patched for KUKSA VAL v2 and a VAL v2-capable Velocitas Python SDK.
- **KUKSA Databroker with `mw::com` provider:** the central VSS data store. The provider runs as a worker thread inside the `databroker-mw-com` process. It subscribes to actuator targets and publishes them as `mw::com` Tx events. It also polls Rx feedback and writes it back as current values after checking direction, datatype, quality, age and bounds.
- **`score_app`:** native vehicle menu for testing. It publishes commands only through a private shared-memory ingress and subscribes to feedback. It has no gRPC dependency and does not talk to the Databroker directly.
- **S-CORE `mw::com` / LoLa:** local, service-oriented shared-memory communication between provider and gateway.
- **`gatewayd`:** translates between local `mw::com` service instances and the SOME/IP boundary, including payload serialization.
- **`someipd`:** owns the SOME/IP binding (service `0x4300` for body signals, service `6433` for vehicle dynamics).
- **`udp_bridge`:** maps numeric SOME/IP events to routes and sends fixed 46-byte UDP frames (max. 32 payload bytes) to the remote, and back.
- **Remote app:** handles UDP directly (no remote `someipd`), drives the GPIO LED, reads the switch and offers a menu for test values and feedback.

A standalone body-control profile (`body-control-aarch64.tar.gz`) shows a single-device KUKSA + LoLa setup without gateway, SOME/IP or bridge.

## Demo Description

### Playground use case: speed-dependent high beam

1. Open the project's prototype in the digital.auto Playground and select the registered SDV Runtime (`sdv-hackathon`).
2. Start the Velocitas app on the runtime.
3. On HW-2, increase the vehicle speed above **110** via the remote menu. The value travels as `Vehicle.Speed` from the remote through bridge, `someipd`, `gatewayd` and the provider into the Databroker.
4. The Velocitas app sees the speed and sets the actuator target `Vehicle.Body.Lights.Beam.High.IsOn = true`.
5. The command travels back through the provider, `mw::com`, `gatewayd`, `someipd` and the bridge to HW-2, where the high-beam LED turns on.
6. The remote reports its state back, and the Databroker stores it as the current value.

Primary signals:

```text
Vehicle.Speed                          (receive-only, float in the broker, double on the wire)
Vehicle.Body.Lights.Beam.High.IsOn     (bidirectional: actuator target + current-value feedback)
```

The vehicle-dynamics SOME/IP service also carries `speed` and `speedAck` events. These are transport events, not VSS paths: the remote echoes a vehicle speed on `speedAck`.

### Forward flow: vehicle to remote (actuation)

A Velocitas app (or `score_app`) requests a new value as a Databroker **actuator target**. The provider maps the VSS signal to its `mw::com` Tx binding and publishes the sample over LoLa shared memory. `gatewayd` serializes it (e.g. one byte `0x01` for a boolean) and hands it to `someipd`, which delivers a local SOME/IP event to the bridge. The bridge looks up the route and sends a UDP frame to the remote app, which switches the LED.

### Reverse flow: remote to vehicle (feedback and sensor values)

The remote app publishes state or sensor values (button, menu, sweep test) as UDP frames. The bridge converts them into SOME/IP events. `someipd` and `gatewayd` publish them as `mw::com` Rx samples, and the provider writes them into the Databroker as **current values**. Velocitas apps receive them through KUKSA subscriptions, and `score_app` receives them through its feedback subscription.

### Example event flow

```mermaid
sequenceDiagram
    participant R as Remote App (HW-2)
    participant B as udp_bridge
    participant S as someipd
    participant G as gatewayd
    participant D as Databroker + mw::com provider
    participant V as Velocitas app (SDV Runtime)

    R->>B: UDP: speed = 120
    B->>S: Local SOME/IP event
    S->>G: SOCom IPC
    G->>D: mw::com Rx sample (shared memory)
    D->>V: Vehicle.Speed current value (VAL v2 subscription)
    V->>D: Set actuator target High.IsOn = true
    D->>G: mw::com Tx sample
    G->>S: Serialized payload 0x01
    S->>B: Local SOME/IP event
    B->>R: UDP frame
    R->>R: Switch LED on (GPIO 27)
    R->>B: UDP feedback: High.IsOn = true
    B->>S: SOME/IP event
    S->>G: SOCom IPC
    G->>D: mw::com Rx sample
    D->>D: Update current value
```

### Supported signal catalogue

The reference implementation ships with a manifest of 44 body, door and powertrain signals plus transmission mode and speed:

- **37 bidirectional body signals:** lights (high beam, parking, fog, hazard, indicators, brake), horn, hood, trunk, mirrors, wipers and washer fluid, rain detection, window heating, door locks, open state and window positions
- **6 receive-only signals:** engine running, oil temperature, traction-battery cell voltages (up to 8 values), vertical acceleration, brake pedal position, start-stop state
- **Transmission and speed:** `Vehicle.Powertrain.Transmission.PerformanceMode` (bidirectional) and `Vehicle.Speed` (receive-only)

Supported wire types are `boolean`, `uint8`, `int16`, `float`, `float_array` and `string`. New signals for the existing body service can be added with a manifest entry and the generator (`configure_signals.py`). A new SOME/IP service needs coordinated changes across generator, gateway and LoLa manifests, vsomeip configuration, routes, build scripts and the runtime model. This makes a good advanced hackathon track.

### Why this is a good hackathon blueprint

Participants work with:

- browser-based vehicle app development (Velocitas, digital.auto Playground)
- VSS signals and the KUKSA Databroker (actuator targets vs. current values)
- service-oriented in-vehicle communication with S-CORE
- protocol bridging across network boundaries (SOME/IP to UDP)
- real hardware on low-cost Raspberry Pi 5 boards with visible LED feedback
- extensible signal configuration for custom use cases

It is simple enough to demonstrate in minutes, yet deep enough to show the integration patterns that matter in SDV systems.

## Ease of Start

The blueprint must be easy to start and easy to maintain.

### Current state

The reference implementation is complete and documented end to end, but setting it up still needs integration experience:

- cross-compilation for ARM64 on an x86-64 host (Bazelisk, Rust ≥ 1.96, ARM GNU toolchain 12.3 with a sysroot copied from the Pi, Docker Buildx)
- pinned upstream commits (KUKSA Databroker `0.7.2-dev.0`, KUKSA incubation `mw-com-provider`) plus demo patches, applied by `apply-patches.sh`
- scripted build and packaging (`build-aarch64.sh`, `package-aarch64.sh`) into three archives: `vehicle-aarch64.tar.gz`, `remote-aarch64.tar.gz`, `body-control-aarch64.tar.gz`
- deployment by copying archives, setting four values in `network.env` and running `start-remote.sh` / `start-vehicle.sh`
- host regression tests (Bazel) and a troubleshooting guide

### Target state for event organizers

- prebuilt, versioned release archives and the SDV Runtime image, so organizers do not need to build anything
- a "first 15 minutes" quick start: flash, copy, set IPs, start, open Playground
- optional orchestration of the vehicle services with Eclipse Ankaios (an ARM64 cross-compile guide already exists in the repository)
- a virtual / single-device mode for participants without hardware
- standard challenge templates

## Eclipse Projects and Technologies Used

| Project | Use in the blueprint | Status |
| --- | --- | --- |
| **Eclipse S-CORE** | `communication` (`mw::com` / LoLa shared memory), `baselibs`, `inc_someip_gateway` (`gatewayd`, `someipd`, serializers) | Integrated |
| **Eclipse KUKSA** | Databroker (VAL v1 and VAL v2), Databroker CLI, `mw-com-provider` from KUKSA incubation | Integrated; provider is in incubation |
| **Eclipse Velocitas** | Python vehicle app SDK used by Playground apps (VAL v2-capable fork, pinned) | Integrated via fork |
| **Eclipse AutoWRX / digital.auto** | `sdv-runtime` container on HW-1 and the digital.auto Playground for browser-based app development | Integrated; runtime patched for VAL v2 |
| **COVESA VSS** | Signal naming and data model for all signals | Integrated |
| **Eclipse Ankaios** | Workload orchestration on the vehicle device | Planned; ARM64 cross-compile guide available |

Other Eclipse SDV components can be added over time as examples, challenge tracks or demo extensions. The blueprint is deliberately not tied to one stack. It shows how one event can combine several Eclipse SDV building blocks into an accessible experience.

## Known Limitations and Upstream Work

- The KUKSA `mw-com-provider` is in KUKSA incubation and is used at a pinned commit with demo patches.
- The upstream SDV Runtime does not yet support KUKSA VAL v2. The blueprint uses a local runtime patch and a forked Velocitas Python SDK. The runtime syncer and CLI still use VAL v1, so both APIs are required.
- UDP transport is best effort. Returned values report remote software state; LED operation should be checked on the hardware.
- `speedAck` cannot tell an echoed speed from a remote-entered value. A separate remote-originated speed needs a third event.
- All participants (gateway daemons, provider, apps) must be rebuilt and redeployed together after dependency or signal-contract changes.
- The integration currently lives on the `score-middleware-integration` branch; `main` has to be updated before a blueprint release.

Upstreaming the VAL v2 runtime support, the Velocitas SDK changes and the provider is part of the proposed roadmap.

## Relationship to SDV Blueprints

This proposal fits the goals of the Eclipse SDV Blueprints initiative:

- it demonstrates practical SDV value across several Eclipse SDV projects
- it can be reused by the community
- it supports education and experimentation
- it lowers the barrier for new participants
- multiple organizations and contributors can extend it

It should be an open, collaborative blueprint that evolves with community needs while staying light enough for local meetup organizers and demo teams.

## Expected Value

- lower barrier for hands-on learning
- more local and regional SDV engagement
- support for community-led innovation and prototyping
- a reusable demo building block for member-led fairs and technical showcases
- a common entry point for new contributors and event organizers
- real-world integration feedback for S-CORE, KUKSA, Velocitas and AutoWRX

## Deliverables and Status

| Deliverable | Status |
| --- | --- |
| Architecture documentation (`ARCHITECTURE.md`, diagrams) | Available |
| Reference demo code (vehicle app, bridge, remote app, provider integration) | Available |
| Build, packaging and deployment scripts for ARM64 | Available |
| Signal manifest, generators and regression tests | Available |
| SDV Runtime image with VAL v2 and Playground integration | Available (patched) |
| Operator guide and troubleshooting | Available |
| Prebuilt release archives / container images | Open |
| Simplified quick start for event organizers | Open |
| Hackathon challenge catalogue and templates | Open |
| Ankaios-based deployment | Open |
| Virtual / hardware-free mode | Open |
| Guidance for integrating into larger demonstrations | Open |

## Maintenance and Community Participation

This blueprint should be maintained as an open, community-driven contribution. Committers and maintainers will:

- keep the build and quick-start flow working against pinned and, over time, released upstream versions
- track and upstream changes to KUKSA, Velocitas, AutoWRX and S-CORE
- review and improve event documentation
- contribute example scenarios, signals and tasks
- help adapt the blueprint for different communities and event types
- support integration into fairs and member demos

## Conclusion

We propose a new Eclipse SDV Blueprint called "Hackathon-in-a-Box" to make SDV experimentation more accessible, more community-driven and more reusable for real events.

A working reference implementation already connects a browser-based Velocitas app in the digital.auto Playground through the KUKSA Databroker and Eclipse S-CORE middleware to real hardware on two Raspberry Pi 5 boards. The next steps are to make it easier to start, to add challenge material and to upstream the remaining patches.

---

## Suggested Issue / Proposal Text

### Title

Hackathon-in-a-Box: an easy-to-start SDV blueprint for local meetups, community hackathons and member demos

### Short description

We propose a new blueprint called "Hackathon-in-a-Box" that supports local meetups and community hackathons with a reproducible SDV environment. A reference implementation integrates Eclipse S-CORE, Eclipse KUKSA, Eclipse Velocitas and the Eclipse AutoWRX SDV Runtime / digital.auto Playground on two Raspberry Pi 5 boards. It also serves as a reusable building block for fair demonstrations and technology showcases by Eclipse SDV members.

### Proposed intent

The blueprint provides a lightweight SDV demo environment in which participants write vehicle apps in the browser, see them act on real hardware and learn SDV concepts such as VSS, vehicle data brokers, service-oriented middleware and SOME/IP. It targets community events, meetup organizers, members and demo teams, and aims to need only low-cost hardware and prebuilt packages.
