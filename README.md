# Pip Browser for Windows

Organize tabs into workspaces, save a set of tabs to reopen later, and view two pages side by side.

**[Download the latest preview for Windows x64](https://github.com/Gadonk/pip-browser-releases/releases/latest)** · [All releases](https://github.com/Gadonk/pip-browser-releases/releases)

The installer and browser interface are currently in Danish. You can download Pip without a GitHub or Pip account.

## Install Pip Browser

1. Open the latest release and review the known limitations.
2. Under **Assets**, download the file named `Pip-Browser-Setup-<version>-x64.exe`. The ZIP and TAR archives contain only the download guide.
3. Close Pip if it is running, then open the installer. It installs Pip for your Windows account and lets you add a desktop shortcut. Your default browser stays the same.
4. Open **Pip Browser** from the Windows Start menu.

## Updates

By default, Pip checks GitHub for updates when it starts. To check manually, open the **⋯** menu and select the updates section. Save your work on any open pages before restarting Pip.

Pip verifies the signed update manifest and checks the downloaded installer against it. You only need the `.exe` file for installation. The `latest.json` and `.sha256` files are for verification.

## Known limitations

- Use a supported browser for MitID, online banking, and other sensitive sign-ins while Pip is in preview.
- Workspaces share cookies and sign-in sessions. Keep passwords and other secrets out of quick notes.
- The preview installer has no Windows code-signing certificate. Windows may show **Unknown publisher**. Download the installer only from this repository's releases and stop if you are unsure of its origin.
