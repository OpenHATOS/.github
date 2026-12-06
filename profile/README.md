<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/OpenHATOS/.github/main/profile/assets/header-dark.svg">
  <img alt="HATOS: Rust kernel and userspace from EL1 to Iced" src="https://raw.githubusercontent.com/OpenHATOS/.github/main/profile/assets/header.svg" width="100%">
</picture>

[![CI](https://github.com/kerryhatcher/hatos/actions/workflows/ci.yml/badge.svg)](https://github.com/kerryhatcher/hatos/actions/workflows/ci.yml)
![Rust 1.100, edition 2024](https://img.shields.io/badge/rust-1.100%20%7C%20edition%202024-orange.svg)
![First board: Raspberry Pi 3 B, verified in QEMU and on hardware](https://img.shields.io/badge/first%20board-Pi%203%20B%20%2B%20QEMU-brightgreen.svg)

**HATOS** (the HATcher Operating System) is a general-purpose operating system written in Rust, from the bare-metal kernel up through PID 1, a custom Wayland compositor, and a multi-app Iced GUI. It started on the Raspberry Pi 3 B, its first supported board; more hardware is planned.

<p align="center">
  <img src="https://raw.githubusercontent.com/OpenHATOS/.github/main/profile/assets/screenshot-launcher.png" alt="The HATOS app launcher showing six apps" width="48%">
  <img src="https://raw.githubusercontent.com/OpenHATOS/.github/main/profile/assets/screenshot-monitor.png" alt="System Monitor with live temperature, CPU, RAM and filesystem gauges" width="48%">
</p>

## ✨ Features

- **🦀 Rust from EL1 to GUI**: a bare-metal AArch64 kernel, PID 1, compositor, UI, SSH, and shell
- **🔁 A swappable kernel**: the Rust kernel is the default, and one variable switches back to Linux
- **🖥️ Verified on real hardware**: HDMI, USB HID, Ethernet, Wi-Fi, audio, microSD, and 1080p H.264
- **🔒 A C-free guest**: a CI check keeps C builds out of the HATOS guest crates
- **🪟 A custom Wayland compositor**: fullscreen apps with shared buffers and damage-based drawing

## 📑 Contents

- [Features](#-features)
- [Quick start](#-quick-start)
- [Installation](#-installation)
- [Usage](#-usage)
- [Why HATOS](#-why-hatos)
- [Documentation](#-documentation)
- [Contributing](#-contributing)
- [Acknowledgements](#-acknowledgements)
- [License](#-license)

## 🚀 Quick start

You need Fedora (or similar), [rustup](https://rustup.rs), and the host tools listed in the [project README](https://github.com/kerryhatcher/hatos#-installation).

```sh
git clone https://github.com/kerryhatcher/hatos.git
cd hatos
just gui
```

`just gui` builds the Rust kernel and the ARM64 apps, then runs them in a window on QEMU's emulated Raspberry Pi 3 B, the first supported board.

## 📦 Installation

Install Rust with [rustup](https://rustup.rs). The repository pins Rust 1.100.0 and the `aarch64` targets for you. On Fedora, install the host tools:

```sh
sudo dnf install just make gcc clang qemu-system-aarch64 python3
```

The project README lists the full package set. Fedora is the only tested host.

## 🕹️ Usage

```sh
just build   # build the Rust kernel and update the SD image
just run     # build and start the headless serial shell
just check   # run the userspace and kernel checks
just smoke   # verify headless boot with PID 1, 4 CPUs, and a shell
```

## 💡 Why HATOS

Most small systems carry a large C kernel and a C userspace. HATOS asks how small and clean a graphical OS can be when every layer is Rust.

The Rust kernel speaks the Linux AArch64 ABI, so the same musl binaries run on the Rust kernel or on upstream Linux. You can compare them side by side.

<details>
<summary><b>📋 Project status</b></summary>

HATOS runs on one board today. Support for more hardware is planned.

| Target | Status |
| --- | --- |
| QEMU `raspi3b` | Verified by scripted smoke tests |
| Raspberry Pi 3 B Rev 1.2 | Verified on a physical bench |

</details>

## 📚 Documentation

| Need | Go to |
| --- | --- |
| Source, issues, and releases | [kerryhatcher/hatos](https://github.com/kerryhatcher/hatos) |
| Guides and architecture notes | [docs/](https://github.com/kerryhatcher/hatos/tree/main/docs) |
| Engineering journal (archived 2026-12-06) | [worklog.md in git history](https://github.com/kerryhatcher/hatos/blob/55b2ff2f56a97914274af3be13a9e4ee0b513d12/worklog.md) |

## 🤝 Contributing

Open an issue or a pull request on [kerryhatcher/hatos](https://github.com/kerryhatcher/hatos). Run `just check` and the matching QEMU smoke test before you send a change.

## 🙏 Acknowledgements

HATOS builds on [Rust](https://www.rust-lang.org), [Iced](https://iced.rs), [musl](https://musl.libc.org), [QEMU](https://www.qemu.org), and the Raspberry Pi community.

## 📄 License

The kernel is GPL-2.0-or-later. Userspace is MIT OR Apache-2.0. See the [project README](https://github.com/kerryhatcher/hatos#-license) for details.
