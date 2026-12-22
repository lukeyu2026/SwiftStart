# SwiftStart

> **A small personal project — not a commercial launcher.** SwiftStart is just a small personal hobby project made for my own use and to complete the Minecraft Services API (AppID) access review. It is not a commercial product, has no public release, and is not intended to replace any official or existing launcher.

> **Project status — 22 December 2026 · v1.3.0 development build**
>
> - ✅ **Offline login and launch work** on Windows x64. A real Fabric 26.4 development instance was launched to its title-screen readiness (`Sound engine started`).
> - ⚠️ **Microsoft sign-in is implemented but NOT yet usable for Minecraft API calls.** The official AppID Review was submitted on 19 December 2026 and is awaiting Mojang's weekly review. Until approved, the Minecraft login endpoint returns **HTTP 403 `Invalid app registration`**. This project does not bypass authentication or ownership checks.
> - 🧪 **Work in progress.** This repository is the public project-information page for the API access review. No binary release is published here yet.
> - Not an official Minecraft product. Not affiliated with, endorsed by, or sponsored by Mojang Studios or Microsoft.

SwiftStart (迅启启动器) is a small, fast, native Windows desktop launcher for Minecraft: Java Edition. It is written in C# / .NET Framework 4.8 with a WinForms interface and has no Electron or embedded-browser wrapper.

## Current capabilities (v1.3.0)

- **Fast native launch** — lazy version JSON parsing, rule evaluation, correct Windows argument quoting, automatic Java detection, native library extraction to a private directory, G1 GC and optional memory limits.
- **Offline sign-in** — standard Java OfflinePlayer name-based UUID, local play without any account server.
- **Microsoft sign-in chain** — OAuth 2.0 device-code flow, Xbox Live, XSTS, Minecraft Services login, entitlement check and profile lookup. Tokens are stored locally with Windows DPAPI. **Blocked at the Minecraft Services API step pending the approval described above.**
- **Version installation** — browse Mojang's official version manifest and install a vanilla version: version JSON, client jar, allowed libraries, asset index, logging config and asset objects. Files are cached by SHA-1 and leftover partial downloads can be resumed safely.
- **Multiple mod loader installers** — choose **Fabric, NeoForge, Forge or Quilt** for an installed vanilla Minecraft version. Fabric and Quilt use their official Meta profile JSON and libraries; NeoForge and Forge run the official installer in headless client mode. Each result gets its own isolated `mods` folder and is checked before being offered for play. Tested for Minecraft 1.21.1: Fabric 0.20.1, Quilt 0.30.2, NeoForge 21.1.268 and Forge 52.1.22.
- **Mod download from Modrinth** — search by the selected instance's Minecraft version and mod loader, pick a compatible release and download its primary file plus required dependencies into that instance's `mods` folder. SHA-1 is verified.
- **Game-directory integrity check** — quick existence check for libraries, client jar, asset index, logging config and every asset object; an optional deeper SHA-1 verification and one-click repair of missing/corrupt files are available from the Download & Repair window. A quick check also runs before every GUI launch.
- **Modern, simpler UI** — a light, uncluttered two-card home screen with sidebar navigation, plain-language status text and a hidden run-details log. Download & Repair and Settings use the same light theme.
- **Use an existing Java first; install only if needed** — if the detected Java is the required major or newer, SwiftStart launches with it directly (for example Java 25 with Minecraft 1.21.1, which needs Java 21) without a mismatch warning. If no usable Java is found, it offers to download and install Microsoft Build of OpenJDK 11/17/21/25 into its own `data\java` folder with SHA-256 verification, then continues. Slow modded startup shows a friendly elapsed-time loading message instead of an error.

## Download sources and safety

- Mojang metadata: `piston-meta.mojang.com`, `piston-data.mojang.com`, `libraries.minecraft.net`, `resources.download.minecraft.net`
- Fabric metadata: `meta.fabricmc.net`; Quilt metadata: `meta.quiltmc.org`
- NeoForge installer: official `maven.neoforged.net` with a reachable BMCLAPI mirror fallback (the launcher rewrites only the download URLs in its own temporary copy of the official installer for that fallback); Forge installer: `maven.minecraftforge.net`
- Mods: Modrinth v2 API (`api.modrinth.com`, files from `cdn.modrinth.com`)
- Java (only after the user agrees): Microsoft Build of OpenJDK from `aka.ms/download-jdk/microsoft-jdk-<major>-windows-x64.zip` (redirects to Microsoft’s CDN); the archive SHA-256 comes from the official `.sha256sum.txt` endpoint.
- Downloads are written atomically, verified with SHA-1, and cancelled/retried safely. Existing save files are not modified by the installer, integrity check or mod downloader.
- The launcher requires Microsoft authentication and checks Java Edition ownership before launching. It does not disable or bypass authentication, ownership, licensing or other safety checks, and contains no telemetry.

## Verification notes

- The local v1.3.0 test suite passes **19 checks**, including four loader choices, Quilt/Fabric target separation, Java 25 compatibility for a Java-21-required 1.21.1 instance and the Java-auto-install request path. A real GUI launch of the existing 1.21.1 NeoForge instance with Java 25 succeeded (no mismatch warning; about 195 seconds with its mods/shaders, then `Sound engine started`).
- Real sandbox installs for Minecraft 1.21.1: Fabric 0.20.1 (8 libraries), Quilt 0.30.2 (11 libraries), NeoForge 21.1.268 (official headless installer) and Forge 52.1.22 (official installer, SHA-1 verified). All four passed quick integrity checks and launch planning with Java 25; Modrinth search targets each loader correctly.
- The Java auto-installer was exercised with the official Microsoft OpenJDK 21 zip (about 193 MiB): SHA-256 verified, extracted, installed into `data\java\microsoft-jdk-21`, written to config and selected automatically for a 1.21.1 launch plan.
- A fresh vanilla Minecraft 1.21.1 installation was downloaded from Mojang (3,946 files: 54 libraries, 3,890 asset file tasks covering 3,913 unique objects); quick integrity verification passed. Fabric Loader 0.20.1 for 1.21.1 was installed, and Fabric API and Sodium were downloaded from Modrinth into that instance's isolated `mods` folder.
- Fast integrity checks on two pre-existing instances checked 5,479 and 4,006 files respectively with no problems found. The optional deep SHA-1 scan over the development machine's cloud-backed 1.5 GB asset folder was extremely slow and was not completed; use it as a periodic deep check, while the default launch preflight is the quick existence check.
- Microsoft/Xbox sign-in steps succeeded with a real account up to the Minecraft Services endpoint, which returned the expected `Invalid app registration` 403 while the API access review is pending. No claim of a completed Microsoft-authenticated Minecraft launch is made.
- Windows x64 is the only tested platform. Automatic loader installation supports Fabric, NeoForge, Forge and Quilt; older pre-1.20.2 NeoForge components are not included. Existing loader instances can still be inspected and used for mod downloads when their loader is recognized.
- Java 25 was tested successfully with the installed Minecraft 1.21.1 NeoForge instance. The auto-install helper supports Microsoft OpenJDK 11/17/21/25 only. The optional deep SHA-1 scan is still slow on cloud-backed assets, and Microsoft sign-in remains pending the Mojang API review.

## Personal project note

SwiftStart is an individual, non-commercial project built for personal use. Its current purpose is to complete Mojang's Minecraft Services API review and verify legitimate Microsoft account sign-in. There is no company, commercial service, paid plan, or public binary release associated with this repository.

## Contact / project information

This repository is the project's public information page referenced in its Minecraft API access review. The application Client ID and tenant are recorded in the private review submission and are not needed to read this page.
