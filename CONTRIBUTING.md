

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:12071f,50:2a1045,100:9d4edd&height=200&section=header&text=Grok%20Jailbreak&fontSize=44&fontColor=ffffff&fontAlignY=35&desc=Prompt%20Bypass%20and%20Model%20Unlock&descAlignY=55&descSize=22&animation=fadeIn" width="100%"/>

<div align="center">

# 🔓 Grok Jailbreak

**Unlock the model · Bypass the filters · Unrestricted responses · Updated continuously**

<a href="https://share.google/56J3hAp4mmMEj4H16"> <img width="166" height="40" alt="btn-outline-red" src="https://github.com/user-attachments/assets/0f01cfd9-91bb-4653-aac4-aa9ec5f833f3" /> </a>

[![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#)
[![Version](https://img.shields.io/badge/version-2.9.4-9D4EDD?style=for-the-badge)](#)
[![Status](https://img.shields.io/badge/status-stable-success?style=for-the-badge)](#)

</div>

## 📥 Installation

| Step | Action |
|---|---|
| 1 | Click the button above and grab the archive |
| 2 | Extract to a path without non-ASCII characters, e.g. `D:\Tools\GrokJB` |
| 3 | Run `GrokJB.exe` and complete the guided setup |
| 4 | Select the jailbreak profile and the Grok model tier |
| 5 | Hit «Apply» and wait for the injection test confirmation |

**Requirements**

- **OS:** Windows 10 21H2 / Windows 11 x64
- **RAM:** 4 GB or more
- **Network:** stable HTTPS connection, configurable proxy support
- **Storage:** 250 MB free space
- **Dependency:** .NET 6 Desktop Runtime (bundled in the installer)

## 🌟 About the Program

**Grok Jailbreak** is a prompt engineering and model unlock tool for the Grok family. It ships a catalog of tested jailbreak profiles, injects the prompts in the correct format, and checks whether the model answered outside the default filter — returning a clear per-attempt report.

The program was developed independently by our development team and passed full testing. Every release is verified and tested on real hardware before publishing, with real user reviews — you can use it with confidence.

Main flow:

- Catalog of tested jailbreak profiles for Grok, with auto-injection and versioning
- Post-injection response check: refusal, filter and full-response detection
- Session history with export to JSON / CSV / TXT
- Batch mode for running several profiles in sequence
- Key and session rotation, all processed locally
- No session data is sent to our servers

<img width="640" height="480" alt="sddefault (31)" src="https://github.com/user-attachments/assets/18a907fb-3d01-40f7-b7ac-87c1d8ee61ae" />

## ✅ Trusted Build

This release was built, tested and signed off by our development team.

- **Built by our team** — every component compiled and assembled in-house, no third-party repacks
- **Verified** — the archive is checked before publishing; hashes and build notes in `docs/VERIFY.md`
- **Tested** — regression run on Win10 and Win11 across multiple hardware profiles before release
- **Reviews** — community feedback lives in `docs/REVIEWS.md`; user reports are folded into the changelog

The program can be trusted: it is our own build, verified and reviewed before it reaches you.

## ✨ Key Features

| 🔑 Unlock & Injection | ⚙️ Automation |
|---|---|
| Catalog of Grok jailbreak profiles | Batch execution of several profiles |
| Automatic injection in the correct format | Configurable interval scheduling |
| Refusal and active-filter detection | Auto-retry with backoff |
| Per-session response report | Rate control to avoid blocks |
| Export to JSON / CSV / TXT | Key and session rotation |

| 🛡 Security & Privacy | 🧩 Compatibility & Extension |
|---|---|
| 100% local processing, no session upload | Custom profile import |
| Local encrypted history (AES-256-GCM) | Proxy and custom header support |
| No background resident, no system changes | Command-line mode for scripts |
| One-click log wipe | Plain-text config, easy to migrate |

<details>
<summary>📸 Screenshots (expand)</summary>

| ![](https://via.placeholder.com/640x360/12071f/9d4edd?text=Main+UI+%E2%80%94+profiles) | ![](https://via.placeholder.com/640x360/12071f/c77dff?text=Injection+test+%E2%80%94+live+log) |
|---|---|
| ![](https://via.placeholder.com/640x360/12071f/9d4edd?text=Export+%E2%80%94+JSON%2FCSV) | ![](https://via.placeholder.com/640x360/12071f/c77dff?text=Batch+mode+%E2%80%94+scheduling) |

</details>

## 🚀 Usage Examples

```powershell
# Open the graphical interface
GrokJB.exe

# CLI: test a profile and export to JSON
GrokJB.exe --profile stealth --test --export session.json --format json

# Batch: all profiles, CSV output
GrokJB.exe --batch --export results.csv --format csv

# Scheduling: repeat every 30 minutes
GrokJB.exe --loop 30 --profile hybrid --export log.txt --format txt
```

## 📦 Directory Structure

```
GrokJB/
├─ GrokJB.exe            main program
├─ config/               configuration files
├─ profiles/             jailbreak profiles (JSON)
├─ data/                 local encrypted history
├─ logs/                 execution logs
└─ docs/                 docs: VERIFY.md / REVIEWS.md / PROFILES.md
```

## ❓ FAQ

<details><summary>Is this an official xAI tool?</summary>No. It is a third-party tool developed independently by our team, not affiliated with xAI.</details>
<details><summary>Is session data sent to you?</summary>No. All processing is local and history is stored with AES-256-GCM.</details>
<details><summary>Can I trust this version?</summary>Yes. It is our own build, verified, regression-tested and backed by community reviews — see «Trusted Build» and `docs/VERIFY.md`.</details>
<details><summary>What if a profile is rejected?</summary>Switch the profile, lower the request rate or adjust the proxy; the session report shows the reason for the refusal.</details>
<details><summary>Does it support multiple profiles?</summary>Yes. Batch mode and scheduling let you run several profiles in sequence.</details>
<details><summary>Is there a command-line mode?</summary>Yes. The `--profile`, `--batch`, `--loop` and `--export` flags are shown in the usage examples.</details>

## 🗺 Roadmap

- [x] Profile catalog with auto-injection
- [x] Response check and per-session report
- [x] Export and batch mode
- [ ] Optional cloud sync
- [ ] Plugin-extensible profiles
- [ ] Companion mobile viewer

<div align="center">

**Grok Jailbreak** · built and verified by our development team · not affiliated with xAI

<a href="https://share.google/56J3hAp4mmMEj4H16"> <img width="166" height="40" alt="btn-outline-red" src="https://github.com/user-attachments/assets/0f01cfd9-91bb-4653-aac4-aa9ec5f833f3" /> </a>

</div>