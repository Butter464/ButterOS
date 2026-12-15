# ButterOS

Releases for the **ButterOS Installer**.

- **ButterOS Installer.html**: download this once. Put it in the same folder as your ButterOS files (next to the `le games` folder) and open it instead of ButterOS.html. The first time, it installs ButterOS in your browser. After that it starts ButterOS right away and installs updates by itself.
- **ButterOS.html**: the newest ButterOS. The installer downloads it from here.
- **version.json**: tells installers which version is newest. It's signed with the owner's key, and the installer only installs a ButterOS.html that matches it exactly.

To publish an update, replace `ButterOS.html` and `version.json` together, using the files exactly as they were made.

## Betas

`beta/` holds dev builds that aren't announced yet. They're encrypted (`ButterOS.html.enc`), so only owners and people an owner gives beta access to (Control Center → Betas) can open them, through the installer. When a beta is ready for everyone, it's published as the normal `ButterOS.html` + `version.json`.
