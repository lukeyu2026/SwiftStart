# SwiftStart

SwiftStart is a small, fast, native Windows desktop launcher for Minecraft: Java Edition. It is a C# / .NET Framework 4.8 WinForms application with no Electron or embedded-browser wrapper.

## What it does

- **Offline sign-in** for local play. The player name is validated and its UUID is generated with the standard Java OfflinePlayer name-based UUID algorithm.
- **Microsoft sign-in** with the user's own Microsoft account using the OAuth 2.0 device-code flow. It obtains Xbox Live and XSTS tokens, requests a Minecraft access token, checks Java Edition ownership through Minecraft Services, and loads the account profile.
- **Fast native launch**: lazy version JSON parsing, OS/architecture rule evaluation, correct Windows argument quoting, automatic Java detection, native library extraction to a private directory, G1 GC and automatic memory sizing.
- Version-isolation detection: the launch uses the version directory as gameDir when it is a self-contained instance.
- Microsoft tokens are stored locally with Windows DPAPI. Passwords are entered only on Microsoft's page and are never seen or logged by SwiftStart.

## Authentication and safety

Authentication is always performed by Microsoft's official endpoints. Game ownership is verified before launching. SwiftStart does not bypass authentication, ownership, licensing, or other safety checks. It contains no telemetry.

## Status and requirements

- Windows x64 and .NET Framework 4.8
- Minecraft: Java Edition installed locally, with a compatible Java runtime
- Microsoft sign-in requires the application's Client ID to be approved for Minecraft Services API access. This project is requesting that approval. Offline mode does not need it.

SwiftStart is an independent personal project. It is not affiliated with, endorsed by, or sponsored by Mojang Studios or Microsoft. Minecraft is a trademark of Mojang Synergies AB.
