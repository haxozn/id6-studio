<p align="center"><img src="poze/antet.png" alt="ID6 Studio: aplicații gratuite pentru BMW cu iDrive 5 și iDrive 6" width="100%"></p>

**Română** | [English](README.en.md)

<p align="center"><a href="https://www.tiktok.com/@andrei_scornea"><img src="poze/tiktok.png" alt="TikTok: andrei_scornea" height="44"></a>&nbsp;&nbsp;<a href="https://www.tiktok.com/@apexgarajtimisoara"><img src="poze/tiktok-apex.png" alt="TikTok: apexgarajtimisoara" height="44"></a>&nbsp;&nbsp;<a href="https://wa.me/40749976115"><img src="poze/whatsapp.png" alt="WhatsApp: 0749 976 115" height="44"></a></p>

ID6 Studio pune aplicații noi în meniul **My Vehicle** al unui BMW cu iDrive 5 sau iDrive 6 (navigație NBT Evo): turbo, temperaturi, cutia
automată, DPF, injectoare, cronometru de accelerație, dyno, G-meter. Le instalezi de pe un laptop cu Windows, prin cablul ENET. E gratuit.

<p align="center"><img src="poze/demo.gif" alt="Turbo Check, Drag Timer, G-meter și Dyno, în modul demo" width="100%"></p>

*Imaginile de pe pagina asta sunt desenate de aplicații pe calculator, cu valori inventate.*

## Descărcare

Din **[Releases](../../releases/latest)** iei `ID6-Studio-….zip`. Aplicațiile sunt gata compilate și Python e înăuntru, deci nu
instalezi nimic pe laptop. Dacă lista e goală, prima versiune apare în curând.

## Ce îți trebuie

- BMW cu navigație **NBT Evo** și **iDrive 5 sau iDrive 6**, cu ecran de cel puțin 1280×480. Ai iDrive 4? Vezi [serviciile](#servicii-contra-cost).
- Laptop cu Windows 10 sau 11 și cablu **OBD → ENET**. Adaptoarele OBD pe WiFi sau Bluetooth nu merg.
- **SSH deschis pe navigație.** ID6 Studio nu îl deschide. O faci cu uneltele altor autori,
  [TurboCode ENET Tool](https://turbocode.shop/bmw-remote-enet-tool/) și [Bavarian SSH Client](https://ssh.bavarian-aa.uk/).
  Pașii sunt [aici](CITESTE-01-deschide-SSH.md).

## Aplicațiile noastre

Sunt 12 și **doar citesc** de la mașină: nu scriu, nu codează și nu șterg nimic.

<table>
<tr>
<td width="50%" valign="top"><img src="poze/turbo.png" alt="Turbo Check"><br><b>Turbo Check</b><br>Boost și aer, cerut și real, live. Turbina se învârte după boost.</td>
<td width="50%" valign="top"><img src="poze/temps.png" alt="Temps"><br><b>Temps</b><br>Ulei, apă și cutie, cu turația până la care poți merge cât e rece.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/gearbox.png" alt="Gearbox"><br><b>Gearbox</b><br>Maneta, treapta, uleiul cutiei și convertizorul: blocat, patinează sau deschis. Pentru 8HP; pe 6HP încă fără ulei și convertizor.</td>
<td width="50%" valign="top"><img src="poze/dyno.png" alt="Dyno"><br><b>Dyno</b><br>Curba de putere și cuplu dintr-o singură accelerare, lângă cea dinainte. Cuplul e cel calculat de calculatorul motorului, nu măsurat pe role.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/drag.png" alt="Drag Timer"><br><b>Drag Timer</b><br>0–100, 0–200, 100–200, 60–100 și 80–120 km/h, 60 ft, 201 m și 402 m. Pornește singur la plecare.</td>
<td width="50%" valign="top"><img src="poze/gmeter.png" alt="G-meter"><br><b>G-meter</b><br>O bilă care fuge încotro te împinge mașina, cu maximul la plecare, frână, stânga și dreapta.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/dpf.png" alt="DPF Monitor"><br><b>DPF Monitor</b><br>Cât de plin e filtrul, funinginea, cenușa și kilometrii de la ultima regenerare. Te avertizează când regenerează.</td>
<td width="50%" valign="top"><img src="poze/injector.png" alt="Injector Check"><br><b>Injector Check</b><br>Valoarea pe fiecare cilindru: corecția injectoarelor la diesel, mersul rotund la benzină.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/cooldown.png" alt="Turbo Cooldown"><br><b>Turbo Cooldown</b><br>La oprire îți spune cât să lași motorul la ralanti.</td>
<td width="50%" valign="top"><img src="poze/battery.png" alt="Battery Check"><br><b>Battery Check</b><br>Tensiunea bateriei, starea ei în repaus și test de alternator.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="poze/hybrid.png" alt="Hybrid Check"><br><b>Hybrid Check</b><br>Bateria de înaltă tensiune la plug-in (530e, 330e, X5 45e): încărcare, putere, temperatură, sănătate.</td>
<td width="50%" valign="top"><img src="poze/dieselprobe.png" alt="Diesel Probe"><br><b>Diesel Probe</b><br>Unealtă pentru depanat: ce răspunde un diesel, în valori brute, de comparat cu ISTA.</td>
</tr>
</table>

- **Fără valori false**: ce e prea vechi sau imposibil apare ca `‑‑`.
- În **română, engleză sau germană**, alese la instalare.
- **Pe tot ecranul**, dacă vrei. Se dau singure la o parte la marșarier și la senzorii de parcare.
- **Patru teme**. O schimbi din mașină, la Opțiuni, „Tema”, și se schimbă în toate aplicațiile.

<p align="center"><img src="poze/teme.png" alt="Turbo Check în temele M Carbon, Glow, Forged și ID6" width="100%"></p>

## Aplicațiile altora, din același loc

- **[iDriveDeck 0.8.1](https://github.com/inotbarnacle/iDriveDeck)**, 14 aplicații: BoostDeck, ShiftDeck, SportDeck, WarmDeck, LaunchDeck, DPFDeck,
  HybridDeck, Engine Fault Codes, Road Jet, BEAMer, MHD+ Suite, Bootmod3 Suite, MG Flasher și xDrive Control. Sunt în engleză și rămân cu titlul
  autorilor lor. Cele marcate „Trimite comenzi” chiar schimbă ceva în mașină.
- **[Android Auto wireless (NBT-AAD)](https://github.com/Sq00ky/Supra-iDrive6-Android-Auto)**, făcut de nanaisu. E gratuit la autor; dacă ți-a
  cerut cineva bani pe el, ai fost păcălit. Cere Apple CarPlay activ și scrie pe partiția de sistem a navigației, după ce Studio face o copie
  de siguranță.

## Ce mai face programul

<p align="center"><img src="poze/studio.png" alt="Ecranul principal din ID6 Studio" width="100%"></p>

- **Scanează** mașina doar citind: motorul, firmware-ul, ecranul și ce e instalat. Bifează singur aplicațiile potrivite.
- **Instalează cu verificare.** Fiecare fișier e citit înapoi și comparat, iar versiunea veche rămâne într-o copie.
- **Poza mașinii tale** în My Vehicle și **videoul tău** la pornirea iDrive, sau animația de mai jos, cu numele tău. Originalele se pot pune la loc.
- **Fișă de dyno**: compară două trageri și face o poză de trimis.
- **Video din Drag Timer**, pe fond verde, pentru CapCut.
- **Depanare**: spune de ce lipsește o valoare și dă la o parte aplicațiile dacă iDrive repornește singur.

<p align="center"><img src="poze/airlines.jpg" alt="Animația de pornire Airlines: cardul de îmbarcare, comutatoarele, turbina, decolarea, trei avioane și numele tău în nori" width="100%"></p>

„Airlines” e animația noastră de pornire. Îți scrii numele și mașina, le vezi pe loc, iar programul îți face filmul: 12 secunde, pentru orice ecran.

Programul e în **română și în engleză**: butonul RO / EN de sus. Aplicațiile din mașină sunt și în germană.

## Pe ce merge

**Navigații.** Pe NBT Evo, iDrive 5 și iDrive 6 au același firmware, iar din codare se alege doar cum arată meniurile. Aplicațiile sunt deci
aceleași pe amândouă. NBT Evo mai vechi, cu iDrive 4 (`NBTevo_A` până la `NBTevo_E`), are alt program și nu merge
decât după [trecerea pe iDrive 6](#servicii-contra-cost).

Studio știe 25 de versiuni de firmware, din 2017 până în 2024. Pe 13 dintre ele, aplicațiile iDriveDeck sunt confirmate pe mașini;
la celelalte 12 funcțiile de care au nevoie aplicațiile sunt aceleași, dar nu e niciun raport de pe o mașină. Pe o versiune necunoscută, Studio
compară singur funcțiile înainte să instaleze.

**Motoare.** Ce valori au aplicațiile noastre, pe fiecare motor:

| Motor | Valori |
|---|---|
| **B58** (DME 8.6) | cele BMW, comparate pe mașină cu Tool32 |
| **B57** (DDE 8.32) | cele BMW, comparate pe două mașini cu Tool32 |
| **N57** (DDE 7.41) | cele BMW; injectoarele și funinginea nu sunt încă verificate |
| **B48** (DME 8.4) | cele BMW de la B58, văzute doar cu motorul oprit |
| Altele | OBD standard și datele pe care le are deja iDrive |

Ai alt motor? În Studio, la Motoare, „Motor nou” îi adună codurile, tot doar prin citire.

**Noi, de confirmat.** Gearbox, Dyno, G-meter și tema ID6 sunt din 24–26 decembrie 2026 și nu au încă rapoarte de pe mașini. Pe Toyota Supra nu am încercat
nimic. Dacă le încerci, scrie la [Issues](../../issues) motorul, versiunea navigației și ce ai văzut.

## Instalare

1. Dezarhivezi tot zip-ul: clic dreapta, *Extract All*.
2. Dublu-clic pe `Porneste.bat`. Dacă Windows te oprește: *More info*, apoi *Run anyway*.
3. Cu mașina parcată, pui contactul, legi cablul ENET și închizi ISTA și Tool32.
4. La **Mașina** scrii adresa și parola navigației și apeși **Scanează mașina**.
5. La **Aplicații** apeși **Instalează**, apoi **Repornește interfața iDrive**.

Ghidul complet: [CITESTE.md](CITESTE.md) (în engleză: [GUIDE.md](GUIDE.md)).

## Servicii contra cost

ID6 Studio rămâne gratuit. Separat de el, AXS&APEX face contra cost:

<table>
<tr><td><img src="poze/s-telefon.png" alt="" width="56"></td><td><b>CarPlay și Android Auto pe CIC, NBT și EntryNav2</b><br>Ai altă navigație? Întreabă pe WhatsApp.</td></tr>
<tr><td><img src="poze/s-idrive6.png" alt="" width="56"></td><td><b>Trecere de la iDrive 4 la iDrive 6</b><br>Flash pe navigația NBT Evo. După trecere merg și aplicațiile de aici.</td></tr>
<tr><td><img src="poze/s-carplay.png" alt="" width="56"></td><td><b>Activare CarPlay pe iDrive 5 și iDrive 6</b><br>Pe navigațiile NBT Evo.</td></tr>
</table>

Scrie pe WhatsApp la **[0749 976 115](https://wa.me/40749976115)** modelul, anul și versiunea navigației.

<a href="https://wa.me/40749976115"><img src="poze/whatsapp-qr.png" alt="Cod QR care deschide WhatsApp" width="130"></a>

Android Auto din ID6 Studio (NBT-AAD) nu face parte din servicii: e al lui nanaisu, gratuit, iar licența lui nu permite nici instalarea pe
bani.

## Bine de știut

- Programul e gratuit și fără garanție. Îl folosești pe răspunderea ta. Nu are nicio legătură cu BMW AG.
- Prima dată pornești aplicațiile cu mașina parcată. Drag Timer și Dyno se folosesc doar pe drum închis sau pe stand.
- Când scrii la Issues, nu pune VIN-ul sau parola navigației.
- Suntem și pe TikTok: [andrei_scornea](https://www.tiktok.com/@andrei_scornea) și [apexgarajtimisoara](https://www.tiktok.com/@apexgarajtimisoara).

## Credite și licență

ID6 Studio și aplicațiile AXS sunt făcute de AXS&APEX: gratuite, nu se vând ([PolyForm Noncommercial](LICENSE.md)). Se sprijină pe munca
altora: iDriveDeck și ID6 Apps, CalgonDD, cauliflowermossgrape (MIT), nanaisu (PolyForm Noncommercial), AAIdrive și alții. Lista întreagă, cu
licențe: [CREDITE.md](CREDITE.md).
