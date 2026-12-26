# Pasul 0: deschide SSH, înainte de ID6 Studio

*In English: [GUIDE-01-open-SSH.md](GUIDE-01-open-SSH.md).*

ID6 Studio nu deschide SSH pe navigație. Pasul ăsta îl faci cu două unelte ale altor autori, luate de pe site-urile lor. După ce SSH e
deschis, continui în ID6 Studio.

Nu le găsești în pachet: sunt programele lor și le iei direct de la ei.

## Ce îți trebuie

- Cablu OBD → ENET, direct în laptop. Adaptoarele OBD pe WiFi sau Bluetooth nu merg.
- Laptop cu port de rețea sau cu adaptor USB-Ethernet.
- Contactul pus și mașina parcată.

## Ordinea

1. **Găsești adresa navigației** cu TurboCode BMW Remote ENET Tool: https://turbocode.shop/bmw-remote-enet-tool/
   - Conectezi cablul ENET și apeși „Search ZGW”.
   - Apar VIN-ul și o adresă de forma 169.254.x.x:22. Notează adresa.
   - „Start” trimite 127.0.0.1:6969 către 169.254.x.x:22.
2. **Activezi SSH** cu Bavarian SSH Client: https://ssh.bavarian-aa.uk/
   - Verifici întâi că îți suportă exact navigația și firmware-ul.
   - Apeși „Start”. Când termină, SSH e deschis temporar pe navigație.
3. **Treci la ID6 Studio**: pornești `Porneste.bat`, scrii la Mașina adresa (169.254.x.x) și parola navigației, apoi „Scanează mașina”.

## Parola navigației

O afli de la unealta de deblocare. ID6 Studio o ține minte doar dacă bifezi tu, criptată de Windows pentru utilizatorul tău.

## Dacă te blochezi

Nu forța. Un pas greșit la deblocare poate cere rescrierea navigației la un service. Dacă uneltele nu îți suportă navigația, oprește-te acolo:
ID6 Studio nu merge fără SSH deschis.
