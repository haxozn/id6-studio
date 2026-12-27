<p align="center"><img src="poze/en/antet.png" alt="ID6 Studio: free apps for BMWs with iDrive 5 and iDrive 6" width="100%"></p>

[Română](README.md) | **English**

<p align="center"><a href="https://www.tiktok.com/@andrei_scornea"><img src="poze/tiktok.png" alt="TikTok: andrei_scornea" height="44"></a>&nbsp;&nbsp;<a href="https://www.tiktok.com/@apexgarajtimisoara"><img src="poze/tiktok-apex.png" alt="TikTok: apexgarajtimisoara" height="44"></a>&nbsp;&nbsp;<a href="https://wa.me/40749976115"><img src="poze/en/whatsapp.png" alt="WhatsApp: +40 749 976 115" height="44"></a></p>

ID6 Studio adds new apps to the **My Vehicle** menu of a BMW with iDrive 5 or iDrive 6 (NBT Evo head unit): turbo, temperatures, automatic
gearbox, DPF, injectors, drag timer, dyno, G-meter. You install them from a Windows laptop over an ENET cable. It is free.

<p align="center"><img src="poze/en/demo.gif" alt="Turbo Check, Drag Timer, G-meter and Dyno in demo mode" width="100%"></p>

*The pictures on this page are drawn by the apps on a computer, with invented values.*

## Download

Get `ID6-Studio-….zip` from **[Releases](../../releases/latest)**. The apps are already compiled and Python is inside, so there is
nothing to install on the laptop. If the list is empty, the first version is coming soon.

## What you need

- A BMW with an **NBT Evo** head unit and **iDrive 5 or iDrive 6**, with a screen of at least 1280×480. On iDrive 4? See the
  [paid services](#paid-services).
- A laptop with Windows 10 or 11 and an **OBD → ENET** cable. WiFi and Bluetooth OBD adapters do not work.
- **SSH opened on the head unit.** ID6 Studio does not open it. You do that with tools by other authors,
  [TurboCode ENET Tool](https://turbocode.shop/bmw-remote-enet-tool/) and [Bavarian SSH Client](https://ssh.bavarian-aa.uk/).
  The steps are [here](GUIDE-01-open-SSH.md).

## Our apps

There are 12 and they **only read** from the car: they write nothing, code nothing and clear nothing.

<table>
<tr>
<td width="50%" valign="top"><img src="poze/en/turbo.png" alt="Turbo Check"><br><b>Turbo Check</b><br>Boost and air mass, target and actual, live. The turbine spins with the boost.</td>
<td width="50%" valign="top"><img src="poze/en/temps.png" alt="Temps"><br><b>Temps</b><br>Engine oil, coolant and gearbox oil, with the rpm you should stay under while it is cold.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/en/gearbox.png" alt="Gearbox"><br><b>Gearbox</b><br>The lever, the gear, the gearbox oil and the converter: locked, slipping or open. For the 8HP; no oil and converter yet on the 6HP.</td>
<td width="50%" valign="top"><img src="poze/en/dyno.png" alt="Dyno"><br><b>Dyno</b><br>Power and torque curve from a single pull, next to the previous one. Torque is what the engine computer calculates, not measured on rollers.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/en/drag.png" alt="Drag Timer"><br><b>Drag Timer</b><br>0–100, 0–200, 100–200, 60–100 and 80–120 km/h, 60 ft, 201 m and 402 m, or mph. Starts by itself.</td>
<td width="50%" valign="top"><img src="poze/en/gmeter.png" alt="G-meter"><br><b>G-meter</b><br>A ball that rolls the way the car pushes you, with the peak for launch, braking, left and right.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/en/dpf.png" alt="DPF Monitor"><br><b>DPF Monitor</b><br>How full the filter is, soot, ash and distance since the last regeneration. Warns you while it regenerates.</td>
<td width="50%" valign="top"><img src="poze/en/injector.png" alt="Injector Check"><br><b>Injector Check</b><br>A value for each cylinder: injector correction on diesels, smooth running on petrol engines.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/en/cooldown.png" alt="Turbo Cooldown"><br><b>Turbo Cooldown</b><br>Tells you how long to let the engine idle before you switch it off.</td>
<td width="50%" valign="top"><img src="poze/en/battery.png" alt="Battery Check"><br><b>Battery Check</b><br>Battery voltage, its state at rest and an alternator test.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/en/hybrid.png" alt="Hybrid Check"><br><b>Hybrid Check</b><br>High-voltage battery on plug-ins (530e, 330e, X5 45e): charge, power, temperature, health.</td>
<td width="50%" valign="top"><img src="poze/en/dieselprobe.png" alt="Diesel Probe"><br><b>Diesel Probe</b><br>A troubleshooting tool: what a diesel answers, as raw values, to compare with ISTA.</td>
</tr>
</table>

- **No false values**: anything too old or impossible shows as `‑‑`.
- In **English, German or Romanian**, chosen when you install.
- **Full screen** if you want. They step aside for the reversing camera and the parking sensors.
- **Four themes**. Change it in the car, under Options, "Theme", and every app follows.

<p align="center"><img src="poze/en/teme.png" alt="Turbo Check in the M Carbon, Glow, Forged and ID6 themes" width="100%"></p>

## Apps by others, from the same place

- **[iDriveDeck 0.8.1](https://github.com/inotbarnacle/iDriveDeck)**, 14 apps: BoostDeck, ShiftDeck, SportDeck, WarmDeck, LaunchDeck, DPFDeck,
  HybridDeck, Engine Fault Codes, Road Jet, BEAMer, MHD+ Suite, Bootmod3 Suite, MG Flasher and xDrive Control. They keep their authors' titles.
  Those marked "Sends commands" really change something in the car.
- **[Android Auto wireless (NBT-AAD)](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)** by nanaisu. The author gives it away for free; if you
  paid for it, you were scammed. It needs an active Apple CarPlay and writes to the head unit's system partition, after ID6 Studio makes a backup.

## What else it does

<p align="center"><img src="poze/en/studio.png" alt="The main screen of ID6 Studio" width="100%"></p>

- **Scans** the car by reading only: engine, firmware, screen and what is installed. It ticks the right apps by itself.
- **Checks what it installs.** Every file is read back and compared, and the old version is kept in a backup.
- **Your car's picture** in My Vehicle and **your own video** when iDrive starts, or the film below with your name in it. The originals can be put back.
- **Dyno sheet**: compares two pulls and makes a picture you can send.
- **Drag Timer video** on a green background, for CapCut.
- **Troubleshooting**: tells you why a value is missing and moves the apps out of the way if iDrive keeps restarting.

<p align="center"><img src="poze/airlines.jpg" alt="The Airlines startup film: boarding card, cockpit switches, turbine, take-off, three jets and your name in the clouds" width="100%"></p>

"Airlines" is our own startup film. Type your name and your car, see them right away, and the program makes the film: 12 seconds, for any screen.

The program is in **English and Romanian**: the RO / EN button at the top. The in-car apps are in German too.

## What it works on

**Head units.** On the NBT Evo, iDrive 5 and iDrive 6 share one firmware, and coding only picks how the menus look. So the apps are the same
on both. Older NBT Evo units with iDrive 4 (`NBTevo_A` to `NBTevo_E`) run a different program and do not work
until they are [moved to iDrive 6](#paid-services).

ID6 Studio knows 25 firmware versions, from 2017 to 2024. On 13 of them the iDriveDeck apps are confirmed in cars; on the other 12
the functions the apps need are the same, but nobody has reported from a car yet. On an unknown version it compares the functions by itself
before installing.

**Engines.** Which values our apps have on each engine:

| Engine | Values |
|---|---|
| **B58** (DME 8.6) | BMW's own, compared with Tool32 in the car |
| **B57** (DDE 8.32) | BMW's own, compared with Tool32 in two cars |
| **N57** (DDE 7.41) | BMW's own; injectors and soot are not verified yet |
| **B48** (DME 8.4) | BMW's own, taken from the B58 and seen only with the engine off |
| Others | standard OBD and the data iDrive already has |

Another engine? In ID6 Studio, under Engines, "New engine" collects its codes, also by reading only.

**New, still to be confirmed.** Gearbox, Dyno, G-meter and the ID6 theme are from 24–26 December 2026 and have no reports from cars yet. We have not tried
anything on a Toyota Supra. If you try them, tell us in [Issues](../../issues) your engine, head unit version and what you saw.

## Installing

1. Unzip everything: right click, *Extract All*.
2. Double-click `Porneste.bat`. If Windows stops you: *More info*, then *Run anyway*.
3. With the car parked, switch the ignition on, connect the ENET cable and close ISTA and Tool32.
4. Under **Car** type the head unit's address and password and press **Scan the car**.
5. Under **Apps** press **Install**, then **Restart iDrive**.

The whole guide: [GUIDE.md](GUIDE.md).

## Paid services

ID6 Studio stays free. Separately, AXS&APEX does this for a fee:

<table>
<tr><td><img src="poze/s-telefon.png" alt="" width="56"></td><td><b>CarPlay and Android Auto on CIC, NBT and EntryNav2</b><br>Another head unit? Ask on WhatsApp.</td></tr>
<tr><td><img src="poze/s-idrive6.png" alt="" width="56"></td><td><b>From iDrive 4 to iDrive 6</b><br>A flash of the NBT Evo head unit. After it, the apps here work too.</td></tr>
<tr><td><img src="poze/s-carplay.png" alt="" width="56"></td><td><b>CarPlay activation on iDrive 5 and iDrive 6</b><br>On NBT Evo head units.</td></tr>
</table>

Write on WhatsApp to **[+40 749 976 115](https://wa.me/40749976115)** with the model, the year and the head unit version.

<a href="https://wa.me/40749976115"><img src="poze/whatsapp-qr.png" alt="QR code that opens WhatsApp" width="130"></a>

The Android Auto in ID6 Studio (NBT-AAD) is not part of these services: it is nanaisu's work, free, and its license does not allow paid
installs either.

## Good to know

- Free software with no warranty. You use it at your own risk. It is not affiliated with BMW AG.
- Start the apps for the first time with the car parked. Use Drag Timer and Dyno only on a closed road or on a dyno.
- When you write in Issues, leave out your VIN and the head unit password.
- We are also on TikTok: [andrei_scornea](https://www.tiktok.com/@andrei_scornea) and [apexgarajtimisoara](https://www.tiktok.com/@apexgarajtimisoara).

## Credits and license

ID6 Studio and the AXS apps are made by AXS&APEX: free, not for sale ([PolyForm Noncommercial](LICENSE.md)). They build on the work of others:
iDriveDeck and ID6 Apps, CalgonDD, cauliflowermossgrape (MIT), nanaisu (PolyForm Noncommercial), AAIdrive and more. The full list, with
licenses: [CREDITS.md](CREDITS.md).
