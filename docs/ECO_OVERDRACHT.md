# Overdracht — ECO-boiler-controller (ESP32C6_ECO-boiler)

*Stand 23 november 2026 — Filip Delannoy (FiDel), Zarlardinge (BE)*

Dit document start een nieuw gesprek met Claude over de ECO-boiler-controller: zonnecollector-pomp en warmte-inhoud van de 490 L-boiler. Alle details: [`README.md`](../README.md).

**Werkwijze en afspraken:** zie de [overkoepelende overdracht](https://github.com/FidelDworp/Zarlardinge-Home-Automation/blob/main/docs/ZARLAR_OVERDRACHT.md). Kort: Nederlands · nooit een sketch of script zonder GO · eerst een plan, één stap per versie (versiekop + changelog) en daarna een 48 u-test · alles via OTA · `/json`-keys en bedieningsadressen niet wijzigen zonder akkoord · README en deze overdracht mee bijwerken · na GO compileert Claude en zet de `.bin` in `bin/`.

---

## 1. Wat en waar

| | |
|---|---|
| Adres | `http://192.168.0.71` (vast IP, nog geen mDNS) |
| Sketch | `ESP32-C6_ECO-boiler/ESP32-C6_ECO-boiler.ino` **v2.1** (23/11/2026), zonder Matter |
| Klaar om te uploaden | `bin/ESP32-C6_ECO-boiler_v2.1.ino.bin` |
| Hardware | 6× DS18B20 (GPIO 3), pomprelais (GPIO 1), pomp-PWM (GPIO 5), MAX31865 PT1000 collector (SPI 20–23) |
| Bibliotheken | OneWireNg, Adafruit MAX31865, ESPAsyncWebServer |
| Sheet | S-ECO `1nn_GBmLhS9zZhp5On_3r-LRLonetSjnHCuHZiNOc4Q0` (via het Dashboard) |
| Systeemdocument | Master-document §5 (`Zarlardinge-Home-Automation/docs/`) |

## 2. Stand (23/11)

- **v2.1 getest en in gebruik (23/11):** wifi-herstel na stroompanne (AP `ECO-Setup` alleen nog als fallback), versie zichtbaar (`ECO_VERSION`: koptekst, OTA-pagina, `/json` `ver`), herstart na OTA/reboot/opslaan via `scheduleReboot()` in `loop()`. De pompregeling werkt lokaal, ook zonder wifi.
- **23/11 stroompanne:** de controller ging na 5 × 20 s voorgoed in AP-modus. Opgelost in deze versie: blijft de router proberen (elke 30 s), fallback-AP in AP_STA na 3 min, AP uit zodra verbonden, herstart na 10 min zonder netwerk en zonder AP-gebruiker. Zie de lessen "stroompanne" in de overkoepelende overdracht.

- v2.0 in productie. 48 u-test liep af op 5/11 22:15 (op 5/11 20:00: 45,8 u zonder herstart, grootste blok 251 KB): resultaat nog in de README noteren.
- Compileert in de sessie met core 3.3.12 (1,36 MB).

## 3. Open punten

1. Resultaat 48 u-test v2.0 in de README zetten.
2. **v2.1:** dode `publishHVAC()` weg (post naar `/eco_energy`, dat de HVAC niet heeft) en mDNS (`eco.local`).
3. **Zelf loggen (FiDel 4/12).** Volgt het principe **"elke controller logt zelf"** (FiDel 4/12, zie [ZARLAR_OVERDRACHT §4](https://github.com/FidelDworp/zarlardinge-home-automation/blob/main/docs/ZARLAR_OVERDRACHT.md)): voorbeeld = Vakantiehuizen (`gas_url` + loginterval in `/settings`, eigen HTTPS-post). ECO logt nu (als er een URL is) via het Dashboard; bij omschakelen daar de ECO-URL leegmaken. Heap meten tijdens de HTTPS-post.
4. **Apple Home: elk element een apart toestel (FiDel 9/12).** Elke lamp, sensor of schakelaar van een room of systeem verschijnt als **apart toestel met eigen naam**, niet als onderdeel van één samengesteld toestel (Apple toont de namen van onderdelen niet). Gedaan: buitenlichten (bridge v0.9.1), B&B (bridge v0.10, `apart: true` in `ROOMS_APPLE`). De bridge staat in de umbrella-repo (`matterbridge-zarlar`). **ECO: nog om te zetten** (nu één samengesteld toestel "ECO-boiler" met collector, boiler boven/onder, vulling, pomp). Werk in de umbrella-repo (bridge + `server.js`).
5. **Houtkachels meten (FiDel 12/12).** 4 extra DS18B20 op dezelfde bus (GPIO 3): aanvoer en retour van de **houtkachel in de schuur** en van de **kachel in de woning** (Maarten), daar waar ze in de boiler gaan. Zo meet één controller beide kachels. Nu staan 6 vaste adressen in de code: uitbreiden naar 10 (zie punt 6). Nieuwe `/json`-sleutels en Sheet-kolommen: eerst een voorstel. De HVAC leest ze via `/json` (HVAC to-do 6c).
6. **DS18B20 op adres, met naam en rol (FiDel 12/12), naar voorbeeld van ROOM v3.22**, vóór punt 5. Nu staan de 6 sensoradressen vast in de code: een sensor vervangen of toevoegen vraagt een nieuwe sketch. Voortaan: naam en rol (bv. ETopH, kachel schuur aanvoer) horen bij het ROM-adres, ingesteld in `/settings` en bewaard in NVS. Herscan houdt bekende sensoren op hun nummer, nieuwe komen achteraan, een ontbrekende blijft staan ("geen antwoord", knop "vergeten"); configbestand terugzetten via het adres. Bestaande adressen bij de eerste opstart overnemen met hun huidige rol, zodat `/json` en de Sheet niet verschuiven. Voorbeeld: [ROOM TECHNIEK](https://github.com/FidelDworp/ESP32C6_ROOMS/blob/main/docs/TECHNIEK.md) (`scanDS18B20`, `dsForget`, DS-tabel in `/settings`).

## 4. Praktisch

- Compileren: ESP32C6 Dev Module, Flash 16 MB, Partition Custom, USB CDC On Boot Enabled.
- OTA: enkel `ESP32-C6_ECO-boiler.ino.bin` via `/update`.
