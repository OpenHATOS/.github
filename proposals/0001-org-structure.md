# Proposal 0001: OpenHATOS organization, repositories and releases

- **Status:** Draft. Nothing has moved yet.
- **Date:** 2026-12-06
- **Scope:** How to organize `github.com/openhatos`, its repositories, release
  hosting on `openhatos.org`, versioning, update delivery, planning and
  contributor policy. The source still lives in
  [kerryhatcher/hatos](https://github.com/kerryhatcher/hatos) until the move.

## Summary

HATOS is a general-purpose operating system. The Raspberry Pi 3 B is its first
supported board, so some details below (SD cards, the A/B slot layout,
Raspberry Pi Imager) describe that board. Design each piece so other boards
can be added.


Keep the operating system in one main repository. Give each separate product
(website, imager, bench hardware, infrastructure) its own repository. Do not
store built packages, OS updates or SD images in git. CI attaches them to
GitHub Releases and publishes them to Cloudflare R2 behind `openhatos.org`
subdomains.

```text
GitHub: openhatos/*          Release pipeline                 openhatos.org
-------------------          ----------------                 -------------
hatos   (OS monorepo) ─┐     tag + GitHub Release  ─┐         openhatos.org          site, docs, blog
imager  (GUI + CLI)   ─┼──>  sign (TUF, GPG,        ├──>      updates.openhatos.org  TUF repo, devices poll
website (Astro)       ─┤     build provenance)      │         images.openhatos.org   SD images + os_list JSON
bench   (firmware)    ─┤     publish job to R2     ─┘         pkgs.openhatos.org     apt + dnf repos
infra   (Cloudflare)  ─┘     site build pulls hatos/docs
.github (this repo)
```

## Decisions from the owner (2026-12-06)

1. **Imager:** a new desktop app and a new CLI.
2. **Contributors:** there is some outside interest. Set up for contributors now.
3. **Versions:** the kernel follows the Linux example. Userspace can use a
   different scheme. The distro release is date-based, like Ubuntu.
4. **Agent files:** undecided. Research best practice and vendor
   recommendations (findings below).
5. **Updates:** devices check for updates themselves, like any mainline Linux
   distribution.

## 1. Monorepo or many repositories

### Findings

- The choice is mostly about people and release flow, not tooling (Nx).
  Thoughtworks names access control as a monorepo weak point, and CI as harder
  once one repository holds several sub-projects. A multi-repo setup costs
  extra CI pipelines and duplicated tooling (Nx).
- Comparable projects split by product, not by crate. The Asahi Linux org keeps
  m1n1, U-Boot, the kernel and docs in separate repositories. Raspberry Pi
  splits the kernel, firmware, bootloader and imager, and keeps `pi-gen` in a
  second org (RPi-Distro). Redox OS goes further, with a repository per
  component and a separate build-system repository.

### Criteria for HATOS: split only when one of these is true

| Test | Keep together when | Split when |
| --- | --- | --- |
| Release unit | Parts ship in one image and one version | A part has its own users and version (imager, website) |
| Atomic change | One change touches kernel ABI, init and tests in one PR | Parts meet at a stable, versioned interface (update manifest, os_list JSON) |
| Toolchain | Same Cargo workspace, musl target and `just check` | Node/Astro, desktop GUI targets, firmware, Cloudflare config |
| Access | The same maintainers review everything | Others should edit content or infra without OS merge rights |
| CI gates | Changes need the QEMU, SonarCloud and CodeRabbit gates | A website typo should not wait for kernel checks |

HATOS already relies on the first two: `AGENTS.md` requires docs in the same
commit as code, and the Rust kernel, `hatos-init` and the smoke tests change
together.

### Options

**A. One big monorepo.** Everything, including website and imager, in
`openhatos/hatos`. One tracker and one set of gates, and docs always sit next
to code. But every website or imager PR waits for the OS gates unless path
filters are kept correct, CI mixes Rust, Node and desktop packaging, and
products with different cadences share one version stream.

**B. Core monorepo with satellites (recommended).** The OS stays one
repository. Website, imager, bench, infra and `.github` are separate. Keeps
atomic OS changes and the current gates. Each satellite has its own toolchain,
CI and cadence, and depends on the OS only through published, versioned
outputs. The cost is six repositories to keep healthy; shared CI goes into
reusable workflows in this repository. With outside interest, now is the time
to set this up.

**C. Repository per component** (kernel, init, compositor, each app). Clear
ownership, but kernel-to-userspace ABI changes need coordinated PRs, a
manifest or meta-repository must pin versions, and SonarCloud and CodeRabbit
need per-repository setup. Revisit only if a component gains its own outside
users (for example the compositor or `hatos-git`).

## 2. Repositories under option B

| Repository | Contains | Releases | CI gate |
| --- | --- | --- | --- |
| `hatos` | The current repository, transferred as-is: `kernel/`, `crates/`, `config/`, `scripts/`, `tests/`, `docs/`, the `linux/` submodule | Distro releases with board images and update payloads; kernel and userspace tags | `just check`, SonarCloud, CodeRabbit, QEMU smoke (advisory) |
| `imager` | Cargo workspace: core library, CLI, desktop app | SemVer; CLI and desktop ship together as .deb and .rpm, later Flatpak, macOS, Windows | Rust checks; package builds on x86_64 and aarch64 |
| `website` | Astro + Starlight site, blog drawn from the engineering record (see section 7), downloads page | Continuous deploy on merge | Build, link check, preview deploy per PR |
| `bench` | `tools/esp32s3-hid-injector`, `tools/xiao-uart-bridge`, fixtures, bench docs and bench-only agent skills | Firmware tags when needed | Firmware build |
| `infra` | Wrangler configs, R2 bucket settings, DNS records, public signing keys, update-channel policy | Applied on merge through a protected environment | Plan on PR, apply on merge |
| `.github` | Org profile, default community health files, issue and PR templates, reusable workflows, proposals like this one | None | Lint |

### Where the docs live

Product docs stay in `hatos/docs`, so the docs-with-code rule still holds. The
website build fetches `docs/` from the latest distro release tag (and from
`main` for a "next" version) and renders it with Starlight. Marketing pages,
blog and downloads live only in `website`. The alternative, a `website/`
folder in the OS repository, is simpler but puts Node in the OS CI.

### The imager and existing card code

The imager is a Cargo workspace with three crates:

- **core:** catalogue, download, signature check, safe device selection, write
  and read-back verify.
- **cli:** command-line front end.
- **desktop:** GUI front end.

Both front ends call the same core.

`crates/hatos-image` already holds card-writing code with safety checks
(`card_sys.rs` accepts only whole-disk paths under `/dev/disk/by-id`; also
`card_record.rs` and `card_cmd.rs`). Do not keep two copies. Split the crate:

- **Image building** (boot files, root filesystem, manifests) stays in `hatos`,
  because it changes with the OS.
- **Card writing and verifying** moves into the imager core. `hatos` then uses
  the imager CLI, pinned to a release, from its `just` recipes, so maintainers
  flash cards with the same code as users.

The imager reads its catalogue from `images.openhatos.org` and checks it with
the same signing keys as the update repository. Keep the Raspberry Pi Imager
`os_list` JSON layout, so the official Raspberry Pi Imager can also install
HATOS on Raspberry Pi boards from a custom repository URL. Entries list the
boards they support, so the same catalogue can carry images for later
boards.

## 3. Release delivery on openhatos.org

Package repositories and update channels are generated output, not source.
Each tag builds its artifacts once, attaches them to a GitHub Release, and a
publish job copies them to R2 and rebuilds the indexes.

| Endpoint | Serves | How |
| --- | --- | --- |
| `openhatos.org` | Site, docs, blog | Static Astro build on Cloudflare Workers static assets, Cloudflare's recommended path for new projects (Pages still works) |
| `updates.openhatos.org` | Board-specific A/B slot releases by channel | Static TUF repository on R2 that devices poll (section 4) |
| `images.openhatos.org` | Full SD images, checksums, `os_list` JSON | Static files on R2 |
| `pkgs.openhatos.org` | apt and dnf repositories for the imager | `cargo-deb` and `cargo-generate-rpm` build packages; `reprepro` and `createrepo_c` build signed indexes; R2 serves them. Cloudflare documents this setup for `cloudflared`. |

Signing:

- Separate keys for OS update metadata and for apt/rpm packages.
- Offline update root key. CI holds only the online keys, in a GitHub
  environment that requires owner approval.
- GitHub build provenance attestations on release artifacts.
- Public keys and fingerprints published in `infra` and on the website.

## 4. How devices check for updates

Mainline distributions download signed repository metadata (apt `InRelease`,
dnf `repomd.xml`) and compare versions. HATOS updates whole A/B slots, so the
closer models are image-based systems:

| Project | How devices find updates | What HATOS takes |
| --- | --- | --- |
| Bottlerocket | The `updog` client reads a TUF repository. Each image contains a signed `root.json`, which can rotate if the old keys sign the new root. Updates roll out in waves from a per-host random seed, and `max_version` stops hosts going past a set version. | Repository format, root of trust in the image, waves, version holds |
| Fedora CoreOS | The Zincati agent polls a Cincinnati update graph: releases are nodes, allowed upgrades are edges. Fedora is moving the graph to a static file next to the payloads, removing the graph server. | Allowed upgrade paths as data on static storage |

Proposed design:

- **Static TUF repository on R2.** TUF needs only files. On the device, the
  Rust `tough` crate (from the Bottlerocket project) can be the client inside a
  new `hatos-update` service, with `hatosctl` as the front end.
- **Four TUF roles.** Root key offline (for example on a hardware key). Targets
  key signs each release after owner approval in a protected environment.
  Snapshot and timestamp keys online in CI. A scheduled workflow re-signs
  `timestamp.json` daily, so devices detect stale or frozen metadata.
- **Targets carry a manifest:** board, slot images, digests, sizes, minimum
  source version, and "must pass through" releases for data migrations that
  rollback has to survive. This is the Cincinnati graph as signed data.
- **Channels:** nightly, beta and stable, each a delegated targets role. A
  device follows one channel from its config.
- **Waves:** each device picks a random seed at first boot and waits until its
  slot in the wave opens, so a bad release reaches a few devices first.
- **Install flow:** download, stage, trial boot, confirm, using the slot flow
  in `docs/system-updates.md`. Checks are automatic. Install and reboot follow
  a policy: notify only, stage only, or install in a maintenance window.
- **Privacy:** requests carry no device ID. Count downloads from R2 logs.

To verify: `tough` is reported as MIT OR Apache-2.0. Confirm with `cargo deny`
against the licence policy before adopting it.

## 5. Versioning

| Stream | Scheme | Example | Tag | Notes |
| --- | --- | --- | --- | --- |
| Kernel | Linux style: `MAJOR.MINOR` per merge window, `-rcN` pre-releases, `.PATCH` stable fixes | `0.4-rc2`, `0.4`, `0.4.3` | `kernel-v0.4.3` | Major goes up when minor gets large, not for compatibility |
| Userspace | SemVer for the whole Cargo workspace | `0.9.0` | `userspace-v0.9.0` | Built and tested together, so one version |
| Distro | Ubuntu style `YY.MM`, then `.N` point releases | `27.04`, `27.04.2` | `v27.04.2` | The image and update unit; its manifest names the kernel and userspace versions. Add LTS only when it can be supported. |
| Imager | SemVer | `1.2.0` | `v1.2.0` in `imager` | Own cadence |

Ubuntu numbers releases `YY.MM[.POINT]`, puts LTS releases every two years in
April, and ships point releases that include all updates so far.

Kernel note: `uname -r` currently reports `0.1.0-hatos-rust` (`sys_uname` in
`kernel/crates/hatos-kernel/src/syscall/mod.rs`). Some programs read
`uname -r` to choose a Linux feature level, and Linux-ABI kernels such as
gVisor report a Linux version for this reason. If HATOS runs such software,
report a Linux-compatible version and keep the HATOS version in another field.

## 6. Agent files and public-repository hygiene

### Findings

- **Claude Code docs:** commit project instructions (`CLAUDE.md`),
  `.claude/settings.json` and project skills so everyone who clones the
  repository gets them. Personal settings go in `.claude/settings.local.json`,
  which is gitignored. Claude Code also reads `AGENTS.md`, the cross-tool name.
- **Linux kernel rules for tool-generated content:** contributors disclose the
  tools used and which parts they affected, and must be able to defend every
  line. AI agents must not add `Signed-off-by`, because only humans can certify
  the Developer Certificate of Origin. Contributions carry an `Assisted-by` tag
  naming the model.

### Recommendations

| Item in `hatos` today | Recommendation |
| --- | --- |
| `AGENTS.md` | Keep it public. Move the parts meant for people into `CONTRIBUTING.md`; keep agent-specific rules in `AGENTS.md`. |
| `.agents/skills` and the `.claude/skills` link | The three skills (collector, hardware bench, HID injector) work only on the owner's bench host. Move them to `bench`, or read the host from an environment variable. |
| `docs/superpowers/specs`, `plans` | Keep; they are design history that the README and `docs/kernel-build.md` link to. Rename to tool-neutral `docs/design/` and `docs/plans/` and give each a status (proposed, active, done, superseded). |
| `.coderabbit.yaml`, `sonar-project.properties` | Keep; they are CI config. |
| Lab addresses and hostnames | About 30 tracked files name private LAN addresses or the bench hostname in docs, tests and examples. Not secrets, but they expose the home network layout and break for contributors. Use placeholders (`bench.local`, the `192.0.2.0/24` documentation range) with environment-variable overrides. |
| `todo.txt` | Move items into issues; remove the file. |

Add to `CONTRIBUTING.md`:

- An AI use policy: AI tools are allowed; disclose the tool in the PR and with
  an `Assisted-by:` or `Co-Authored-By:` trailer; a human author must
  understand, test and answer for every change.
- DCO sign-off by the human author, which fits GPL-2.0-or-later. Check it with
  the DCO GitHub App.
- `good first issue` and `help wanted` labels, and a guide to running
  `just check` without the physical bench.

## 7. Planning across repositories

- One org-level Project, "HATOS roadmap", with board, table and roadmap views,
  pulling issues from every repository.
- Org issue types: Bug, Feature, Task, Limitation (replacing the `limitation`
  label), with sub-issues for epics.
- Org issue fields: Area (kernel, userspace, GUI, updates, imager, site) and
  Hardware (QEMU, Pi 3 B, and later boards). Keep labels for `testing`, `hgit`, `hatosctl`.
- Milestones per distro release in `hatos`.
- Discussions on `hatos` only, so issues stay actionable.
- Blog material. `worklog.md` was retired on 2026-12-06 (commit `ab797d2`)
  because one shared append-only file was too cumbersome with several agents
  working in parallel. Its full history stays in git: the last version is at
  [`55b2ff2`](https://github.com/kerryhatcher/hatos/blob/55b2ff2f56a97914274af3be13a9e4ee0b513d12/worklog.md), and `git log --follow -- worklog.md` shows every entry.
  The website draws posts from that archive for the early history, and from
  the places new findings now go: `docs/` pages, commit messages, pull
  request descriptions and issues. Label notable PRs and issues (for example
  `blog`) so they are easy to collect into posts.

## 8. Organization settings

- At least two owners (a recovery account counts), as GitHub recommends.
- Require 2FA. Turn on secret scanning, push protection and Dependabot alerts
  by default.
- Teams, not individuals: `maintainers`, `website`, `infra`. Point
  `CODEOWNERS` at teams.
- Apply the current `hatos` `main` ruleset (PR required, required checks, no
  force push, no deletion) to every repository. Check whether the plan allows
  org-level rulesets; if not, apply per repository from a script in `infra`.
  This repository's `main` is not protected yet.
- Reusable workflows here for Rust checks, licence checks and release
  publishing.
- Reserve `hatos` and `openhatos` on crates.io and any other registry that may
  be used.

## 9. Migration plan (when it is time)

1. Org basics: this repository, profile, community files, 2FA, security
   defaults, teams. No code moves.
2. Clean up the current repository (section 6): CONTRIBUTING with AI policy and
   DCO, placeholder lab addresses, renamed design docs, `todo.txt` to issues.
3. Create `website` and `infra` first; put a placeholder site on
   `openhatos.org`.
4. Transfer `kerryhatcher/hatos` to `openhatos/hatos`. GitHub keeps issues,
   stars and forks, and redirects the old URL. Never create a new repository
   with the old name, or the redirect breaks.
5. After the transfer: re-create the ruleset, re-add Actions secrets,
   reconnect SonarCloud and CodeRabbit, update badges, links,
   `sonar-project.properties`, issue links in docs, and this org profile.
6. Split `tools/` into `bench` with `git filter-repo` to keep history; leave a
   pointer in the OS README.
7. Create `imager` when its work starts, with a release workflow writing to
   `pkgs.openhatos.org`; then split `hatos-image` as described in section 2.

## 10. Open questions

- **Imager GUI toolkit:** Iced to match the HATOS apps, or a toolkit with
  native file dialogs and accessibility on macOS and Windows?
- **Distro cadence:** every six months (`YY.04`, `YY.10`), or when a milestone
  is ready, dated by release month?
- **Signing keys:** where the offline TUF root and targets keys live (for
  example two hardware keys, one off-site), and who besides the owner can sign.
- **Default update policy on a headless device:** stage automatically and wait for
  SSH confirmation, or install automatically in a maintenance window?
- **DCO:** require sign-off on every commit, including agent-made ones (the
  human signs)?
- **Not verified in research:** how SonarCloud and CodeRabbit behave after a
  repository transfer; whether the current GitHub plan allows org-level
  rulesets; the licence of `tough`.

## Sources

Repository layout and organization:

- [Nx: monorepo vs polyrepo](https://nx.dev/docs/concepts/decisions/monorepo-vs-polyrepo)
- [Thoughtworks: monorepo vs multirepo](https://www.thoughtworks.com/en-ca/insights/blog/agile-engineering-practices/monorepo-vs-multirepo)
- [GitHub Well-Architected: repository architecture strategy](https://wellarchitected.github.com/library/architecture/recommendations/scaling-git-repositories/repository-architecture-strategy)
- [Asahi Linux organization](https://github.com/AsahiLinux)
- [Raspberry Pi software sources](https://www.raspberrypi.com/documentation/computers/software-sources.html)
- [GitHub: best practices for organizations](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/best-practices-for-organizations)
- [GitHub: transferring a repository](https://docs.github.com/en/enterprise-cloud@latest/repositories/creating-and-managing-repositories/transferring-a-repository)

Planning:

- [GitHub: best practices for Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/best-practices-for-projects)
- [GitHub: evolving Issues and Projects (issue types, sub-issues)](https://github.blog/changelog/2025-04-08-evolving-github-issues-and-projects/)
- [GitHub: managing issue fields in your organization](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-fields-in-your-organization)

Hosting and packaging:

- [Cloudflare: Workers static assets, migrating from Pages](https://developers.cloudflare.com/workers/static-assets/migrate-from-pages/)
- [Cloudflare: using R2 as an apt/yum repository](https://blog.cloudflare.com/using-cloudflare-r2-as-an-apt-yum-repository)
- [Raspberry Pi: how to add your own images to Imager](https://www.raspberrypi.com/news/how-to-add-your-own-images-to-imager/)
- [Raspberry Pi Imager documentation](https://www.raspberrypi.com/documentation/computers/imager.html)
- [Automated Rust releases](https://blog.orhun.dev/automated-rust-releases/)
- [NLnet Labs Ploutos: OS packaging with cargo-deb and cargo-generate-rpm](https://github.com/NLnetLabs/ploutos/blob/main/docs/os_packaging.md)

Updates:

- [Bottlerocket: PUBLISHING.md](https://github.com/bottlerocket-os/bottlerocket/blob/develop/PUBLISHING.md)
- [AWS: a deep dive into the Bottlerocket ECS updater](https://aws.amazon.com/blogs/containers/a-deep-dive-into-bottlerocket-ecs-updater)
- [The Update Framework specification](https://theupdateframework.io/specification)
- [Foundries.io: why FoundriesFactory uses TUF](https://foundries.io/insights/blog/why-foundries-factory-uses-tuf/)
- [Zincati: Cincinnati protocol](https://coreos.github.io/zincati/development/cincinnati/protocol)
- [Fedora: move CoreOS updates from OSTree to OCI](https://www.fedoraproject.org/wiki/Changes/CoreOSOstree2OCIUpdates)
- [FOSDEM 2025: open-source dual A/B update solutions](https://fosdem.org/2025/events/attachments/fosdem-2025-6299-exploring-open-source-dual-a-b-update-solutions-for-embedded-linux/slides/236750/leon-anav_nHAgFc8.pdf)

Versioning:

- [Ubuntu release cycle](https://ubuntu.com/about/release-cycle)
- [Ubuntu releases (numbering)](https://documentation.ubuntu.com/project/release-team/ubuntu-releases)

Agent files and AI contributions:

- [Claude Code: the .claude directory](https://code.claude.com/docs/en/claude-directory)
- [Claude Code: memory and CLAUDE.md](https://code.claude.com/docs/en/memory)
- [Linux kernel: guidelines for tool-generated content](https://docs.kernel.org/process/generated-content.html)
- [Linux kernel: AI coding assistants](https://kernel.org/doc/html/next/process/coding-assistants.html)
