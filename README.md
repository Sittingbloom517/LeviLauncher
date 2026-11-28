# LeviLauncher

LeviLauncher is an independent, third-party desktop launcher for Minecraft: Java Edition, built from scratch using C++20, Qt 6 and QML. Its goal is to provide a lightweight, user-friendly way to manage Minecraft installations and accounts on Windows.

**Development status:** v0.3 is an early development build. Microsoft and Minecraft authentication integration is pending approval and end-to-end testing. Launching the game is not yet implemented.

## Features

- Local Minecraft profile management and configurable memory allocation.
- Minecraft version discovery and downloads from Mojang services.
- Library and asset downloads with SHA-1 integrity verification.
- Java detection and persistent local settings.
- Microsoft device-code authentication and Minecraft account management under development.
- Windows DPAPI-protected refresh token storage.

## Technical stack

C++20, Qt 6, QML, CMake, Ninja and MinGW (Windows x64).

## Roadmap

- v0.4: Minecraft launch engine.
- v0.5: Fabric, Forge and NeoForge support.
- v0.6: Modrinth integration.

## Privacy Policy

**Last updated: November 28, 2026**

### Scope and purpose

This policy describes the intended data handling of the LeviLauncher v0.3 development build. Authentication functionality remains subject to service approval and testing.

### Information processed

When users choose to sign in, the launcher is designed to process Microsoft authorization tokens, Xbox authentication responses, Minecraft entitlement information, Minecraft usernames and profile identifiers (UUIDs). Local settings may include installation paths, Java configuration and memory preferences. These data are used to authenticate accounts, verify game access and manage installations.

### Authentication and storage

Users authenticate through Microsoft's official sign-in interface. LeviLauncher does not ask users to enter their Microsoft password into the launcher. Refresh tokens are designed to be encrypted locally using Windows Data Protection API (DPAPI), scoped to the Windows user account. Account information and settings are retained locally as needed for launcher functionality.

### Third-party services

Authentication and game downloads involve Microsoft, Xbox and Minecraft/Mojang services. Requests to those services may include authorization information and ordinary connection metadata, such as IP addresses. Their processing is governed by their own policies:

- [Microsoft Privacy Statement](https://privacy.microsoft.com/privacystatement)
- [Minecraft website](https://www.minecraft.net/)

The project is designed for local operation rather than a developer-operated account or analytics service. The current development build has not undergone an independent privacy or security audit.

### Retention and user controls

Users can remove accounts from the launcher and clear locally stored application data when no longer needed. Removing a local account does not necessarily revoke authorization at Microsoft; users can manage their Microsoft account permissions separately. Users should not share authorization codes, tokens or logs containing credentials.

### Children and family accounts

LeviLauncher is not intended to bypass Microsoft family settings, age restrictions, parental consent or Minecraft ownership requirements. Users must follow the applicable account and service rules.

### Contact and changes

For privacy questions or security concerns, contact the project maintainer through the GitHub repository. Do not publish sensitive account information or authentication tokens in public issues. This policy may be updated as the launcher develops.

## Disclaimer

LeviLauncher is an unofficial, independent project and is not affiliated with, endorsed by, or sponsored by Microsoft, Mojang Studios or Minecraft. Minecraft and associated marks belong to their respective owners. A valid Minecraft entitlement is required to use the game where applicable.
