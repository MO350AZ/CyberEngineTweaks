# Cyber Engine Tweaks (Arabic RTL Fork)

[![Patreon](https://img.shields.io/badge/Patreon-donate-purple.svg)](https://www.patreon.com/tiltedphoques) [![Discord](https://img.shields.io/discord/717692382849663036.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://discord.gg/Epkq79kd96)

* Bitcoin: bc1q0neujk5e8v8sc3934ajn8z8zav7hl6557fjj54
* Bitcoin Cash: qps5ze9p8fxmu4rszyxwy3g0ctlmrhvc3uqq0fzsnl
* Dogecoin: DMoReR33D87D6rYeUkyQb2BsEHJTqfBFva
* Ethereum: 0x7Cd23BE1C507Da85ABF0B05c7A3C03e6d3d0233B

## What's this?

**Cyber Engine Tweaks** is a framework giving modders a way to script mods using [Lua](https://www.lua.org/) with access to all the internal scripting features.
It also comes with a [Dear ImGui](https://github.com/ocornut/imgui/tree/v1.82) to provide GUI for different mods you are using, along with console and TweakDB editor for more advanced usage.
It also adds some patches for quality of life, all of which can be enabled/disabled through the settings menu or config files (requires game restart to apply).

Cyber Engine Tweaks tracks the current release of Cyberpunk 2077 closely.
The current release of CET is available from the official releases page:
[![All Releases](https://img.shields.io/github/downloads/maximegmd/CyberEngineTweaks/total)](https://github.com/maximegmd/CyberEngineTweaks/releases).

---

## Fork Features

This fork adds native **Arabic (RTL)** text rendering support for Lua mods and CET's ImGui overlay, along with an optional **Settings → Font** language selector with live font reloading.

### Features

- Native Arabic right-to-left (RTL) rendering.
- Automatic bidirectional (BiDi) text processing and Arabic contextual shaping via **FriBidi**.
- Bundled **Noto Sans Arabic** font support.
- Hidden ImGui IDs (`##` / `###`) remain fully compatible.
- Works automatically with Lua mods without requiring changes to the mods themselves.
- **Language Selector UI (optional branch):** Choose the font/character set directly from `Settings → Font` with safe DX12 live font reloading (no game restart required).

### Fork Branches

| Branch | Purpose |
| :----- | :------ |
| `arabic-rtl-support` | Clean Arabic RTL support branch for upstream PR #1059 (Cyberpunk 2077 2.50). |
| `feat/arabic-with-language-ui-250` | Arabic RTL + `Settings → Font` language selector & live font reload (Cyberpunk 2077 2.50). |
| `local-play-231-fixed` | Personal/local build with Arabic RTL + language selector for Cyberpunk 2077 2.31. |

### Credits

- Arabic RTL & Language UI implementation: [Moaz Emad](https://github.com/MO350AZ)
- [FriBidi](https://github.com/fribidi/fribidi)
- [Noto Sans Arabic](https://fonts.google.com/noto/specimen/Noto+Sans+Arabic)

---

### Current patches

| Patch | Description |
| :------------- | :------------------------------ |
| AMD SMT | For AMD CPUs that did not get a performance boost after CDPR's patch |
| Remove pedestrians and traffic | Removes most of the pedestrians and traffic |
| Disable Async Compute | Disables async compute, this can give a boost on older GPUs (Nvidia 10xx series for example) |
| Disable Temporal Antialiasing | Disables antialiasing, not recommended but you do what you want! |
| Skip start menu | Skips the menu asking you to press space bar to continue (Breaching...) |
| Suppress Intro Movies | Disables logos played at the beginning |
| Disable Vignette | Disables vignetting along screen borders |
| Disable Boundary Teleport | Allows players to access out-of-bounds locations |
| Disable Windows 7 VSync | Disables VSync on Windows 7 to bypass the 60 FPS limit |

### Current mod development options

| Development | Description |
| :------------- | :------------------------------ |
| Draw ImGui Diagnostics Window | Toggles drawing of internal ImGui diagnostics window to show what is going on behind the scenes (good for mod debugging) |
| Remove Dead Bindings | Removes bindings for mods that were not loaded |
| Enable ImGui Assertions | Enables all ImGui assertions (use this option to check mods for errors before shipping!) |
| Debug Menu | Enables the debug menus in game |
| Dump Game Options | Dumps all game options into main log file |

## Usage and configuration

You first need to install [RED4ext](https://github.com/WopsS/RED4ext).

[Read the wiki](https://wiki.redmodding.org/cyber-engine-tweaks/)

[Official mod examples](https://github.com/WolvenKit/cet-examples)

[Usage with Proton](https://wiki.redmodding.org/cyber-engine-tweaks/getting-started/installing/untitled)

## Contributing

If you wish to contribute to the main repo, try to follow the coding style in the code, otherwise not much to say, don't use code that is not yours unless the license is compatible with the project license.

As for the wiki, please ask on discord for write permissions.
