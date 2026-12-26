# Credits and licenses

*În română: [CREDITE.md](CREDITE.md).*

ID6 Studio builds on other people's work. If you pass it on, keep this file and the license texts whole.

The paths below are inside the `program` folder of the zip.

## Apps and code

- **ID6 Studio and the 12 AXS apps** – AXS&APEX. PolyForm Noncommercial 1.0.0: free, not for sale. Text: `LICENSE.md`.
- **[iDriveDeck / ID6 Apps](https://github.com/inotbarnacle/iDriveDeck)** – © 2026 ID6 Apps contributors. MIT.
  The 14 iDriveDeck apps are their own built files, unchanged, from version 0.8.1 (20.12.2026, revision `06931b4`). When installing, Studio only
  adjusts the place in the menu, the icon and the position on the screen. The structure of our apps, the battery codes in Hybrid Check
  (HybridDeck) and the firmware list also come from them. What they publish after 24.12.2026 has another license and is not here.
  Text: `packages/abi/LICENSE-iDriveDeck-MIT.txt`, `packages/reference-n18032i/licenses/ID6-Apps-MIT.txt`.
- **[Custom-ID6-Apps](https://github.com/CalgonDD/Custom-ID6-Apps)** – © 2026 CalgonDD. MIT. Drawing on the full screen.
  Text: `packages/fullscreen_common/LICENSE-Custom-ID6-Apps-MIT.txt`.
- **[idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps)** – © 2026 cauliflowermossgrape; Chinese translation © 2026 小白151
  (JackieZ123430). MIT. The codes of the G-series 8HP gearbox (speeds, converter state, oil) used by Gearbox come from there.
  Text: `packages/reference-n18032i/licenses/idrive7-apps-MIT.txt`.
- **[NBT-AAD, Android Auto wireless](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)** – nanaisu and contributors. PolyForm
  Noncommercial 1.0.0. Studio installs the official files, v1.9.133 (fallbacks: v1.9.125 and v1.9.94), from the zip or straight from the
  author's page. The optional Romanian translation is added by Studio when installing. If someone asked you for money for it, you were cheated:
  it is free, from the author. Text: `packages/android-auto/licenses`.
  Required Notice: Copyright (c) 2026 nanaisu - NBT-AAD (https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)
- **[AAIdrive](https://github.com/BimmerGestalt/AAIdrive)** – Walter Huf (BimmerGestalt). MIT. From there we know the names of the values iDrive
  publishes (torque, engine speed, pedal). No code from them.
- **[hackaday.io/project/173276](https://hackaday.io/project/173276)** – public DDE 7.3 (N47) codes, used only as a first try in the capture
  assistant.
- **stb_image** – Sean Barrett. Public domain or MIT. Reads the full-screen images.
- **[TweetNaCl](https://tweetnacl.cr.yp.to/)** – Bernstein, van Gastel, Janssen, Lange, Schwabe, Smetsers. Public domain.
- **[ed25519](https://github.com/pyca/ed25519)** – Bernstein, Stufft, Gaynor, Price. CC0, public domain.

## Fonts and images

- **[Barlow](https://github.com/jpt/barlow)** – © 2017 The Barlow Project Authors. **[Poppins](https://github.com/itfoundry/Poppins)** – © 2020 The
  Poppins Project Authors. **[Orbitron](https://github.com/theleagueof/orbitron)** – © 2018 The Orbitron Project Authors. **Rajdhani** – © 2014 Indian
  Type Foundry. All SIL Open Font License 1.1. Texts: `packages/fonts`, `packages/assets_common/fonts`, `ui/fonts`.
- **[The car photo](https://unsplash.com/photos/yoqHLUayUTg)** on Studio's home screen – Devon Janse van Rensburg (@huntleytography), Unsplash.
  Unsplash License. Cut out; in the zip for everyone the badges are removed too.
- **The gear lever** in Gearbox – cut out of a photo taken by AXS&APEX, without badges.

## Python and libraries

They are in the ready-built zip, in the `python` folder, unchanged, each with its license next to it (`LICENSE.txt` and the `*.dist-info`
folders).

- Python 3.12.10 – Python Software Foundation, PSF License.
- bcrypt 5.1.0 and PyNaCl 1.6.2 – Apache 2.0. cryptography 51.0.1 – Apache 2.0 or BSD.
- bottle 0.13.5, clr_loader 0.3.1, pythonnet 3.2.1 – MIT. cffi 2.1.1 – MIT-0. Pillow 13.0.0 – MIT-CMU.
- capstone 5.0.9, pycparser 3.12, pywebview 6.2.1 – BSD.
- paramiko 3.5.1 – LGPL 2.1. The source code is the very one in the zip, and you can replace it with another version.
- pyelftools 0.33 – public domain. typing_extensions 4.16.0 – PSF License.
- proxy_tools 0.1.0 – © 2013 Armin Ronacher, © 2014 Jonathan Tushman. MIT, the text is below.
- ffmpeg is not in the zip. Studio takes it from pypi.org (imageio-ffmpeg) at the first animation or the first video.

## Tools that are not included

- **[TurboCode ENET Tool](https://turbocode.shop/bmw-remote-enet-tool/)** and **[Bavarian SSH Client](https://ssh.bavarian-aa.uk/)** belong to their
  authors. You get them straight from them.
- QNX, the BMW libraries and ISTA are not included, and installing does not need them.

BMW, MINI, iDrive, ConnectedDrive, Toyota, Android Auto, Apple CarPlay, MHD, bootmod3 and MG Flasher are trademarks of their owners. We name them
only to say what the program works with. ID6 Studio has no connection with them.

---

### MIT (proxy_tools)

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to
deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or
sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.
