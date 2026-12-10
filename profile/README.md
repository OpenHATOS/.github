# OpenHATOS

OpenHATOS builds **HATOS**, a Rust operating system, and open-source software for device management, privacy, weather monitoring, and development. The Raspberry Pi 3 B is the first board verified on hardware. x86-64 development now runs in virtual machines, and Zorva has its first Fedora release.

## HATOS

[HATOS](https://github.com/OpenHATOS/hatos) (the HATcher Operating System) combines a Linux-ABI Rust kernel, its own PID 1 and service manager, and an Iced desktop on a custom Wayland compositor. On the Raspberry Pi 3 B, the AArch64 Rust kernel is the default and upstream Linux is available as a fallback.

<p align="center">
  <img src="https://raw.githubusercontent.com/OpenHATOS/.github/main/profile/assets/screenshot-launcher.png" alt="HATOS Iced desktop showing the app launcher" width="48%">
  <img src="https://raw.githubusercontent.com/OpenHATOS/.github/main/profile/assets/screenshot-monitor.png" alt="HATOS System Monitor showing temperature, CPU, memory and storage" width="48%">
</p>

| Target | Where it stands |
| --- | --- |
| **Raspberry Pi 3 B and QEMU `raspi3b`** | The first hardware target and the quickest way to try the desktop from source. The physical bench has also verified signed A/B updates, trial confirmation, and watchdog rollback. [Quick start](https://github.com/OpenHATOS/hatos#-quick-start) · [Pi update guide](https://github.com/OpenHATOS/hatos/wiki/Pi-3-B-System-Updates) |
| **x86-64 in QEMU/KVM** | HATOS userspace and its desktop run with both kernel paths. An optional COSMIC session on the experimental Rust kernel has verified graphical login and a save/readback test in COSMIC Text Editor. [x86-64 bring-up](https://github.com/OpenHATOS/hatos/wiki/x86-64-Port) · [COSMIC VM results](https://github.com/OpenHATOS/hatos/wiki/COSMIC-on-Ryzen#rust-kernel-cosmic-vm-result) |
| **Physical x86-64 and Sonim XP8** | Native x86-64 graphics and desktop qualification are tracked for a Ryzen bench. The Sonim XP8 handheld port is at the research and virtual bring-up stage. [Ryzen qualification](https://github.com/OpenHATOS/hatos/issues/358) · [Sonim XP8 plan](https://github.com/OpenHATOS/hatos/wiki/Sonim-XP8-Port) |

### HATOS roadmap

- **Make the base system reliable.** Improve kernel robustness, Linux ABI and POSIX coverage, and repeatable signed-update qualification across QEMU and the Pi bench. [Milestones](https://github.com/OpenHATOS/hatos/milestones) · [A/B release qualification](https://github.com/OpenHATOS/hatos/issues/318)
- **Make the desktop usable on more hardware.** Stabilize COSMIC sessions and qualify the core apps in the VM, then validate native graphics and apps on Ryzen. Continue Wayland standards and accessibility work. [COSMIC tracking issue](https://github.com/OpenHATOS/hatos/issues/350) · [Desktop standards](https://github.com/OpenHATOS/hatos/milestone/11) · [Accessibility](https://github.com/OpenHATOS/hatos/milestone/12)
- **Expand what can run on HATOS.** Packaging experiments inform the proposed Hat Rack app manager. Separate milestones track Linux binary compatibility, sandboxing and containers, virtualization, and Windows compatibility. [Hat Rack RFC](https://github.com/OpenHATOS/hatos/wiki/Hat-Rack-RFC) · [HATOS Roadmap project](https://github.com/orgs/OpenHATOS/projects/2)

## Device management and browser

| Project | Where it stands and what’s next |
| --- | --- |
| **[Zorva](https://github.com/OpenHATOS/zorva)** | A self-hosted suite for device management, endpoint protection, and private mesh networking. The first release provides Fedora 45 x86-64 agent and server RPMs, tested together in Fedora VMs. Open milestones cover security check packs, endpoint posture, fleet policy and access controls. [Fedora release](https://github.com/OpenHATOS/zorva/releases/tag/v0.1.0) · [Admin guide](https://openhatos.github.io/zorva/) · [Milestones](https://github.com/OpenHATOS/zorva/milestones) |
| **[MDM](https://github.com/OpenHATOS/mdm) and [EEP](https://github.com/OpenHATOS/EEP)** | The source projects for Zorva’s Fedora device management and endpoint protection. Their repositories retain the original research, design decisions and backlogs while the migration continues in Zorva. [Migration RFC and test evidence](https://github.com/OpenHATOS/zorva/wiki/RFC-0001-Unify-MDM-and-EEP-into-Zorva) |
| **[ECHeeweb](https://github.com/OpenHATOS/ECHeeweb)** | A privacy-focused Rust browser with HATOS as its first target and optional local Zorva integration in the design. The repository has a bootstrap binary and design docs. Engine feasibility, HATOS platform gaps and automation design are open work. [Design wiki](https://github.com/OpenHATOS/ECHeeweb/wiki) · [Issues](https://github.com/OpenHATOS/ECHeeweb/issues) |

## Applications and tools

| Repository | Where it stands |
| --- | --- |
| **[rustywx](https://github.com/OpenHATOS/rustywx)** | Desktop weather app with live NEXRAD radar, weather alerts, tropical guidance, and local forecasts. Version 0.11.0 has a Windows download. Release coverage across platforms and desktop accessibility are tracked work. [Releases](https://github.com/OpenHATOS/rustywx/releases) · [Milestones](https://github.com/OpenHATOS/rustywx/milestones) |
| **[hatvert](https://github.com/OpenHATOS/hatvert)** | Early VM manager with a macOS path for creating and booting Fedora VMs. Local and remote management across hypervisors is the broader design. |
| **[o2man](https://github.com/OpenHATOS/o2man)** | CLI and desktop tools for OpenObserve administration, plus a read-only MCP server for querying logs, metrics, and traces. |
| **[tuido](https://github.com/OpenHATOS/tuido)** | Terminal task list organized by Git repository and branch. The wiki records a local MVP with CLI, TUI, and MCP interfaces. The public main branch currently contains the project stub. [tuido roadmap](https://github.com/OpenHATOS/tuido/wiki/Roadmap) |

## HATOS supporting repositories

| Repository | Where it stands |
| --- | --- |
| **[website](https://github.com/OpenHATOS/website)** | The Astro source for [openhatos.org](https://www.openhatos.org/), currently a landing page. Documentation, downloads, and an engineering blog are planned. |
| **[imager](https://github.com/OpenHATOS/imager)** | Reserved for standalone boot-media tooling. The current CLI and image-building code live in HATOS. A desktop imager and an x86-64 installer are planned. [Imager design](https://github.com/OpenHATOS/hatos/blob/main/docs/imager-design.md) · [Installer research](https://github.com/OpenHATOS/hatos/wiki/x86-64-USB-Installer) |
| **[bench](https://github.com/OpenHATOS/bench)** | Reserved for hardware-test firmware, fixtures, and scripts. The current test tools live in [HATOS](https://github.com/OpenHATOS/hatos/tree/main/tools). |
| **[infra](https://github.com/OpenHATOS/infra)** | Repository stub for hosting and release infrastructure. The Pi signed-update demo channel is already live. The infrastructure repo describes the proposed broader release services. [Pi demo channel](https://updates.openhatos.org/channels/demo/rpi3b/ab1.json) |
| **[.github](https://github.com/OpenHATOS/.github)** | This profile and the original [organization and release proposal](https://github.com/OpenHATOS/.github/blob/main/proposals/0001-org-structure.md). |

## Contribute

To try HATOS, follow the [build and QEMU quick start](https://github.com/OpenHATOS/hatos#-quick-start). For implementation notes and test results, see the [repository docs](https://github.com/OpenHATOS/hatos/tree/main/docs) and [HATOS wiki](https://github.com/OpenHATOS/hatos/wiki).

Report bugs and propose changes in the relevant repository. For HATOS work, start with the [roadmap board](https://github.com/orgs/OpenHATOS/projects/2) and use the linked issue to coordinate substantial changes. Milestones and issues carry the current scope and acceptance criteria.
