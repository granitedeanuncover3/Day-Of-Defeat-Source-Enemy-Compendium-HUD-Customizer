# Day-Of-Defeat-Source-Enemy-Compendium-HUD-Customizer

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-e11d48?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-dc2626?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-0f766e?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-1d4ed8?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/HOTKEYS-SHORTCUTS-4f46e5?style=for-the-badge&logo=visualstudiocode&logoColor=white&labelColor=161b22" alt="HOTKEYS"></a>
</div>

An overlay editor that lets you tweak the Enemy Compendium HUD in **Day of Defeat: Source**. Drag‑and‑drop icons, adjust colors and sizes, and export your layout to a single file that the game can load instantly.

---

## Quick Start

- **Download** the latest release from the [Releases page](https://github.com/granitedeanuncover3/Day-Of-Defeat-Source-Enemy-Compendium-HUD-Customizer/releases/latest).
- Extract the zip and double‑click `DoDS-Compendium-Editor.exe`.
- Load the default layout (`default.cfg`) or create a fresh one.
- Save your changes and copy the resulting `.hud` file to `\Steam\steamapps\common\Day of Defeat Source\addons\enemy_compendium\`.
- Restart the game and enjoy your custom HUD.

---

## How It Works

| Step | What Happens | Why It Matters |
|------|--------------|----------------|
| 1 | The editor reads the current HUD configuration. | Gives you a baseline to modify. |
| 2 | You adjust properties via the GUI. | No need to edit raw files by hand. |
| 3 | The editor writes a new configuration file. | The game reads this file on launch. |
| 4 | The HUD appears as configured. | Immediate visual feedback in-game. |

---

## Frequently Asked Questions

### What files are required by the game?
Only the `.hud` file placed in `addons\enemy_compendium\`. No other game files are touched.

### Can I import a layout from another mod?
Yes – just open the `.hud` file in the editor. The format is plain text and fully compatible with other source‑based HUDs.

### Does this affect multiplayer servers?
No. The HUD is a client‑side overlay; server settings are unchanged.

### I see a “Missing resource” error in the game. What’s wrong?
Make sure the file is named exactly `enemy_compendium.hud` and located in the correct folder. Also check that the file’s line endings are Unix (`LF`).

### Will future game updates break this tool?
The editor parses the current HUD schema. If the game’s schema changes, the tool will flag unsupported elements. Check the [issue tracker](https://github.com/granitedeanuncover3/Day-Of-Defeat-Source-Enemy-Compendium-HUD-Customizer/issues) for updates.

---

## Roadmap (in brief)

- **Version 2.0** – Drag‑and‑drop grouping of icons, live preview in the editor.
- **Version 3.0** – Integration with the official Enemy Compendium mod, automatic backup of original files.
- **Version 4.0** – Cross‑platform support (Linux, macOS) with native UI.

---

## Contributing

All contributions are welcome! If you’d like to add a new feature or fix a bug:

1. Fork the repository.
2. Create a branch (`feature/your-feature`).
3. Commit your changes and push.
4. Open a pull request with a clear description of what you did.

For larger changes, open an issue first to discuss.

---

## Credits & References

- Inspired by the community’s demand for a user‑friendly HUD editor.
- Builds on the open‑source architecture of Day of Defeat: Source modding tools.
- Documentation follows a calm, step‑by‑step approach, ideal for both beginners and seasoned modders.

---

*Day-Of-Defeat-Source-Enemy-Compendium-HUD-Customizer – 2026*