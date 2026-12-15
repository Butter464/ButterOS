# ButterOS

Releases for the **ButterOS Installer**.

- **ButterOS Installer.html**: download this once. Put it in the same folder as your ButterOS files (next to the `le games` folder) and open it instead of ButterOS.html. The first time, it installs ButterOS in your browser. After that it starts ButterOS right away and installs updates by itself.
- **ButterOS.html**: the newest ButterOS. The installer downloads it from here.
- **version.json**: tells installers which version is newest. It's signed with the owner's key, and the installer only installs a ButterOS.html that matches it exactly.

To publish an update, replace `ButterOS.html` and `version.json` together, using the files exactly as they were made.
