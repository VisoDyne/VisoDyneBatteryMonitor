# VisoDyne Battery Monitor for Windows and Linux

**Check Bluetooth and 2.4 GHz wireless device battery levels from your system tray.** [VisoDyne Battery Monitor](https://visodyne.com/en/battery-monitor) tracks supported AirPods, earbuds, headphones, gaming headsets, wireless mice, keyboards, and game controllers, with low-battery alerts so you know when to recharge.

[Get it from the Microsoft Store](https://apps.microsoft.com/detail/xpfpjch810mwl0) | [Download classic Windows setup](https://download.visodyne.com/v1/batterymonitor/setup) | [Supported devices](https://visodyne.com/en/battery-monitor/supported-devices) | [Official product page](https://visodyne.com/en/battery-monitor)

<p align="center">
  <img src="assets/screenshots/application-light.png" alt="VisoDyne Battery Monitor device overview in light theme" width="360">
  <img src="assets/screenshots/application-dark.png" alt="VisoDyne Battery Monitor device overview in dark theme" width="360">
</p>

## Download VisoDyne Battery Monitor

Windows 10 and 11:

- **[Microsoft Store](https://apps.microsoft.com/detail/xpfpjch810mwl0)** - install VisoDyne Battery Monitor from its Windows Store listing.
- **Classic setup:** [x64](https://download.visodyne.com/v1/batterymonitor/setup) or [ARM64](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/Setup/VisoDyneBatteryMonitorSetup-1.1-arm64.exe).

Both versions include the **free Community edition** and a **free trial of Pro features**. The same VisoDyne Pro license key works with both versions.

Linux downloads require an x86-64 PC; Linux ARM64 is not supported:

- [DEB for Ubuntu 24.04/26.04](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.28/visodyne-battery-monitor_1.28_amd64.deb) or [RPM for Fedora 45 / Enterprise Linux 10](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.28/visodyne-battery-monitor-1.28.x86_64.rpm). Enterprise Linux 10 requires EPEL.
- [Native tar.gz](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.28/VisoDyneBatteryMonitor-1.28-linux_amd64.tar.gz), [AppImage](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.28/VisoDyneBatteryMonitor-1.28-x86_64.AppImage), or [Flatpak bundle](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.28/VisoDyneBatteryMonitor-1.28-x86_64.flatpak). For Flatpak updates, install from the signed repository instead: `flatpak install --user https://packages.visodyne.com/flatpak/com.visodyne.BatteryMonitor.flatpakref` (add `--reinstall` to move an existing bundle install).

## Wireless Battery Monitoring Features

- **Battery percentage in the Windows system tray:** see the charge of supported Bluetooth, 2.4 GHz, and proprietary wireless devices without opening a vendor utility.
- **AirPods battery on Windows:** view separate left earbud, right earbud, and charging case levels when reported by the device.
- **Wireless headset, mouse, keyboard, and controller monitoring:** keep battery information together in one app.
- **Low-battery notifications:** get default alerts in Community, or customize normal and urgent warnings with Pro.
- **Customizable tray icons:** choose device visibility, with additional icon styles and battery-color thresholds in Pro.
- **Estimated battery time:** get remaining-time estimates for devices that report charge in coarse steps.
- **Background operation:** keep monitoring from the tray, with optional launch at Windows startup.

Feature availability depends on the edition and the battery information supplied by each device. See [Community vs. Pro](#free-community-edition-and-pro) below.

## Supported Bluetooth and Wireless Devices

The models below are **supported examples, not a complete compatibility list**. Compatibility varies by app version, model, firmware, receiver, and connection type. A supported connection must expose battery data; not every device provides an exact percentage or separate earbud and case readings. Some recently added support is based on documented protocols and has not been tested on VisoDyne hardware.

### Additional Supported Devices

Supported examples include:

| Device type | Models and supported connections |
| --- | --- |
| Bluetooth earbuds | HONOR Choice Earbuds Wingcloud X5s Pro (Chinese Bluetooth name), Technics EAH-AZ80, MOONDROP ZZZ-ANGELS-OWS, MOONDROP PILL, MOONDROP Pudding, MOONDROP MIRAGE, MOONDROP EDGE, Edifier FitBuds Turbo, Edifier FitClip Ultra |
| SteelSeries and Logitech headsets | SteelSeries Arctis Nova Pro Omni (USB-1 GameHub), SteelSeries Arctis Nova Elite (base station), Logitech G325 LIGHTSPEED, Astro A50 X |
| Razer headsets | Razer BlackShark V2 HyperSpeed, Razer BlackShark V3 Pro (receiver), Razer BlackShark V3 X HyperSpeed, Razer Kraken V4, Razer Nari, Razer Nari Essential, Razer Nari Ultimate |
| Other gaming headsets | ASUS TUF Gaming H3 Wireless, Audeze Maxwell 2 ANC (PlayStation/PC receiver), ATK N9 V2 Ultra (receiver), Sony INZONE Buds (USB receiver), Turtle Beach Stealth Pro II Xbox |
| DAREU and Corsair mice | DAREU A980 Pro (receiver or USB cable), DAREU EM901X (USB cable), Corsair Sabre v3 Pro Ultralight |
| Other mice | Motospeed X6, Attack Shark R5 Ultra (receiver), Attack Shark R11 Ultra, IO Aurora, Fantech Helios Go XD5 (USB cable), Ironcat Infinity (USB cable), VXE R1 Pro Max (USB cable), Pulsar X2 V3 Mini |
| Keyboards | AULA F75, AULA F87 Pro, AULA F99 Pro, Womier L65, MCHOSE G98 Pro, GANSS GS3075T (receiver), Attack Shark X66 (receiver), Red Square Alumix TKL Wireless Satori (receiver), DAREU EK75 Pro (receiver or USB cable), X820 Ultra (shared receiver), MonsGeek FUN60 Pro, URX Core75 (receiver), LANGTU T87 (receiver) |

### AirPods, Beats, Bluetooth Headphones, and Earbuds

| Brand | Supported examples |
| --- | --- |
| Apple AirPods | AirPods 1, 2, 3, 4, AirPods 4 ANC, AirPods 5, AirPods Pro, AirPods Pro 2, AirPods Pro 3, AirPods Max, AirPods Max (USB-C), AirPods Max 2 |
| Beats | Studio Buds, Studio Buds+, Fit Pro, Solo Buds, Flex, Powerbeats Pro, Powerbeats Pro 2, Powerbeats Fit, Solo 3, Solo 4, Studio Pro |
| Sony | WH-1000XM2, WH-1000XM3, WH-1000XM4, WH-1000XM5, WH-1000XM6, WH-CH720N, WH-XB900N, WH-XB910N, ULT WEAR, WF-1000XM3, WF-1000XM4, WF-1000XM5, WF-1000XM6, WF-SP800N, WF-C500, WF-C510, WF-C700N, WF-C710N, LinkBuds S, WI-SP600N, WI-C100 |
| Nothing and CMF | Nothing Ear (1), Ear (2), Ear (3), Ear (a), Ear (stick), Ear (open), Nothing Headphone (1), Nothing Headphone (1) Pro, Nothing Headphone (a), CMF Buds, CMF Buds 2 Plus, CMF Headphone Pro |
| Samsung Galaxy Buds | Galaxy Buds, Galaxy Buds+, Galaxy Buds Live, Galaxy Buds Pro, Galaxy Buds2, Galaxy Buds2 Pro, Galaxy Buds FE, Galaxy Buds Core, Galaxy Buds3, Galaxy Buds3 Pro, Galaxy Buds3 FE, Galaxy Buds4, Galaxy Buds4 Pro |
| Huawei | FreeBuds 3, FreeBuds 4i, FreeBuds 5i, FreeBuds 6i, FreeBuds Pro, FreeBuds Pro 2, FreeBuds Pro 3, FreeBuds Pro 4, FreeBuds Pro 5, FreeBuds SE, FreeBuds SE 2, FreeBuds SE 4 ANC, FreeBuds Studio, FreeClip, FreeClip 2, FreeLace Pro, FreeLace Pro 2 |
| HONOR | Earbuds 2, Earbuds 2 SE, Earbuds 2 Lite, Earbuds S2 |
| OnePlus | Buds Pro, Buds Pro 2, Buds 4, Nord Buds 3 Pro |
| realme | Buds Air 7, Buds Air 7 Pro, Buds Air 8 |
| Bose | QuietComfort 35, QuietComfort 35 II, QuietComfort 45, QuietComfort Headphones, QuietComfort Earbuds, QuietComfort Earbuds II, QuietComfort Ultra Headphones, QuietComfort Ultra Headphones (2nd Gen), QuietComfort Ultra Earbuds, QuietComfort Ultra Earbuds (2nd Gen), Noise Cancelling Headphones 700, Ultra Open Earbuds |
| Soundcore | Liberty 3 Pro, Liberty 4 NC, Sport X20, A30i, AeroFit 2, Space 2, Q30 / Life Q30, Life Tune, Life Tune XR, Life Dot 2 NC |
| Other Bluetooth audio | Apollo Q10, QCY H3, Edifier W860NB Pro, Edifier Evo Pro, vivo TWS Air3 Pro, SOUNDPEATS Q3 Pro, Soundcore Motion 300 speaker |

### Wireless Gaming Headsets

| Brand | Supported examples |
| --- | --- |
| SteelSeries | Arctis Nova 7, Nova 7 Gen 2, Nova 7X, Nova 7P, Nova 5, Nova 5X, Arctis Nova 3P Wireless, Arctis Nova 3X Wireless, Nova Pro Wireless, Arctis 7, 7+, 7P+, 7X+, Arctis 1 Wireless, Arctis 9, Arctis Pro Wireless, Arctis GameBuds |
| Logitech | G533, G535, G633, G635, G733, G933, G935, G PRO X Wireless, G PRO X 2 LIGHTSPEED, G PRO X 3 LIGHTSPEED, G522 LIGHTSPEED |
| HyperX | Cloud Flight, Cloud Flight S, Cloud Alpha 2, Cloud Alpha Wireless, Cloud II Wireless, Cloud II Core Wireless, Cloud III Wireless, HyperX Cloud III S Wireless, Cloud Stinger 2 Wireless |
| Corsair | Virtuoso RGB Wireless SE, Virtuoso XT Wireless, Virtuoso Max Wireless, Void Wireless, Void Pro Wireless, Void Elite Wireless, Void v2 Wireless, HS80 Max Wireless |
| Razer | Barracuda Pro (newer receiver), Barracuda X Chroma, BlackShark V2 Pro (2020), BlackShark V3 |
| ASUS ROG | Delta S Wireless, Delta II, Pelta, Strix Go 2.4 |
| JBL | Quantum 350 (USB receiver), Quantum 810, Quantum 910 |
| Astro | A50 Wireless Gen 3, A50 Wireless Gen 4, A50 Gen 5 |
| Turtle Beach | Stealth 700X Gen 3, Turtle Beach Stealth 600 Gen 3 (PC), Stealth Pro II, Turtle Beach Atlas Air |
| ATK and MCHOSE | ATK N9 V2 Ultimate (receiver), MCHOSE X9 Wireless, MCHOSE V9 Pro, MCHOSE V9 Pro 2 (receiver), MCHOSE V9 Turbo+ |
| Other gaming headsets | Audeze Maxwell, AKG N9 Hybrid (USB receiver), EPOS H3PRO Hybrid, Fractal Design Scape, FIFINE HT6 (receiver), AULA G9, Sony INZONE H5, Sony INZONE H9 II |
| Jabra | Jabra Link 380 dongle, Jabra Link 390 dongle, Jabra Evolve2 65 Flex (USB cable), Jabra Evolve3 75 (USB cable) |

### Wireless Mice and Keyboards

| Brand or device family | Supported examples |
| --- | --- |
| Logitech | G PRO X SUPERLIGHT, G502 LIGHTSPEED, MX Mechanical, and supported mice and keyboards using Unifying, LIGHTSPEED, or Bolt receivers |
| Razer mice | Basilisk Ultimate, Basilisk V3 Pro, Basilisk V4 Pro, Basilisk X HyperSpeed, DeathAdder V2 Pro, DeathAdder V3 Pro, DeathAdder V4 Pro, Viper Ultimate, Viper V2 Pro, Viper V3 Pro, Viper V4 Pro, Orochi V2, Naga Pro, Naga V2 Pro, Naga V3 Pro, Cobra Pro |
| Razer keyboards | BlackWidow V3 Pro, BlackWidow V3 Mini HyperSpeed, BlackWidow V4 Mini HyperSpeed, BlackWidow V4 Low-profile Tenkeyless HyperSpeed, DeathStalker V2 Pro, DeathStalker V2 Pro TKL, Pro Type Ultra |
| SteelSeries mice | Aerox 3 Wireless, Aerox 5 Wireless, Aerox 9 Wireless, Rival 3 Wireless, Rival 3 Wireless Gen 2 |
| Corsair | Dark Core RGB Pro, Dark Core RGB Pro SE, Ironclaw RGB Wireless, Harpoon RGB Wireless, Corsair M65 RGB Ultra Wireless, Corsair Sabre v2 Pro Ultralight (receiver), Corsair SLIPSTREAM receiver, K65 PLUS Wireless, K57 RGB Wireless |
| HyperX mice | HyperX Pulsefire Haste Wireless, HyperX Pulsefire Haste 2 Wireless, HyperX Pulsefire Haste 2 Core Wireless |
| VXE and ATK mice | VXE R1, VXE R1 Pro Max, ATK VXE R1 SE+, ATK X1 Ultimate, ATK ZERO, ATK NK NANO dongle |
| VGN mice | VGN Dragonfly 4K receiver, VGN Dragonfly F1 V5 Turbo+, VGN Dragonfly 3 Pro Max, VGN Dragonfly Y2 V2 Pro Max, VGN Dragonfly F1 V2 Pro Max, VGN Dragonfly 3 Ultra, VGN Dragonfly F1 V5 Ultra, VGN Dragonfly F2 V2 Ultra |
| MCHOSE mice | MCHOSE G3 V2, MCHOSE A5 V2 Ultra, MCHOSE A7 / A7 Pro, MCHOSE A7 V2 Pro, MCHOSE A7 V2 Ultra+, MCHOSE M7 Ultra, MCHOSE 8K receiver (A7 V3 / K7 V2) |
| Pulsar and WLmouse | Pulsar X2 V2 Mini, Pulsar X2 V3 Mini, WLmouse Beast X, WLmouse Beast X V2 8K receiver, WLmouse YING Magnesium (8K receiver) |
| LAMZU | LAMZU Maya X, LAMZU Inca 8K |
| Keychron mice | Keychron M6 8K (receiver), Keychron Link receiver (M1, M2, M3, M6, M7), Keychron Nape Pro |
| Glorious mice | Glorious Model O Wireless, Glorious Model O- Wireless, Glorious Model D Wireless, Glorious Model D- Wireless |
| EWEADN mice | EWEADN S9, EWEADN S9 Pro, EWEADN S9 Max, EWEADN S9 Ultra, EWEADN H2 |
| AULA mice | AULA V9 Max+, AULA L9 Ultra, AULA SC580 |
| AJAZZ and Rapoo mice | AJAZZ AJ179 NLP, Rapoo VT9 Pro (1st gen), Rapoo MT760 (receiver), Rapoo VT3, Rapoo VT2S Air MAX V2 |
| Other wireless mice | Attack Shark X11, Attack Shark R1, Attack Shark X3 Max, Finalmouse UltralightX, Ninjutso Sora V3, Ninjutso Ten / Ten Air, AUSDOM G04 Ultra 8K (receiver), LINGBAO M5PRO Max, FNATIC BOLT, Cooler Master MM712 (cable), ASUS ROG Gladius III Wireless AimPoint, Vancer Akitsu Medium 3950, EVGA X20, Akko Dash V9 Ultra (receiver), VAXEE ZYGEN NP-01S V2 Wireless (USB cable) |
| Other mouse receivers | CROCIRIS X7 8K receiver, Darmoshark 8K receiver, Darmoshark 1K receiver, Incott G23 receiver, VAXEE 4K receiver, VAXEE 8K receiver, HECATE wireless mouse receiver, MSI VERSA 300 ELITE WIRELESS (receiver), MSI VERSA PRO WIRELESS (receiver), MSI STRIKE PRO WIRELESS (receiver) |
| AULA keyboards | F75 Max, F87 Pro V2C, AULA HERO 68 Air |
| AJAZZ keyboards | AJAZZ AK820 Max Ultra, AJAZZ AK870 |
| MCHOSE keyboards | MCHOSE G87, MCHOSE K87, MCHOSE G98 V3, MCHOSE K87 V3 |
| LANGTU keyboards | LANGTU T87 (receiver), LANGTU T98 (receiver) |
| VGN keyboards | VGN V98 Pro V3, VGN V87 V2, VGN N75 V2, VGN V108, VGN Neon75 Air, VGN Neon75 Turbo |
| Other wireless keyboards | Lofree Flow Lite84, Rapoo V700DIY-98, MonsGeek FUN60 Pro, MonsGeek M2 V5 HE, CAROTMAS Mars68, Cherry MX 3.0S Wireless (receiver), URX Core75 (receiver) |

### Wireless Game Controllers

- **PlayStation:** DualSense, DualSense Edge, DualShock 4, and Access Controller.
- **Xbox:** Xbox Wireless Controller.
- **Nintendo:** Switch Pro Controller, Joy-Con, and Switch Online SNES, N64, and SEGA Genesis controllers.
- **Valve:** Steam Controller, Steam Controller (2026), and Steam Deck.
- **8BitDo:** 8BitDo Ultimate 2 Wireless, 8BitDo Ultimate 2C Wireless (with battery patch), 8BitDo Pro 3, 8BitDo Pro 2, 8BitDo SN30 Pro, and 8BitDo SF30 Pro. The Ultimate 2C requires the patch on both controller and receiver.
- **Other controllers:** FlyDigi Vader 5 Pro, FlyDigi APEX 6, MOJHON GALE2, BETOP Kunpeng 20, BETOP Kunpeng 20 Elite, BETOP Kunpeng 70, BETOP KP40D, HORI Wireless Switch Pad, PDP Afterglow Wireless Switch Controller, PDP REALMz Wireless Controller, and compatible PS4 controllers.

Other Bluetooth devices may also work when they report battery information through a supported protocol. The free Community edition works with supported devices on compatible connections. Visit the [supported-device catalog](https://visodyne.com/en/battery-monitor/supported-devices) for more models and receiver-specific notes; recent additions may not appear there yet.

## How to Install

### Microsoft Store

1. Open the [VisoDyne Battery Monitor Microsoft Store listing](https://apps.microsoft.com/detail/xpfpjch810mwl0).
2. Install the app, then launch **VisoDyne Battery Monitor** from the Start menu.
3. Connect your wireless devices and check their battery levels in the app.

### Classic Windows Setup

1. [Download the classic setup installer](https://download.visodyne.com/v1/batterymonitor/setup).
2. Run the installer and approve the administrator prompt.
3. Launch **VisoDyne Battery Monitor** from the Start menu or desktop shortcut.
4. Connect your wireless devices and choose which device to show in the system tray.

### WinGet

You can also install from Windows Terminal or PowerShell:

```powershell
winget install --id VisoDyne.BatteryMonitor
```

## Free Community Edition and Pro

The **Community edition is free and never expires**: no account and no time limit. It detects and shows every supported device in the app window, with one device in the system tray and default low-battery alerts. You can switch the tray icon to another device at any time.

**Pro** adds tray icons for unlimited devices, custom icon styles, custom battery colors, custom notification rules, and faster refresh intervals. Pro is a **one-time purchase, not a subscription**. A free trial lets you try the paid features before buying.

See the [official product page for current Pro features and licensing](https://visodyne.com/en/battery-monitor).

## Screenshots

| Device overview | Notifications |
| --- | --- |
| <img src="assets/screenshots/application-dark.png" alt="Device overview in dark theme" width="260"> | <img src="assets/screenshots/notifications-dark.png" alt="Low-battery notification settings in dark theme" width="300"> |

| AirPods detail | Color rules |
| --- | --- |
| <img src="assets/screenshots/device-detail-dark.png" alt="AirPods battery detail in dark theme" width="260"> | <img src="assets/screenshots/color-rules-dark.png" alt="Color rules in dark theme" width="300"> |

| Device settings | Battery warning |
| --- | --- |
| <img src="assets/screenshots/settings-dark.png" alt="Device settings in dark theme" width="260"> | <img src="assets/screenshots/warning-dark.png" alt="Low-battery notification in dark theme" width="300"> |

## Updates

The classic setup version includes built-in update checks. Downloaded updates are verified against a SHA-256 checksum before installation, and interrupted updates retain rollback data.

## Frequently Asked Questions

### How do I check AirPods battery levels on Windows?

Install VisoDyne Battery Monitor, connect your AirPods via Bluetooth, and open the app. Supported AirPods report separate left earbud, right earbud, and case battery levels. Readings depend on what the device is currently reporting.

### Can I see my wireless mouse, headset, or controller battery in the taskbar?

Yes, supported devices can show their battery level in the Windows system tray, also called the taskbar notification area. Community shows one device there; Pro adds a tray icon for each device.

### Does it work with 2.4 GHz USB receivers as well as Bluetooth?

Yes. The app supports Bluetooth battery reporting and supported 2.4 GHz or proprietary wireless receivers. Compatibility depends on the device and receiver, not just the brand. See the [supported-device catalog](https://visodyne.com/en/battery-monitor/supported-devices) for receiver-specific notes.

### What if my device is not listed or its battery is missing?

The list is not exhaustive, and device support is continually updated. You can help in two ways:

- Enable **Share usage data to help improve the app** in **Settings > About**. These periodic device and battery diagnostics help us find devices the app detects but cannot read reliably yet.
- Use the **Feedback** button in the app's title bar and choose the **Device Support** category to report a missing or misreported device, including its model and connection type.

## Official Links

- [VisoDyne Battery Monitor product page](https://visodyne.com/en/battery-monitor)
- [Supported Bluetooth and wireless devices](https://visodyne.com/en/battery-monitor/supported-devices)
- [Microsoft Store download](https://apps.microsoft.com/detail/xpfpjch810mwl0)
- [Classic Windows setup download](https://download.visodyne.com/v1/batterymonitor/setup)