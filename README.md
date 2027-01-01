# MP Upnp Renderer 2.2.0.999 for MediaPortal 1.39

## Original project

- Original repository: https://code.google.com/archive/p/mp-upnp-renderer/
- Original author(s): hierl_w, Team MediaPortal
- Licence: No standalone licence file was found; the original source headers name Team MediaPortal / Mediaportal-Plugin-Team authors and all rights remain with them.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Port of the `UPNP Renderer` plugin (SourceForge `mp-plugins` / Google Code `mp-upnp-renderer`) to MediaPortal 1.39 / .NET 4.7.2.

## Status

| Item | Value |
|---|---|
| Version | 2.2.0.999 |
| Package | `MPUpnpRenderer-2.2.0.999.mpe1` (3 files, 136,193 bytes) |
| Target | AnyCPU, .NET 4.7.2, MediaPortal 1.39 |
| Build | 0 errors (1 unused-field warning) |
| Runtime | MediaPortal 1.39 x64 loads `UPNP_RendererPlugin.dll` and initializes window `45645698` |
| Skin | Titan `MyUPNP_Renderer.xml` included |
| MPE1 probe | Preflight PASS; install 3 / remove 3 / 0 leftovers, 1 empty directory |
| Extension GUID | `a8f75f92-e820-4d55-a56d-f032f3b5ddc0` |

## Changes from upstream

- Rebuilt from the MediaPortal GUI-window source revision (`UPNP Renderer`) instead of the older console-style trunk variant.
- `TargetFrameworkVersion` updated to v4.7.2; MediaPortal references point at the 1.39 client; `CompatibleVersion` set to `1.39.0.0`.
- Added minimal Titan skin file `MyUPNP_Renderer.xml` for window `45645698`.
- Package installs `UPNP_RendererPlugin.dll`, Intel `UPnP.dll`, and the Titan skin file.
