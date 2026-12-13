# Factory Sim i3X Packaging Line

**Part 1 of 2: the simulator.** Part 2 is its Fuuz package, [Factory Sim i3X Packaging Line Package](https://marketplace.fuuz.com/apps/factory-pkg-i3x-packaging-line) ([repo](https://github.com/Fuuz-Deployment/factory-pkg-i3x-packaging-line)).

A CESMII i3X 1.0 server over a bottling and packaging line.

This is the **i3X packaging line (CESMII i3X)** simulator (`i3x-packaging`) of the [Factory Simulation Suite](https://github.com/Fuuz-Deployment/factory-simulation-suite). It runs in Docker on
your own computer, speaks its native protocol on ports 7071, 8071, and has its own web page at http://localhost:7071
to watch it run and inject faults. Nothing is installed into Fuuz from here: that is Part 2.

## How the two parts fit

| | What it is | Where it runs | Marketplace listing |
|---|---|---|---|
| Part 1 | This simulator | Docker on your computer | [Factory Sim i3X Packaging Line](https://marketplace.fuuz.com/apps/factory-sim-i3x-packaging-line) |
| Part 2 | Its Fuuz package: 3 devices, 1 device subscription, 5 data flows and 1 screen | Your Fuuz tenant | [Factory Sim i3X Packaging Line Package](https://marketplace.fuuz.com/apps/factory-pkg-i3x-packaging-line) |
| Suite | Installer, launch panel and the shared device gateway (`sims-gateway`) | Your computer | [Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) |

The suite's installer and launch panel install only the version Fuuz approved on this simulator's listing: the
release has to come from the approved commit, and its Docker image is pinned by digest.

## Install the simulator

- **Windows:** download [Install-i3XPackaging.cmd](https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/Install-i3XPackaging.cmd) and double-click it, or in PowerShell
  `& ([scriptblock]::Create((irm https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.ps1))) -Sim i3x-packaging`.
- **macOS or Linux:** `curl -fsSL https://github.com/Fuuz-Deployment/factory-simulation-suite/releases/latest/download/install.sh | bash -s -- i3x-packaging`

The installer installs Docker if you don't have it (it asks first), starts the simulator and the shared device
gateway, and opens the launch panel at http://localhost:7990. Open **i3X Packaging Line** there, or go to http://localhost:7071.

## Connect it to Fuuz (Part 2)

1. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
2. Install [Factory Sim i3X Packaging Line Package](https://marketplace.fuuz.com/apps/factory-pkg-i3x-packaging-line) into the same tenant from the Fuuz Marketplace.
3. Give yourself the **Plant Simulators** role, then open **i3X Packaging Line Dashboard**. The simulator's own page walks through
   the same steps under **Connect to Fuuz**.

For development, demos and training, not for production use.

## The simulator's source

This repo holds the simulator's source, tests and image build. See [SIMULATOR.md](SIMULATOR.md) for the
device, its protocol and how to run it. A `vX.Y.Z` tag (matching `package.json`) runs the tests, pushes
`ghcr.io/fuuz-deployment/plant-sim-i3x-packaging:X.Y.Z` and publishes the release that the Factory Simulation
Suite installs once Fuuz approves the version on the marketplace. It is built on the
[Factory Simulation Suite SDK](https://github.com/Fuuz-Deployment/factory-sim-sdk).
