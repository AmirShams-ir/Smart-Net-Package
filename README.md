<div align="center">

# 🍊 Smart Net Package

### A Unified Suite of Intelligent Network Services for Linux

**DNS • Cloudflare Proxy • Proxy Switching • Secure Gateway • Private Drive**

<p>
  <img src="https://img.shields.io/badge/Platform-Debian%20%7C%20Ubuntu%20%7C%20Armbian-blue?logo=linux&logoColor=white" alt="Linux platforms">
  <img src="https://img.shields.io/badge/Architecture-Modular-8A2BE2" alt="Modular architecture">
  <img src="https://img.shields.io/badge/Installer-One--Command-2ea44f" alt="One-command installation">
  <img src="https://img.shields.io/badge/Language-Bash%20%7C%20Shell-4EAA25?logo=gnubash&logoColor=white" alt="Shell">
  <img src="https://img.shields.io/badge/License-Apache%202.0-red" alt="Apache 2.0">
</p>

**One package. Five services. One unified Linux experience.**

[Features](#-the-five-services) • [Architecture](#-architecture) • [Installation](#-unified-installation) • [Project Structure](#-project-structure) • [Roadmap](#-roadmap)

</div>

---

## 🌐 What is Smart Net Package?

**Smart Net Package** is a modular collection of intelligent network services designed to bring essential networking capabilities together on a single Linux system.

It combines independent services for DNS optimization, Cloudflare-based proxy discovery, subscription-based proxy switching, secure remote access, and — in a future release — private network storage.

The project is designed for **Debian, Ubuntu, and Armbian** systems, from small single-board computers and thin clients to mini PCs, home servers, and VPS instances.

Rather than maintaining several unrelated installation workflows, Smart Net aims to provide one unified package and a **single-command installation experience**. Each service remains a separate module with its own code, configuration, runtime components, and documentation.

### ✨ Design principles

- 🧩 **Modular by design** — independent services with clearly separated responsibilities.
- ⚙️ **Unified installation** — one package-level installation workflow for the available services.
- 🪶 **Lightweight** — practical for small Linux devices and resource-constrained systems.
- 🔧 **Independently manageable** — each service can evolve without turning the suite into one monolithic application.
- 🔐 **Security and privacy conscious** — designed to keep network services under the operator's control.
- 🚀 **Extensible** — new services and capabilities can be integrated over time.

---

## ⭐ The Five Services

Smart Net Package brings together five services. **Four are represented by existing module projects; Smart Drive is planned and has not been implemented yet.**

<table>
<tr>
<td width="50%" valign="top">

<h3>🌐 1. Smart DNS</h3>

**Intelligent DNS resolution and protection**

Powered by **Unbound** and the Smart Race Engine.

- ⚡ Intelligent upstream resolver race
- 🚀 Fast resolver selection and recovery
- 🔐 DNSSEC validation
- 🔒 DNS over TLS (DoT)
- 🛡 ACL and DNS rate limiting
- 🚫 Ads, malware, adult and social blocking
- 📊 Live DNS monitor and statistics
- ⚙️ Interactive control panel and automatic rearm

[📖 Module documentation](modules/smart-dns/README.md)

</td>
<td width="50%" valign="top">

<h3>☁️ 2. Smart CFP</h3>

**Cloudflare Proxy discovery and optimization**

An automated Cloudflare edge discovery and proxy configuration pipeline.

- 🌍 Cloudflare edge IP discovery
- 🧩 VLESS and Trojan candidate generation
- 🩺 Protocol-aware connectivity validation
- 📊 Download, upload and latency scoring
- 🏆 Automatic winner selection
- 🚀 Multi-instance sing-box forwarding
- ⏱️ Scheduled pipeline rebuild

[📖 Module documentation](modules/smart-cfp/README.md)

</td>
</tr>
<tr>
<td width="50%" valign="top">

<h3>🔀 3. Smart Proxy Switcher</h3>

**Automatic selection of the best subscription node**

Reads proxy nodes from a sing-box subscription, evaluates their health and selects the best-performing available node.

- 📥 Subscription-based node extraction
- 🔍 Node connectivity and health checks
- 📈 Performance scoring
- 🧠 Automatic best-node selection
- 🔄 Adaptive switching and recovery
- 🚀 SOCKS5 forwarding through the selected node
- ⚙️ Automatic rearm and systemd integration

[📖 Module documentation](modules/smart-proxy/README.md)

</td>
<td width="50%" valign="top">

<h3>🌍 4. Smart Gateway</h3>

**Secure remote access through Cloudflare Tunnel**

A lightweight gateway for securely reaching private Linux services without exposing inbound ports.

- ☁️ Cloudflare Named Tunnel
- 🔐 SSH over HTTPS
- 🌐 HTTP/2 transport
- 🚫 No router port forwarding required
- 🔄 Automatic tunnel recovery
- 🩺 Built-in health check
- ⚙️ systemd service integration

[📖 Module documentation](modules/smart-gateway/README.md)

</td>
</tr>
<tr>
<td colspan="2" valign="top">

<h3>💾 5. Smart Drive <sup>PLANNED</sup></h3>

**Private storage and file services for your network**

Smart Drive is part of the Smart Net vision, but development has not started yet. Its module directory or future integration must not be interpreted as a working release.

Planned direction:

- 📁 Private network file storage
- 🔐 Controlled access to personal files
- 🌐 Network-based file access
- 🔄 Integration with the Smart Net service ecosystem

<em>Status: Planned — not yet implemented or installable.</em>

</td>
</tr>
</table>

---

## 🧠 Architecture

Smart Net Package is the **integration layer**. Its services are separate modules, not one large application.

```mermaid
flowchart TB
    A["🍊 Smart Net Package"] --> B["Unified Installer & Manager"]

    B --> C["🌐 Smart DNS"]
    B --> D["☁️ Smart CFP"]
    B --> E["🔀 Smart Proxy Switcher"]
    B --> F["🌍 Smart Gateway"]
    B -. "Future module" .-> G["💾 Smart Drive"]

    C --> C1["Unbound · Race · DNSSEC · DoT"]
    D --> D1["Edge Discovery · Maker · Validator · Scoring"]
    E --> E1["Subscription · Health · Selection · SOCKS5"]
    F --> F1["Cloudflare Tunnel · Secure SSH"]
    G --> G1["Private Storage · File Services"]
```

### Independent modules, unified experience

Each service owns its internal implementation and service-specific configuration. The package-level installer is responsible for coordinating the installation of available modules and providing a consistent entry point.

This separation makes it possible to:

- install and maintain services as distinct components;
- update one module without redesigning the others;
- keep module-specific documentation close to its source;
- add future services without restructuring the entire suite.

---

## ⚙️ Unified Installation

Smart Net Package is being developed around a **one-command Linux installation workflow**.

The package-level installer will detect the host environment, prepare shared prerequisites, and coordinate installation of the available service modules.

### Target platforms

| Platform | Target |
|---|---|
| Debian | Supported distribution family |
| Ubuntu | Supported distribution family |
| Armbian | Supported distribution family |
| ARM single-board computers | Target hardware |
| x86 / x86-64 mini PCs and thin clients | Target hardware |
| Linux VPS and servers | Target hardware |

Actual compatibility depends on each module's dependencies, architecture, and release status.

> **Development status:** The unified package installer and manager are part of the integration work. Until that work is complete, use each module's own installation instructions. Smart Drive is not yet available for installation.

---

## 📂 Project Structure

The repository is organized around independent service modules:

```text
Smart-Net-Package/
│
├── modules/
│   ├── smart-dns/       # Unbound-based intelligent DNS
│   │   ├── config/
│   │   ├── lib/
│   │   ├── scripts/
│   │   ├── systemd/
│   │   ├── blocklists/
│   │   ├── install.sh
│   │   ├── panel.sh
│   │   └── README.md
│   │
│   ├── smart-cfp/       # Cloudflare Proxy discovery pipeline
│   │   ├── config/
│   │   ├── docs/
│   │   ├── lib/
│   │   ├── systemd/
│   │   ├── templates/
│   │   ├── scanner.sh
│   │   ├── maker.sh
│   │   ├── validator.sh
│   │   ├── score.sh
│   │   ├── forwarder.sh
│   │   └── README.md
│   │
│   ├── smart-proxy/     # sing-box Proxy Switcher
│   │   ├── config/
│   │   ├── lib/
│   │   ├── profile/
│   │   ├── systemd/
│   │   ├── install.sh
│   │   └── README.md
│   │
│   └── smart-gateway/   # Cloudflare Tunnel Gateway
│       ├── cloudflare/
│       ├── public/
│       ├── scripts/
│       └── README.md
│
├── LICENSE
├── CHANGELOG.md
└── README.md
```

*Smart Drive and the package-level installer/manager will be added as their implementation progresses.*

---

## 📚 Module Documentation

| Module | Responsibility | Documentation |
|---|---|---|
| Smart DNS | Intelligent DNS, filtering and security | [README](modules/smart-dns/README.md) |
| Smart CFP | Cloudflare edge discovery and proxy pipeline | [README](modules/smart-cfp/README.md) |
| Smart Proxy Switcher | Subscription node selection and SOCKS forwarding | [README](modules/smart-proxy/README.md) |
| Smart Gateway | Cloudflare Tunnel and secure remote access | [README](modules/smart-gateway/README.md) |
| Smart Drive | Future private storage service | Planned |

For implementation details, configuration options, commands, and module-specific requirements, refer to the corresponding module README.

---

## 🛣️ Roadmap

- [x] Establish the Smart Net Package repository
- [x] Integrate the Smart DNS module
- [x] Integrate the Smart CFP module
- [x] Integrate the Smart Proxy Switcher module
- [x] Integrate the Smart Gateway module
- [ ] Standardize module interfaces and installation contracts
- [ ] Build the unified package installer
- [ ] Build the package-level service manager
- [ ] Unify dependency detection and prerequisite handling
- [ ] Add Smart Drive
- [ ] Integrate Smart Drive into the unified installer
- [ ] Add package-wide diagnostics and health reporting
- [ ] Improve cross-module configuration and lifecycle management

---

## 🤝 Contributing

Smart Net is an evolving modular project. Contributions, bug reports, feature suggestions, and documentation improvements are welcome.

Before changing a service, please review its module README and preserve the separation between module-specific logic and package-level integration.

---

## 📜 License

Smart Net Package is distributed under the **Apache License 2.0**. See [LICENSE](LICENSE) for details.

Individual modules may include their own dependency and third-party license notices. Please review those notices when redistributing or modifying a module.

---

<div align="center">

## 🍊 Smart Net Package

### One Package. Five Services. Smarter Networking.

**Smart DNS • Smart CFP • Smart Proxy Switcher • Smart Gateway • Smart Drive**

Built with ❤️ by **[AmirShams-ir](https://github.com/AmirShams-ir)**

[⭐ Star the repository](https://github.com/AmirShams-ir/Smart-Net-Package) · [🐛 Report an issue](https://github.com/AmirShams-ir/Smart-Net-Package/issues)

</div>
