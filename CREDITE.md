# Credite și licențe

*In English: [CREDITS.md](CREDITS.md).*

ID6 Studio se sprijină pe munca altora. Dacă îl dai mai departe, lasă fișierul ăsta și textele licențelor întregi.

Căile de mai jos sunt în folderul `program` din zip.

## Aplicații și cod

- **ID6 Studio și cele 12 aplicații AXS** – AXS&APEX. PolyForm Noncommercial 1.0.0: gratuit, nu se vinde. Text: `LICENSE.md`.
- **[iDriveDeck / ID6 Apps](https://github.com/inotbarnacle/iDriveDeck)** – © 2026 ID6 Apps contributors. MIT.
  Cele 14 aplicații iDriveDeck sunt fișierele lor compilate, neschimbate, din versiunea 0.8.1 (20.12.2026, revizia `06931b4`). Studio potrivește
  la instalare doar locul din meniu, iconița și așezarea pe ecran. Tot de la ei vin structura aplicațiilor noastre, codurile bateriei din Hybrid
  Check (HybridDeck) și lista de firmware-uri. Ce publică ei după 24.12.2026 are altă licență și nu e aici.
  Text: `packages/abi/LICENSE-iDriveDeck-MIT.txt`, `packages/reference-n18032i/licenses/ID6-Apps-MIT.txt`.
- **[Custom-ID6-Apps](https://github.com/CalgonDD/Custom-ID6-Apps)** – © 2026 CalgonDD. MIT. Desenarea pe tot ecranul.
  Text: `packages/fullscreen_common/LICENSE-Custom-ID6-Apps-MIT.txt`.
- **[idrive7-apps](https://github.com/cauliflowermossgrape/idrive7-apps)** – © 2026 cauliflowermossgrape; traducerea în chineză © 2026 小白151
  (JackieZ123430). MIT. De acolo sunt codurile cutiei 8HP din seria G (turațiile, starea convertizorului, uleiul), folosite de Gearbox.
  Text: `packages/reference-n18032i/licenses/idrive7-apps-MIT.txt`.
- **[NBT-AAD, Android Auto wireless](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)** – nanaisu și contribuitorii. PolyForm
  Noncommercial 1.0.0. Studio instalează fișierele oficiale, v1.9.133 (rezerve: v1.9.125 și v1.9.94), din zip sau direct din pagina autorului.
  Traducerea în română o pune Studio la instalare. Dacă ți-a cerut cineva bani pe el, ai fost păcălit: se ia gratuit, de la autor.
  Text: `packages/android-auto/licenses`.
  Required Notice: Copyright (c) 2026 nanaisu - NBT-AAD (https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)
- **[AAIdrive](https://github.com/BimmerGestalt/AAIdrive)** – Walter Huf (BimmerGestalt). MIT. De acolo știm cum se numesc valorile publicate de
  iDrive (cuplul, turația, pedala). Fără cod de la ei.
- **[hackaday.io/project/173276](https://hackaday.io/project/173276)** – coduri publice DDE 7.3 (N47), folosite doar ca primă încercare în
  asistentul de captură.
- **stb_image** – Sean Barrett. Domeniu public sau MIT. Citește imaginile pe tot ecranul.
- **[TweetNaCl](https://tweetnacl.cr.yp.to/)** – Bernstein, van Gastel, Janssen, Lange, Schwabe, Smetsers. Domeniu public.
- **[ed25519](https://github.com/pyca/ed25519)** – Bernstein, Stufft, Gaynor, Price. CC0, domeniu public.

## Fonturi și imagini

- **[Barlow](https://github.com/jpt/barlow)** – © 2017 The Barlow Project Authors. **[Poppins](https://github.com/itfoundry/Poppins)** – © 2020 The
  Poppins Project Authors. **[Orbitron](https://github.com/theleagueof/orbitron)** – © 2018 The Orbitron Project Authors. **Rajdhani** – © 2014 Indian
  Type Foundry. Toate SIL Open Font License 1.1. Texte: `packages/fonts`, `packages/assets_common/fonts`, `ui/fonts`.
- **[Fotografia mașinii](https://unsplash.com/photos/yoqHLUayUTg)** de pe ecranul principal din Studio – Devon Janse van Rensburg (@huntleytography),
  Unsplash. Unsplash License. Decupată; în zip-ul pentru toți are și siglele scoase.
- **Maneta** din Gearbox – decupată dintr-o poză făcută de AXS&APEX, fără sigle.

## Python și biblioteci

Sunt în zip-ul gata compilat, în folderul `python`, neschimbate, fiecare cu licența ei lângă ea (`LICENSE.txt` și folderele `*.dist-info`).

- Python 3.12.10 – Python Software Foundation, PSF License.
- bcrypt 5.1.0 și PyNaCl 1.6.2 – Apache 2.0. cryptography 51.0.1 – Apache 2.0 sau BSD.
- bottle 0.13.5, clr_loader 0.3.1, pythonnet 3.2.1 – MIT. cffi 2.1.1 – MIT-0. Pillow 13.0.0 – MIT-CMU.
- capstone 5.0.9, pycparser 3.12, pywebview 6.2.1 – BSD.
- paramiko 3.5.1 – LGPL 2.1. Codul sursă e chiar cel din zip și îl poți înlocui cu altă versiune.
- pyelftools 0.33 – domeniu public. typing_extensions 4.16.0 – PSF License.
- proxy_tools 0.1.0 – © 2013 Armin Ronacher, © 2014 Jonathan Tushman. MIT, textul e mai jos.
- ffmpeg nu e în zip. Studio îl ia de pe pypi.org (imageio-ffmpeg) la prima animație sau la primul video.

## Unelte care nu sunt incluse

- **[TurboCode ENET Tool](https://turbocode.shop/bmw-remote-enet-tool/)** și **[Bavarian SSH Client](https://ssh.bavarian-aa.uk/)** sunt ale autorilor
  lor. Le iei direct de la ei.
- QNX, bibliotecile BMW și ISTA nu sunt incluse și nici nu se cer pentru instalare.

BMW, MINI, iDrive, ConnectedDrive, Toyota, Android Auto, Apple CarPlay, MHD, bootmod3 și MG Flasher sunt mărci ale proprietarilor lor. Le numim doar ca
să spunem cu ce merge programul. ID6 Studio nu are nicio legătură cu ei.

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
