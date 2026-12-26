# Pip Browser for Windows

Organize tabs into workspaces, save a set of tabs to reopen later, and view two pages side by side.

**[Download the latest preview for Windows x64](https://github.com/Gadonk/pip-browser-releases/releases/latest)** · [All releases](https://github.com/Gadonk/pip-browser-releases/releases)

You can download and use Pip without a GitHub or Pip account.

## Try the Windows preview

- Choose **⋯ → Import browser data** to preview bookmarks and optional history from another browser. You can also import an HTML bookmarks file. Pip skips duplicates and leaves passwords and cookies behind.
- Links that open in new tabs load in the background. To switch immediately, turn on **Settings → Tabs → Switch to new tabs opened from links**. **Ctrl + T** still takes you straight to a new blank tab.
- Right-click the address bar or press **Shift + F10** to use **Paste and go**.
- **Try saving a fictional login.** On supported HTTPS forms, Pip asks whether to save your login or update a saved password. Choose **Review**, unlock the vault and check the site and username. Confirm only after the site accepts the sign-in or password change. Updating a saved password requires your master password again.
- **Fill a saved login.** Click the username or email field and select **Choose a login**. You decide when to submit the form. To turn off save prompts, go to **Settings → Local data → Offer to save or update passwords**.
- **Try a Pip account.** Open the profile menu and select **Pip account → Create account** when registration is open. Use a test account and a unique test password. Each account has a separate local profile. Signing out returns you to your original profile.

## Choose your language

Starting with version 0.2.3, the Windows installer and Pip Browser default to English. Choose **Dansk** in the first setup dialog to start a new profile in Danish.

To switch at any time, open **Settings → Language** or press **Ctrl + ,** and choose **English** or **Dansk**. Pip updates its menus immediately and remembers your choice after restarts and upgrades.

## Install Pip Browser

1. Open the latest release and review the known limitations.
2. Under **Assets**, download the file named `Pip-Browser-Setup-<version>-x64.exe`. The ZIP and TAR archives contain only the download guide.
3. Run the installer for your Windows account. Starting with installer 0.2.4, you can leave Pip open. Your default browser stays the same.
4. If Pip is running, choose whether to restart it when setup finishes or keep working. The next time you start **Pip Browser** from the Windows Start menu, it uses the new version.

If an older installer reports **DeleteFile failed** with code 5, choose **Cancel installation** and confirm. Wait for that installer to exit, then run installer 0.2.4 or later. Avoid skipping files.

## Updates

If you are upgrading from 0.2.3 or earlier, the built-in updater installs on exit. To upgrade while Pip stays open, download and run the latest installer directly.

By default, Pip checks GitHub for updates at startup. You can also select **⋯ → Updates → Check for updates**. Starting with Pip 0.2.4, the browser installs verified updates in the background. When an update is ready, choose **Restart now** or **At next launch**. Save your work on open pages before restarting Pip. Windows can stay running.

Pip verifies the signed update manifest and checks the downloaded installer against it. You only need the `.exe` file for installation. The `latest.json` and `.sha256` files are for verification.

## Known limitations

- **Use fictional logins only in Pip Passwords.** The vault and login suggestions are experimental and await an independent security review. Keep real passwords in your existing password manager.
- The account preview currently has no email verification, password reset, passkeys or cross-device sync. You can use the local password vault without a Pip account.
- Use a supported browser for MitID, online banking, and other sensitive sign-ins while Pip is in preview.
- Workspaces share cookies and sign-in sessions. Keep passwords and other secrets out of quick notes.
- The preview installer has no Windows code-signing certificate. Windows may show **Unknown publisher**. Download the installer only from this repository's releases and stop if you are unsure of its origin.
