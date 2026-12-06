> ⚠️ **Note:** The rest of this repository (code, comments, scripts, docs, commits, issues) is written in **French**. Only this README is in English.

<div align="center">

<p align="center"><img src="https://raw.githubusercontent.com/MlkBlk-IT/MlkBlk-IT/main/assets/mlkblk-banner-v8.svg" width="100%" alt="MLKBLK — AI infrastructure & agent-platform builder" /></p>

<img src="https://img.shields.io/badge/Linux%20kernel-4285f4?style=for-the-badge&logo=linux&logoColor=4285f4&labelColor=0b1f4d" /> <img src="https://img.shields.io/badge/eBPF-ea4335?style=for-the-badge&labelColor=0b1f4d" /> <img src="https://img.shields.io/badge/network%20namespaces-ea4335?style=for-the-badge&labelColor=0b1f4d" /> <img src="https://img.shields.io/badge/OpenVPN-4285f4?style=for-the-badge&labelColor=0b1f4d" />
<a href="https://github.com/MlkBlk-IT/Redmi-Note-10-HomeLab/releases"><img src="https://img.shields.io/github/downloads/MlkBlk-IT/Redmi-Note-10-HomeLab/total?style=for-the-badge&logo=github&label=Downloads&labelColor=0b1f4d&color=34a853" alt="Downloads" /></a>
<a href="https://github.com/MlkBlk-IT/Redmi-Note-10-HomeLab"><img src="https://komarev.com/ghpvc/?username=MlkBlk-IT-Redmi-Note-10-HomeLab&style=for-the-badge&color=4285f4&label=PAGE+VIEWS&labelColor=0b1f4d" alt="Page Views" /></a>

</div>

> **Part of the [MLKBLK-IT ecosystem](https://github.com/MlkBlk-IT)** — local-first AI infrastructure, native apps & security, CPU-only, `$0` budget, runtime-verified.
>
> **Ecosystem:** [ACT-AI](https://github.com/MlkBlk-IT/ACT-AI) · [Aurora](https://github.com/MlkBlk-IT/aurora-android) · [Smart RAM Booster](https://github.com/MlkBlk-IT/smart-ram-booster) · [Hermes](https://github.com/MlkBlk-IT/hermes-environment) · [KYRX](https://github.com/MlkBlk-IT/kyrx) · [IcyLoom](https://github.com/MlkBlk-IT/icy-loom) · [Osiris](https://github.com/MlkBlk-IT/osiris) · [IcyCache](https://github.com/MlkBlk-IT/icycache)


> Turning an Android smartphone (Xiaomi Redmi Note 10 5G / camellia) into a Linux server
> Kernel, network namespaces, eBPF, zram, exit-node VM

## At a glance

| | |
|---|---|
| **Goal** | Turn a Xiaomi Redmi Note 10 5G (**camellia**) into a Linux server. |
| **Stack** | Linux kernel · network namespaces · eBPF · zram · OpenVPN exit node |
| **Type** | A documented lab — phases, a reproduced WinNAT/ICS bug, and what it demonstrates |

## What's new — 2026-12-02 — Unified visuals & portfolio sync

| Tag | Change | Evidence |
|---|---|---|
| 🎨 ecosystem | Unified profile-hosted MLKBLK banner v5 + MLKBLK-IT ecosystem cross-link | commit `2550d33` (2026-11-30) |
| 🔄 sync | Portfolio-wide timestamp & status synchronization across all MLKBLK-IT repos | 2026-12-02 |

## What's new — 2026-11-28 — Repository hygiene & unified visuals

| Tag | Change | Evidence |
|---|---|---|
| 🔐 security | Full-history secret scan | gitleaks 8.30.1 · all branches · 0 findings |
| 🧹 privacy | Git history sanitised: author identity → GitHub noreply; local network details redacted | verified on a fresh clone: 0 occurrences |
| 🛡️ hardening | GitHub secret scanning + push protection enabled | repository settings |
| 🧹 privacy | A public IP address was redacted in `Addendum_02_Routage_Kernel_Namespaces.md` (and its history) | verified: 0 occurrences |
| 🎨 visuals | Unified MLKBLK banner v5 (same design system as the profile) | `docs/mlkblk-banner-v5.svg` |
| ⚠️ note | Commit SHAs changed with the history rewrite — re-clone, or `git fetch && git reset --hard origin/<branch>` | — |

## Objective

Use a rooted Android phone as a 24/7 bare-metal Linux server: routing, network isolation, VPN tunnel, exit-node.

## Phases

| Phase | Description | Artifact |
|-------|-------------|----------|
| 0 | Preface & architecture | `00_Preface.md` |
| 1 | Kali + debloat + VPNGate | `Addendum_01_Kali_Debloat.md` |
| 2 | Kernel routing & namespaces | `Addendum_02_Routage_Kernel_Namespaces.md` |
| 3 | Security & firewall & DNS | `Addendum_03_DNS_Firewall_Risques.md` |
| 4 | Anonymous namespace (`anon_ns`) | `Addendum_04_Creation_Anon_Namespace.md` + PS1 script |
| 5 | eBPF & ICMP diagnostics | `Addendum_05_Diagnostic_eBPF_ICMP.md` |
| 6 | OpenVPN tunnel & switchover | `Addendum_06_Bascule_OpenVPN.md` |
| IV | Anonymous namespace (addendum) | `Addendum_IV_AnonNamespace.md` |
| VI | Exit-node VM (WinNAT/ICS bug) | `Addendum_VI_VM_ExitNode.md` |

## Documented WinNAT/ICS bug

Diagnosis of a native Windows hypervisor limitation:
- `WinNAT` (`New-NetNat`) and `ICS` tolerate **only one active NAT interface per host**
- Attempting parallel double-NAT → indeterminate state (`COM 0x80040201`)
- Sources: Microsoft Learn, system Q&A
- Pivot: dropped the Parrot VM → dedicated Windows Server RRAS

## Structure

```
├── 00_Preface.md
├── 01_Projet_Mobile_Server/
├── 02_Diagnostic_Reseau/
├── 03_HomeLab_Android/
│   ├── 00_Document_Principal/
│   ├── 01_Phase_1_Kali_et_Debloat/
│   ├── 02_Phase_2_Routage_Kernel/
│   ├── 03_Phase_3_Securite_Firewall/
│   ├── 04_Phase_4_Anon_Namespace/  (+ .ps1 script)
│   ├── 05_Phase_5_Diagnostic_Avance/
│   └── 06_Phase_6_OpenVPN_Tunnel/
├── Addendum_IV_AnonNamespace.md
├── Addendum_VI_VM_ExitNode.md
└── CONTEXT_RESUME_WINSERVER_EXITNODE.md
```

## What this project demonstrates

1. **Low-level Linux kernel** — network namespaces (`ip netns`), veth, eBPF
2. **Diagnosing complex system bugs** — WinNAT/ICS single-NAT limitation
3. **Managing constrained resources** — zram, swapfile, 24/7 battery monitoring
4. **Resilience** — a clean architectural pivot when facing a non-negotiable limitation

## Author

Malik — IT Support student (DEP), self-taught
Project: August 13–16, 2026


## Ownership and license

[Project origin and evidence](PROJECT-ORIGIN.md) · [License](LICENSE)

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:4285f4,33:ea4335,66:fbbc04,100:34a853&height=100&section=footer" width="100%" alt="" />

**⚡ Built on CPU. Proven on disk. ⚡**

</div>


---

<div align="center">

<sub>Original project and documentation by <strong>Malik Belkacemi · MLKBLK-IT</strong> · © 2026</sub>

</div>

---

<sub>Designed & orchestrated by **Malik Belkacemi ([MlkBlk-IT](https://github.com/MlkBlk-IT))** — IT student & hybrid AI systems/product builder in Montréal (CPU-only, `$0` budget, AI-assisted & runtime-verified).</sub>
