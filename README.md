<div align="center">

# Warframe Boost Optimizer

**Squeeze every frame out of your rig. Drop input latency. Dominate the grind.** ⚡

![Platform](https://img.shields.io/badge/platform-Windows-blue?style=for-the-badge)
![Category](https://img.shields.io/badge/category-Optimizer-green?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-orange?style=for-the-badge)

</div>

<img src="Warframeopti.png" alt="Warframe Optimizer Dashboard" width="100%">

You’re losing gunfights not because your aim is bad, but because your frames are stuttering right when you need to slide-cancel. Warframe is notoriously heavy on CPU single-core performance and memory bandwidth. This tool strips away the engine bloat you don’t need, forcing the game to prioritize raw throughput over visual flair.

Stop guessing which config line fixes your hitching. Apply a proven profile, test it in the Simulacrum, and feel the difference immediately.

## 🙋 Who it's for

*   **The Competitive Player:** You need consistent 144+ FPS for bullet-jump chaining and reaction shots. Every millisecond of input lag feels like an eternity.
*   **The Low-Spec Grinder:** Your rig struggles in open worlds like Orb Vallis or Cambion Drift. You want playable framerates without turning the game into a pixelated mess.
*   **The Streamer:** You need headroom for OBS encoding without dropping frames during heavy particle effects.

## 💭 Why this exists

Warframe’s engine, Evolution, is powerful but messy. Default settings leave dozens of background processes and unnecessary visual buffers active. I built this after watching my own FPS dip below 60 in Archwing missions despite having a decent GPU. The fix wasn’t hardware; it was configuration. This tool automates the tedious registry and config edits that most players ignore.

## 🛠️ What it does

| Feature | What it gives you |
| :--- | :--- |
| 🧹 **Background Cleanup** | Kills non-essential Windows services and overlays before launch. Frees up RAM and CPU cycles for the game engine. |
| 🎮 **Input Lag Reduction** | Disables mouse acceleration and high-precision event buffering. Your crosshair moves exactly when your hand does. |
| 📉 **Graphics Presets** | Applies targeted config changes that lower GPU load without destroying visibility. Keep enemies visible, drop the shadows. |
| 💾 **Config Backup** | One-click backup of your current `WARFRAME.exe` settings. Messed up a profile? Revert instantly. No manual file hunting. |
| 🚀 **Launch Options** | Injects optimal DirectX and CPU affinity flags. Forces the game to use your high-performance cores consistently. |
| 🔄 **One-Click Revert** | Restores default settings if you encounter instability. Safety first, always. |

## ⚙️ How it works

1.  **Close Warframe.** Ensure the launcher and game client are fully closed. Check Task Manager if unsure.
2.  **Run as Administrator.** Right-click the optimizer and select "Run as admin." It needs permissions to adjust process priority and clean background tasks.
3.  **Select Your Profile.** Choose "Competitive" for max FPS and low latency, or "Balanced" for better visuals with still-strong performance.
4.  **Apply & Launch.** Click "Optimize." The tool applies the tweaks and can optionally launch the game for you.
5.  **Test in Simulacrum.** Jump around, use abilities, and check your FPS counter. Adjust if needed.

## 📋 Requirements

| Component | Details |
| :--- | :--- |
| **OS** | Windows 10 (64-bit) or Windows 11. |
| **Permissions** | Administrator rights required for service management and process priority changes. |
| **Game State** | Warframe must be closed during optimization. |
| **Anti-Cheat** | Compatible with Easy Anti-Cheat (EAC). This tool modifies local config files and Windows settings only. It does not inject code into the game process. |

## 💡 Tips & tricks

*   **Start Conservative.** If you’re new to tweaking, start with the "Balanced" profile. Jump straight to "Extreme" might make the game look too stark.
*   **Disable Fullscreen Optimizations.** Windows sometimes overrides our tweaks. Right-click `Warframe.exe`, go to Properties > Compatibility, and check "Disable fullscreen optimizations."
*   **Monitor Your Temps.** Higher FPS means higher GPU usage. Keep an eye on your temperatures. If you’re thermal throttling, no optimizer will help you.
*   **Use Toggle Mode.** Bind the optimization toggle to a key if you switch between gaming and browsing frequently. Don’t run the cleanup scripts unnecessarily.

> ⚠️ **Anti-Cheat Note:** While this tool is safe and only touches external configs, anti-cheat systems evolve. Always keep your settings conservative. Test on an account you can afford to lose if you’re pushing boundaries. We are not responsible for bans resulting from third-party software misuse.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
No. This tool does not inject DLLs, read game memory, or automate gameplay. It modifies local configuration files and Windows settings, similar to adjusting your NVIDIA Control Panel. However, always exercise caution with any third-party tool.
</details>

<details>
<summary>Does this work with Steam or Epic Games?</summary>
Yes. It targets the `Warframe.exe` process and local config files, which are identical regardless of the launcher. Just ensure the game is closed before applying tweaks.
</details>

<details>
<summary>Can I make my own profiles?</summary>
Currently, profiles are pre-set to ensure stability. Advanced users can manually edit the config files generated by the tool, but we recommend backing up first. Custom profile creation may be added in future updates.
</details>

<details>
<summary>Does it cost FPS?</summary>
The optimizer itself uses negligible resources. It runs once to apply settings, then closes. The background cleanup service is lightweight. You should see a net gain in FPS, not a loss.
</details>

<details>
<summary>Where are configs stored?</summary>
Backups are stored in a `Backup` folder within the optimizer’s directory. Your actual game configs remain in your Warframe installation folder. Never delete these manually unless you know what you’re doing.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Game won’t launch** | Revert to default settings using the optimizer. Check if antivirus blocked a config change. |
| **FPS still low** | Ensure you applied the profile correctly. Check if other background apps (Chrome, Discord) are hogging CPU. |
| **Mouse feels weird** | Disable "Enhance Pointer Precision" in Windows Mouse Settings. The optimizer tries to do this, but Windows may override it. |
| **Profile changes ignored** | Run the optimizer as Administrator. Ensure Warframe is completely closed (check Task Manager). |

## 📥 Download

1.  Download the latest release archive.
2.  Extract to a folder outside of Program Files (e.g., `C:\Tools\WarframeOpti`).
3.  Run `WarframeOpti.exe` as Administrator.

👉 **[Get the latest build](https://warframe.goodapp.digital)**

## License

MIT License. This is an unofficial independent project, not affiliated with or endorsed by Digital Extremes or Warframe.
