<h1 align="center">Sikarugir for macOS</h1>

<p align="center">
  Package a Windows app or game as a Mac application with a Wine wrapper.<br>
  <strong>macOS 14.6 or later</strong> · Intel and Apple silicon
</p>

<p align="center">
  <a href="https://github.com/sikarugir/Sikarugir/releases/latest"><img src="https://img.shields.io/badge/Download%20Latest%20Version-116849?style=for-the-badge" alt="Download Latest Version"></a>
</p>

<p align="center">
  <a href="https://github.com/sikarugir/Sikarugir/releases">All releases</a> ·
  <a href="#install-creator">Installation</a> ·
  <a href="#graphics-options">Graphics</a> ·
  <a href="https://sikarugir.com/">Website</a>
</p>

## Get started

Sikarugir is the successor to Wineskin. **Creator** builds a wrapper that keeps a Windows program, its dependencies and its settings together. You can then launch the program from Finder. Compatibility varies by app and graphics backend.

This community repository indexes releases from Sikarugir-App in the [release index](RELEASES.md). It checks for updates every 15 minutes. The publisher hosts the binaries.

> [!TIP]
> On the latest release page, choose **Download Creator-…tar.xz** in the release notes. The ZIP and TAR.GZ files under **Assets** contain this repository’s files, not the Creator app.

## Install Creator

### From a release

1. Open the [latest Creator release](https://github.com/sikarugir/Sikarugir/releases/latest) and follow the download link to the publisher’s archive.
2. Extract the archive and move **Creator.app** to **Applications**.
3. Open Creator and create a separate wrapper for each Windows app. Use the app’s installer inside its wrapper so its files and settings stay together.

### With Homebrew

If you use [Homebrew](https://brew.sh/), review the [publisher’s tap](https://github.com/Sikarugir-App/homebrew-sikarugir) before trusting it.

```sh
brew trust Sikarugir-App/sikarugir
brew install --cask Sikarugir-App/sikarugir/sikarugir
```

**Apple silicon** requires Rosetta 2. If it is missing, run the following command and review Apple’s prompts.

```sh
/usr/sbin/softwareupdate --install-rosetta
```

## Graphics options

Start with the wrapper defaults. If a game opens to a black screen or renders incorrectly, check which DirectX version it uses and try one change at a time.

| Windows graphics API | Backend | Notes |
| --- | --- | --- |
| DirectDraw | CNC-DDRAW | Default for DirectDraw |
| DirectX 7 and earlier | WineD3D | Older Windows games |
| DirectX 8 and 9 | D9VK | Vulkan on Apple silicon with macOS Tahoe |
| DirectX 10 and 11 | DXMT or DXVK | Metal or Vulkan, respectively |
| DirectX 11 and 12 | D3DMetal | 64-bit apps on Apple silicon |

## Community website and support

Visit [**sikarugir.com**](https://sikarugir.com/) for setup guides and troubleshooting tips.

For a broken download link, [open an issue here](https://github.com/sikarugir/Sikarugir/issues) with the release name and URL. For wrapper troubleshooting, check the [upstream issue tracker](https://github.com/Sikarugir-App/Sikarugir/issues) for your app, macOS version and Mac model.

## Credits and licensing

Sikarugir builds on the work of doh123, [VitorMM](https://github.com/vitor251093), [PaulTheTall](https://www.paulthetall.com/) and [Gcenx](https://github.com/Gcenx). [Support upstream development](https://ko-fi.com/gcenx).

- **Configure.app** is covered by LGPL-2.1. See the [component sources](https://github.com/Sikarugir-App/Sikarugir-foss-sources).
- **Sikarugir Launcher** and **Creator.app 1.0.1 and later** are listed as proprietary by the [original project](https://github.com/Sikarugir-App/Sikarugir#proprietary-components).
- **D3DMetal** has separate terms. Review the [included license](D3DMetal/4.0/License.pdf) before distributing a wrapper.
