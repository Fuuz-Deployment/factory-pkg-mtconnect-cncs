# Factory Sim MTConnect CNCs Package

**Part 2 of 2: the Fuuz package.** It installs into your Fuuz tenant and connects it to the **CNC machines (MTConnect)**
simulator (`mtconnect-cnc`), which is [Part 1, Factory Sim MTConnect CNCs](https://marketplace.fuuz.com/apps/factory-sim-mtconnect-cncs) and runs in Docker on your own computer.

CNC machines served as MTConnect agents. Machine monitoring on MTConnect, which Fuuz reads with flows.

The package adds 6 devices, 4 device subscriptions, 9 data flows and 4 screens to your tenant, bound to the device gateway the
[Factory Simulation Suite](https://marketplace.fuuz.com/apps/factory-simulation-suite) installs and pairs as `sims-gateway`.

## Install

1. Install the Factory Simulation Suite once ([how](https://github.com/Fuuz-Deployment/factory-simulation-suite#install)): its installer for Windows, macOS or Linux sets up
   Docker, the launch panel and the shared Fuuz device gateway.
2. Install the simulator, [Factory Sim MTConnect CNCs](https://marketplace.fuuz.com/apps/factory-sim-mtconnect-cncs): in the launch panel at http://localhost:7990 click
   **Install** on it, or pick it in the installer's list.
3. Pair the gateway once: open http://localhost:5990, sign in with your Fuuz email, password and domain, pick your
   tenant, keep the suggested gateway user email and click **Create/Log in user**. It pairs as `sims-gateway`.
4. Install this package into the same tenant from the Fuuz Marketplace, or import
   [Plant Sim MTConnect CNCs@1.2.3.fuuz](Plant%20Sim%20MTConnect%20CNCs@1.2.3.fuuz) from this repo.
5. Give yourself the **Plant Simulators** role, then open **FANUC Lathe Dashboard**. The simulator's own page (from the launch panel) walks
   through the same steps under **Connect to Fuuz**.

## What's inside

- Devices: sims: MTConnect FANUC 0i-TF lathe, sims: MTConnect Haas VF-2 (NGC), sims: MTConnect Haas ST-20 (NGC), sims: MTConnect Mori NHX 5000, sims: MTConnect ingest (HTTP Server on the gateway), sims: MTConnect ingest client (posts into the HTTP Server)
- Screens: Plant Sim FANUC Lathe Dashboard, Plant Sim Haas VF-2 Dashboard, Plant Sim Haas ST-20 Dashboard, Plant Sim Mori NHX 5000 Dashboard
- Routes: FANUC Lathe Dashboard, Haas VF-2 Dashboard, Haas ST-20 Dashboard, Mori NHX 5000 Dashboard
- Data flows: simsMtconnectPoll, simsMtconnectListener, simsIngestHealth, simsDeviceDashboard, simsNativeSeed, simsMtcFanucLatheLive, simsMtcHaasVf2Live, simsMtcHaasSt20Live, simsMtcMoriNhx5000Live
- Roles: Plant Simulators
- Device subscriptions: 4

Version 1.2.3. Built in [fuuz-plant-sim](https://github.com/Fuuz-Deployment/fuuz-plant-sim). For development, demos
and training, not for production use.
