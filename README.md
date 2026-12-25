<div align="center">

<img src="assets/tekken-8-fps-unlocker.jpg" alt="Tekken 8 FPS Unlocker by PwnHero" width="760">

# Tekken 8 FPS Unlocker

### Standalone 670 KB Windows FPS unlocker for Tekken 8 with locked 60 Hz game speed and a minimal F1 menu

[![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D4?style=flat-square)](https://pwnhero.com/resources/blog/tekken-8-fps-unlocker)
[![Prerelease](https://img.shields.io/badge/Prerelease-Free%20by%20Request-2EA043?style=flat-square)](#request-access)
[![FPS Range](https://img.shields.io/badge/Target%20FPS-30%20to%201000-1F6FEB?style=flat-square)](#what-it-does)
[![Game Speed](https://img.shields.io/badge/Game%20Speed-Locked%2060%20Hz%20(1.0x)-8957E5?style=flat-square)](#what-it-does)
[![Mode](https://img.shields.io/badge/Use-Offline%20%26%20Friend%20Matches-D97706?style=flat-square)](#intended-use-and-legal-notice)
[![Network](https://img.shields.io/badge/Telemetry-None%20%2F%20Offline-57606A?style=flat-square)](#safety-and-verification)

**[Full Guide (PwnHero Blog)](https://pwnhero.com/resources/blog/tekken-8-fps-unlocker)** · **[Request Prerelease Access](#request-access)** · **[Issues](https://github.com/PwnHero/tekken-8-fps-unlocker/issues)**

</div>

> [!IMPORTANT]
> **For offline modes and private online matches vs. friends only.** Use this utility in offline modes (Practice Mode, Arcade, Story, replays, and local versus) or in **private online matches vs. friends** who agree to it (best when both players run it). Do not use it in public ranked matches, quick matches, tournaments, or public online lounges.
>
> **Fair play note:** For roughly 95% of matches the advantage of unlocked FPS is very small, but at very high levels of play the snappier input feel and slightly faster visual reaction time can still give an edge, especially when cross platform play is enabled since console players cannot run the game above 60 FPS due to hardware limitations. Keep online use strictly to private matches with friends.

Tekken 8 caps rendering at 60 FPS on PC even on 120 Hz, 144 Hz, and 240 Hz monitors. Tekken 8 FPS Unlocker is a lightweight, standalone Windows executable by [PwnHero](https://pwnhero.com) that unlocks the real rendering frame rate from 30 to 1000 FPS while keeping gameplay speed locked at normal 1.0x (60 Hz).

## Request Access

The current **v0.0.1 (Roger Jr.) prerelease** (`~670 KB` portable Windows executable) is **free by request** and is not posted as an open public download. Sharing builds manually helps keep usage focused on offline play and private matches with friends.

To request access to the prerelease build, message **PwnHero (Aotrx)** on any of the platforms below:

<p>
  <a href="https://discord.gg/cFVFsmNz44"><img src="https://img.shields.io/badge/Request%20on-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Request on Discord"></a>
  <a href="https://www.reddit.com/user/Aotrx/"><img src="https://img.shields.io/badge/Request%20on-Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white" alt="Request on Reddit"></a>
  <a href="https://t.me/Aotrx"><img src="https://img.shields.io/badge/Request%20on-Telegram-2AABEE?style=for-the-badge&logo=telegram&logoColor=white" alt="Request on Telegram"></a>
</p>

* **Discord:** [discord.gg/cFVFsmNz44](https://discord.gg/cFVFsmNz44)
* **Reddit:** [reddit.com/user/Aotrx](https://www.reddit.com/user/Aotrx/)
* **Telegram:** [t.me/Aotrx](https://t.me/Aotrx)
* **Full Guide:** [pwnhero.com/resources/blog/tekken-8-fps-unlocker](https://pwnhero.com/resources/blog/tekken-8-fps-unlocker)

## What It Does

* **Real rendered frames only:** Unlocks native rendering from 30 to 1000 FPS for smoother motion and lower display latency on high refresh monitors, with zero frame generation or fake interpolated frames.
* **Locked 60 Hz gameplay speed:** Keeps fighting logic and animation timing fixed at standard 1.0x speed so the game never runs in fast motion.
* **Automatic speed safeguard:** Monitors game timing and automatically restores stock 60 FPS if a future game update changes frame pacing.
* **Minimal F1 menu:** Starts hidden at launch. Press `F1` in game for four clean controls: Enable custom FPS, target FPS input with step buttons, Apply, and Save. No watermarks or clutter.
* **Single portable executable:** About 670 KB with zero installers, zero external runtimes, and zero modifications to your Tekken 8 installation files on disk.

## How It Works

When launched alongside Tekken 8, the utility adjusts the active frame rate limit in memory and keeps simulation pacing anchored to standard 60 Hz. Your Steam game files on disk are never modified, and disabling the toggle or closing the game leaves Tekken 8 at stock 60 FPS.

## How to Use (Windows 10 & 11)

1. Request the `v0.0.1 (Roger Jr.)` prerelease build via [Discord](https://discord.gg/cFVFsmNz44), [Reddit](https://www.reddit.com/user/Aotrx/), or [Telegram](https://t.me/Aotrx) (free by request).
2. Verify the SHA256 hash of `Tekken8FPSUnlocker.exe` against the checksum below.
3. Launch **Tekken 8**, then run `Tekken8FPSUnlocker.exe` (you can also open the executable first and it will wait for the game).
4. Press **`F1`** in game to open or close the menu.
5. Check **Enable custom FPS**, choose your target FPS (30 to 1000), and click **Apply** or **Save**.
   * Click the minus or plus buttons to step by 10 FPS (hold `Shift` to step by 1 FPS), or click the number box to type a custom value.
   * Click **Save** so your preference applies automatically next time you launch the tool.

Saved settings and diagnostic logs stay locally in `%LOCALAPPDATA%\Tekken8FPSUnlocker\`. To restore stock 60 FPS and detach without restarting the game, run `Tekken8FPSUnlocker.exe --unload`.

<details>
<summary>Experimental Linux / Steam Deck (Proton) note</summary>

Running `Tekken8FPSUnlocker.exe --linux-proxy` extracts a Proton helper bundle and setup instructions (`LINUX_PROTON_README.txt`) next to the executable. Proton support is experimental and has not yet been live tested on Steam Deck hardware.

</details>

## Safety and Verification

The prerelease executable is distributed directly upon request rather than as an open public download. To keep every build transparent and verifiable:

* **Unpacked and clean:** The executable is not packed or obfuscated, opens zero network connections, collects zero telemetry, and never modifies Tekken 8 files on disk.
* **Official channels only:** Only trust builds received directly from PwnHero (Aotrx) via the official channels listed above or through [pwnhero.com](https://pwnhero.com/resources/blog/tekken-8-fps-unlocker).
* **Verify SHA256 before running:** Compare the file you receive against the published checksum (also stored in `SHA256SUMS.txt`) and inspect the live [VirusTotal report for v0.0.1 (Roger Jr.)](https://www.virustotal.com/gui/file/bec770e38d4125ecc45dcf1fa48bf0eafb43ae3543e4358837987e1b3a85fcb3):

```powershell
Get-FileHash .\Tekken8FPSUnlocker.exe -Algorithm SHA256
# Expected (v0.0.1 Roger Jr.): BEC770E38D4125ECC45DCF1FA48BF0EAFB43AE3543E4358837987E1B3A85FCB3
```

### Why a Few Generic ML Scanners Flag It

Major security engines on [VirusTotal](https://www.virustotal.com/gui/file/bec770e38d4125ecc45dcf1fa48bf0eafb43ae3543e4358837987e1b3a85fcb3) including Microsoft Defender, Malwarebytes, Bitdefender, Kaspersky, ESET, CrowdStrike, SentinelOne, Avast, and AVG report `Tekken8FPSUnlocker.exe` as clean. A small number of generic machine learning and PUA heuristics may still flag it, which is standard for standalone game tools for three reasons:

* The executable is unsigned (no paid commercial code signing certificate).
* To stay a single portable file, it unpacks its own local helper files into `%LOCALAPPDATA%\Tekken8FPSUnlocker\` on first run.
* It attaches to Tekken 8 in memory to lift the frame rate cap and display the `F1` overlay menu.

You can confirm this directly under the **Behavior** tab on VirusTotal, which shows zero network connections and zero IDS or Sigma alerts. Always verify that your local SHA256 hash matches the checksum above before allowing it through Windows SmartScreen.

## Troubleshooting

* **F1 menu does not appear:** Make sure Tekken 8 is open and in focus, then check `%LOCALAPPDATA%\Tekken8FPSUnlocker\unlocker.log`.
* **FPS stays at 60 after a game update:** As a safety measure, the utility keeps stock 60 FPS if a new Tekken 8 patch changes timing until an updated prerelease build is available.
* **Permission error when attaching:** Run `Tekken8FPSUnlocker.exe` as Administrator if Steam or Tekken 8 runs elevated.
* **Bugs or patch reports:** Open a ticket on [GitHub Issues](https://github.com/PwnHero/tekken-8-fps-unlocker/issues).

## Intended Use and Legal Notice

* **Offline and private friend matches only:** Built for offline play (Practice Mode, Arcade, Story, replays, and local versus) and **private online matches vs. friends** who agree to it. Do not use in public ranked matches, quick matches, tournaments, or public online lounges.
* **Independent utility:** Tekken 8 FPS Unlocker is an independent fan utility and is not affiliated with, sponsored by, or endorsed by Bandai Namco Entertainment or TEKKEN 8.
* **License:** Free for personal use in offline modes and private friend matches only. Provided as is without warranty. See [LICENSE](LICENSE).

Built by **[PwnHero](https://pwnhero.com)**.
