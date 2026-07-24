# AltDeck updates

This is the public distribution feed for stable AltDeck desktop updates. It is not the AltDeck source-code repository and does not accept feature requests, account information, or support data.

## Installing AltDeck

Download the newest Windows installer from the [latest release](../../releases/latest), run it, and follow the Windows installer prompts. Existing AltDeck settings and encrypted local account data are kept in place during a normal update.

If AltDeck is already installed, open **Settings → Updates** and choose **Check for updates**. When a newer version is available, review the release notes and select **Download and install**. AltDeck only installs after you confirm the action.

## Release files

Every stable release contains:

- a signed Windows NSIS installer (`.exe`)
- its detached Tauri updater signature (`.exe.sig`)
- `latest.json`, the signed-update manifest used by installed AltDeck apps

The updater verifies the signature with the public key embedded in the installed app before it accepts an update. Do not replace release assets, alter `latest.json`, or use installers from reposted mirrors.

## Release policy

Only stable, production-ready Windows releases are published here. Development, diagnostic, beta, and prerelease builds are intentionally excluded from this feed.

The release notes on each version describe user-visible changes and known considerations. If an update fails to install, download the matching installer directly from that release page and run it manually.

## Support and privacy

For source code, product feedback, or support, use the private AltDeck project channels provided by its maintainers. Never include Roblox session cookies, passwords, signing keys, installer signatures, or other credentials in an issue, screenshot, or message.

## Security reports

Please do not create a public issue for a suspected security problem. Follow the private reporting guidance in [SECURITY.md](SECURITY.md).
