# ManusMano (Prostovolec)

**Celovita spletna platforma za povezovanje prostovoljcev z neprofitnimi organizacijami in društvi v Sloveniji.**

ManusMano je polno funkcionalna platforma, razvita v Node.js, Express in MySQL, ki digitalizira proces prostovoljnega dela. Omogoča društvom objavljanje humanitarnih projektov in upravljanje prijav, prostovoljcem pa odkrivanje, prijavljanje in spremljanje sodelovanja na lokalnih dobrodelnih akcijah.

## Kazalo

- [Ključne funkcionalnosti](#ključne-funkcionalnosti)
- [Tehnološki sklad](#tehnološki-sklad)
- [Arhitektura](#arhitektura)
- [Struktura projekta](#struktura-projekta)
- [Namestitev](#namestitev)
- [Zagon](#zagon)
- [API končne točke](#api-končne-točke)
- [Status projekta](#status-projekta)

## Ključne funkcionalnosti

### Dvojni uporabniški sistem
* Ločeni profili in funkcionalnosti za prostovoljce in društva (neprofitne organizacije).
* Registracija in prijava s šifriranjem gesel preko MySQL AES_ENCRYPT.
* Urejanje profilov, kontaktnih podatkov in podatkov o organizaciji.

### Upravljanje projektov
* Društva ustvarjajo, urejajo in brišejo prostovoljske projekte.
* Vsak projekt vključuje naziv, cilj, datum izvajanja, trajanje, težavnost, rok prijave, lokacijo, kapaciteto, zahtevane spretnosti, kratek opis, podroben opis in naslovno sliko.
* Validacija datumov (rok prijave mora biti pred datumom izvajanja).
* Avtorizacija lastništva pri urejanju in brisanju.

### Napredno iskanje in filtriranje
* Iskanje po nazivu projekta, opisu, kratkem opisu in nazivu društva.
* Filtri po težavnosti, lokaciji in zahtevanih spretnostih.
* Razvrščanje po datumu izvajanja, roku prijave, nazivu in težavnosti (naraščajoče ali padajoče).
* Prikaz najnovejših treh aktivnih projektov na začetni strani.

### Sistem prijav in potrjevanj
* Prostovoljci se prijavljajo na projekte z enim klikom.
* Preprečevanje dvojnih prijav na isti projekt.
* Društva pregledajo prošnje in jih sprejmejo ali zavrnejo.
* Po končanem projektu društva potrdijo udeležbo, dodelijo opravljene ure, oceno in komentar.
* Možnost odjave prostovoljca s projekta.

### Sistem obvestil v realnem času
* Implementacija preko Socket.io z lastnimi sobami za vsakega uporabnika.
* Avtomatska obvestila ob: oddaji prijave, sprejemu ali zavrnitvi prijave, potrditvi ali zavrnitvi udeležbe, odjavi s projekta.
* Trajno shranjevanje obvestil v bazo z označevanjem prebranosti.
* Števec neprebranih obvestil v glavi strani.
* Funkcije za označevanje vseh obvestil kot prebranih in množično brisanje.

### Sistem značk in nagrad
Petstopenjski sistem priznanj na podlagi opravljenih ur:

| Značka | Opravljene ure |
|--------|----------------|
| Začetnik | 0 do 9 ur |
| Bronasti humanitarec | 10 do 49 ur |
| Srebrni humanitarec | 50 do 99 ur |
| Zlati humanitarec | 100 do 999 ur |
| Platinasti humanitarec | 1000+ ur |

Vizualni prikaz znački na profilih in lestvici.

### Naše zvezde (lestvica najboljših)
* Javna lestvica šestih najaktivnejših prostovoljcev po opravljenih urah.
* Skupna platformska statistika: število prostovoljcev, društev, projektov in vseh opravljenih ur.

### Upravljanje datotek
* Nalaganje slik projektov preko Multer z validacijo tipa (samo slike) in omejitvijo velikosti (3 MB).
* Avtomatsko poimenovanje datotek z časovnim žigom za preprečevanje konfliktov.

### Geografska vizualizacija
* Integracija z Mapbox GL za prikaz lokacij projektov na interaktivnem zemljevidu.
* Pojavna okna s podatki ob lebdenju nad lokacijo.

### Dodatne strani in vsebina
* Kontaktni obrazec za stik z administratorji platforme.
* Stran »O nas« s predstavitvijo poslanstva.
* Modalna prijavna okna in Bootstrap responsivna zasnova za mobilne, tablične in namizne naprave.

## Tehnološki sklad

### Zaledje (Backend)
* Node.js z Express 4.21
* MySQL2 z gostovanjem na Microsoft Azure
* Socket.io 4.8 za WebSocket komunikacijo
* Multer 2.0 za upravljanje datotek
* dotenv za upravljanje konfiguracije
* Cookie-parser, Morgan, Debug

### Sprednja stran (Frontend)
* HTML5, CSS3, vanilni JavaScript
* Bootstrap 5.3 za responsivni postavitveni sistem
* jQuery 3.6
* Font Awesome 6.5 ikone
* Google Fonts (Montserrat, Roboto)
* FilePond za naprednejše nalaganje datotek
* Mapbox GL JS za zemljevide

### Podatkovna baza
Relacijska MySQL shema s tabelami:
* `Prostovoljec` (prostovoljci)
* `Drustvo` (društva)
* `Projekt` (projekti)
* `Prosnja` (prošnje za prijavo)
* `Prosnja_Prostovoljec` (povezovalna tabela)
* `Prostovoljec_Projekt` (sodelovanja in ocene)
* `Obvestila` (obvestila)

Tuji ključi za referenčno celovitost med uporabniki, projekti in prijavami.

## Arhitektura

* RESTful API z modularnimi Express usmerjevalniki za vsako entiteto (projekti, profili, prijave, registracija, obvestila, nalaganje slik, naše zvezde).
* WebSocket sloj za asinhrono dvosmerno komunikacijo med strežnikom in odjemalci.
* Ločitev statičnih datotek (`public/`) od poslovne logike (`routes/`) in podatkovnega sloja (`db/`).
* Centralizirano rokovanje z napakami in 404 odzivi.

## Struktura projekta

```
prostovolec/
├── app.js                  # Glavna Express aplikacija
├── bin/
│   └── www                 # HTTP strežnik in zagonska skripta
├── db/
│   └── database.js         # Povezava z MySQL bazo
├── public/                 # Statične datoteke (HTML, CSS, JS, slike)
│   ├── scripts/            # Frontend JavaScript moduli
│   ├── stylesheets/        # CSS slogi
│   └── img/                # Slike in ikone
├── routes/                 # Express usmerjevalniki
│   ├── prijava.js
│   ├── registracija.js
│   ├── projekti.js
│   ├── profil.js
│   ├── dodajanjeProjekta.js
│   ├── prijavaProjekt.js
│   ├── naseZvezde.js
│   ├── obvestila.js
│   └── uploadSlike.js
├── websocket/
│   └── socketHandler.js    # Socket.io logika za obvestila
└── package.json
```

## Namestitev

### Predpogoji
* Node.js (priporočena različica 18 ali višja)
* npm
* Dostop do MySQL baze (privzeto Azure MySQL)

### Koraki

1. Kloniraj repozitorij:
   ```bash
   git clone <url-repozitorija>
   cd prostovolec
   ```

2. Namesti odvisnosti:
   ```bash
   npm install
   ```

3. (Neobvezno) Ustvari `.env` datoteko za prilagoditev porta:
   ```
   PORT=4000
   ```

## Zagon

```bash
npm start
```

Aplikacija privzeto teče na portu **4000**:

```
http://localhost:4000/
```

## API končne točke

### Avtentikacija
* `POST /prijava` - prijava prostovoljca ali društva
* `POST /registracija/prostovoljec` - registracija prostovoljca
* `POST /registracija/drustvo` - registracija društva

### Projekti
* `GET /api/projekti` - seznam projektov z iskanjem in filtri
* `GET /api/projekti/latest` - trije najnovejši aktivni projekti
* `GET /api/projekti/:id` - podrobnosti projekta
* `GET /api/projekti/drustvo?id=` - projekti določenega društva
* `GET /api/projekti/prostovoljec?id=` - projekti določenega prostovoljca
* `GET /api/projekti/:id/volunteers` - potrjeni prostovoljci na projektu
* `POST /api/projekti/:id/volunteers/feedback` - povratne informacije in ocene
* `POST /api/dodajanjeProjekta` - dodajanje novega projekta
* `POST /api/dodajanjeProjekta/urejanje` - urejanje projekta
* `DELETE /api/dodajanjeProjekta/odstraniProjekt/:id` - brisanje projekta

### Profili
* `GET /api/profil/prostovoljec?id=` - podatki prostovoljca
* `GET /api/profil/drustvo?id=` - podatki društva
* `POST /api/profil/prostovoljecShrani` - shranjevanje profila prostovoljca
* `POST /api/profil/drustvoShrani` - shranjevanje profila društva
* `GET /api/profil/prijavnice?drustvoId=` - prijavnice za društvo
* `POST /api/profil/potrditev-prijave` - sprejem ali zavrnitev prijave

### Prijave na projekt
* `POST /api/prijavaProjekt/projekt` - prijava prostovoljca na projekt
* `DELETE /api/prijavaProjekt/projekt` - odjava s projekta
* `POST /api/prijavaProjekt/check` - preverjanje obstoječe prijave

### Obvestila
* `GET /api/obvestila/:userType/:userId` - seznam obvestil
* `GET /api/obvestila/unread-count/:userType/:userId` - število neprebranih
* `PUT /api/obvestila/mark-read/:userType/:userId` - označi vse kot prebrana
* `DELETE /api/obvestila/delete-all/:userType/:userId` - brisanje vseh obvestil

### Statistika in lestvica
* `GET /api/naseZvezde/top-volunteers` - šest najaktivnejših prostovoljcev
* `GET /api/naseZvezde/statistics` - skupna platformska statistika

### Nalaganje datotek
* `POST /api/upload/projekt` - nalaganje slike projekta

## Status projekta

Aktivno razvojni projekt z delujočo produkcijsko bazo na Azure MySQL. Vse glavne funkcionalnosti so implementirane in testirane.
