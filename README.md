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

- [DEB for Ubuntu 24.04/26.04](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.29/visodyne-battery-monitor_1.29_amd64.deb) or [RPM for Fedora 45 / Enterprise Linux 10](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.29/visodyne-battery-monitor-1.29.x86_64.rpm). Enterprise Linux 10 requires EPEL.
- [Native tar.gz](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.29/VisoDyneBatteryMonitor-1.29-linux_amd64.tar.gz), [AppImage](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.29/VisoDyneBatteryMonitor-1.29-x86_64.AppImage), or [Flatpak bundle](https://github.com/VisoDyne/VisoDyneBatteryMonitor/releases/download/v1.29/VisoDyneBatteryMonitor-1.29-x86_64.flatpak). For Flatpak updates, install from the signed repository instead: `flatpak install --user https://packages.visodyne.com/flatpak/com.visodyne.BatteryMonitor.flatpakref` (add `--reinstall` to move an existing bundle install).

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

### AirPods, Beats, Bluetooth Headphones, and Earbuds

| Brand | Supported examples |
| --- | --- |
| Apple AirPods | AirPods 1, 2, 3, 4, AirPods 4 ANC, AirPods 5, AirPods Pro, AirPods Pro 2, AirPods Pro 3, AirPods Max, AirPods Max (USB-C), AirPods Max 2 |
| Beats | Studio Buds, Studio Buds+, Fit Pro, Solo Buds, Flex, Powerbeats Pro, Powerbeats Pro 2, Powerbeats 3, Powerbeats 4, Powerbeats Fit, BeatsX, Solo 3, Solo 4, Solo Pro, Studio 3, Studio Pro, Beats 360 |
| Sony | WH-1000XM2, WH-1000XM3, WH-1000XM4, WH-1000XM5, WH-1000XM6, WH-CH720N, WH-XB900N, WH-XB910N, ULT WEAR, WF-1000XM3, WF-1000XM4, WF-1000XM5, WF-1000XM6, WF-SP800N, WF-C500, WF-C510, WF-C700N, WF-C710N, LinkBuds S, LinkBuds, WI-SP600N, WI-C100 |
| Nothing and CMF | Nothing Ear (1), Ear (2), Ear (3), Ear (a), Ear (stick), Ear (open), Nothing Headphone (1), Nothing Headphone (1) Pro, Nothing Headphone (a), CMF Buds, CMF Buds 2 Plus, CMF Neckband, CMF Headphone Pro |
| Samsung Galaxy Buds | Galaxy Buds, Galaxy Buds+, Galaxy Buds Live, Galaxy Buds Pro, Galaxy Buds2, Galaxy Buds2 Pro, Galaxy Buds FE, Galaxy Buds Core, Galaxy Buds3, Galaxy Buds3 Pro, Galaxy Buds3 FE, Galaxy Buds4, Galaxy Buds4 Pro |
| Huawei | FreeBuds 3, FreeBuds 4i, FreeBuds 5i, FreeBuds 6i, FreeBuds Pro, FreeBuds Pro 2, FreeBuds Pro 3, FreeBuds Pro 4, FreeBuds Pro 5, FreeBuds SE, FreeBuds SE 2, FreeBuds SE 4 ANC, FreeBuds Studio, FreeClip, FreeClip 2, FreeLace Pro, FreeLace Pro 2 |
| HONOR | Earbuds 2, Earbuds 2 SE, Earbuds 2 Lite, Earbuds S2, Choice Earbuds Wingcloud X5s Pro (Chinese Bluetooth name) |
| OnePlus | Buds Pro, Buds Pro 2, Buds 4, Nord Buds 3 Pro |
| realme | Buds Air 7, Buds Air 7 Pro, Buds Air 8 |
| Bose | QuietComfort 35, QuietComfort 35 II, QuietComfort 45, QuietComfort Headphones, QuietComfort Earbuds, QuietComfort Earbuds II, QuietComfort Ultra Headphones, QuietComfort Ultra Headphones (2nd Gen), QuietComfort Ultra Earbuds, QuietComfort Ultra Earbuds (2nd Gen), Noise Cancelling Headphones 700, Ultra Open Earbuds |
| Soundcore | Liberty 3 Pro, Liberty 4 NC, Sport X20, A30i, AeroFit 2, Space 2, Q30 / Life Q30, Life Tune, Life Tune XR, Life Dot 2 NC |
| Other Bluetooth audio | Apollo Q10, QCY H3, Edifier W860NB Pro, Edifier Evo Pro, Edifier FitBuds Turbo, Edifier FitClip Ultra, vivo TWS Air3 Pro, SOUNDPEATS Q3 Pro, Technics EAH-AZ80, MOONDROP ZZZ-ANGELS-OWS, MOONDROP PILL, MOONDROP Pudding, MOONDROP MIRAGE, MOONDROP EDGE, SteelSeries Arctis GameBuds, SteelSeries Arctis GameBuds X, Soundcore Motion 300 speaker |

### Wireless Gaming Headsets

| Brand | Supported examples |
| --- | --- |
| SteelSeries | Arctis Nova 7, Nova 7 Gen 2, Nova 7X, Nova 7P, Arctis Nova 7 Diablo IV Edition, Arctis Nova 7 WoW Edition, Nova 5, Nova 5X, Arctis Nova 4, Arctis Nova 4X, Arctis Nova 3P Wireless, Arctis Nova 3X Wireless, Nova Pro Wireless, Arctis Nova Pro Wireless for Xbox, Arctis Nova Pro Omni (USB-1 GameHub), Arctis Nova Elite (base station), Arctis 7, 7+, 7P+, 7X+, Arctis 7+ Destiny Edition, Arctis 7X, Arctis 7P, Arctis 1 Wireless, Arctis 1 Wireless for Xbox, Arctis 9, Arctis Pro Wireless |
| Logitech | G533, G535, G633, G635, G733, G735 (Windows receiver), G933, G935, G PRO X Wireless, G PRO X 2 LIGHTSPEED, G PRO X 3 LIGHTSPEED, G522 LIGHTSPEED, G325 LIGHTSPEED |
| HyperX | Cloud Flight, Cloud Flight S, Cloud Alpha 2, Cloud Alpha Wireless, Cloud II Wireless, Cloud II Core Wireless, Cloud III Wireless, HyperX Cloud III S Wireless, Cloud MIX 2 (Windows receiver), Cloud Stinger 2 Wireless, Cloud Stinger Core Wireless (PlayStation) (Windows receiver), Cloud Stinger 3 Wireless (Windows receiver) |
| Corsair | Virtuoso RGB Wireless SE, Virtuoso XT Wireless, Virtuoso Max Wireless, Void Wireless, Void Pro Wireless, Void Elite Wireless, Void v2 Wireless, HS80 Max Wireless |
| Razer | Barracuda Pro (newer receiver), Barracuda X Chroma, BlackShark V2 HyperSpeed, BlackShark V2 Pro (2020), BlackShark V3, BlackShark V3 Pro (receiver), BlackShark V3 Pro Xbox (2.4 GHz receiver, Windows), BlackShark V3 X HyperSpeed, BlackShark V3 X HyperSpeed (Xbox 2.4 GHz receiver), Hammerhead V3 X HyperSpeed (Windows receiver), Kraken V4, Nari, Nari Essential, Nari Ultimate |
| ASUS ROG | Delta S Wireless, Delta II, Delta II KJP (Windows receiver), Pelta, Strix Go 2.4, Strix Go 2.4 Electro Punk |
| JBL | Quantum 350 (USB receiver), Quantum 360 (USB receiver), Quantum 360X Wireless (Windows receiver), Quantum 610 Wireless, Quantum 800 (Windows 2.4 GHz USB receiver), Quantum 810, Quantum 910 (Bluetooth; 2.4 GHz receiver on Windows) |
| Astro | A20 X (Windows receiver and USB cable), A50 Wireless Gen 3, A50 Wireless Gen 4, A50 Gen 5, A50 X |
| Turtle Beach | Stealth 700X Gen 3, Turtle Beach Stealth 600 Gen 3 (PC), Stealth Pro II, Stealth Pro II Xbox, Turtle Beach Atlas Air |
| ATK and MCHOSE | ATK N9 V2 Ultimate (receiver), ATK N9 V2 Ultra (receiver), ATK N9 V2 PRO (receiver), ATK Mercury I (Windows receiver, select firmware), MCHOSE X9 Wireless, MCHOSE V9 Pro, MCHOSE V9 Pro 2 (receiver), MCHOSE R9 (Windows receiver), MCHOSE V9 Turbo (Windows receiver), MCHOSE V9 Turbo+ |
| Other gaming headsets | Audeze Maxwell, Audeze Maxwell 2 ANC (PlayStation/PC receiver), ASUS TUF Gaming H3 Wireless, AKG N9 Hybrid (USB receiver), EPOS H3PRO Hybrid, Fractal Design Scape, FIFINE HT6 (receiver), AULA G9, Sony INZONE H5, Sony INZONE H9 II, Sony INZONE Buds (USB receiver), Sony PULSE Explore (PlayStation Link CFI-ZWA2, Windows), Sony PULSE Elite (PlayStation Link, Windows), Skullcandy PLYR, Skullcandy Crusher PLYR 720, ENDORFY Viro Wireless (2.4 GHz receiver, Windows and Linux), ENDORFY Viro Wireless Onyx White (2.4 GHz receiver, Windows and Linux), HECATE G3 MAX (Windows receiver), HECATE G4 MAX (Windows dock receiver), XIBERIA K03S Wireless 7.1 (Windows receiver), Edifier Halo Space (Windows receiver), ROCCAT Syn Max Air (receiver) |
| Jabra | Jabra Link 380 dongle, Jabra Link 390 dongle, Jabra Evolve2 65 Flex (USB cable), Jabra Evolve3 75 (USB cable) |

### Wireless Mice and Keyboards

| Brand or device family | Supported examples |
| --- | --- |
| Logitech | G PRO X SUPERLIGHT, G502 LIGHTSPEED, MX Mechanical, and supported mice and keyboards using Unifying, LIGHTSPEED, or Bolt receivers |
| Razer mice | Atheris, Basilisk Mobile, Basilisk Ultimate, Basilisk V3 Pro, Basilisk V3 Pro 35K, Basilisk V3 X HyperSpeed, Basilisk V4 Pro, Basilisk X HyperSpeed, Cobra HyperSpeed, Cobra Pro, DeathAdder V2 Pro, DeathAdder V2 X HyperSpeed, DeathAdder V3 HyperSpeed, DeathAdder V3 Pro, DeathAdder V4 Pro, Lancehead, Lancehead Wireless, Mamba, Mamba (2012), Mamba Wireless, Naga Epic, Naga Epic Chroma, Naga Pro, Naga V2 HyperSpeed, Naga V2 Pro, Naga V3 Pro, Orochi V2, Ouroboros, Pro Click, Pro Click Mini, Pro Click V2, Pro Click V2 Vertical Edition, Viper Mini SE, Viper Ultimate, Viper V2 Pro, Viper V3 HyperSpeed, Viper V3 Pro, Viper V3 Pro SE, Viper V4 Pro |
| Razer keyboards | BlackWidow V3 Pro, BlackWidow V3 Mini HyperSpeed, BlackWidow V4 Mini HyperSpeed, BlackWidow V4 Tenkeyless HyperSpeed, BlackWidow V4 Low-profile Tenkeyless HyperSpeed, DeathStalker V2 Pro, DeathStalker V2 Pro TKL, Pro Type Ultra |
| SteelSeries mice | Aerox 3 Wireless, Aerox 3 Wireless Gen 2 (receiver), Aerox 5 Wireless (receiver and USB cable), Aerox 9 Wireless, Prime Wireless (receiver), Prime Mini Wireless (USB cable), Rival 3 Wireless, Rival 3 Wireless Gen 2 |
| Corsair | Dark Core RGB Pro, Dark Core RGB Pro SE, Ironclaw RGB Wireless, Harpoon RGB Wireless, Corsair M65 RGB Ultra Wireless, Corsair Sabre v2 Pro Ultralight (receiver), Corsair Sabre v3 Pro Ultralight, Corsair SLIPSTREAM receiver, K65 PLUS Wireless, K57 RGB Wireless |
| HyperX mice | HyperX Pulsefire Haste Wireless, HyperX Pulsefire Haste 2 Wireless, HyperX Pulsefire Haste 2 Mini (Windows receiver), HyperX Pulsefire Haste 2 Core Wireless, HyperX Pulsefire Saga Pro (Windows receiver) |
| VXE and ATK mice | VXE R1, VXE R1 NearLink (USB cable, Windows), VXE R1 Pro Max, VXE R1 Pro Max (USB cable), VXE R1 SE 1K receiver, ATK VXE R1 SE+, ATK X1 Ultimate, ATK ZERO, ATK NK NANO dongle, ATK 1K dongle, ATK 8K dongle |
| VGN mice | VGN Dragonfly 4K receiver, VGN Dragonfly 3 Turbo (Windows receiver), VGN Dragonfly 3 Turbo+ (Windows receiver), VGN Dragonfly F1 V5 Turbo (Windows receiver), VGN Dragonfly F1 V5 Turbo+, VGN Dragonfly 3 Pro (receiver), VGN Dragonfly 3 MasterGT (Windows receiver), VGN Dragonfly 3 Pro Max, VGN Dragonfly F2 Master+, VGN F1 MOBA, VGN Dragonfly F2 Ultra+, VGN UFO Pro, VGN UFO Ultra, VGN Dragonfly F1 SE, VGN Dragonfly Y2 V2 Pro Max, VGN Dragonfly F1 V2 Pro Max, VGN Dragonfly 3 Ultra, VGN Dragonfly F1 V5 Ultra, VGN Dragonfly F2 V2 Ultra, VGN Dragonfly 3 Master (USB cable and receiver, Windows), VGN Dragonfly F2 MasterGT (Windows receiver), VGN Dragonfly 3 MINI SE+ (Windows receiver), VGN Dragonfly Y2 V2 MasterGT (Windows receiver), VGN Dragonfly F2 Turbo (Windows receiver), VGN Dragonfly F2 Turbo+ (Windows receiver), VGN Dragonfly F1 V2 SE+ (Windows receiver) |
| MCHOSE mice | MCHOSE G7, MCHOSE G3 V2, MCHOSE G3 Ultra Dual 8K, MCHOSE A5 Pro Max, MCHOSE A5 receiver (A5 Ultra / A5 V2 Ultra), MCHOSE A5 V2 Ultra (USB cable, Windows), MCHOSE A7 / A7 Pro, MCHOSE A7 V2 Pro, MCHOSE A7 V2 Ultra+, MCHOSE M7 Ultra, MCHOSE 8K receiver (A7 V3 / K7 V2), MCHOSE K7 V2 Ultra+ (USB cable), MCHOSE K5 Ultra (receiver) |
| Pulsar and WLmouse | Pulsar X2 V2 Mini, Pulsar X2 V3 Mini, Pulsar X2 V3 eS (USB cable), Pulsar Link 8K Dongle (receiver), Pulsar Feinmann FO1 (8K receiver), Pulsar X2 CrazyLight Mini, Pulsar X2N CrazyLight Mini (USB cable, Windows), WLmouse Beast X, WLmouse Beast X Max, WLmouse Beast X Mini Pro, WLmouse Beast X V2 8K receiver, WLmouse Beast G (8K receiver), WLmouse Sword X 8K receiver, WLmouse YING Magnesium (8K receiver) |
| LAMZU | LAMZU Maya X, LAMZU Inca 8K, LAMZU Paro Aurora (USB cable, Windows), LAMZU Crystal V2 8K Dongle (Windows), LAMZU Atlantis V2 (1K receiver, Windows), LAMZU 4K receiver, LAMZU Aurora 8K receiver |
| Keychron mice | Keychron M6 8K (receiver), Keychron M6 (Link-KM receiver, Windows), Keychron M6 (USB cable, Windows), Keychron Link receiver (M1, M2, M3, M6, M7), Keychron Nape Pro |
| Glorious mice | Glorious Model O Wireless, Glorious Model O- Wireless, Glorious Model D Wireless, Glorious Model D- Wireless, Glorious Model O PRO Wireless (Windows receiver), Glorious Model D 2 PRO Wireless (Windows receiver) |
| EWEADN mice | EWEADN S9, EWEADN S9 Pro, EWEADN S9 Max, EWEADN S9 Ultra, EWEADN S7 / S9 shared receiver, EWEADN H2 |
| AULA mice | AULA V9 Max+, AULA V9 Pro+ (Windows receiver), AULA L9 Ultra, AULA Kunlun X5 (shared Windows receiver), AULA SC580 |
| AJAZZ and Rapoo mice | AJAZZ AJ179 V2 MAX, AJAZZ AJ179 NLP, AJAZZ AJ200 / AJ200P AI MC (Windows receiver), AJAZZ NJ07 (receiver), Rapoo VT7 Gen 2, Rapoo VT7 V2 (Windows receiver), Rapoo VT9 Pro (1st gen), Rapoo VT9 Air (receiver), Rapoo MT760 (receiver), Rapoo VT3, Rapoo VT3 PRO V2 (Windows receiver), Rapoo VT2S Air MAX V2, Rapoo VT2 MAX, Rapoo VT3S V2, Rapoo VT9 PRO V2, Rapoo VT9 Pro 4K, Rapoo VT1 Pro Max |
| Other wireless mice | Attack Shark X11, Attack Shark R1, Attack Shark R5 Ultra (receiver), Attack Shark R11 Ultra, Attack Shark X3 Max, Finalmouse UltralightX, Ninjutso Sora V3, Ninjutso Sora V2 (USB cable, Windows), Ninjutso Ten / Ten Air, AUSDOM G03 Pro 8K (Windows), AUSDOM G03 Ultra 8K (Windows), AUSDOM G04 Ultra 8K (receiver), LINGBAO M5PRO Max, FNATIC BOLT, Cooler Master MM712 (cable), Cooler Master MM712 (Windows 2.4 GHz receiver), ASUS TX Gaming Mouse Mini Miku, ASUS ROG Gladius III Wireless AimPoint, ASUS ROG Harpe Ace Mini (ROG OMNI receiver; USB cable on Windows), ASUS ROG Keris Wireless AimPoint (2.4 GHz receiver and USB cable, Windows), ASUS ROG Gladius II Wireless (2.4 GHz receiver, Windows), ASUS ROG Strix Impact II Wireless (2.4 GHz receiver and USB cable, Windows), ASUS ROG Keris EVA (2.4 GHz receiver and USB cable, Windows), ASUS ROG Keris Wireless (2.4 GHz receiver and USB cable, Windows), ASUS ROG Pugio II (2.4 GHz receiver and USB cable, Windows), ASUS ROG Chakram (2.4 GHz receiver and USB cable, Windows), ASUS ROG Spatha X (2.4 GHz receiver and USB cable, Windows), ASUS ROG Keris II Ace (USB cable, Windows), ASUS ROG Harpe Ace Extreme (USB cable, Windows), ASUS ROG Harpe Ace Aim Lab (2.4 GHz receiver and USB cable, Windows), ASUS ROG Gladius III EVA-02 (2.4 GHz receiver and USB cable, Windows), ASUS ROG Gladius III Wireless (2.4 GHz receiver and USB cable, Windows), ASUS ROG Chakram X (2.4 GHz receiver and USB cable, Windows), Vancer Akitsu Medium 3950, Arbiter Studio Akitsu 3950 (receiver and USB cable), Arbiter Studio Akitsu (receiver and USB cable), EVGA X20, Akko Dash V9 Ultra (receiver), Akko V9 Dash Pro, VAXEE ZYGEN NP-01S V2 Wireless (USB cable), Angry Miao AM Infinity 8K, Angry Miao AM Infinity .97 (feature-report receiver), Angry Miao AM Infinity .100R2 (feature-report receiver), DAREU A980 Pro (receiver or USB cable), DAREU EM901X (USB cable), DAREU EM901 (2.4 GHz receiver, Windows and Linux), Darmoshark M3 PRO (USB cable, Windows), G-Wolves WARG (8K receiver), G-Wolves HSK Pro ACE, G-Wolves Fenrir Pro (8K receiver), G-Wolves Fenrir Asym (USB cable and 8K receiver, Windows), G-Wolves HTM Plus (USB cable), G-Wolves HTXU (USB cable), Hitscan Hyperlight, Hitscan Hyperlight X (USB cable, Windows), Hitscan Hyperlight N (USB cable, Windows), Inphic In9 Pro, Inphic IN9 StarFlash (receiver), Redragon M991, Redragon K1NG Max, Scyrox 8K, Solakaka SM809 Pro (USB cable, Windows), THUNDEROBOT ML903 NearLink Se (receiver), THUNDEROBOT ML6PRO, Xiaomi Wireless Mouse 4 Pro (receiver), Xiaomi Gaming Mouse 2, Alienware AW610M (receiver), VortexSeries IGNIX F3 Pro (USB cable, Windows), Press Play ICARUS V2 NearLink (Windows receiver), Motospeed X6, XuanXiongMao P1, Endgame Gear XM2we / OP1we (Windows receiver), iRocks M31R (Windows receiver), Sprime PM1 (receiver), IO Aurora, Jingzao JZ M5 (Windows receiver), Fantech Helios Go XD5 (USB cable), Ironcat Infinity (USB cable), Rampage Zenith Pro (USB cable, Windows and Linux), Zaopin Z2 4K (USB cable and 2.4 GHz receiver, Windows and Linux), NZXT Lift Elite Wireless, LunaFury LUNA33 (Windows USB cable), EXX Alpha 6, Delux M800 mini (USB cable, Windows), Delux M900 Pro (2.4 GHz Windows receiver), MACHENIKE L9 X1 8K (USB cable and receiver, Windows) |
| Other mouse receivers | CROCIRIS X7 8K receiver, Darmoshark 8K receiver, Darmoshark 1K receiver, DAREU A950 Pro / Pro Mg / A950G receiver (Windows), DAREU A950 Air / A950 GM / LM180T receiver (Windows), Incott G23 (1K receiver), VAXEE 4K receiver, VAXEE 8K receiver, HECATE wireless mouse receiver, MSI VERSA 300 ELITE WIRELESS (receiver), MSI VERSA PRO WIRELESS (receiver), MSI STRIKE PRO WIRELESS (receiver), Akko 8K Receiver (Windows), Akko Pulse01 8K receiver, ASUS ROG SpeedNova 8K mouse receiver (Windows), Scyrox 8K receiver, RAWM HS receiver (Windows, one connected receiver), RAWM receiver (Windows, one connected receiver), Cherry XTRFY 1K mouse receiver (Windows), HATOR 2.4G 1K receiver (Windows; one paired device), WAIZOWL 2.4 GHz receiver (Windows and Linux), Delux 4K Receiver (Windows) |
| AULA keyboards | F75, F75 Max, F108 Pro, F87 Pro, F87 Pro V2C, F99 Pro, AULA HERO 68 Air |
| AJAZZ keyboards | AJAZZ AK820 Max Ultra, AJAZZ AK870 |
| MCHOSE keyboards | MCHOSE G87, MCHOSE G87 V2 (1K receiver, Windows), MCHOSE K87, MCHOSE G98 Pro, MCHOSE G98 V3, MCHOSE K87 V3 |
| LANGTU keyboards | LANGTU T87 (receiver), LANGTU T98 (receiver) |
| VGN keyboards | VGN V98 Pro V3, VGN V98Pro V4 (2.4 GHz dongle, Windows), VGN V98Pro V4 TIMI (2.4 GHz receiver, Windows), VGN V87 V2, VGN N75 V2, VGN V108, VGN Neon75 Air, VGN Neon75 Turbo |
| Other wireless keyboards | Lofree Flow Lite84, Rapoo V700DIY-98, Womier L65, MonsGeek FUN60 Pro, MonsGeek M1 V5 VIA (Windows receiver), MonsGeek M2 V5 HE, CAROTMAS Mars68, Cherry MX 3.0S Wireless (receiver), Cherry MX 2.0S WL Pro (USB and 2.4G, Windows), CHERRY MX-LP 2.1 Compact Wireless (2.4 GHz receiver and USB cable, Windows), CHERRY MX 8.3 (USB cable, Windows), Cherry XTRFY K63W Pro (wireless receiver, Windows), Cherry PIXIU75, URX Core75 (receiver), ASUS ROG Falchion RX Low Profile (ROG OMNI receiver), ASUS ROG Azoth (ROG OMNI receiver), ASUS ROG AZOTH 96 HE (USB cable), ASUS ROG Claymore II (Windows receiver), ASUS ROG Strix Scope RX TKL Wireless Deluxe (Windows receiver), ATK A98 Pro (receiver), ATK A87 PRO, ATK Yogo 75 Pro (Windows receiver), Attack Shark X66 (receiver), Attack Shark X98 (USB cable, Windows), DAREU EK75 Pro (receiver or USB cable), EPOMAKER Galaxy100 (2.4 GHz receiver, Windows), EPOMAKER P75 (2.4 GHz receiver, Windows), MSI FORGE GK600 TKL WIRELESS (2.4 GHz receiver, Windows), MSI FORGE TKL W FRIEREN EDITION (2.4 GHz receiver, Windows), Alienware Pro Wireless Gaming Keyboard (receiver), GANSS GS3075T (receiver), SONiX 2.4 GHz keyboard receiver (select variants, Windows), Royal Kludge RK 2.4G Dongle (one receiver variant, Windows), SXS-W910 (Windows 2.4 GHz receiver), Jingzao JZ990 Pro (Windows receiver), Red Square Alumix TKL Wireless Satori (receiver), Dark Project ALU87A Onionite (receiver), Meletrix Zoom64 (Windows receiver), NuPhy Halo75 V2 (Windows receiver), Keychron BM25 (USB cable, Windows), 8BitDo Retro 87 Mechanical Keyboard X (Windows receiver), MADLIONS MAD60 HE Lightless (Windows receiver), REKT Hiro 60 (Windows receiver), Tezarre TK63 Pro (2.4 GHz receiver, Windows), X820 Ultra (shared receiver) |

### Wireless Game Controllers

- **PlayStation:** DualSense, DualSense Edge, DualShock 4, and Access Controller.
- **Xbox:** Xbox 360 Controller and Xbox Wireless Controller.
- **Nintendo:** Switch Pro Controller, Joy-Con, and Switch Online SNES, N64, and SEGA Genesis controllers.
- **Valve:** Steam Controller, Steam Controller (2026), and Steam Deck.
- **8BitDo:** 8BitDo Ultimate 2 Wireless, 8BitDo Ultimate 2C Wireless (with battery patch), 8BitDo Pro 3, 8BitDo Pro 2, 8BitDo SN30 Pro, and 8BitDo SF30 Pro. The Ultimate 2C requires the patch on both controller and receiver.
- **Other controllers:** FlyDigi Vader 5 Pro, FlyDigi APEX 5, FlyDigi APEX 6, GameSir Nova 2 (receiver), GameSir Nova 2 Lite (receiver), GameSir Super Nova (Windows receiver), GameSir Tarantula Pro (Windows receiver), ATK AXE Wireless Controller (Windows receiver), BIGBIG WON Rainbow 2 Pro, LEADJOY Saber Plus (Windows receiver, one USB connection), MOJHON GALE2, BETOP Kunpeng 20, BETOP Kunpeng 20 Elite, BETOP Kunpeng 70, BETOP Kunpeng 70 6D (Windows USB cable and 2.4 GHz receiver), BETOP KP40D, HORI Wireless Switch Pad, PDP Afterglow Wireless Switch Controller, PDP REALMz Wireless Controller, compatible PS4 controllers, and DualShock 4 clones.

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