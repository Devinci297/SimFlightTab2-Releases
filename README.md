# SimFlightTab 2

A Windows companion for Microsoft Flight Simulator 2020 and 2024, and X-Plane 11 and 12. Plan a flight, follow the moving map, run checklists, review landings and stream flight data to OBS.

**[Download Alpha 26 for Windows x64](https://github.com/Devinci297/SimFlightTab2-Releases/releases/download/v2.0.0-alpha.26/SimFlightTab2-2.0.0-alpha.26-win-x64.zip)** · [Release notes and checksums](https://github.com/Devinci297/SimFlightTab2-Releases/releases)

## Getting started

1. Download the Windows ZIP from **Releases**. GitHub’s auto-generated source archives contain only this page.
2. Extract the entire folder and launch **SimFlightTab2.exe**. Keep the files together. Microsoft Edge WebView2 Runtime is required.
3. For X-Plane, close the simulator and copy the bundled **XPlane/SimFlightTab2** folder into **Resources/plugins**. MSFS uses the bundled SimConnect library.

Select **Main Menu** in the sidebar to return to the launcher. Drag it to a preferred position or focus it and use **Alt + ↑ / ↓**.

## Camera controls

Load an MSFS flight and open **Cameras**. Run the camera add-on on the simulator PC. Update both PCs for a network setup.

- **FS Camera Studio for MSFS 2024** reads saved aircraft profiles. Named views with a unique positive View ID can be recalled directly. Unnumbered views are listed with their buttons disabled.
- **ChasePlane** loads the current aircraft’s views from the running add-on over its local interface. Select a view to recall it directly.
- When both are available, use the provider buttons to switch. Keyboard shortcuts are optional. These integrations are in preview and need live simulator verification.

For XP Camera Studio in X-Plane 12, load a flight with the plugin and the local Web API available on port 8086. The camera add-ons are separate installations.

## Using a second screen

- **Second Windows PC** — Run the same version on both computers. On the simulator PC, open **Settings → Simulator → Share this simulator** and start sharing. On the second PC, choose **Use another PC** and enter the address and code.
- **GSX Pro** — Install GSX only on the simulator PC. If you see **GSX Pro package not found**, open **GSX → Choose GSX folder** in SimFlightTab on that PC and select **Addon Manager** or **fsdreamteam-gsx-pro**. The paired PC will retry automatically.
- **iPad or browser** — Open **Settings → Connections** on the PC running the app, start sharing and scan the QR code.

Use sharing only on a trusted private network. The ZIP includes a setup guide and third-party notices.

**For flight simulation only.** This repository hosts release downloads and notes. The application source is private.
