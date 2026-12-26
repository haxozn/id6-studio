# ID6 Studio, the guide

*În română: [CITESTE.md](CITESTE.md).*

A Windows program that reads a car with iDrive 5 or iDrive 6 (NBT Evo head unit), builds the apps for it and puts them in the My Vehicle
menu. Older NBT Evo units with iDrive 4 run a different program, and the apps do not work on them.

## Starting

1. Unzip everything (right click, Extract All).
2. Double-click `Porneste.bat`. In the ready-built zip Python is included. In the other one, if Python is missing, press D and it installs
   by itself; the first start takes 1–2 minutes and needs internet.
3. The black window stays open while you work.

**Language:** the RO / EN button at the top. Your choice is remembered. In English, the in-car apps are also installed in English, unless you
pick another language under Apps.

If the program window does not refresh, start `Porneste-in-browser.bat`: the same program, in the browser.

**New version:** unzip it in another folder, next to the old one. At start, Studio finds the old version and asks whether to bring over the
builds that are still good, the known head units and the profiles you made. It changes nothing in the old folder.

SSH must first be opened on the head unit, with an unlocking tool (see [GUIDE-01-open-SSH.md](GUIDE-01-open-SSH.md)).

## How it is laid out

- **Home**: the three steps (Scan, Build, Install) and one tile for each feature. The white button is always the next step.
- **Search at the top** (the `/` key): type "dpf", "animation", "language" or "new engine" and you land right there.
- **The log**: the bar at the bottom shows what the program is doing; "Log" opens the whole text.

## In a car, from start to finish

1. **Car**: ignition on, ENET cable in the computer, ISTA and Tool32 closed. Type the head unit address and password, then "Scan the car".
   The scan only reads: the engine, the firmware, the resolution, the libraries, what is installed.
2. **Build**: only once, for all head units. If you already have the built apps, this step is ticked by itself.
3. **Apps**: the ones that fit the engine are already ticked. "Install" puts them all on at once. For each one, Studio uploads the files to a
   work folder, reads them back, compares them, moves the old version to a backup and only then puts the app in place. If one fails, it is
   put back as it was and Studio goes on to the next.
4. "Restart iDrive", with the car parked.

## Building

The apps are built **only once** and work on any checked NBT Evo head unit, whatever the firmware.

Why: from the head unit they only need about 50 functions from two BMW libraries (`libAppFramework.A.so` and `libCoreFramework.A.so`), and
nothing in the built file is tied to one firmware. When scanning, Studio reads the two libraries and compares the functions (size, code and
the PluginApp/Runnable tables) with the N18032I reference. If they are identical, the build you have works. The result is remembered in
`rapoarte/compatibilitate.json`. The check is repeated when installing.

iDriveDeck does the same: one built file, on 25 firmware versions from 2017 to 2024. You see them under Build, "Head units it works on", by
year, with the proof for each: "In cars" (an owner confirmed it) or "Same functions" (compared, with no report from a car). The scanned head
unit is highlighted, and the ones you compare are added by themselves. In the search at the top type the number, for example "23236". The list
comes from iDriveDeck 0.8.1 and sits in `packages/abi/firmware-cunoscute.json`. On a firmware that is not in the list but has identical
functions, Studio installs and tells you to start the apps for the first time with the car parked.

You build again in two cases only: a new version of the apps, or a head unit with other functions (Studio tells you).

### Zip for everyone (the others build nothing)

Only you build, once per version. Under Build, "Make the zip" makes a zip with Studio, with the apps already built and with Python included.
If the apps are not built yet, the same button builds them first. The first time it downloads Python for Windows from the official sources
(~28 MB) and checks its checksum; without internet the zip comes out without Python and `Porneste.bat` installs it.

Whoever gets it unzips, double-clicks `Porneste.bat`, scans and installs. They need no QNX, Python or internet, and the "Build" step does not
show up at all: their Build page is called "Head units". On a head unit with other functions than the known ones, Studio makes a report they
can send you, without VIN or passwords.

**Android Auto in the zip:** it is made by nanaisu and may only be given away for free; not even installing it may be charged for. The author
writes that TurboCode is the only one allowed to bundle it, and lists publicly those who take money for it. If you untick "With the Android
Auto files in it", the zip leaves without them, and whoever gets it takes them straight from the author: Customize, Android Auto, "Get the
files from the author". Studio checks their checksum. This is the cleanest way for a public zip.

**How it differs from Studio on the PC with QNX:** the zip for everyone does not contain frames from BMW's original animations, and the car
photo has no badges.

It contains no reports, passwords, private keys or profiles tied to a VIN. License protection must be off, otherwise the apps would ask for
licenses from you; if it is on, Studio asks and turns it off. Give the zip away for free only: the non-commercial QNX license and Android Auto
do not allow selling.

### On the PC with the QNX machine

Choose "On this PC" and press "Build". The virtual machine must be running, with its FTP started (`inetd &`) and with a password for root
(`passwd`). If you close the QNX machine with "Save the machine state", Studio starts it by itself when it needs it.

### From the client, on your PC

Only when the laptop at the car has Studio without the built apps and you cannot take the package there. It is under Build, "Building between
two PCs". Nothing extra is installed at the client: just Studio, the same version on both PCs.

1. **At home**, before you leave: Studio, Build, "Receive builds from a client", type the QNX password, "Start", "Copy the link". The first
   time also press "Install the tunnel" (the free Cloudflare Tunnel program, through winget; Windows asks you to confirm). The PC stays on,
   with Studio open; it does not go to sleep while this is on.
2. **At the client**: Studio, Build, "On the PC with QNX, remotely", paste the link, "Build". After a few minutes the apps are ready to
   install. If the internet drops at the end, press again: it takes them from the library.

Good to know:

- The link looks like `https://….trycloudflare.com#CODE`. The code is the key: everything that passes is encrypted with it, and it reaches
  neither the log nor Cloudflare. It is a new one at every start. Do not make it public.
- Whoever has the link can only ask for builds and licenses. They see and change nothing else on the PC.
- The free tunnel is made by Cloudflare for tests, with no guarantee. The second way: "Own network or Tailscale", with Tailscale on both PCs.
  Do not leave your Tailscale account on a client's PC: remove it from the list when you are done. With "Own network", Windows asks once
  whether to let Python through the firewall: press "Allow".
- The third way, with no network between the PCs: **Through files**. At the client "Save the request", send the file
  `Cerere-compilare-….id6` home, there "Open the request", and `Aplicatii-compilate-….id6` is opened at the client. The files are in
  `rapoarte/schimb`.
- QNX 6.5 with a non-commercial license is for non-commercial use. Do not install the QNX machine on clients' PCs and do not pass it on.

### By hand

Build, "Through files", "Step by step, by hand": "Copy the libraries", "Send to the VM", run in the VM the command Studio shows, then "Get the
results from the VM".

## Apps

- **Language in the car**: Romanian, English or German, chosen when installing, without building again.
- **Full screen**: the app fills the whole screen, without the iDrive frame. It steps aside by itself for the reversing camera, the parking
  sensors and any other iDrive screen.
- **Screens**: 1280×480, 1440×540, 1280×720 and 1920×720. On a larger screen our apps sit in the middle, just as sharp.
- **Four themes**: M Carbon, Glow, Forged and ID6 (the colors of Studio). You change them in the car: in any of our apps, Options, "Theme". It
  is one choice for all the apps and it stays after a restart. An app from an older version, without the ID6 theme, shows M Carbon until you
  reinstall it.
- **Your name** (optional) shows in the title of the apps. In the zip for everyone it goes only on ours; the iDriveDeck ones keep their
  authors' title.
- **Demo**: on the bench or when showing it, runs through every state with made-up values. Turn it off afterwards.
- Our apps only read (UDS 22, OBD 01 and 06). The iDriveDeck ones marked "Sends commands" change something in the car.
- **Different version in the car**: the installed program is not the one Studio would put now. Reinstall it when you like.
- **G-meter** (new, 24.12.2026): a ball that runs the way the car pushes you, with the maximum when pulling away, braking, left and right. The
  g-force comes from iDrive's data, on any engine. If iDrive does not give it, it is taken from the engine computer (B48, B58, B57), and if it
  is not there either, only acceleration and braking are shown, from the speed. The screen always says where it comes from. If the ball runs
  the wrong way in corners: Options, "Left-right". Options also clears the maximums and changes the theme.
- **Dyno** (new, 24.12.2026): floor it once up to the top and you get the power and torque curve on the screen, next to the previous one. 3rd
  or 4th gear in manual, from 2000 rpm (1500 for a diesel), foot to the floor until close to the red line. Only on a closed road or on a dyno.
  - The torque is the one **worked out by the engine computer**, at the clutch; the power is the torque times the engine speed. It is not
    measured on rollers. On a tuned car it can be wrong if the software also changed the torque calculation. For before and after on the same
    car it is good. On hybrids it is only the combustion engine, without the electric one.
  - The screen says where it comes from: the engine computer (B48, B58, B57), iDrive (any engine) or OBD. "OBD, raw" means the engine does not
    give its friction, so the number includes it.
  - It keeps the last 20 pulls on the head unit, in `/var/opt/hmi/data/ID5/AxsDyno`. With `save=0` in `AxsDyno.cfg` it writes nothing.
  - Options: this pull and the previous one on the same chart, one pull pinned as reference, the theme.
  - In Studio, under Tools, "Dyno": read the pulls, compare two and make the **sheet** (a picture to send), in `rapoarte/dyno`.
- **Gearbox** (new, 26.12.2026): the automatic gearbox. The lever, the gear, the gearbox oil, the converter (locked, slipping, open) and the
  last shift, with its engine speed.
  - **On any automatic**, 6HP or 8HP, the gear, the lever, the engine speed, the torque and the speed come from iDrive's data, without
    diagnosis.
  - **8HP**: the oil too. With B38, B48, B58, S58, S63, B37, B47, B57 or with the G-series gearbox, also the speed at the gearbox input and the
    converter slip. On older engines (N20, N55, N47) the converter stays at "--". Hybrid gearboxes have no converter, and the app says so.
  - **6HP**: the oil and the converter stay at "--" until we know their codes. How you can help: an SG_FUNKTIONEN export, only read, of the
    gearbox and of the engine, from a car with a 6HP.
  - **Slip** is the engine speed minus the gearbox input speed, read at the same moment. Up to 40 rpm it is locked, up to 200 it slips, above
    that it is open. A little slip with a "locked" converter is normal: that is how the gearbox holds it.
  - Options, "Show": the oil history, how much of its life the gearbox spent above 110 or 125 °C (petrol only, from the engine computer). There
    you also choose 6, 7 or 8 gears, if they were not found by themselves.
  - On the bench: `demo=1` in `AxsGearbox.cfg`; with `demo_gears=6` it shows a 6-speed gearbox.
- **iDriveDeck** (0.8.1, 20.12.2026): 14 ready-built apps. SportDeck and DPFDeck do not go in the same car, because SportDeck takes the port
  DPFDeck reads from. A Battery Check built before 24.12.2026 also clashes with SportDeck: reinstall it from the new version. iDrive Appearance
  is not included: it draws over the reversing camera too and writes to the system partition.
- **The place in the menu**: two apps with the same place can freeze My Vehicle, and some iDriveDeck packages share places. Studio gives them
  different ones and checks again when installing, against what is already on the head unit.

## How the apps read the values

- **Several codes in one request** (ISO 14229-1, service 22): after the first reading they ask for all the values at once, so all the
  cylinders come from the same moment. If a computer refuses, they go back to reading one by one.
- **No false values**: anything older than 2–3.5 seconds or outside physical limits shows as "--".
- **Without a BMW profile**, Injector Check shows the misfires of each cylinder from standard OBD (service 06), in any car.
- **Gearbox temperature** comes straight from the gearbox where it answers, otherwise from the engine.
- **Two routes**: first the network (ENET) and, if it does not answer, the head unit's internal route (MOST), also for the gearbox and the
  hybrid battery. Cars with Android Auto work this way too. The good route is remembered until the next start.
- **Without diagnosis**, engine speed, road speed, water, oil and charge come from the data iDrive already has. While diagnosis works, it counts.
- **While the app is not on the screen**, it asks the car for nothing. The timers and the full screen are the exception.
- **DPF Monitor** also shows the regeneration from standard OBD (PID 8B), where the engine sends it.

## Engines

DPF Monitor, Turbo Check, Injector Check and Temps take the BMW codes from profiles (`packages/profiles`, on the head unit in
`/var/opt/hmi/data/ID5/AxsProfiles`). In the car they pick by themselves, from precise to general:

1. `Profile_VIN_<last7>.cfg`: a single car. It stays on your PC and is not exported.
2. `Profile_DME_<index>.cfg`: the computer database. The codes belong to the engine computer, so a capture made once works in any car with the
   same computer.
3. `Profile_<ENGINE>.cfg`: the engine.

**In a new car:** install the apps, start the engine, open Injector, Turbo and DPF for a few seconds, then Engines, Profiles, "Check the cars
automatically". For each one Studio shows "works directly" or "needs an ISTA capture".

**New engine (Tool32):** export the engine's SG_FUNKTIONEN table as CSV, without running any job, close Tool32, then Engines, New engine.
Studio reads the possible codes from the car, checks them and writes the profile. Only reads.

**ISTA capture:** Studio on the laptop with ISTA (with Wireshark and Npcap). Start the recording, open the values in ISTA, type them and press
"Mark", then "Stop and analyze" and "Save and put on the head unit". It only listens to the network card. If you captured on another laptop,
load the file and type the minute of each mark.

**Checking against ISTA:** compare the values and press "Mark “checked against ISTA”".

"Export the database" makes a zip without VINs and without BMW files. "Import the database" adds what is missing and overwrites nothing; it only
replaces an unchecked profile with a checked one.

## Customize

**Car picture:** replaces the picture in My Vehicle with your car, at the right sizes, with a backup. "Show the cars in the head unit" shows
which one is coded; tick only that one.

**Startup animation:** a video (mp4, mov, avi, gif) of 1–12 seconds, one of our animations or one of the original animations already on the
head unit. "Airlines, with your name" has texts everyone writes for themselves: the name, the car, the greeting, the airline, from and to. You
see them right away, and the film is made on the laptop in under a minute; it also stays in `rapoarte/animatii`, so you can send it. "AXS&APEX
Airlines" is our own showcase version. "Read the animations on the head unit" brings the preview from the car. Studio converts it to the head
unit's format (AVI, H.264, 25 fps) for each resolution and keeps the originals in `/fs/sda0/opt/car/data/eva/id6studio-boot-<date>`, only once,
however many times you change it. It first reads how much free space the head unit has, then writes and checks all the films next to the old
ones and only at the end swaps them: if the connection breaks, the previous ones stay. A film is about 3 MB, like the originals. "Put the
original animation back" brings them all back. After replacing, restart iDrive.

**Android Auto** (the NBT-AAD project): it writes to the protected system partition, so it is riskier than the rest. It is done with a backup
and a way back. It needs Apple CarPlay active. "Check" writes nothing. The files are the official ones, v1.9.133 (the latest, 15.12.2026), with
v1.9.125 and v1.9.94 as fallbacks. If they are missing from the package, "Get the files from the author" brings them from the author's page.
From v1.9.131 there is also `kombi-player`, which draws the Android Auto map in the cluster and HUD (optional). Studio can also put it in
Romanian. The license is PolyForm Noncommercial: free, not sold and not included in anything sold. The video apps in Android Auto live on the
phone and are not part of the program.

## Tools

**Drag and video:** Drag Timer measures 0–100, 0–200, 100–200, 60–100, 80–120 km/h, 60 ft, 201 m and 402 m (or the mph versions). It starts by
itself when you pull away. On 40 simulated runs the average error was 0.01–0.05 s, the largest 0.11 s. Runs are kept on the head unit only with
`save=1` in `AxsDrag.cfg`; from them Studio makes a video on a green background for CapCut.

**Online updates:** the checked head units and the new engines reach everyone whose Studio has the same GitHub address. You press "Make the
file", upload `actualizari.zip` to a public repo and put its "Raw" link in Studio. The zip for everyone leaves with the address in it, and the
updates come by themselves at start. They are only added. VINs do not go in the file. The apps are not updated this way: for them you make a
new zip.

**Troubleshooting**, when something does not work:

- **Car check** asks the engine, the gearbox and the hybrid battery over the network and through MOST, only reads, and says where the values
  come from or why they are missing. It uses the program of one of our apps already installed (the version from 24.12.2026 or newer).
- **iDrive keeps restarting**: "Stop all the apps" tries for up to 4 minutes to catch the head unit between two restarts and moves the apps
  folder out of the way, without deleting anything. Once the head unit stays on, put them back one by one and find out which one it was.
  Android Auto sits elsewhere: it is removed under Customize.
- **Log of the apps**: start it, open the app for 30 seconds, get the logs.

**License:** with protection on, the apps work only in the car they were installed for (by VIN). The private key stays on the PC where you made
it. When you build from a client, the licenses are signed on the PC with QNX.

## The head unit is at someone else's place

**Through Radmin VPN, you install from home.** They, next to the car: the ENET cable, SSH open, then `Remote-pe-masina.bat` (right click, Run as
administrator). The window shows them an address like `26.x.x.x:2222`. You type it as the head unit address, with the password, and work as on
the bench. At the end they press a key and the connection closes.

**ISTA at your place, the car at theirs.** On their PC: SSH open, TurboCode Proxy running (it passes the diagnosis on) and
`Remote-pe-masina.bat`. At yours: the address `<their Radmin IP>:2222`, gateway `<their Radmin IP>` without a port. One diagnosis program at a
time: first the scan in Studio, then ISTA.

## Special cases

- **SSH works in PowerShell but not from Studio:** fill in "PC address" with the 169.254.x.x address of the ENET cable. It helps on PCs with
  Radmin, Wi-Fi or a VPN.
- **Head units with two processors:** use the SSH address 169.254.199.119 (hu-omap), that is where the apps are.
- **Gateway 169.254.255.1** (for example F32 440i): Studio finds it by itself on the cable, or reads it from the head unit in
  `/var/opt/hmi/data/ID5/gateway-ip.txt`, or you type it. When installing, it writes it in the shared file read by all the apps, the iDriveDeck
  ones too. The iDriveDeck installer (also 0.8.1) refuses a 169.254.255.x gateway: in these cars put their apps on from Studio.

## Your name

In `config.json`: `brand` (the name at the top), `author` (shows at the bottom of the home screen) and `signature` (the name put in the title of
the apps when the field in Studio is empty). The name an installed app has in the iDrive menu is changed under Car, "Rename".

## The .exe version

`build-exe.bat` makes `dist\ID6-Studio.exe` on Windows, with its own window. It creates its `rapoarte` folder next to it.

## Passwords

The head unit password and the QNX password are remembered only if you tick the box, encrypted by Windows for your user. They do not end up in
the program folder, in the log or in reports.

## Licenses and credits

The full list, with authors, links and the place of each license text, is in [CREDITS.md](CREDITS.md) and in the program, under Tools →
Credits. In short:

- ID6 Studio and the AXS apps: free, not for sale (PolyForm Noncommercial, `LICENSE.md`).
- iDriveDeck 0.8.1, Custom-ID6-Apps and idrive7-apps: MIT. What iDriveDeck publishes after 24.12.2026 has another license: nothing more is taken
  from there without their written consent.
- NBT-AAD (Android Auto), by nanaisu and contributors: PolyForm Noncommercial. Not sold and not included in anything sold.

Keep these files when you pass the program on; if you post it, leave the credits whole.

## Tests

`py -3 -m unittest discover -s tests` runs the tests on a simulated car.
