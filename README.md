# PipSurfer for Windows

Organize tabs into workspaces, save a set of tabs to reopen later, and view two pages side by side.

**[Download the latest preview for Windows x64](https://github.com/Gadonk/pip-browser-releases/releases/latest)** · [All releases](https://github.com/Gadonk/pip-browser-releases/releases)

You can download and use Pip without a GitHub or Pip account.

## PipSurfer 0.3.2 Alpha

This public test build is under development. It uses standalone Chromium and includes ShadowSurfer. Back up your profile before upgrading. Use test data and expect incomplete features. Protected streaming, including Netflix, may fail.

This update speeds up Windows startup and fixes a P03 error when sync changes your profile just before PipSurfer saves your tabs.

If you have 0.3.1, 0.3.0 or 0.2.10 installed, open **⋯ → Updates → Update**. Once installation finishes, choose **Restart now** or **At next launch**. The installer keeps the historical Pip Browser filename for update compatibility.

## Try the Windows preview

- **Meet PipSurfer.** Pip Browser has a new name. Look for the violet sparrow on Windows. Choose **Customize → PipSurfer design** on a new tab to toggle the artwork. Reduced motion skips the surfing animation.
- **Use the bookmarks bar.** Click the star or press **Ctrl + D** to save a page below the address bar. Open **Settings → Bookmarks bar** to choose **Always**, **Only on new tabs** or **Never**. Press **Ctrl + Shift + B** to show or hide the bar.
- **Open a bookmark in a new tab.** Middle-click or Ctrl-click it. Right-click or press **Shift + F10** to copy its address or remove it. Select **More bookmarks** to jump to the first item that does not fit. Select **All bookmarks** to search the full list.
- Choose **⋯ → Import browser data** to preview bookmarks and optional history from another browser. You can also import an HTML bookmarks file. Pip skips duplicates and leaves passwords and cookies behind.
- Links that open in new tabs load in the background. To switch immediately, turn on **Settings → Tabs → Switch to new tabs opened from links**. **Ctrl + T** still takes you straight to a new blank tab.
- Right-click the address bar or press **Shift + F10** to use **Paste and go**.
- **Try saving a fictional login.** On supported HTTPS forms, Pip asks whether to save your login or update a saved password. Choose **Review**, unlock the vault and check the site and username. Confirm only after the site accepts the sign-in or password change. Updating a saved password requires your master password again.
- **Fill a saved login.** Click the username or email field and select **Choose a login**. You decide when to submit the form. To turn off save prompts, go to **Settings → Local data → Offer to save or update passwords**.
- **Try a Pip account.** Open the profile menu and select **Pip account → Create account** when registration is open. Use a test account and a unique test password. Each account has a separate local profile. Signing out returns you to your original profile.
- **Test appearance sync.** Open **Pip account → Sync appearance** to share your theme, built-in background and clock setting.
- **Test bookmark sync.** Use **Pip account → Sync bookmarks and folders** to choose what to include. New account-managed copies do not require a separate personal key. Keep any existing recovery keys safe.

## Language

PipSurfer 0.3.2 Alpha and Windows Setup are available in English only. Your earlier language preference is preserved.

## Install PipSurfer

1. Open the latest release and review the known limitations.
2. Under **Assets**, download the file named `Pip-Browser-Setup-<version>-x64.exe`. The ZIP and TAR archives contain only the download guide.
3. Run the installer for your Windows account. Starting with installer 0.2.4, you can leave Pip open. Your default browser stays the same.
4. If Pip is running, choose whether to restart it when setup finishes or keep working. The next time you start **PipSurfer** from the Windows Start menu, it uses the new version.

If an older installer reports **DeleteFile failed** with code 5, choose **Cancel installation** and confirm. Wait for that installer to exit, then run installer 0.2.4 or later. Avoid skipping files.

## Updates

If you are upgrading from 0.2.3 or earlier, the built-in updater installs on exit. To upgrade while Pip stays open, download and run the latest installer directly.

Select **⋯ → Updates → Update** to check for a new version. Pip also checks at startup by default. If you turned off automatic checks in an earlier version, Pip keeps that choice and waits for you to select **Update**.

In 0.2.9, the button is called **Check for updates**. If your older installation cannot find the new version, run the latest installer from this page once. You can leave Pip open.

Pip installs verified updates in the background. When an update is ready, choose **Restart now** or **At next launch**. Save your work on open pages before restarting Pip. Windows can stay running.

Pip verifies the signed update manifest and checks the downloaded installer against it. You only need the `.exe` file for installation. The `latest.json` and `.sha256` files are for verification.

## Known limitations

- Two-PC sync, Windows default browser selection, extension compatibility and protected playback are still being tested. Netflix may report E100. Keep a backup and use test data. Report installation or update failures with the Windows version and error text, without credentials.

- **Use fictional logins only in Pip Passwords.** The vault and login suggestions are experimental and await an independent security review. Keep real passwords in your existing password manager.
- The account preview currently has no email verification, password reset or passkeys. You can use the local password vault without a Pip account.
- Sync is optional. Signing out or stopping sync removes the corresponding key from that PC. The encrypted copy remains on the server. Keep your recovery keys safe. This preview has no key reset or server deletion control. Use test data while sync is in preview.
- Use a supported browser for MitID, online banking, and other sensitive sign-ins while Pip is in preview.
- Workspaces share cookies and sign-in sessions. Keep passwords and other secrets out of quick notes.
- The preview installer has no Windows code-signing certificate. Windows may show **Unknown publisher**. Download the installer only from this repository's releases and stop if you are unsure of its origin.
