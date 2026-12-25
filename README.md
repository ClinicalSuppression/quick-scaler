<div align="center">
  <a href="https://github.com/ClinicalSuppression/quick-scaler">
    <img src="Assets/QuickScaler-icon-preview.png" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">Quick Scaler</h3>

  <p align="center">
    A small Windows desktop utility for changing display scaling and applying saved scaling presets.
    <br />
    <a href="https://github.com/ClinicalSuppression/quick-scaler"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/ClinicalSuppression/quick-scaler/issues">Report Bug</a>
    ·
    <a href="https://github.com/ClinicalSuppression/quick-scaler/issues">Request Feature</a>
  </p>
</div>

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![project_license][license-shield]][license-url]

<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li><a href="#usage">Usage</a></li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About The Project

I built Quick Scaler for switching between a desk and a couch about 10 feet away. It changes display scaling and applies saved scaling presets from its dashboard, the notification-area (system tray) icon, hotkeys, or the command line.

Current version: 1.2. I renamed it in 1.2. It was previously released as Windows Quick Scaler, and it is now simply Quick Scaler (`QuickScaler.exe`). First launch migrates `%LOCALAPPDATA%\WindowsQuickScaler` to `%LOCALAPPDATA%\QuickScaler` and rewrites the startup registry entry.

What it does:

- Shows each connected display's friendly name, native resolution, and current scale, with a relative layout map I can click (or use the keyboard on) to select targets.
- Gives me one-click Desk and Couch mode buttons (I can pin any preset to either), plus per-display and all-display scaling from 100% to 500%.
- Gives me a revert safety net: after applying, I get 15 seconds to revert to the previous scales, in the dashboard or via a notification popup when the window is hidden.
- Lets me create named presets, with rename, delete (with confirmation), and duplicate-name protection. Presets persist in `%LOCALAPPDATA%\QuickScaler\presets.json`.
- Puts the same presets in the tray icon right-click menu. Double-clicking the tray icon reopens the dashboard.
- Supports hotkeys (toggleable): `Ctrl+Alt+D` Desk, `Ctrl+Alt+C` Couch, `Ctrl+Alt+↑/↓` step the scale.
- Supports the command line: `--preset`, `--scale`, `--desk`, `--couch`, `--tray`, `--export`/`--import` (see `--help`).
- Can auto-apply a preset when displays are added or removed, and per-app profiles based on the foreground program.
- Detects display changes and refreshes on its own. It can run from Windows startup minimized to the tray if I enable it.
- Opens a first-run wizard that offers Desk (125%) / Couch (200%) presets, hotkeys, and startup registration.

### Built With

* [![C#][CSharp-shield]][CSharp-url]
* [![.NET][NET-shield]][NET-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

* Windows 10 or later with active displays.
* For the framework-dependent build: the .NET 8 Desktop Runtime (x64). The self-contained publish profile needs no runtime.
* Inno Setup 6 to compile the installer.
* The app does not require administrator privileges.

### Installation

Terminal / CLI (source). I clone the repo and build the app from source:

```powershell
git clone https://github.com/ClinicalSuppression/quick-scaler.git
cd quick-scaler
dotnet restore .\QuickScaler.slnx
dotnet build .\QuickScaler.slnx -c Release -warnaserror
```

Windows installer: download the latest installer (`QuickScaler_Setup_X.Y.exe`) from the [Releases](https://github.com/ClinicalSuppression/quick-scaler/releases) page and run it.

Portable: download the latest portable build (if available) from the [Releases](https://github.com/ClinicalSuppression/quick-scaler/releases) page and run the executable directly, with no installation.

To build the installer from source, publish first, then compile `installer.iss` with Inno Setup 6:

```powershell
& "${env:ProgramFiles(x86)}\Inno Setup 6\ISCC.exe" .\installer.iss
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

1. Launch Quick Scaler (or press `Ctrl+Alt+D` / `Ctrl+Alt+C`).
2. The status bar shows the current scale of every display. Click monitor cards to choose targets.
3. Pick a Target Scale, then Apply to Selected, or double-click a card to apply to that display only.
4. To save a preset, optionally type a name (for example "Couch Night") and click Save Preset.
5. Pin a preset with Pin as Desk / Pin as Couch so the big buttons (and hotkeys) use it.
6. After applying, use Revert within 15 seconds to undo, or Keep to confirm.

Scaling in Windows normally requires a sign-out to take visual effect; the app says so in the status bar.

```text
QuickScaler.exe                  open the dashboard
QuickScaler.exe --tray           start minimized to the tray
QuickScaler.exe --desk           apply the Desk preset (or 125% on all)
QuickScaler.exe --couch          apply the Couch preset (or 200% on all)
QuickScaler.exe --preset "Couch Night"
QuickScaler.exe --scale 200 --all
QuickScaler.exe --scale 200 --monitor 1,2     (1-based monitor numbers)
QuickScaler.exe --scale 150 --device "\\.\DISPLAY1"
QuickScaler.exe --preset "Desk" --exit         apply, then exit
QuickScaler.exe --export presets.json
QuickScaler.exe --import presets.json
QuickScaler.exe --help
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

I have not published a roadmap for this project in this repo.

See the [open issues](https://github.com/ClinicalSuppression/quick-scaler/issues) for a full list of proposed features (and known issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement".
Don't forget to give the project a star! Thanks again!

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the PolyForm Noncommercial License 1.0.0. See `LICENSE` for more information.

The license permits use, modification, and distribution for permitted noncommercial purposes. Commercial use, including incorporating the software into a paid app, is not permitted under these terms. PolyForm Noncommercial is source-available and is not an OSI-approved open-source license.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

Chris Miller - chrispm84@gmail.com

Project Link: [https://github.com/ClinicalSuppression/quick-scaler](https://github.com/ClinicalSuppression/quick-scaler)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Acknowledgments

* [Best-README-Template](https://github.com/othneildrew/Best-README-Template)

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[contributors-shield]: https://img.shields.io/github/contributors/ClinicalSuppression/quick-scaler.svg?style=for-the-badge
[contributors-url]: https://github.com/ClinicalSuppression/quick-scaler/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/ClinicalSuppression/quick-scaler.svg?style=for-the-badge
[forks-url]: https://github.com/ClinicalSuppression/quick-scaler/network/members
[stars-shield]: https://img.shields.io/github/stars/ClinicalSuppression/quick-scaler.svg?style=for-the-badge
[stars-url]: https://github.com/ClinicalSuppression/quick-scaler/stargazers
[issues-shield]: https://img.shields.io/github/issues/ClinicalSuppression/quick-scaler.svg?style=for-the-badge
[issues-url]: https://github.com/ClinicalSuppression/quick-scaler/issues
[license-shield]: https://img.shields.io/github/license/ClinicalSuppression/quick-scaler.svg?style=for-the-badge
[license-url]: https://github.com/ClinicalSuppression/quick-scaler/blob/main/LICENSE
[CSharp-shield]: https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white
[CSharp-url]: https://learn.microsoft.com/dotnet/csharp/
[NET-shield]: https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white
[NET-url]: https://dotnet.microsoft.com/
