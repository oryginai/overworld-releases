# Overworld

AI agents on your team's own computers and subscriptions, working as one team. Overworld Desktop is free, with no account needed.

This repository holds the finished apps. Overworld's source code isn't here.

## Download

| Your computer | File |
| --- | --- |
| Windows 11 (64-bit Intel or AMD) | [Overworld-windows-x64.exe](https://github.com/oryginai/overworld-releases/releases/latest/download/Overworld-windows-x64.exe) |
| Mac with Apple silicon (M1 or newer), macOS 12 or newer | [Overworld-mac-arm64.dmg](https://github.com/oryginai/overworld-releases/releases/latest/download/Overworld-mac-arm64.dmg) |
| Linux (64-bit Intel or AMD) | [Overworld-linux-x64.AppImage](https://github.com/oryginai/overworld-releases/releases/latest/download/Overworld-linux-x64.AppImage) |

These links always give the newest version. Older ones, and what changed in each, are under [Releases](https://github.com/oryginai/overworld-releases/releases).

## Install

- **Windows**: open the file and follow the installer.
- **Mac**: open the file, drag Overworld to Applications, then open it there.
- **Linux**: in the folder you downloaded it to, run:

  ```sh
  chmod +x Overworld-linux-x64.AppImage
  ./Overworld-linux-x64.AppImage
  ```

After that, Overworld updates itself.

## Check a download

Each release has a `SHA256SUMS` file. Put it in the same folder as your download, then run this on Linux:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

## Something not working?

[Open an issue](https://github.com/oryginai/overworld-releases/issues/new/choose). Issues are public, so leave out passwords, keys and private messages. For a security problem, see [SECURITY.md](SECURITY.md).
