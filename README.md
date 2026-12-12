# Factory Sim i3X Packaging Line

A CESMII i3X 1.0 server over a bottling and packaging line. Contextualized data from an i3X platform: types, hierarchy, relationships.

This is the Fuuz package for the **i3X packaging line (CESMII i3X)** simulator (`i3x-packaging`) of the [Factory Simulation Suite](https://github.com/Fuuz-Deployment/factory-simulation-suite):
realistic plant machines and business systems that run in Docker on your own computer. It adds to your Fuuz tenant
3 devices, 1 device subscription, 5 data flows and 1 screen, bound to the device gateway the suite installs and pairs as `sims-gateway`.

## Install

1. Install the simulator with the Factory Simulation Suite installer: on Windows download
   [Install-i3XPackaging.cmd](https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/Install-i3XPackaging.cmd) and double-click it, or in PowerShell
   `& ([scriptblock]::Create((irm https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.ps1))) -Sim i3x-packaging`. On macOS or Linux:
   `curl -fsSL https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.sh | bash -s -- i3x-packaging`.
2. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
3. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim i3X Packaging Line@1.1.3.fuuz](Plant%20Sim%20i3X%20Packaging%20Line@1.1.3.fuuz) from this repo.
4. Give yourself the **Plant Simulators** role, then open **i3X Packaging Line Dashboard**. The simulator's own page (from the launch panel at
   http://localhost:7990) walks through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: sims: i3X packaging line (CESMII i3X 1.0, HTTP Client), sims: i3X line ingest (HTTP Server on the gateway), sims: i3X line ingest client (posts into the HTTP Server)
- Screens: Plant Sim i3X Packaging Line Dashboard
- Routes: i3X Packaging Line Dashboard
- Data flows: simsI3xPoll, simsIngestHealth, simsDeviceDashboard, simsNativeSeed, simsI3XLine3Live
- Roles: Plant Simulators
- Device subscriptions: 1

Version 1.1.3. Built from [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim) and released with
Factory Simulation Suite 0.3.8. For development, demos and training, not for production use.

## The simulator's source

This repo is also the simulator itself: the source, tests and image build. See [SIMULATOR.md](SIMULATOR.md) for the
device, its protocol and how to run it. A `vX.Y.Z` tag (matching `package.json`) runs the tests, pushes
`ghcr.io/fuuz-deployment/plant-sim-i3x-packaging:X.Y.Z` and publishes the release that the Factory Simulation
Suite installs once Fuuz approves the version on the marketplace. It is built on the
[Factory Simulation Suite SDK](https://github.com/Fuuz-Deployment/factory-sim-sdk).
