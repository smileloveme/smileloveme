<div align="center">
  <a href="https://smileloveme.net/">
    <img src="./assets/studio-hero-banner.png" alt="SmileLoveMe Studio — Calm 4K Aesthetics & Eco PC Care for Windows 10 & 11" width="100%" />
  </a>

  <p>
    <a href="https://smileloveme.net/"><img src="https://img.shields.io/badge/Website-smileloveme.net-0284c7?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
    <img src="https://img.shields.io/badge/Platform-Windows%2010%20%26%2011%20x64-0ea5e9?style=flat-square&logo=windows11&logoColor=white" alt="Windows 10 & 11 x64" />
    <img src="https://img.shields.io/badge/Privileges-Zero%20Admin%20%2F%200%20UAC-10b981?style=flat-square" alt="Zero Admin / 0 UAC" />
    <img src="https://img.shields.io/badge/License-100%25%20Freeware-6366f1?style=flat-square" alt="100% Freeware" />
    <a href="https://smileloveme.net/app-releases/"><img src="https://img.shields.io/badge/Checksums-SHA--256%20Verified-059669?style=flat-square" alt="SHA-256 Verified" /></a>
  </p>
</div>

---

### Flagship Windows 10 & 11 Applications

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Nature21 <code>v2.1.0</code></h3>
      <p><em>4K Multi-Monitor Wallpapers, 2M+ Zen Podcasts, 30,000+ Global FM Radio &amp; Eye Care</em></p>
      <a href="https://smileloveme.net/nature21/">
        <img src="https://smileloveme.net/wp-content/uploads/nature21-wallpapers-v210.png" alt="Nature21 4K Wallpaper Studio" width="100%" />
      </a>
      <ul>
        <li><strong>4K Multi-Monitor Wallpapers:</strong> Bing UHD, curated 4K feeds &amp; personal folders per screen with a live Now Showing bar, 1-click Shuffle, <code>Ctrl+Alt+F</code> favorites &amp; adaptive accent.</li>
        <li><strong>2M+ Zen Podcasts &amp; 30,000+ Global FM:</strong> Stream free RSS podcasts with Global + 15-country charts, Web Audio Smart Silence Trim, Up Next queue, 1-click OPML import/export &amp; System Tray controls, plus instant-start live FM with 3-Band EQ &amp; rain mixes.</li>
        <li><strong>20-20-20 Eye-Care &amp; Pomodoro:</strong> Non-intrusive floating Live Bar breaks, calm breathing &amp; 1-click Clean Desktop.</li>
        <li><strong>Whisper-Light Footprint:</strong> ~9 MB Deep Tray Hibernate, 0 ms instant reopen, 50.27 MB verified setup.</li>
      </ul>
      <p>
        <a href="https://smileloveme.net/get/nature21/"><strong>Download Free (v2.1.0)</strong></a> &middot;
        <a href="https://smileloveme.net/nature21/">Product Page</a> &middot;
        <a href="https://github.com/smileloveme/smileloveme-studio/releases">GitHub Releases</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>SaverPlanet <code>v2.2.2</code></h3>
      <p><em>Eco Power Autopilot, Live CO2 Tracker &amp; Zero-Admin PC Health Forensics</em></p>
      <a href="https://smileloveme.net/saverplanet/">
        <img src="https://smileloveme.net/wp-content/uploads/saverplanet-dashboard-v222.png" alt="SaverPlanet Dashboard" width="100%" />
      </a>
      <ul>
        <li><strong>Eco Autopilot &amp; Max Survival (Up to 2.5x Battery):</strong> Cuts idle watts with Smart Game Guard for full FPS, plus 5 zero-admin OS battery levers &amp; 24/7 Remote Desktop protection.</li>
        <li><strong>Live Power, CO2 &amp; 4-Tier Battery Forecast:</strong> Real multi-component wattage, yearly savings &amp; unplugged runtime vs. Windows default across Max Survival, Eco, Balanced &amp; Max Performance.</li>
        <li><strong>Tri-Vendor 0-UAC Thermals &amp; Used-PC Forensics:</strong> Live NVIDIA/AMD/Intel sensors, 23 ms Battery IOCTL, SMBIOS RAM topology, NVMe S.M.A.R.T. &amp; offline HTML reports.</li>
        <li><strong>Visual Storage Map &amp; Safe Clean-Up:</strong> Disk treemap, duplicate finder, non-admin startup manager &amp; ~13 MB tray sleep (50.70 MB verified setup).</li>
      </ul>
      <p>
        <a href="https://smileloveme.net/get/saverplanet/"><strong>Download Free (v2.2.2)</strong></a> &middot;
        <a href="https://smileloveme.net/saverplanet/">Product Page</a> &middot;
        <a href="https://github.com/smileloveme/smileloveme-studio/releases">GitHub Releases</a>
      </p>
    </td>
  </tr>
</table>

---

### Quick Install (Windows 10 & 11 x64)

```powershell
# Install SaverPlanet via Microsoft WinGet (Official Live)
winget install SmileLoveMe.SaverPlanet

# Install both apps via Official Scoop Bucket (Instant)
scoop bucket add smileloveme https://github.com/smileloveme/scoop-smileloveme
scoop install nature21 saverplanet

# Nature21 on Microsoft WinGet (Azure Sandbox Passed — PR #505178)
# winget install SmileLoveMe.Nature21
```

---

### Engineering Philosophy

- **100% User-Mode, Zero Kernel Drivers:** Every sensor (Win32 Battery IOCTL, Storage S.M.A.R.T., SMBIOS Type 16/17, signed vendor user-mode DLLs) runs strictly without administrator elevation or Ring-0 drivers.
- **Native Performance & Low RAM:** Built on modern `.NET 8`, C#, Win32 P/Invoke, and hardware-accelerated Light Liquid-Glass / Classic WebView2 interfaces with instant toggle parity.
- **Transparent Releases:** Every public installer publishes verifiable SHA-256 checksums on [smileloveme.net/app-releases](https://smileloveme.net/app-releases/) and mirrors cleanly to [smileloveme-studio](https://github.com/smileloveme/smileloveme-studio).

---

### Windows 11 Technical Guides

- [How to Check Used PC Hardware & Laptop Battery Health on Windows 11 (Dell, HP & Lenovo)](https://smileloveme.net/check-used-pc-battery-health-windows-11/)
- [Best 4K Dual-Monitor Wallpapers & 20-20-20 Eye-Care Setup for Windows 11](https://smileloveme.net/4k-dual-monitor-wallpapers-eye-care-windows-11/)
- [How to Reduce Desktop PC Power Usage & Heat on Windows 11 Without Losing FPS](https://smileloveme.net/reduce-pc-power-usage-cooling-windows-11/)
- [How to Check CPU & GPU Temperature on Windows 11 Without Admin or BIOS](https://smileloveme.net/check-cpu-gpu-temp-windows-11-without-admin/)
- [How to Check If Laptop RAM Is Soldered or Upgradeable on Windows 11](https://smileloveme.net/check-soldered-ram-slots-windows-11/)
- [Best Free Lightweight 4K Wallpaper Apps for Windows 11 (Low RAM Alternatives)](https://smileloveme.net/best-free-lightweight-wallpaper-apps-windows-11/)
- [How to Check NVMe SSD Health & Test Fake USB Flash Drives on Windows 11](https://smileloveme.net/check-ssd-health-fake-usb-drive-windows-11/)
- [Best Free Internet Radio & Ambient Rain Focus Apps for Windows 11 (Zero Ads)](https://smileloveme.net/best-free-internet-radio-ambient-focus-app-windows-11/)
- [How to Safely Free Up Disk Space & Speed Up Windows 11 Startup Without Bloatware](https://smileloveme.net/safe-windows-11-disk-cleanup-startup-apps/)

---

<div align="center">
  <a href="https://smileloveme.net/">Official Website</a> &middot;
  <a href="https://smileloveme.net/download-app/">Download Center</a> &middot;
  <a href="https://smileloveme.net/app-releases/">Release Checksums</a> &middot;
  <a href="https://github.com/smileloveme/smileloveme-studio">Release Hub</a> &middot;
  <a href="https://github.com/smileloveme/scoop-smileloveme">Scoop Bucket</a> &middot;
  <a href="https://smileloveme.net/contact/">Contact</a>
</div>
