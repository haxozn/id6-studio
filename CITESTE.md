# ID6 Studio

*In English: [GUIDE.md](GUIDE.md).*

Program pentru Windows care citește o mașină cu iDrive 5 sau iDrive 6 (navigație NBT Evo), compilează aplicațiile pentru navigația ei și
le pune în meniul My Vehicle. NBT Evo mai vechi, cu iDrive 4, are alt program și aplicațiile nu merg pe el.

## Pornire

1. Dezarhivezi tot zip-ul (clic dreapta, Extract All).
2. Dublu-clic pe `Porneste.bat`. În zip-ul gata compilat Python e inclus. În celălalt, dacă lipsește, apeși D și îl instalează singur;
   prima pornire durează 1–2 minute și cere internet.
3. Fereastra neagră rămâne deschisă cât lucrezi.

**Limba programului:** butonul RO / EN de sus. Alegerea se ține minte. În engleză, și aplicațiile din mașină se instalează în engleză, dacă nu
alegi altă limbă la Aplicații.

Dacă fereastra programului nu se actualizează, pornește cu `Porneste-in-browser.bat`: același program, în browser.

**Versiune nouă:** o dezarhivezi în alt folder, lângă cea veche. La pornire, Studio găsește versiunea veche și te întreabă dacă
aduce de acolo compilările bune și acum, navigațiile cunoscute și profilurile făcute de tine. În folderul vechi nu schimbă nimic.

SSH se activează întâi pe navigație, din unealta de deblocare (vezi `CITESTE-01-deschide-SSH.md`).

## Cum e așezat

- **Acasă**: cei trei pași (Scanează, Compilează, Instalează) și câte un widget pentru fiecare funcție. Butonul alb e
  mereu pasul următor.
- **Căutarea de sus** (tasta `/`): scrii „dpf”, „animație”, „limbă”, „motor nou” și ajungi direct acolo. Găsește și
  numerele secțiunilor din versiunile vechi („secțiunea 12”).
- **Jurnalul**: bara de jos arată ce face programul; „Jurnal” deschide tot textul.

| Unde era | Unde e acum |
|---|---|
| 01–03 Scanare, rezultat, valori | Mașina |
| 04–05 Aplicații | Aplicații |
| 06 Pe unitate, repornire | Mașina |
| 07 Android Auto | Personalizare |
| 08 Poza mașinii | Personalizare |
| 09 Limbă, jurnal | Unelte |
| 10 Compilare | Compilare |
| 11 Animație de pornire | Personalizare |
| 12 Profiluri, captură, verificare | Motoare |
| 13 Drag și video | Unelte |
| 14 Licență | Unelte |
| 15 Motor nou | Motoare |

## La o mașină, de la început la sfârșit

1. **Mașina**: contactul pus, cablul ENET în calculator, ISTA și Tool32 închise. Scrii adresa și parola navigației,
   apoi „Scanează mașina”. Scanarea doar citește: motorul, firmware-ul, rezoluția, bibliotecile, ce e instalat.
2. **Compilează**: o singură dată, pentru toate navigațiile. Dacă ai deja aplicațiile compilate, pasul e bifat singur.
3. **Aplicații**: cele potrivite motorului sunt deja bifate. „Instalează” le pune pe toate odată. La fiecare, Studio
   urcă fișierele într-un folder de lucru, le citește înapoi, le compară, mută versiunea veche într-o copie și abia
   apoi pune aplicația. Dacă una nu reușește, o pune la loc și trece la următoarea.
4. „Repornește interfața iDrive”, cu mașina parcată.

## Compilare

Aplicațiile se compilează **o singură dată** și merg pe orice navigație NBT Evo verificată, oricare ar fi firmware-ul.

De ce: de la navigație au nevoie doar de vreo 50 de funcții din două biblioteci BMW (`libAppFramework.A.so` și
`libCoreFramework.A.so`), iar în fișierul compilat nu rămâne nimic de la un firmware anume. La scanare Studio citește cele două
biblioteci și compară funcțiile (mărimea, codul și tabelele PluginApp/Runnable) cu referința N18032I. Dacă sunt identice, merge
compilarea pe care o ai. Rezultatul se ține minte în `rapoarte/compatibilitate.json`. Verificarea se repetă la instalare.

iDriveDeck face la fel: un singur fișier compilat, pus pe 25 de firmware-uri din 2017 până în 2024. Le vezi la Compilare,
„Navigații pe care merg”, pe ani, cu dovada fiecăreia: „Pe mașini” (un proprietar a confirmat) sau „Funcții identice” (comparate, fără
raport de pe o mașină). Navigația scanată e aprinsă, iar cele comparate de tine se adaugă singure. În căutarea de sus scrii numărul,
de exemplu „23236”. Lista vine din iDriveDeck 0.8.1 și stă în `packages/abi/firmware-cunoscute.json`. Pe un firmware care nu e în
listă, dar are funcțiile identice, Studio instalează și îți spune să pornești prima dată aplicațiile cu mașina parcată.

Compilezi din nou doar în două cazuri: versiune nouă a aplicațiilor, sau o navigație cu alte funcții (Studio îți spune).

### Zip pentru toți (ceilalți nu compilează nimic)

Compilezi doar tu, o dată pe versiune. La Compilare, „Fă zip-ul” face un zip cu Studio, cu aplicațiile deja compilate și cu Python
inclus. Dacă aplicațiile nu sunt compilate încă, le compilează întâi, din același buton. Prima dată descarcă Python pentru Windows de
la sursele oficiale (~28 MB) și îi verifică suma de control; fără internet, zip-ul iese fără Python și îl instalează `Porneste.bat`.

Cine îl primește dezarhivează, dublu-clic pe `Porneste.bat`, scanează și instalează. Nu-i trebuie QNX, Python sau internet, iar
pasul „Compilează” nu apare deloc: pagina Compilare se numește la el „Navigații”. Pe o navigație cu alte funcții decât cele știute,
Studio îi face un raport de trimis la tine, fără VIN sau parole.

**Android Auto în zip:** e făcut de nanaisu și se dă doar gratuit; nici instalarea nu se plătește. Autorul scrie că singurul care are voie să îl
pună la pachet e TurboCode, iar pe cei care iau bani pe el îi trece într-o listă publică. Dacă scoți bifa „Cu fișierele Android Auto în el”,
zip-ul pleacă fără ele, iar cine îl primește le ia direct de la autor: Personalizare, Android Auto, „Ia fișierele de la autor”. Studio le
verifică suma de control. Varianta asta e cea mai curată pentru un zip public.

**Ce diferă față de Studio de pe PC-ul cu QNX:** zip-ul pentru toți nu are cadrele din animațiile originale BMW, iar poza mașinii e fără sigle.
În Studio-ul de acasă rămân toate.

Nu conține rapoarte, parole, chei private sau profiluri legate de un VIN. Protecția pe licență trebuie să fie oprită, altfel
aplicațiile ar cere licențe de la tine; dacă e pornită, Studio te întreabă și o oprește. Dă zip-ul doar gratuit: licența QNX
necomercială și Android Auto nu permit vânzarea.

### Pe PC-ul cu mașina QNX

Alegi „Pe PC-ul ăsta” și apeși „Compilează”. Mașina virtuală trebuie să fie pornită, cu FTP-ul din ea pornit
(`inetd &`) și cu parolă la root (`passwd`). Dacă închizi mașina QNX cu „Save the machine state”, Studio o pornește
singur când are nevoie de ea.

### De la client, pe PC-ul tău

Doar când laptopul de la mașină are Studio fără aplicațiile compilate și nu poți duce pachetul. E la Compilare, „Compilare între
două PC-uri”. La client nu se instalează nimic în plus: doar Studio, aceeași versiune pe ambele PC-uri.

1. **Acasă la tine**, înainte să pleci: Studio, Compilare, „Primește compilări de la client”, scrii parola din QNX,
   „Pornește”, „Copiază legătura”. Prima dată apeși și „Instalează tunelul” (programul gratuit Cloudflare Tunnel, prin
   winget; Windows îți cere confirmarea). PC-ul rămâne pornit, cu Studio deschis; nu intră în somn cât e pornită primirea.
2. **La client**: Studio, Compilare, „Pe PC-ul cu QNX, de la distanță”, lipești legătura, „Compilează”. După câteva minute
   aplicațiile sunt gata de instalat. Dacă pică internetul la sfârșit, apeși din nou: le ia din bibliotecă.

Bine de știut:

- Legătura e de forma `https://….trycloudflare.com#COD`. Codul e cheia: tot ce trece e criptat cu el, iar el nu ajunge
  nici în jurnal, nici la Cloudflare. La fiecare pornire e altul. Nu o pune public.
- Cine are legătura poate cere doar compilări și licențe. Nu vede și nu schimbă altceva pe PC.
- Tunelul gratuit e făcut de Cloudflare pentru teste, fără garanție. Varianta a doua: „Rețea proprie sau Tailscale”, cu
  Tailscale pe ambele PC-uri. Pe PC-ul unui client nu lăsa contul tău de Tailscale: scoate-l din listă după ce termini.
  La „Rețea proprie”, Windows întreabă o dată dacă lași Python prin firewall: apeși „Permite”.
- Varianta a treia, fără nicio rețea între PC-uri: **Prin fișiere**. La client „Salvează cererea”, trimiți fișierul
  `Cerere-compilare-….id6` acasă, acolo „Deschide cererea”, iar `Aplicatii-compilate-….id6` se deschide la client.
  Fișierele sunt în `rapoarte/schimb`.
- QNX 6.5 cu licență necomercială e pentru uz necomercial. Nu instala mașina QNX pe PC-urile clienților și n-o da mai departe.

### De mână

Compilare, „Prin fișiere”, „Pas cu pas, de mână”: „Copiază bibliotecile”, „Trimite în VM”, rulezi în VM comanda pe care
o arată Studio, apoi „Ia rezultatele din VM”. Detalii în `packages/build-all/CITESTE.md`.

## Aplicații

- **Limba din mașină**: română, engleză sau germană, la instalare, fără recompilare.
- **Ecran complet**: aplicația pe tot ecranul, fără rama iDrive. Se dă singură la o parte la marșarier, la senzorii de
  parcare și la orice alt ecran iDrive.
- **Ecrane**: 1280×480, 1440×540, 1280×720 și 1920×720. Pe un ecran mai mare aplicațiile noastre se așază la mijloc, la
  aceeași claritate.
- **Patru teme**: M Carbon, Glow, Forged și ID6 (culorile din Studio). Le schimbi din mașină: în orice aplicație de-a noastră,
  Opțiuni, „Tema”. Alegerea e una singură pentru toate aplicațiile și rămâne după repornire. O aplicație dintr-o versiune mai veche, care nu
  are tema ID6, arată M Carbon până o reinstalezi.
- **Semnătura ta** (opțional) apare în titlul aplicațiilor. În zip-ul pentru toți se pune doar pe ale noastre; cele iDriveDeck rămân acolo cu
  titlul autorilor lor.
- **Demo**: pe banc sau la prezentare, arată toate stările cu valori inventate. Oprește-l după.
- Aplicațiile noastre doar citesc (UDS 22, OBD 01 și 06). Cele iDriveDeck marcate „Trimite comenzi” schimbă ceva în mașină.
- **Altă versiune pe mașină**: programul instalat nu e cel pe care l-ar pune acum Studio. O reinstalezi când vrei.
- **G-meter** (nou, 24.12.2026): o bilă care fuge încotro te împinge mașina, cu maximul la plecare, frână, stânga și dreapta. Forța g
  vine din datele iDrive, pe orice motor. Dacă iDrive nu o dă, o ia din calculatorul motorului (B48, B58, B57), iar dacă nici acolo nu e,
  arată doar accelerarea și frâna, din viteză. Pe ecran scrie mereu de unde vine. Dacă bila fuge invers în viraje: Opțiuni,
  „Stânga-dreapta”. Tot din Opțiuni ștergi maximele și schimbi tema.
- **Dyno** (nou, 24.12.2026): calci accelerația până sus o dată și ai pe ecran curba de putere și cuplu, lângă cea dinainte.
  Treapta 3 sau 4 pe manual, de la 2000 rpm (1500 la diesel), pedala la podea până aproape de linia roșie. Doar pe drum închis sau pe stand.
  - Cuplul e cel pe care îl **socotește calculatorul motorului**, la ambreiaj; puterea e cuplul înmulțit cu turația. Nu e măsurat pe role.
    Pe o mașină modificată poate greși dacă softul a schimbat și calculul cuplului. Pentru înainte și după pe aceeași mașină e bun.
    La hibride e doar motorul termic, fără cel electric.
  - Pe ecran scrie de unde vine: calculatorul motorului (B48, B58, B57), iDrive (orice motor) sau OBD. „OBD, brut” înseamnă că motorul nu își
    dă frecările, deci cifra e cu tot cu ele.
  - Ține pe navigație ultimele 20 de trageri, în `/var/opt/hmi/data/ID5/AxsDyno`. Cu `save=0` în `AxsDyno.cfg` nu scrie nimic.
  - Opțiuni: puterea de acum și cea dinainte pe același grafic, o tragere fixată ca referință, tema.
  - În Studio, la Unelte, „Dyno”: citești tragerile, compari două și faci **fișa** (o poză de trimis clientului), în `rapoarte/dyno`.
- **Gearbox** (nou, 26.12.2026): cutia automată. Maneta, treapta, uleiul cutiei, convertizorul (blocat, patinează, deschis) și ultima schimbare,
  cu turația ei.
  - **Pe orice automată**, 6HP sau 8HP, treapta, maneta, turația, cuplul și viteza vin din datele iDrive, fără diagnoză.
  - **8HP**: și uleiul. Cu B38, B48, B58, S58, S63, B37, B47, B57 sau cu cutia din seria G, și turația de la intrarea în cutie și patinarea
    convertizorului. La motoarele mai vechi (N20, N55, N47) convertizorul rămâne pe „--”. Cutiile de pe hibride nu au convertizor, iar
    aplicația scrie asta.
  - **6HP**: uleiul și convertizorul rămân pe „--”, până le știm codurile. Cum ajuți: un export SG_FUNKTIONEN, doar citit, al cutiei și al
    motorului, de pe o mașină cu 6HP.
  - **Patinarea** e turația motorului minus cea de la intrarea în cutie, citite în aceeași clipă. Până la 40 rpm e blocat, până la 200
    patinează, peste e deschis. Puțină patinare cu convertizorul „blocat” e normală: așa îl ține cutia.
  - Opțiuni, „Arată”: istoricul uleiului, cât la sută din viața ei a stat cutia peste 110 sau 125 °C (doar la benzină, din calculatorul motorului).
    Tot acolo alegi 6, 7 sau 8 trepte, dacă nu le-a găsit singură.
  - Pe banc: `demo=1` în `AxsGearbox.cfg`, iar cu `demo_gears=6` arată o cutie cu 6 trepte.
- **iDriveDeck** (0.8.1, 20.12.2026): 14 aplicații gata compilate. SportDeck și DPFDeck nu se pun amândouă pe aceeași mașină, pentru că
  SportDeck ocupă portul din care citește DPFDeck. Un Battery Check compilat înainte de 24.12.2026 se încurcă și el cu SportDeck:
  reinstalează-l din versiunea nouă. iDrive Appearance nu e inclusă: desenează și peste camera de marșarier și scrie pe partiția de sistem.
- **Locul din meniu**: două aplicații cu același loc pot bloca My Vehicle, iar unele pachete iDriveDeck au locuri la fel. Studio le dă
  locuri diferite și verifică din nou la instalare, față de ce e deja pe navigație.

## Cum citesc aplicațiile valorile

- **Mai multe coduri într-o cerere** (ISO 14229-1, serviciul 22): după prima citire cer toate valorile odată, deci toți
  cilindrii vin din aceeași clipă. Dacă un calculator refuză, revin singure la citirea pe rând.
- **Fără valori false**: ce e mai vechi de 2–3,5 secunde sau în afara limitelor fizice apare ca „--”.
- **Fără profil BMW**, Injector Check arată rateurile pe fiecare cilindru din OBD standard (serviciul 06), pe orice mașină.
- **Temperatura cutiei** vine direct de la cutie unde răspunde, altfel de la motor.
- **Două drumuri**: întâi rețeaua (ENET), iar dacă nu răspunde, drumul intern al navigației (MOST), și pentru cutie și bateria hibrid.
  Merg așa și mașinile cu Android Auto. Drumul bun se ține minte până la următoarea pornire.
- **Fără diagnoză**, turația, viteza, apa, uleiul și încărcarea vin din datele pe care iDrive le are oricum. Cât diagnoza merge, contează ea.
- **Cât aplicația nu e pe ecran**, nu cere nimic de la mașină. Fac excepție cronometrările și ecranul complet.
- **DPF Monitor** arată regenerarea și din OBD standard (PID 8B), acolo unde motorul o trimite.

## Motoare

DPF Monitor, Turbo Check, Injector Check și Temps iau codurile BMW din profiluri (`packages/profiles`, pe navigație în
`/var/opt/hmi/data/ID5/AxsProfiles`). Pe mașină aleg singure, de la precis la general:

1. `Profile_VIN_<ultimele7>.cfg`: o singură mașină. Rămâne doar pe PC-ul tău, nu se exportă.
2. `Profile_DME_<index>.cfg`: baza de calculatoare. Codurile țin de calculatorul de motor, deci o captură făcută o dată
   merge pe orice mașină cu același calculator.
3. `Profile_<MOTOR>.cfg`: motorul.

**Pe o mașină nouă:** instalezi aplicațiile, pornești motorul, deschizi Injector, Turbo și DPF câteva secunde, apoi
Motoare, Profiluri, „Verifică automat mașinile”. Studio arată pentru fiecare „merge direct” sau „trebuie captură”.

**Motor nou (Tool32):** exporți tabelul SG_FUNKTIONEN al motorului ca CSV, fără să rulezi vreun job, închizi Tool32, apoi
Motoare, Motor nou. Studio citește de pe mașină codurile posibile, le verifică și scrie profilul. Doar citiri.

**Captură ISTA:** Studio pe laptopul cu ISTA (cu Wireshark și Npcap). Pornești înregistrarea, deschizi valorile în ISTA, le
scrii și apeși „Marchează”, apoi „Oprește și analizează” și „Salvează și pune pe navigație”. Doar ascultă placa de rețea.
Dacă ai capturat pe alt laptop, încarci fișierul și scrii minutul fiecărui marcaj.

**Verificare față de ISTA:** compari valorile și apeși „Marchează „verificat ISTA””.

„Exportă baza” face un zip fără VIN-uri și fără fișiere BMW. „Importă baza” adaugă ce lipsește și nu suprascrie nimic, doar
înlocuiește un profil neverificat cu unul verificat.

## Personalizare

**Poza mașinii:** înlocuiește poza din My Vehicle cu mașina clientului, la mărimile corecte, cu copie de siguranță.
„Arată mașinile din navigație” ți-o arată pe cea codată; bifează doar pe ea.

**Animația de pornire:** un video (mp4, mov, avi, gif) de 1–12 secunde, una dintre animațiile noastre sau una din animațiile originale deja aflate pe
navigație. „Airlines, cu numele tău” are texte pe care le scrie fiecare: numele, mașina, salutul, compania, de la și către. Le vezi pe loc, iar
filmul se face pe laptop în mai puțin de un minut și rămâne și în `rapoarte/animatii`, ca să-l poți trimite. „AXS&APEX Airlines” e varianta noastră de prezentare. „Citește animațiile de pe navigație” le aduce previzualizarea din mașină. Studio o convertește la formatul navigației (AVI, H.264, 25 fps) pentru fiecare rezoluție și păstrează originalele în
`/fs/sda0/opt/car/data/eva/id6studio-boot-<data>`, o singură dată, oricâte animații schimbi. Întâi citește cât loc liber are navigația, apoi scrie și verifică
toate filmele lângă cele vechi și abia la urmă le schimbă între ele: dacă se rupe legătura, rămân cele de dinainte. Un film are cam 3 MB, ca originalele.
„Pune la loc animația originală” le aduce înapoi pe toate. După înlocuire,
repornește interfața.

**Android Auto** (proiectul NBT-AAD): scrie pe partiția de sistem protejată, deci e mai riscant decât restul. Se face cu copie de
siguranță și revenire. Cere Apple CarPlay activ. „Verifică” nu scrie nimic. Fișierele sunt cele oficiale, v1.9.133 (ultima,
15.12.2026), cu rezervele v1.9.125 și v1.9.94. Dacă lipsesc din pachet, „Ia fișierele de la autor” le aduce din pagina lui. Din v1.9.131 vine și `kombi-player`, care desenează harta Android Auto în bord și
HUD (optional). Studio pune și limba română. Licența e PolyForm Noncommercial: gratuit, nu se vinde și nu se include în ceva
vândut. Aplicațiile video din Android Auto stau pe telefon și nu fac parte din program.

## Unelte

**Drag și video:** Drag Timer măsoară 0–100, 0–200, 100–200, 60–100, 80–120 km/h, 60 ft, 201 m și 402 m (sau variantele în
mph). Pornește singur la plecarea de pe loc. Pe 40 de curse simulate, eroarea medie a fost 0,01–0,05 s, cea mai mare 0,11 s.
Cursele se păstrează pe navigație doar cu `save=1` în `AxsDrag.cfg`; din ele Studio face video pe fond verde pentru CapCut.

**Noutăți online:** navigațiile verificate și motoarele noi ajung la toți cei care au Studio cu aceeași adresă de GitHub.
Tu apeși „Fă fișierul”, urci `actualizari.zip` într-un repo public și pui linkul „Raw” în Studio. Zip-ul pentru toți pleacă cu adresa
în el, iar noutățile vin singure la pornire. Doar se adaugă. VIN-urile nu intră în fișier. Aplicațiile nu se actualizează așa: pentru
ele faci un zip nou.

**Depanare**, când ceva nu merge:

- **Proba pe mașină** întreabă motorul, cutia și bateria hibrid prin rețea și prin MOST, doar citiri, și spune de unde vin valorile sau
  de ce lipsesc. Folosește programul unei aplicații de-ale noastre deja instalate (versiunea din 24.12.2026 sau mai nouă).
- **iDrive repornește singur**: „Oprește toate aplicațiile” încearcă până la 4 minute să prindă navigația între două reporniri și
  dă la o parte folderul cu aplicații, fără să șteargă nimic. După ce navigația stă pornită, le pui la loc pe rând și afli care era.
  Android Auto stă în alt loc: se scoate de la Personalizare.
- **Jurnalul aplicațiilor**: îl pornești, deschizi aplicația 30 de secunde, aduci jurnalele.

**Licență:** cu protecția pornită, aplicațiile merg doar pe mașina pentru care au fost instalate (după VIN). Cheia privată rămâne
pe PC-ul unde ai făcut-o. Când compilezi de la client, licențele se semnează pe PC-ul cu QNX.

## Navigația e la altcineva

**Prin Radmin VPN, instalezi tu de acasă.** El, lângă mașină: cablul ENET, SSH activat, apoi `Remote-pe-masina.bat` (clic dreapta,
Run as administrator). Fereastra îi arată o adresă de forma `26.x.x.x:2222`. Tu o scrii la adresa navigației, cu parola, și
lucrezi ca pe banc. La final el apasă o tastă și legătura se închide.

**ISTA la tine, mașina la el.** Pe PC-ul lui: SSH activat, TurboCode Proxy pornit (trimite diagnoza mai departe) și
`Remote-pe-masina.bat`. La tine: adresa `<IP-ul lui Radmin>:2222`, gateway `<IP-ul lui Radmin>` fără port. Un singur program de
diagnoză odată: întâi scanarea din Studio, apoi ISTA.

## Cazuri speciale

- **SSH merge în PowerShell, dar nu din Studio:** completează „Adresa PC-ului” cu adresa 169.254.x.x a cablului ENET. Ajută pe
  PC-uri cu Radmin, Wi-Fi sau VPN.
- **Navigații cu două procesoare:** folosește adresa SSH 169.254.199.119 (hu-omap), acolo stau aplicațiile.
- **Gateway 169.254.255.1** (de exemplu F32 440i): Studio îl găsește singur pe cablu, sau îl citește de pe navigație din
  `/var/opt/hmi/data/ID5/gateway-ip.txt`, sau îl scrii tu. La instalare îl scrie în fișierul comun, citit de toate
  aplicațiile, și de cele iDriveDeck. Installerul iDriveDeck (și 0.8.1) refuză gateway-ul 169.254.255.x: pe mașinile astea pune
  aplicațiile lor din Studio.

## Numele tău

În `config.json`: `brand` (numele de sus), `author` (apare jos pe ecranul principal) și `signature` (semnătura pusă în titlul
aplicațiilor când câmpul din Studio e gol). Numele din meniul iDrive al unei aplicații instalate se schimbă din Mașina, „Redenumește”.

## Varianta .exe

`build-exe.bat` face pe Windows `dist\ID6-Studio.exe`, cu fereastra lui. Își face folderul `rapoarte` lângă el.

## Parole

Parola navigației și parola QNX se țin minte doar dacă bifezi, criptate de Windows pentru utilizatorul tău. Nu ajung în
folderul programului, în jurnal sau în rapoarte.

## Licențe și credite

Lista completă, cu autori, linkuri și locul fiecărui text de licență, e în `CREDITE.md` și în program, la Unelte → Credite. Pe scurt:

- ID6 Studio și aplicațiile AXS: gratuit, nu se vinde (PolyForm Noncommercial, `LICENSE.md`).
- iDriveDeck 0.8.1, Custom-ID6-Apps și idrive7-apps: MIT. Ce publică iDriveDeck după 24.12.2026 are altă licență: nu se mai ia de acolo fără
  acordul lor scris.
- NBT-AAD (Android Auto), de nanaisu și contribuitori: PolyForm Noncommercial. Nu se vinde și nu se include în ceva vândut.

Păstrează fișierele astea când dai programul mai departe; dacă îl postezi, lasă creditele întregi.

## Teste

`py -3 -m unittest discover -s tests` rulează testele pe o mașină simulată.
