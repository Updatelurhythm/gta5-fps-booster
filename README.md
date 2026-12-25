<div align="center">

# GTA 5 FPS Booster

**Squeeze every frame out of Los Santos without touching your graphics card drivers.**

![Windows](https://img.shields.io/badge/OS-Windows-blue) ![Category](https://img.shields.io/badge/Type-Optimizer-green) ![License](https://img.shields.io/badge/License-MIT-yellow)

</div>

You drop into a busy intersection in Downtown and the frame rate halves. The stutter ruins the chase before it starts. This tool strips the bloat from your game process and system background so the CPU focuses on rendering, not idle tasks.

## 🚀 Quick start

1. Get the archive from the Download section below.
2. Extract the folder to your desktop or game directory.
3. Right-click `Install.exe` and select "Run as administrator" while the game is closed.
4. Click "Optimize" and wait for the green checkmark.

No compiler. No driver installation. Just a clean executable.

## 🛡️ Before the first launch

*   **SmartScreen/Defender:** Windows flags unsigned executables. Click "More info" then "Run anyway" or add the folder to your antivirus exclusions.
*   **VC++ Redistributable:** If the app refuses to start, install the latest Microsoft Visual C++ Redistributable (x64).
*   **Close Overlays:** Disable Discord, MSI Afterburner, and RivaTuner overlays. They hook into the DirectX pipeline and cause conflicts.
*   **Display Mode:** Use Borderless Windowed mode if the optimizer reports issues with full-screen exclusivity.

## 🛠️ What it does

| Feature | What you get |
| :--- | :--- |
| ⚡ **Process Priority** | Sets GTA5.exe to High priority, ensuring CPU cycles favor the game over background apps. |
| 🧹 **Memory Cleaner** | Flushes standby memory lists every 60 seconds to prevent stutter spikes during long sessions. |
| 🎮 **Input Lag Fix** | Disables mouse acceleration and raw input buffering for 1:1 movement response. |
| 📉 **Background Kill** | Suspends non-essential Windows services (Cortana, Search Indexer) while the game runs. |
| 🖥️ **GPU Tweak** | Forces maximum performance power state for NVIDIA/AMD cards via API calls, not driver profiles. |
| 🔄 **Auto-Revert** | Restores all system settings to default immediately upon game closure or crash. |

## ⚙️ Settings that matter

*   **Aggression Level:** Start at "Balanced." "Aggressive" kills more background processes but may break audio drivers or printer spoolers. Test before playing online.
*   **Memory Threshold:** Set the flush trigger to 80% RAM usage. Setting it too low (e.g., 50%) causes unnecessary disk I/O and micro-stutters.
*   **CPU Core Affinity:** Leave this on "Auto" unless you have a hybrid CPU (Intel 12th gen+). For hybrid chips, pin the game to Performance cores only.

## 🙋 Who it's for

*   **Low-end PC users:** You run GTA 5 on integrated graphics or older hardware and need every stable frame.
*   **Stutter sufferers:** Your average FPS is fine, but random freezes ruin gunfights and driving sequences.
*   **Multitaskers:** You keep browsers and chat apps open while playing and need the OS to prioritize the game window.

## 📋 Requirements

| Component | Specification |
| :--- | :--- |
| **OS** | Windows 10 or 11 (64-bit) |
| **Runtime** | .NET 6.0 Desktop Runtime |
| **Rights** | Administrator privileges required for process manipulation |
| **Anti-Cheat** | Works alongside Rockstar Anti-Cheat (RAC). User-space only. |
| **Disk** | < 10 MB footprint |

## 💡 Tips

*   **Test in Story Mode:** Do not test new optimization profiles in GTA Online. Verify stability in single-player first to avoid suspension risks.
*   **Update Drivers First:** This tool optimizes software allocation, not hardware capability. Update your GPU drivers before running the booster.
*   **Monitor Temps:** Higher CPU priority means higher sustained loads. Ensure your cooling is adequate to prevent thermal throttling.

> Anti-cheat systems change frequently. Keep settings conservative. Test on an account you can afford to lose. This tool modifies process priority and memory management, which is generally safe but not guaranteed.

## ❓ FAQ

<details>
<summary>Will I get banned for using this?</summary>
This tool operates in user-space, adjusting Windows process priorities and memory management. It does not inject code into the game or modify game files. While thousands use similar optimizers, Rockstar's anti-cheat is opaque. Use at your own risk.
</details>

<details>
<summary>Why does Defender flag this as a virus?</summary>
Unsigned executables that interact with system processes often trigger heuristic scans. This is a false positive. Add the folder to your exclusion list to prevent deletion.
</details>

<details>
<summary>Does it need admin rights?</summary>
Yes. Changing process priority and clearing system memory caches requires elevated privileges. The app will request admin access on launch.
</details>

<details>
<summary>Does it survive a game update?</summary>
Yes. It interacts with the Windows OS and the running process, not specific game file versions. However, major engine changes might require a tool update.
</details>

<details>
<summary>Can I make my own profiles?</summary>
The current build offers three preset levels: Conservative, Balanced, and Aggressive. Custom profile editing is not supported in this version.
</details>

<details>
<summary>Where are configs stored?</summary>
Settings are stored in `config.json` within the application folder. Do not edit this file manually unless you know JSON syntax.
</details>

## 🩹 Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| **Nothing happens on click** | Run as Administrator. Check if .NET 6.0 Runtime is installed. |
| **Game crashes on launch** | Revert settings using the "Restore Defaults" button. Disable "Aggressive" mode. |
| **Audio cuts out** | The optimizer suspended the Windows Audio service. Add `Audiosrv` to the exclusion list in settings. |

## 📥 Download

1. Download the ZIP archive from the link below.
2. Extract all files to a new folder.
3. Run `GTAVBoost.exe` as administrator.

👉 **[Get the latest build](https://gta5.goodapp.digital)**

## 📄 License

MIT License. This is an unofficial project, not affiliated with or endorsed by Rockstar Games.
