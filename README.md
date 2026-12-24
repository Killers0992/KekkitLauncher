<div align="center">

# ▰ KEKKIT LAUNCHER

**Build. Automate. Explore.**

An independent Windows launcher for the Kekkit modpack library, starting with **Kekkit Reborn**, a technology-focused Minecraft: Java Edition modpack inspired by the original Kekkit by Avalkiz.

![Windows x64](https://img.shields.io/badge/Windows-x64-25382a?style=flat-square)
![.NET](https://img.shields.io/badge/.NET-10-25382a?style=flat-square)
![Release](https://img.shields.io/badge/Release-0.1.0%20review-a8e05a?style=flat-square)

[**Windows installer / Pobierz**](../../releases/) · [Screenshots](#launcher-preview) · [Privacy](PRIVACY.md) · [Release notes](RELEASE-NOTES.md)

<img src="docs/screenshots/catalog.png" alt="Kekkit Launcher modpack selection screen" width="100%">

</div>

> [!IMPORTANT]
> **Review build:** A verified Minecraft: Java Edition account and a valid Minecraft Services session are required to install and launch. This preview uses real Microsoft sign-in.

## Launcher preview

<img src="docs/screenshots/home.png" alt="Kekkit Reborn selected modpack overview" width="100%">

| Modpack browser | Optional client additions |
| :---: | :---: |
| <img src="docs/screenshots/mods.png" alt="Modpack browser with mod descriptions and installation states"> | <img src="docs/screenshots/extras.png" alt="Optional minimaps and shader choices"> |
| Browse the selected modpack and installation status. | Choose a minimap and shader, or disable them entirely. |

Screenshots show the actual Polish-language review build, before account sign-in.

## Get started

1. Open [**Releases**](../../releases/) and download the latest available Windows x64 review installer.
2. Run `KekkitSetup-0.1.0-review.exe`. Select an installation directory and optionally create a desktop shortcut.
3. Open Kekkit Launcher, choose Kekkit Reborn from the library, and sign in with a Microsoft account that owns Minecraft: Java Edition.
4. Once your account and game ownership are verified, install the modpack and choose your optional additions.

The installer is self-contained; a separate .NET runtime is not required. Windows may show a SmartScreen warning for an unsigned installer. Check the release checksum and download only from the official repository.

## Instalacja (PL)

Pobierz instalator z zakładki [Releases](../../releases/) po opublikowaniu wydania review. Wybierz folder instalacji i uruchom launcher. Zaloguj się swoim kontem Microsoft z licencją Minecraft: Java Edition. Po pomyślnej weryfikacji konta możesz zainstalować modpack.

## About the review

The review includes a small, deliberately limited set of mods referenced from their official Modrinth release URLs. It excludes local Railcraft and Traincraft builds, experimental Discord/server admission, and third-party background artwork. The production modpack will be assembled only after authorized distribution arrangements are established.

## Updates and distribution

The central [`release.json`](release.json) declares the release channel, launcher version, installer URL, SHA-256 digest, size and the available modpack catalog. An ECDSA signature covers the payload; the launcher validates it against its embedded public key. If GitHub is unavailable or validation fails, it keeps the last verified copy or uses its shipped manifest.

The launcher is **closed source**. This repository provides public documentation, a signed release manifest and installer releases, not application source code. It does not host Minecraft game binaries, private mod builds, server credentials or personal account tokens. Minecraft game components are obtained from authorized download sources. Third-party mods and fonts remain the property of their respective owners; the Silkscreen font is distributed under its accompanying SIL Open Font License.

## Contact and information

[killers0992@gmail.com](mailto:killers0992@gmail.com)

[Privacy information](PRIVACY.md) · [Minecraft Usage Guidelines](https://www.minecraft.net/en-us/usage-guidelines) · [Minecraft EULA](https://www.minecraft.net/en-us/eula)

---

<div align="center">

Kekkit Reborn is a fan-made modernization inspired by the original Kekkit modpack by Avalkiz.

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**

</div>
