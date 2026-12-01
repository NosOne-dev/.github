<a href="https://nosone.dev"><img src="https://i.ibb.co/h6kcyn9/c446e388-7151-4c22-b207-ec09da659178.png" alt="NOSONE logo" width="150" align="left"></a>

# NOSONE

**A gaming platform built by the people who play on it.**<br>
A community-run Fortnite private server, made by players, for players.

[![Website](https://img.shields.io/badge/Website-nosone.dev-0d1117?style=for-the-badge&logo=googlechrome&logoColor=white)](https://nosone.dev)
[![Discord](https://img.shields.io/badge/Discord-Join_us-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/Uw2YCbQKTj)
[![Launcher](https://img.shields.io/badge/Launcher-Releases-a5c4ff?style=for-the-badge&logo=windows&logoColor=0d1117)](https://github.com/NosOne-dev/nosone-launcher-releases/releases)

<br clear="left">

---

## 👋 About NOSONE

NOSONE brings back **Fortnite Chapter 2 – Season 4 (build 14.60)** as a free, non-commercial community project. Everything around the game is our own: a Windows launcher, an account system linked to Discord, matchmaking, dedicated game servers, leaderboards and stats.

NOSONE is run by volunteers. There is no company behind it, nothing to buy and no ads.

> **Status:** NOSONE is in active development. Production is online and we are in the last tests before opening the launcher to everyone. Join the [Discord](https://discord.gg/Uw2YCbQKTj) to play-test and to hear first when it opens.

## 🎮 How to play

1. **Join the Discord** and create your game account with `/register`, or sign up on [nosone.dev](https://nosone.dev) with your Discord account.
2. **Download the NOSONE Launcher** from [nosone.dev/downloads](https://nosone.dev/downloads) once it is available.
3. **Sign in, install the game** from the launcher and press **Play**.

## 🧩 How it fits together

```mermaid
flowchart LR
    P([Player]) --> L[NOSONE Launcher]
    P --> W[nosone.dev]
    L -->|account, game files| B[NOSONE Backend]
    W -->|Discord login, leaderboard| B
    L -->|starts| G[Fortnite 14.60 client]
    G -->|login, profile, matchmaking| B
    B -->|sends players to| S[Dedicated game server]
    G <-->|match| S
    D[Discord bots] --> B
```

| Component | What it does |
|---|---|
| **Launcher** | Electron app for Windows: sign-in, verified chunked game downloads with resume, automatic updates, starts the game. |
| **Backend** | Node.js service that speaks the game's own APIs: accounts, profiles and lockers, item shop, friends, parties, XMPP chat, matchmaking and leaderboards. |
| **Game server** | Dedicated Windows servers that host the matches and apply each player's cosmetics. |
| **Website** | [nosone.dev](https://nosone.dev): Discord login, account creation, leaderboard and launcher downloads. |
| **Bots** | Discord bots for registration, moderation and community stats. |
| **Infrastructure** | Docker Compose behind Caddy on our own servers, separate staging and production, CI/CD with manual approval for production. |

## 📦 Public repositories

| Repository | Description |
|---|---|
| [**nosone-launcher-releases**](https://github.com/NosOne-dev/nosone-launcher-releases) | Launcher builds and release notes for players. |
| [**nosone-host**](https://github.com/NosOne-dev/nosone-host) | Our game server, a fork of Project Reboot 3.0, adapted for NOSONE and Fortnite 14.60. |
| [**nosone-redirect**](https://github.com/NosOne-dev/nosone-redirect) | Our build of Tellurium, which points the game client at the NOSONE backend. |

The launcher, backend, website, bots and infrastructure are developed in private repositories.

## 🛠️ Built with

<div align="center">

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Electron](https://img.shields.io/badge/Electron-2B2E3A?style=for-the-badge&logo=electron&logoColor=9FEAF9)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=for-the-badge&logo=caddy&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

</div>

## 👥 Team

| | Role |
|---|---|
| **Kynx** | Founder · Admin, Developer, Content Creator |
| **LkxDev** | Founder · Developer, Admin, Content Creator |
| **DkxDev** | Founder · Content Creator, Admin, Developer |

Plus our contributors and every player who reports bugs and play-tests with us. Want to help? Say hi on [Discord](https://discord.gg/Uw2YCbQKTj).

## 🙏 Credits

NOSONE stands on the work of the Fortnite private server community:

- **[LawinServerV2](https://github.com/Lawin0129)** by Lawin, **Reload Backend** by Burlone and **Better-Reload** by Benzi, the base of our backend
- **Project Reboot 3.0** by Milxnor and contributors, the base of our game server
- **Tellurium**, the base of our redirect

## ⚖️ Disclaimer

NOSONE is a free, non-commercial fan project and is not affiliated with, endorsed by, or sponsored by Epic Games, Inc. Fortnite is a trademark of Epic Games, Inc. NOSONE is also not affiliated with Project Reload. See the [legal notice](https://nosone.dev/legal-notice), [privacy policy](https://nosone.dev/privacy) and [terms](https://nosone.dev/terms).

---

<div align="center">

**NOSONE** · Built by players, for players.

</div>
