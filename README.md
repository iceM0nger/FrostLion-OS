<p align="center"><img src="screenshots/emblem.svg" width="120" alt="FrostLion OS emblem"></p>

<h1 align="center">FrostLion OS</h1>

<p align="center"><strong>An Arch-based desktop made of ice and glass, with gaming built in.</strong></p>

<p align="center"><img src="screenshots/desktop.webp" width="100%" alt="The FrostLion OS desktop: a white lion and a black wolf under the aurora, with a glass taskbar"></p>

<p align="center"><img src="screenshots/beta-sign.svg" width="100%" alt="Not released yet. Coming in beta: ISO, packages and source code will be released with the first public beta"></p>

> [!IMPORTANT]
> **FrostLion OS is in pre-alpha.** This page is information only: there is no ISO, no package and no source code here yet. Everything is released together when the project enters the **beta stage**. Watch this repository to hear about it.

## What it is

FrostLion OS rebuilds [wildOS](https://github.com/wildorigins/wildos), a Debian desktop, on **Arch Linux** and **CachyOS** packages. It keeps the tools and ideas that make wildOS good, and adds its own look, its own package manager and more for gamers.

It is made for desktop PCs, on Wayland, with KDE Plasma 6 underneath. Handhelds are not planned right now, but they are possible later, once FrostLion OS is in beta and feels stable.

### My golden rules for FrostLion

- Beauty must never cost usability.
- Performance must be measured.
- Every customization must have an escape route.
- Beginners should feel comfortable. Experts should feel unrestricted.
- Every component should feel like part of the same OS.
- Stability comes before release deadlines.

## Gallery

### Clear glass, dark and light

<table>
<tr>
<td width="50%"><img src="screenshots/start-menu.webp" alt="Start menu in dark glass"><br><sub>Start menu, dark</sub></td>
<td width="50%"><img src="screenshots/start-menu-light.webp" alt="Start menu in light glass over OS Administration"><br><sub>Start menu, light, over another glass window</sub></td>
</tr>
<tr>
<td><img src="screenshots/files.webp" alt="Dolphin file manager in dark glass"><br><sub>Files, dark</sub></td>
<td><img src="screenshots/files-light.webp" alt="Dolphin file manager in light glass"><br><sub>Files, light</sub></td>
</tr>
</table>

### One place for every setting

<table>
<tr>
<td width="50%"><img src="screenshots/os-administration.webp" alt="OS Administration, display page"><br><sub>OS Administration: displays</sub></td>
<td width="50%"><img src="screenshots/personalization-light.webp" alt="OS Administration, personalization page in light mode"><br><sub>Personalization, light</sub></td>
</tr>
<tr>
<td><img src="screenshots/gaming.webp" alt="OS Administration, gaming page"><br><sub>Gaming</sub></td>
<td><img src="screenshots/sign-in.webp" alt="Sign-in screen with a frosted card"><br><sub>Sign-in screen</sub></td>
</tr>
</table>

### Apps feel at home

<table>
<tr>
<td width="50%"><img src="screenshots/terminal.webp" alt="Ghostty terminal with fastfetch on glass"><br><sub>Ghostty, zsh and fastfetch</sub></td>
<td width="50%"><img src="screenshots/protonplus.webp" alt="ProtonPlus on glass"><br><sub>ProtonPlus, for Proton versions</sub></td>
</tr>
<tr>
<td><img src="screenshots/virshadmin.webp" alt="ViRSHadmin in dark glass"><br><sub>ViRSHadmin, for virtual machines</sub></td>
<td><img src="screenshots/virshadmin-light.webp" alt="ViRSHadmin in light glass"><br><sub>The same app in light mode</sub></td>
</tr>
<tr>
<td><img src="screenshots/faugus.webp" alt="Faugus Launcher on glass"><br><sub>Faugus Launcher, for games outside Steam</sub></td>
<td><img src="screenshots/mission-center.webp" alt="Mission Center on glass"><br><sub>Mission Center</sub></td>
</tr>
</table>

<sub>All pictures are real screenshots of the pre-alpha, taken in a virtual machine.</sub>

## The FrostLion Crown

Designed by iceM0nger and Snippy: the window buttons sit together in one ice-edged glass capsule in the middle of the title bar.

| Button | What it does |
|---|---|
| 💧 Drop | turns the window's glass on (filled) or off (outlined), and remembers it for each app |
| − Line | minimize |
| ◇ Diamond | maximize and restore |
| × Cross | close |

Apps that draw their own title bar have the capsule on the right, without the drop. There, `Meta`+`Alt`+`A` switches the glass.

## What works today

**Look and feel**
- Clear glass on the taskbar, Start menu, pop-ups, FrostLion's own apps, KDE apps and most GTK apps
- Dark and light mode, from the sign-in screen to the apps
- An animated lion boot screen, and a matching boot menu, sign-in screen and lock screen
- FrostLion Task Manager on the taskbar, with animated icons you can tune for each app
- Three sessions to choose from: FrostLion OS, standard KDE Plasma, and LabWC (Tessel)

**Gaming**
- Steam, Wine, Faugus Launcher, ProtonPlus and Protontricks installed
- [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher) built in: double-click a Windows `.exe` or `.msi` and it runs with Proton, without Steam
- GameMode, gamescope, MangoHud and GOverlay installed
- NVIDIA's open driver and Mesa for AMD and Intel on the live disc
- LACT and CoreCtrl for graphics card settings, and OBS Studio with game capture

**System**
- [pala](https://github.com/iceM0nger/pala), a friendly package manager in front of pacman, which checks AUR packages for known malware before building them
- OS Administration: updates, drivers, apps, accounts, storage, recovery and more in one app
- Restore points before every update, in the boot menu too, with your home folder left alone
- CachyOS kernel, plus a long-term kernel as a second boot entry
- A graphical installer for UEFI and BIOS, with optional disk encryption and no internet needed
- [ViRSHadmin](https://github.com/iceM0nger/ViRSHadmin) with QEMU/KVM, Distrobox and Podman ready to use
- Flatpak with Flathub, and printing that finds network printers

## What is coming

- **Game Mode**: a session that starts straight into Steam, and tuning that switches on with a game
- **Windows mode**: Windows apps in ordinary windows on the desktop
- **More wildOS apps** moved to Arch
- **Glass settings** in OS Administration: strength, and a list of apps
- **More real hardware testing**: so far all testing is in virtual machines, one of them running on a real NVIDIA RTX card

## Road to beta

| Step | Status |
|---|---|
| Boots to a desktop | ✅ |
| Core apps run | ✅ |
| Installs to disk, with restore points | ✅ |
| OS Administration manages the whole system | ✅ |
| FrostLion's own look | ✅ |
| Glass everywhere | 🔵 in progress |
| Gaming | 🔵 in progress |
| Windows mode | 🔵 in progress |
| All apps moved over | ⚪ next |
| **Public beta: ISO, packages and source code** | ❄️ **the big day** |

There is no date yet. It comes out when it is ready.

## Changelog

The story so far is in **[CHANGELOG.md](CHANGELOG.md)**.

## Contributors

<table align="center">
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/iceM0nger"><img src="https://github.com/iceM0nger.png?size=240" width="120" alt="iceM0nger's avatar"></a><br>
      <strong><a href="https://github.com/iceM0nger">iceM0nger</a></strong><br>
      Creator of FrostLion OS<br>
      <sub>Ideas, design direction, artwork and testing on real hardware</sub>
    </td>
    <td align="center" width="33%">
      <img src="avatars/claude.webp" width="120" alt="Claude's avatar: an orange burst of ice crystals"><br>
      <strong>Claude</strong><br>
      AI developer, by Anthropic<br>
      <sub>Code, packages, the ISO and testing in virtual machines</sub>
    </td>
    <td align="center" width="33%">
      <img src="avatars/snippy.webp" width="120" alt="Snippy's avatar: a smiling ice fox"><br>
      <strong>Snippy</strong><br>
      AI designer, ChatGPT by OpenAI<br>
      <sub>Artwork, animated icons, the taskbar and the FrostLion Crown concept</sub>
    </td>
  </tr>
</table>

## Thanks

### ❄️ A special thank-you to GloriousEggroll

**[GloriousEggroll](https://github.com/GloriousEggroll)**, thank you! The blur in your **[Tessel](https://github.com/GloriousEggroll/tessel-desktop)** desktop is the most beautiful acrylic glass we have seen. It showed us what Frosty's glass should look like, and Tessel itself is here as our second desktop.

And thank you for **[Proton-GE](https://github.com/GloriousEggroll/proton-ge-custom)** and your work on **[umu-launcher](https://github.com/Open-Wine-Components/umu-launcher)**, which help so many of us play our games on Linux.

### Thank you to everyone Frosty is built on

- **[wildOS](https://github.com/wildorigins/wildos)** by wildorigins: the project this one is built from. Its desktop, apps, tools and ideas are where Frosty began. FrostLion OS is a separate, unofficial project, so please don't report its problems to wildOS.
- **[Arch Linux](https://archlinux.org)** and its packagers, the AUR maintainers and the Arch Wiki writers
- **[CachyOS](https://cachyos.org)** and its team: the kernel, the fast packages and their version of the installer
- **[KDE](https://kde.org)** for Plasma, KWin and many of the apps
- **[Better Blur DX](https://github.com/xarblu/kwin-effects-better-blur-dx)** by xarblu, continuing taj-ny's Better Blur: the engine behind our glass
- **[Kvantum](https://github.com/tsujan/Kvantum)** by tsujan, and the **[Fluent icons](https://github.com/vinceliuice/Fluent-icon-theme)** by vinceliuice
- **[Valve](https://store.steampowered.com/linux)** for Steam, Proton and gamescope, and the **[Wine](https://www.winehq.org)** project
- **[Faugus Launcher](https://github.com/Faugus/faugus-launcher)** by Faugus, **[ProtonPlus](https://github.com/Vysp3r/ProtonPlus)** by Vysp3r, **[MangoHud](https://github.com/flightlessmango/MangoHud)** and Feral Interactive's GameMode
- **[Ghostty](https://ghostty.org)** by Mitchell Hashimoto, **[Powerlevel10k](https://github.com/romkatv/powerlevel10k)** by Roman Perepelitsa, and **[Zen Browser](https://zen-browser.app)** and its team
- **[Calamares](https://calamares.io)** the installer, **[Limine](https://limine-bootloader.org)** the boot loader, and **[Snapper](http://snapper.io)** for restore points
- **[LACT](https://github.com/ilya-zlobintsev/LACT)** by Ilya Zlobintsev, **[Mission Center](https://missioncenter.io)**, **[OBS Studio](https://obsproject.com)** and the makers of every other app on board

The complete list of credits and licences comes with the source code. If we've left you out, that's a mistake: tell us and we'll add you.

## Licence

The source code will be released under **GPL-3.0-or-later**, the same as wildOS. FrostLion's own artwork is **CC BY-SA 4.0**, credited to "iceM0nger / FrostLion OS". Apps in the screenshots belong to their authors.

<p align="center">Made by <strong>iceM0nger</strong> with <strong>Claude</strong> and <strong>Snippy</strong> (ChatGPT) 🦁❄️</p>
