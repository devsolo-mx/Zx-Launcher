<div align="center">

<img src="assets/readme/logo.jpg" alt="ZX Launcher" width="140">

# ZX Launcher

**Minecraft: Java Edition on Android — fast, modern, and powered by two engines.**

<br>

<img src="https://img.shields.io/badge/Android-5.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android 5.0+">
&nbsp;
<img src="https://img.shields.io/badge/License-LGPL--3.0%20%2B%20MIT-6e7681?style=for-the-badge" alt="License">

<br><br>

<a href="https://discord.gg/QAdHK47f9U"><img src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>

<br><br>

</div>

---

## What is ZX Launcher?

ZX Launcher lets you play **Minecraft: Java Edition** on your Android phone or tablet — from the
earliest alpha versions to newer **26.x** snapshots, with Forge, Fabric, NeoForge, Quilt, OptiFine,
shaders, resource packs and modpacks from Modrinth and CurseForge.

Version **1.6** introduces a second game engine written in Rust, a built-in friends system, one-tap
multiplayer hosting and voice chat — all inside the launcher.

> You need your own Minecraft: Java Edition account to play online. ZX Launcher is not affiliated
> with Mojang Studios or Microsoft and ships none of their code or assets.

---

## What's new in 1.6

### ZX Rust Edition — a second engine

**ZX Rust Edition** (displayed in the app as **ZX Engine**) is a Minecraft Java 26.3 client rewritten
in Rust and rendered with Vulkan. It does not require a Java runtime and is designed to reduce memory
overhead and startup time compared with the Java engine.

- Choose an engine when creating a profile: **Java engine** or **ZX Rust Edition**.
- Shared launcher controls, cursor, keyboard and settings across both engines.
- Sandboxed `.hmod` mods, shaders and resource packs, plus a built-in mod browser.
- Custom title screen, loading screen and in-game menu with your 3D skin.
- Android 9+ · 64-bit (arm64).
- Engine source and license: [ZX Rust Edition source](https://github.com/craftstudioteam/cs-rust-edition-) (MIT; upstream attribution retained).

### Friends

A friends system available in the launcher and in-game.

- Create a free ZX username and password (only needed for friends; a local account is enough to play).
- Friend requests, online status, direct messages and notifications.
- **World invites:** when a friend hosts a world, you receive a *Join World* card. Tap it to install
  the required version, launch the game and join automatically.
- Skin sharing between friends; chat bubbles above players in ZX Rust Edition.
- The launcher and engine each have their own friends panel.

### Multiplayer — host from your phone

- **Host a world** with one tap. Your singleplayer world becomes a public server through the free
  **e4mc** relay — no port forwarding, VPN or PC required.
- Works in both engines; the host can view the guest list and kick guests.
- Join a friend's hosted world from an invite, or share the address.
- Hosted-world server icon and Discord Rich Presence showing the server you are playing on.

### Built-in Voice Chat

- Push-to-talk and open-mic voice chat inside the game.
- Password-protected **voice groups** with invites and per-player mute.

### Everything else in 1.6

| Area | What changed |
|:--|:--|
| **Renderers** | CSGE renderer (a MobileGlues build with 26.3 shader fixes) alongside Holy GL4ES, LTW, MobileGlues, Zink and Virgl. Per-renderer icons and a redesigned renderer picker. |
| **Cursor** | Custom in-game pointer: choose an image, click point and size for both engines. |
| **Controls** | ZX Control System on both engines; keybinds page; cursor behaviour similar to PojavLauncher. |
| **Accounts** | Local accounts by default; Microsoft, Ely.by and custom Yggdrasil servers (authlib-injector) with one-field “Add auth server”. Animated account creation, Steve as default skin and skin editor. |
| **Profiles** | Profile creation with engine choice and loader versions; Horizon installation in the same flow; profile editing with “Open folder”, per-profile icons and home shortcuts. |
| **Content** | Mod, modpack, shader and resource-pack browser (Modrinth + CurseForge), OptiFine profiles, recommended-mod card and native mods pipeline for ZX Rust Edition. |
| **Play** | Download status only when a download is active, launch animation, automatic download and start, and crash post-mortem with fixes. |
| **Play Time & Discord** | Play Time tracking for both engines. Discord Rich Presence for home, launching, menu, world, LAN or server, with optional link/unlink. |
| **Settings** | Settings hub with consistent cards, redesigned sub-pages, Storage settings and Updates page. |
| **Languages** | English, Hinglish, Hindi and additional languages. |
| **Polish** | Dark design system, animations, first-launch terms and tutorial, About page with credits and licenses. |

---

## Screenshots

Add your screenshots to `assets/readme/screenshots/` and update the paths below when they are ready.

| Home | Create profile |
|:--:|:--:|
| `assets/readme/screenshots/home.png` | `assets/readme/screenshots/create-profile.png` |

| Friends | Host a world |
|:--:|:--:|
| `assets/readme/screenshots/friends.png` | `assets/readme/screenshots/multiplayer.png` |

| ZX Rust Edition in game | Settings |
|:--:|:--:|
| `assets/readme/screenshots/zx-rust-edition.png` | `assets/readme/screenshots/settings.png` |

---

## Install

The public download link is currently unavailable. Add your official APK release link here when it is ready.

1. Download the ZX Launcher APK from the official release page.
2. Allow installs from your browser or file manager if Android asks.
3. Open the launcher, accept the terms, add an account (local is fine) and press **PLAY**.

**Requirements**

| | Java engine | ZX Rust Edition |
|:--|:--|:--|
| Android | 5.0+ | 9.0+ |
| CPU | arm64, arm32, x86_64 | arm64 |
| RAM | 2 GB (4 GB recommended for mods / 1.17+) | 2 GB |
| Storage | ~1 GB + game files | ~300 MB + game files |

---

## Compatibility

- **Game versions:** rd-132211 → 26.x snapshots (Java engine); 26.3 (ZX Rust Edition).
- **Mod loaders (Java engine):** Forge, NeoForge, Fabric, Quilt and OptiFine.
- **ZX Rust Edition** runs sandboxed `.hmod` mods only — Fabric, Forge and NeoForge Java mods do **not** run on it.
- **Servers:** Java Edition servers; hosted worlds via e4mc. Some servers may restrict third-party clients, so check their rules before joining.

---

## Community & Support

- **Discord:** <https://discord.gg/QAdHK47f9U> — support, announcements and community
- **GitHub Issues:** Enable the repository issue tracker and link it here when ready.

---

## License and credits

The Java launcher is distributed under the **GNU LGPL v3** and is based on the
[PojavLauncher](https://github.com/PojavLauncherTeam/PojavLauncher) family and
[Amethyst](https://github.com/AngelAuraMC/Amethyst-Android).

**ZX Rust Edition** is described as **MIT** licensed and is derived from
[Horizon](https://github.com/horizon-rust/horizon) by Ludovic Marie and the Horizon contributors,
and [Horizon Android](https://github.com/Vasysik/horizon-android) by Vasysik. The original upstream
source link is retained for attribution: [craftstudioteam/cs-rust-edition-](https://github.com/craftstudioteam/cs-rust-edition-).

Every bundled component, author and license should be listed in the app under
**About › Legal › Open source notices**, and in the repository's `NOTICE` / `assets/licenses`
files. Components named in the original project information include OpenJDK (GPL-2.0+CE),
LWJGL (BSD-3), GLFW / SDL3 (zlib), Holy GL4ES, Mesa/Zink (MIT), LTW (LGPL-3),
MobileGlues / CSGE (LGPL-2.1), wgpu, winit, e4mc (MIT/Apache-2.0) and authlib-injector
(AGPL-3, separate program).

Minecraft is a trademark of Mojang Synergies AB / Microsoft. ZX Launcher is an independent,
unofficial project and is not affiliated with Mojang Studios or Microsoft. Review all upstream
licenses and notices before publishing a build.

<div align="center">
<br>
<sub>Made for the Minecraft: Java Edition community.</sub>
</div>
