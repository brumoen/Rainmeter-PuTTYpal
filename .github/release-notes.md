## PuTTYpal for Rainmeter {{VERSION}}

A Rainmeter conversion of **PuTTYpal**, the Windows Sidebar gadget by Matt Dwyer.
It keeps the idea of the original, a one-click list of your saved PuTTY sessions on the desktop, as a skin for current Windows versions.

{{CHANGES}}

### What it does
- Lists all your saved PuTTY sessions, read directly from the registry through a PowerShell script.
- Click a session to open PuTTY connected to it (`putty.exe -load "<session>"`).
- The footer has a button to launch PuTTY itself and a refresh button.
- The list re-scans automatically (every 60 seconds by default) and updates when you add or remove a session in PuTTY.

### Settings
- Right-click the skin and choose **Edit settings** (opens `@Resources\Variables.inc`) to set the path to `putty.exe`, the skin width, the refresh interval and the colours. Save, then choose **Refresh skin**.
- Your settings are kept when you upgrade, as long as the installer's "Backup skins" option stays on (the default). Upgrading from 1.1 resets them once, so note any changes first.

### Requirements
- Rainmeter 4.3 or later and PuTTY.

### Install
- Download the `.rmskin` package and open it. Rainmeter installs and loads the skin.

### Known limitations
- The "Default Settings" entry is hidden.
- Session names containing `#`, `[` or `]` may not display or launch correctly.

Based on the original PuTTYpal gadget by Matt Dwyer. PuTTY is by Simon Tatham.
