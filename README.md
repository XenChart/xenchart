<a href="https://github.com/XenChart/release/releases/latest"><img src="assets/header.svg" width="100%" alt="Xenon Terminal, the desktop trading terminal by XenChart"></a>

<p>
<a href="https://github.com/XenChart/release/releases/latest"><img src="https://img.shields.io/github/v/release/XenChart/release?style=flat-square&label=VERSION&color=5846c4&labelColor=11141d" alt="Latest version"></a>
<img src="https://img.shields.io/badge/STATUS-PUBLIC%20BETA-5846c4?style=flat-square&labelColor=11141d" alt="Status: public beta">
</p>

<code><a href="#download">DOWNLOAD</a></code>&nbsp;
<code><a href="#install">INSTALL</a></code>&nbsp;
<code><a href="#updates">UPDATES</a></code>&nbsp;
<code><a href="#account-and-privacy">ACCOUNT</a></code>&nbsp;
<code><a href="#report-a-problem">REPORT</a></code>

---

## Download

Open the [latest release](https://github.com/XenChart/release/releases/latest) and take the file for your computer.

| System | Chip | File ends with |
|:--|:--|:--|
| macOS | Apple Silicon, M1 and later | `_aarch64.dmg` |
| macOS | Intel | `_x64.dmg` |
| Windows 10 / 11 | 64-bit | `_x64-setup.exe` |
| Linux | any distribution | `.AppImage` |
| Linux | Debian / Ubuntu | `.deb` |

To tell which Mac you have, open the Apple menu, choose **About This Mac**, and read the **Chip** or **Processor** line.

The `.sig`, `.tar.gz` and `latest.json` files in a release belong to the updater. You do not need them.

---

## Install

Beta builds are not signed with a paid developer certificate, so your system asks you to confirm the first launch. This is expected.

### macOS

1. Open the `.dmg` and drag **Xenon Terminal** into **Applications**.
2. Open the app. macOS says it was not opened and offers **Move to Trash**. Click **Done** instead.
3. Open **System Settings → Privacy & Security**, find the message about Xenon Terminal, and click **Open Anyway**.

If macOS says the app is damaged, run this once in Terminal, then open the app again:

```bash
xattr -cr "/Applications/Xenon Terminal.app"
```

### Windows

1. Run the `-setup.exe` file.
2. If SmartScreen shows "Windows protected your PC", click **More info**, then **Run anyway**.

### Linux

```bash
# AppImage
chmod +x Xenon*.AppImage
./Xenon*.AppImage

# Debian / Ubuntu
sudo apt install ./Xenon*.deb
```

---

## Updates

Xenon Terminal checks this repository shortly after it starts. When a new version exists, an **Update** button appears in the top bar. One click downloads the update, verifies its signature, and restarts the app.

The `.deb` package does not update itself. On Linux, use the AppImage if you want automatic updates.

---

## Account and privacy

| | |
|:--|:--|
| `SIGN-IN` | Enter your email, then the 6-digit code sent to it. There is no password. If the code does not arrive within a minute, check your spam folder. |
| `PRIVACY` | Crash reports stay off until you turn them on in **Profile → Privacy**. You can turn them off again at any time. |
| `MT5` | Connects to a MetaTrader 5 terminal running on the same computer. MT5 Cloud is coming soon. |

---

## Report a problem

Open an issue in the [Issues](https://github.com/XenChart/release/issues) tab with:

- your system, for example `macOS 15, Apple Silicon` or `Windows 11`
- the app version you installed
- what you did, what you expected, and what happened instead

Do not post account numbers, pairing codes, or passwords in an issue.

---

<sub>Trading involves risk of loss. Xenon Terminal is a charting and order-entry tool and does not provide financial advice. Beta software can contain defects; verify your orders in your broker's own platform.</sub>

<sub>© XenChart</sub>
