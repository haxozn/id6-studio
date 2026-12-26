# Step 0: open SSH, before ID6 Studio

*În română: [CITESTE-01-deschide-SSH.md](CITESTE-01-deschide-SSH.md).*

ID6 Studio does not open SSH on the head unit. You do this step with two tools made by other authors, taken from their own sites. Once SSH is
open, you go on in ID6 Studio.

You will not find them in the package: they are their programs and you get them straight from them.

## What you need

- An OBD → ENET cable, straight into the laptop. WiFi or Bluetooth OBD adapters do not work.
- A laptop with a network port or with a USB-Ethernet adapter.
- Ignition on and the car parked.

## The order

1. **Find the head unit address** with TurboCode BMW Remote ENET Tool: https://turbocode.shop/bmw-remote-enet-tool/
   - Connect the ENET cable and press "Search ZGW".
   - The VIN and an address like 169.254.x.x:22 show up. Note the address.
   - "Start" forwards 127.0.0.1:6969 to 169.254.x.x:22.
2. **Open SSH** with Bavarian SSH Client: https://ssh.bavarian-aa.uk/
   - First check that it supports your exact head unit and firmware.
   - Press "Start". When it is done, SSH is open on the head unit for the time being.
3. **Go to ID6 Studio**: start `Porneste.bat`, under Car type the address (169.254.x.x) and the head unit password, then press "Scan the car".

## The head unit password

You get it from the unlocking tool. ID6 Studio remembers it only if you tick the box, encrypted by Windows for your user.

## If you get stuck

Do not force it. A wrong step while unlocking may need the head unit to be reflashed at a workshop. If the tools do not support your head unit,
stop there: ID6 Studio does not work without open SSH.
