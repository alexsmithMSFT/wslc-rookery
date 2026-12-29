# WSLC Rookery

<p align="center">
  <img src="docs/WSLC Rookery Logo.png" alt="WSLC Rookery logo" width="200">
</p>

A standalone desktop GUI for managing [WSL containers](https://learn.microsoft.com/en-us/windows/wsl/wsl-container)
(`wslc.exe`) on your Windows machine. A *rookery* is a penguin colony; this one
lets you watch over your whole flock of WSL containers at a glance.

It's a single PowerShell 7 + WPF window that polls `wslc.exe` and shows your
images, containers (with live stats), and volumes, with buttons for the common
management actions.

## Screenshots

**Containers** — live grid with per-container stats:

![Containers tab](docs/screenshot-containers.png)

**Images** and **Volumes**:

![Images tab](docs/screenshot-images.png)

![Volumes tab](docs/screenshot-volumes.png)

## VS Code alternative

The [Container Tools extension](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-containers)
offers similar management features in VS Code. Use **Choose Container Runtime**
and select **WSLC** on Windows to manage containers, images, and volumes in
Container Explorer. VS Code may label the WSLC runtime option as preview even
though WSL containers are generally available.

![Selecting WSLC as the container runtime](docs/vscode-select-wslc-runtime.png)

For developing inside containers, see the separate
[Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers).

## Requirements

- Windows with a current stable version of **WSL** that includes `wslc.exe`
  (on PATH or at `%ProgramFiles%\WSL\wslc.exe`).
  [WSL containers are generally available](https://blogs.windows.com/windowsdeveloper/2026/09/29/wsl-containers-now-generally-available/);
  no pre-release update is needed. If WSL is already installed, update it and
  check the installed versions:

  ```powershell
  wsl --update
  wsl --version
  wslc version
  ```

  For installation help, see the [WSL container tutorial](https://learn.microsoft.com/en-us/windows/wsl/tutorials/wsl-containers)
  and [WSL releases](https://github.com/microsoft/WSL/releases/latest).
- **PowerShell 7** (`pwsh`).

## Run it

Double-click **`Start-WslcRookery.cmd`**, or from a terminal:

```powershell
pwsh -File .\WslcRookery.ps1
```

Add **`-Demo`** to try the interface with sample data. Buttons still show
confirmations where applicable, but even if you confirm **Kill**, **Remove**,
or **Prune**, the action is only simulated. Demo mode never runs `wslc` or
changes real container resources:

```powershell
pwsh -File .\WslcRookery.ps1 -Demo
```

## Features

* **Containers** tab — live grid (auto-refresh every 3s) joining `wslc container
list --all`
    * With `wslc stats`:
Name · Status · Interactive · Image · CPU% · Mem% · Mem usage · Net I/O ·
Block I/O · PIDs · Container ID · Created
    * Actions: Start · Stop · Kill · Remove · Connect · Logs · Inspect ·
      Prune stopped

* **Images** tab — Repository · Tag · Image ID · Size · Created
    * Actions: Remove (rmi) · Inspect · Prune dangling images

* **Volumes** tab — Name · Driver.
    * Actions: Remove · Inspect · Prune unused anonymous local volumes

* Toolbar: Refresh now button and an Auto-refresh (3s) toggle.

* Status bar shows object counts, last refresh time, and any `wslc` error.
* Destructive actions (kill/remove/prune) ask for confirmation.
* **Logs** and **Inspect** open a scrollable text popup.
* **Connect** opens the selected container in a new terminal window on the host,
  starting it first if it is stopped.

## How it works

Rookery checks WSL in the background to keep the lists and stats up to date.
Refreshes preserve your sort order, selection, and scroll position. Use
**Logs** or **Inspect** when you need more detail about a resource.

**Connect** opens a separate terminal window. It joins the container's
interactive session when available, or opens a shell for a non-interactive
container.

## Files

| File | Purpose |
|------|---------|
| `WslcRookery.ps1` | The whole app (data layer + WPF UI + STA bootstrap). |
| `Start-WslcRookery.cmd` | Double-click launcher; runs `pwsh` through headless `conhost` so only the WPF window is visible. |
| `WslcRookery.ico` | Window / taskbar icon (used by the app at runtime). |
| `docs/WSLC Rookery Logo.png` | Logo shown in the README and the About dialog. |

## Limitations

Rookery focuses on monitoring local resources and managing their basic
lifecycle. Currently, it doesn't provide:

- Network management, including attaching containers to networks.
- Creating and configuring new containers.
- Compose stack management.
- Viewing containers across multiple WSLc sessions.
- Historical resource usage charts; Rookery shows current stats only.

Use the `wslc` CLI for image builds, pulls, pushes, and registry management.
**Connect** opens a terminal; it isn't a general-purpose command runner.

- `wslc` is an evolving tool; flags/output may change. If a column shows
  blank or an action fails, check the status bar / the popup error text.

## Contributing

This project welcomes contributions and suggestions. Most contributions require you to
agree to a Contributor License Agreement (CLA) declaring that you have the right to, and
actually do, grant us the rights to use your contribution. For details, visit
https://cla.opensource.microsoft.com.

When you submit a pull request, a CLA bot will automatically determine whether you need
to provide a CLA and decorate the PR appropriately (e.g., status check, comment). Simply
follow the instructions provided by the bot. You will only need to do this once across
all repos using our CLA.

This project has adopted the
[Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/).
For more information see the
[Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact
[opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or
comments.

## Trademarks

This project may contain trademarks or logos for projects, products, or services.
Authorized use of Microsoft trademarks or logos is subject to and must follow
[Microsoft's Trademark & Brand Guidelines](https://www.microsoft.com/en-us/legal/intellectualproperty/trademarks/usage/general).
Use of Microsoft trademarks or logos in modified versions of this project must not cause
confusion or imply Microsoft sponsorship. Any use of third-party trademarks or logos is
subject to those third-parties' policies.

## Disclaimer

This is an informal, community tool. It is **not** an official Microsoft product and is
not covered by Microsoft support. See [SUPPORT.md](SUPPORT.md).

## License

Licensed under the [MIT License](LICENSE).
