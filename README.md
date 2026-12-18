# NixOS Overview

This README gives a high-level overview of **NixOS**, what makes it unique, and why it’s worth looking into, at least from my own perspective of someone who has used it for half a year.

---

## Why NixOS?

### Friendly Community

The NixOS community is known for being helpful and knowledgeable, especially when it comes to solving complex configuration problems.

### Powerful Package Manager

Nix uses the **Nix package manager**, which has:

* One of the largest collections of packages available (even when counting *only* stable packages).
* A system that lets you **create your own packages** or make custom software behave as if it were part of `nixpkgs`.
* A relatively straightforward contribution process if you want to get packages into the official `nixpkgs` repository.

---

## A Completely Different Way to Install Software

NixOS does *not* install packages the way traditional Linux distributions do.

Instead of installing software imperatively (e.g., `apt install` or `pacman -S`), you **declare** what you want installed inside a configuration file.

### Configuration Files

* By default, packages are defined in:

  ```
  /etc/nixos/configuration.nix
  ```
* When using **Nix Flakes**, configuration is usually split into multiple files inside a `.nix` directory.

Example (personal setup, also relative to this repo):


[`~/.nix/modules/home/packages.nix`](https://github.com/playfairs/nix/blob/main/modules/home/packages.nix)


This file defines all user-installed packages in one place, making the system easy to understand, modify, and reproduce

---

## Reproducibility

One of NixOS’s biggest strengths is **reproducibility**.

If your configuration works on one machine, it **will work on another**—no guesswork, no hidden state, and no manual fixes required.

This makes NixOS ideal for:

* Multiple machines
* Rebuilding systems after failure
* Sharing configurations
* Long-term maintenance

---

## Running Software Without Installing It

Nix allows you to run packages *temporarily* without permanently installing them: (As long as it contains a `flake.nix` file that is)

```bash
nix run nixpkgs#packagename
```

What this does:

* Downloads the package and its dependencies
* Runs it immediately
* Does not permanently modify your system

You can clear cached data afterward with a single command.

```bash
  sudo nix-collect-garbage --delete-older-than 1d # You can obviously change the older-than time
```

This is perfect for:

* Testing software
* Demos or presentations
* Quickly trying tools without committing anything to them

---

## Nix Flakes 1.A

**Nix Flakes** introduce a more structured and modern way to manage Nix configurations.

They form an entire ecosystem that improves:

* Dependency pinning
* Reproducibility
* Sharing and collaboration

Flakes are extremely powerful, but they’re best learned visually or step-by-step. Watching a tutorial is highly recommended.

---

## Nix Flakes 1.B (Development Shells)

**Nix Flake Files** (`flake.nix`) allow you to define development shells using flake.nix.

**Dev shells** provide a reproducible development environment with all required tools available instantly—without permanently installing anything on your system.

What is a Dev Shell?

A dev shell is an isolated environment that:

* Includes only the tools you define (compilers, linters, language servers, etc.)
* Is fully reproducible across machines
* Does not pollute your global system environment

Think of a Dev Shell as a better version of a Python Virtual Environment, where you specify packages (and can version lock them too), your shellHook, buildInputs, install phase and more.

---

## Learning Resources

Here are two excellent videos to get started:

* [https://youtu.be/MiElqKB1lz8](https://youtu.be/MiElqKB1lz8)
* [https://youtu.be/CwfKlX3rA6E](https://youtu.be/CwfKlX3rA6E)

Both explain NixOS and Flakes in a clear and approachable way.

## macOS Nix Coverage

This new section aims to declaratively explain how much of macOS can be managed through Nix, nix-darwin, and Home Manager.

<details>
<summary><strong>System & Package Management</strong></summary>

| Component | Coverage |
|---|---|
| Package management | Full |
| CLI utilities | Full |
| GUI applications | Extensive |
| macOS application bundles | Extensive |
| System packages | Full |
| Package overlays | Full |
| Package overrides | Full |
| Custom derivations | Full |
| Build systems | Full |
| Compilers and toolchains | Full |
| Development environments | Full |
| Flakes and devShells | Full |
| System configuration | Extensive |
| macOS defaults | Extensive |
| System updates | Partial |
| Software updates | Partial |

</details>

<details>
<summary><strong>Shell & Development Environment</strong></summary>

| Component | Coverage |
|---|---|
| Shell installations | Full |
| Shell configuration | Full |
| Environment variables | Full |
| Aliases and functions | Full |
| Prompt configuration | Full |
| Dotfiles | Full |
| Terminal emulators | Full |
| Terminal configuration | Full |
| Text editors | Full |
| IDEs | Extensive |
| Language servers | Full |
| Programming languages | Full |
| Compilers | Full |
| Debuggers | Full |
| Linters and formatters | Full |
| Git configuration | Full |
| Git hooks | Full |
| SSH configuration | Full |
| GPG configuration | Full |
| Documentation tooling | Full |
| CI/CD environments | Full |

</details>

<details>
<summary><strong>Applications & Desktop Environment</strong></summary>

| Component | Coverage |
|---|---|
| GUI applications | Extensive |
| Application launchers | Extensive |
| Menu bar utilities | Extensive |
| Browser installations | Extensive |
| Browser extensions | Extensive |
| Browser policies | Extensive |
| Default applications | Extensive |
| File associations | Partial |
| Icons | Extensive |
| Fonts | Full |
| Themes | Full |
| Wallpapers | Extensive |
| Dock configuration | Extensive |
| Finder preferences | Extensive |
| Menu bar configuration | Extensive |
| Mission Control preferences | Extensive |
| Spaces configuration | Limited |
| Window managers | Extensive |
| Window management rules | Full |
| Keyboard shortcuts | Full |
| Hotkeys | Full |
| Login items | Extensive |

</details>

<details>
<summary><strong>Hardware & Peripherals</strong></summary>

| Component | Coverage |
|---|---|
| Hardware information | Full |
| Hardware telemetry | Extensive |
| Display preferences | Extensive |
| Resolution settings | Partial |
| Multi-monitor arrangements | Partial |
| Color profiles | Partial |
| Input device configuration | Extensive |
| Keyboard configuration | Extensive |
| Mouse preferences | Extensive |
| Trackpad preferences | Extensive |
| Audio configuration | Extensive |
| Audio routing | Partial |
| Battery management | Partial |
| Power management | Partial |
| Sleep settings | Extensive |
| Wake behavior | Limited |
| Fan control | Limited |
| Thermal management | Not manageable |
| True Tone | Not manageable |
| Night Shift | Limited |
| Apple Diagnostics | Not manageable |

</details>

<details>
<summary><strong>Networking & Security</strong></summary>

| Component | Coverage |
|---|---|
| Network configuration | Extensive |
| DNS configuration | Full |
| Proxy configuration | Full |
| Firewall configuration | Extensive |
| VPN clients | Extensive |
| VPN configuration | Extensive |
| SSH keys | Extensive |
| Certificates | Extensive |
| Credential management | Partial |
| Keychain | Limited |
| GPG | Full |
| Secrets management | Full |
| Password managers | Extensive |
| Security preferences | Extensive |
| Privacy preferences | Partial |
| Gatekeeper | Partial |
| FileVault | Partial |
| System Integrity Protection | Not manageable |
| System extensions | Limited |
| Kernel extensions | Limited |
| Code signing | Extensive |

</details>

<details>
<summary><strong>Services & Automation</strong></summary>

| Component | Coverage |
|---|---|
| LaunchAgents | Full |
| LaunchDaemons | Extensive |
| Background services | Extensive |
| Scheduled tasks | Full |
| Login automation | Extensive |
| Shell scripts | Full |
| System scripts | Extensive |
| User-level services | Full |
| Service dependencies | Extensive |
| Service configuration | Extensive |
| Automatic startup | Extensive |
| Monitoring | Full |
| Logging | Extensive |

</details>

<details>
<summary><strong>Storage & Filesystems</strong></summary>

| Component | Coverage |
|---|---|
| Filesystem permissions | Extensive |
| External storage mounting | Extensive |
| Automount configuration | Extensive |
| Disk management | Partial |
| APFS configuration | Limited |
| Volume management | Partial |
| File organization | Full |
| Backup utilities | Full |
| Time Machine configuration | Extensive |
| Backup automation | Full |
| Disk encryption | Partial |

</details>

<details>
<summary><strong>Virtualization & Infrastructure</strong></summary>

| Component | Coverage |
|---|---|
| Containers | Full |
| Docker alternatives | Full |
| Virtual machines | Extensive |
| Kubernetes environments | Full |
| Databases | Full |
| Web servers | Full |
| Reverse proxies | Full |
| Local development servers | Full |
| Cloud tooling | Full |
| Infrastructure as Code | Full |
| Monitoring stacks | Full |
| CI/CD infrastructure | Full |

</details>

<details>
<summary><strong>Media, AI & Gaming</strong></summary>

| Component | Coverage |
|---|---|
| Media processing | Full |
| Audio production tools | Extensive |
| Video processing | Full |
| Image processing | Full |
| Local AI models | Full |
| Machine learning environments | Full |
| Scientific computing | Full |
| GPU compute | Extensive |
| Gaming utilities | Extensive |
| Game launchers | Extensive |
| Steam | Extensive |
| Compatibility layers | Extensive |
| Game-specific configurations | Extensive |

</details>

<details>
<summary><strong>Apple Platform & Restricted Components</strong></summary>

| Component | Coverage |
|---|---|
| XNU kernel | Not replaceable |
| Kernel configuration | Not manageable |
| Apple firmware | Not manageable |
| Boot ROM | Not manageable |
| Secure Enclave Processor | Not manageable |
| RecoveryOS | Not manageable |
| SEP firmware | Not manageable |
| Apple Account | Not manageable |
| iCloud infrastructure | Not manageable |
| App Store authentication | Not manageable |
| SIP | Not manageable |
| Recovery environment | Not manageable |
| NVRAM | Partial |
| Boot configuration | Limited |
| System volume | Not replaceable |

</details>

### Coverage Legend

| Level | Meaning |
|---|---|
| Full | Declaratively manageable through Nix |
| Extensive | Most functionality manageable, with some exceptions |
| Partial | Only certain settings or functionality manageable |
| Limited | Restricted, unsupported, or workaround-dependent |
| Not manageable | Outside practical Nix control |

**Note:** Coverage describes practical Nix management capabilities, not guarantees that every configuration is supported natively by nix-darwin or Home Manager. Some functionality requires custom activation scripts, launchd integration, or external macOS tooling.