# DEX AI Studio · Windows updates

**[Download the portable app](https://github.com/dandusnehith9-rgb/dex-ai-studio-updates/releases/latest/download/DEX-AI-Studio-Portable.exe)** · [Windows installer](https://github.com/dandusnehith9-rgb/dex-ai-studio-updates/releases/latest/download/DEX-AI-Studio-Setup.exe) · [All releases and checksums](https://github.com/dandusnehith9-rgb/dex-ai-studio-updates/releases)

Use the portable executable if you want one file. Use the installer for a Start menu entry and an installed copy of the updater. You do not need to download the companion updater separately.

DEX AI Studio 1.1.1 and later check this repository’s **latest stable release**. Editing the repository or publishing a draft does not trigger an app update. The app offers an update only when it finds a higher version with the right Windows package and a SHA256 digest.

## How releases get here

From 1.4.0 the release also includes a [Windows ZIP](https://github.com/dandusnehith9-rgb/dex-ai-studio-updates/releases/latest/download/DEX-AI-Studio-Windows.zip) containing the installer, portable application, updater, bug reporter and encrypted notebook. The ZIP and both additional executables are included in release verification.

The [source repository](https://github.com/dandusnehith9-rgb/dex-ai-studio) builds and tests the Windows binaries. **Publish Windows update** copies the release assets unchanged and checks their GitHub digests. Maintainers can dispatch it immediately after a source release; a scheduled run also checks hourly. No cross-repository write token is needed. Existing v1.1.0 clients still receive the migration from the source repository.

[Application source and MIT license](https://github.com/dandusnehith9-rgb/dex-ai-studio) · [Installation guide](https://github.com/dandusnehith9-rgb/dex-ai-studio/blob/main/docs/guide.md)
