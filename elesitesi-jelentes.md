# FORNERIVA · Pizza & Fuoco – élesítés előtti jelentés

2026. december 18. · Helyi teszt Windows alatt, a négy tartalmi oldalon.

**Állapot: nem publikálható.** 51 jelölés vár kitöltésre vagy ellenőrzésre, összesen 39 különböző kulccsal. A domain ezen felül 16 HTML-kommentben és az indexelési fájlokban szerepel. A tervezetet az üzemeltető jóváhagyásáig tartsátok zárt környezetben. A foglalási űrlap nem továbbít kérést. A teszt nem jelent jogi jóváhagyást vagy teljes akadálymentességi tanúsítást.

## 1. Ellenőrzési eredmények

| Pont | Eszköz | Eredmény | Megjegyzés |
|---|---|---|---|
| A · Érvényesség | html-validate 11.29 standard, tinycss2, BeautifulSoup, git diff --check | ✅ | A négy oldal és a 404 HTML-je 0 hiba, 0 figyelmeztetés. Nincs duplikált ID, tiltott interaktív beágyazás vagy jelzett lezárási hiba. A nyelv, UTF-8 és viewport megvan. Nem találtam CSS szintaktikai hibát. A Git csak a Windows sorvégekre figyelmeztetett. |
| B · Linkek és képek | Playwright, Python, Pillow, grep | ✅ | A helyi célok és horgonyok léteznek, a fájlnevek betűmérete egyezik. A hat JPG dekódolható. Nem volt 404 vagy külső erőforrás-kérés. A grep -c data:image eredménye minden HTML-nél 0. Az új lapot nyitó linkeken mindkét rel érték megvan. |
| C · Funkciók | Playwright 1.66.1, Chromium és Firefox | ✅ | Az alábbi tesztelt folyamatok működtek. Tesztadat csak a böngészőnek átadott válaszban szerepelt. Nem ment ki üzenet. |
| D · Képernyőméretek | Playwright, 64 teljes oldalas JPG, DOM-mérések | ✅ | 320, 375, 390, 768, 1024, 1366 és 1920 × 850, fekvő 844 × 390. Nem mértem oldalszintű vízszintes túlcsordulást. A chatgomb 6 px-es külső díszkeretét a belső mérés érzékeli. A lábléc linkjeinek középpontjai elérhetők. A vizuális ellenőrzés mintavételes volt. |
| E · Akadálymentesség | axe-core, Chrome, billentyűzet | ✅ | 0 serious és 0 critical találat asztali és 390 px-es alapnézetekben. Az adatvédelmi táblázat javítása után mind a nyolc szélességen 0 axe-találat. |
| F · Teljesítmény | Lighthouse 13.9, FontTools, Pillow | ⚠️ | A pontcélok teljesültek. 17 helyi WOFF2, összesen 260 952 bájt. A korábbi külső fontkiszolgálás pixelazonossága nincs igazolva. |
| G · SEO | HTML-ellenőrzés, Lighthouse, fájlvizsgálat | ⚠️ | Egyedi címek, leírások, megosztási metaadatok és ikonok. A végleges URL-ek, a 404 kiszolgálása és az éles megosztási előnézet még hiányzik. |
| H · Biztonság és adatvédelem | forráskeresés, hálózati napló, localStorage | ⚠️ | Nem találtam beégetett hitelesítő adatot vagy aktív webhookot. A szolgáltatói naplózás, fejlécek és a sütiszöveg jóváhagyása nyitott. |
| I · Tartalom | magyar szövegek és hivatkozások áttekintése | ⚠️ | A nyilvánvaló címkeeltéréseket javítottam. A tényállítások, közösségi profilok, nyitvatartás és adatkezelési szöveg jóváhagyásra várnak. |
| J · Böngészők | Playwright Chromium, Firefox, WebKit | ❌ | Két motorban mind a négy oldal lefutott, a sikeres körben 0 konzolhiba és 0 figyelmeztetés. A Windows alkalmazásvezérlése blokkolta a WebKit DLL-jeit (WinError 4551). A WebKit-képek és -tesztek hiányoznak. |

### Lighthouse helyi eredmények

| Oldal | Mód | Teljesítmény | Akadálymentesség | Bevált gyakorlatok | SEO |
|---|---|---:|---:|---:|---:|
| index.html | mobil | 98 | 100 | 100 | 100 |
| index.html | asztali | 100 | 100 | 100 | 100 |
| foglalas.html | mobil | 100 | 100 | 100 | 100 |
| foglalas.html | asztali | 100 | 100 | 100 | 100 |
| kapcsolat.html | mobil | 100 | 100 | 100 | 100 |
| kapcsolat.html | asztali | 100 | 100 | 100 | 100 |
| adatvedelem.html | mobil | 100 | 100 | 100 | 100 |
| adatvedelem.html | asztali | 100 | 100 | 100 | 100 |

A kiszolgálást a `python -m http.server 8765 --bind 127.0.0.1` parancs végezte Python 3-mal. A Lighthouse CLI önálló indítása nem érte el a Chrome-ot, ezért a Lighthouse Node API-ját futtattam Playwrighttal indított Chrome-on, mobil és desktop konfigurációval. A pontok helyi laboreredmények. A 100-as SEO-pontszám nem ellenőrzi a végleges domain meglétét.

### Mit teszteltem?

- **Főoldal.** Görgetéskor a fejléc állapota megváltozott. A mobilmenü megnyílt és Esc-re bezárult. A látható foglalási gombokat és a mobilmenü gombját is kipróbáltam. A panel X-szel, Esc-pel és az indítógombbal bezárható. A fókusz visszatér a nyitóelemre vagy a bezárt mobilmenü gombjára. A telefon inaktív, az online opció célja a helyi űrlap, az AI-mező és a küldés tiltott. A galériában az egér, a nyilak, az Esc és a fókusz visszaadása működött. Az „Előbb az étlap” a #menu elemhez vitt. A lábléc céljait és kattintható területét ellenőriztem.
- **Foglalás.** Üres űrlap, csupa szóköz név, háromjegyű telefon, múltbeli dátum és szimulált mai, már elmúlt időpont elutasítva. Jövőbeli érvényes adatokkal megjelent a küldés hiányát jelző üzenet. A kitöltött változatban a mailto URL-t navigáció előtt elfogtam. A tárgy, név, telefon, dátum, idő, létszám és megjegyzés, valamint az ő/ű karakterek helyesen dekódolódtak. Valódi levelezőprogramot nem indítottam.
- **Kapcsolat.** Üresen a kártyák inaktívak. Ideiglenes adatokkal a telefon, a chat telefonszáma, az e-mail, a két jóváhagyott hostmintának megfelelő közösségi URL és a kódolt útvonaltervezés aktiválódott, mind a hét napi sor frissült. HTML-nek látszó cím is egyszerű szöveg maradt.
- **Adatvédelem.** A rács és a gyorssáv navigációját, a két aktív jelölést lefelé és felfelé, valamint mindkét sütigombot ellenőriztem. Az azonos eredeten használt kulcs `forneriva_cookie_choice_v2`, értékei `accepted` és `rejected`. A kódban nincs saját lejárat, analitika vagy marketingküldés. Az elfogadás jelenleg csak a választást tárolja és helyi eseményt jelez.
- **Hozzáférhetőség.** A Tab-sorrendben az alapállapotú oldalak rendre 32, 13, 7 és 15 fókuszpontot adtak, takart fókuszpont nélkül. Az űrlapmezőknél az alsó keret is jelzi a fókuszt. A vizsgált 320, 390, 844, 1024 és 1366 px-es nézetekben az ellenőrzött látható vezérlők mérete legalább 44 × 44 px. A csökkentett mozgású módban a CSS-animációkat, átmeneteket és sima görgetést kikapcsoltam. A hero hangulati illusztráció, nem közöl a környező tartalomtól független információt, ezért maradt az üres alt. A kemence és a galéria képei leíró alternatív szöveget kapnak.
- **Képek és betűk.** A JPG-k progresszívek, méretattribútumaik egyeznek a fájlokkal. A hero elsőbbségi, a kemence és a négy kártya késleltetett betöltésű. A lightbox az első galériafájlt újrahasználja. Helyben van a DM Sans 400/500/600/700, a Lora 400 normál és dőlt, a Cormorant Garamond 300, az Italianno és az Italiana 400. A FontTools az összes latin-ext fájlban megtalálta az ő, ű, Ő, Ű karaktereket. Az Italiana csak latin kiadású, a korábbi hivatkozást megőrző deklaráción kívül nincs ilyen CSS-betűhasználat. A forrás a Fontsource, a licencek mellékelve vannak.

## 2. Elvégzett javítások

| Fájl | Módosítás | Indok |
|---|---|---|
| Mind a négy oldal | Egységes jelölések, helyi fontok, ikonok, SEO-metaadatok, fókuszjelzés, kontraszt és mozgáskorlátozás | Hiányzó adatok láthatósága, külső betöltések megszüntetése, jobb olvashatóság |
| index.html | Minta-telefonszám törlése, Kapcsolat felirat, galéria akadálymentes nevei és eredeti nyitókártyára visszatérő fókusz, görgetett szalag DOM-klónozása | Téves hívás elkerülése, egyértelmű navigáció, HTML-szöveg visszaírásának elhagyása |
| index.html és kapcsolat.html | Chatpárbeszéd szerepe, nyitóelem megjegyzése, 44 px-es bezárógomb és biztonságos új lap | A korábbi fókusz mindig a lebegő gombra ugrott, a telefon pedig adat nélkül nem lehet fókuszcél |
| foglalas.html | Címkonstans, feltételes tájékoztatás és állapotüzenet, elérhetőségek, dinamikus év | Igazolatlan címre ne induljon levél, a felhasználó tudja, hogy nem történt küldés |
| kapcsolat.html | GMAIL helyett E-MAIL, üres közösségi mezők, parkolás és napi nyitvatartás, kompakt mobilos chatgomb | A megosztási URL és a személyesnek tűnő profil nem igazolt éttermi adat |
| adatvedelem.html | Cég- és tárhelyadatok, helyi betűhasználat leírása, dátum és verzió, dinamikus év, táblázat és fejezetkövetés | A tervezet hiányai láthatók, kézi görgetésnél sem marad az előző fejezet aktív a címsorhoz érve |
| 404.html és kísérőfájlok | Egyedi hibaképernyő, favicon, Apple-ikon, robots és sitemap | A tárhely beállításához szükséges statikus elemek |

## 3. Kitöltendő lista

Azonos kulcs minden előfordulását kezeljétek. A JS-ből vezérelt helyeken a konfigurációt töltsétek ki, ne csak a megjelenített szöveget. A közösségi profiloknál a kért konkrét kulcsokat használom Ellenőrizendő felirattal. A régi ellenőrzési jelölések kulcsa ellenorizendo- kezdetű.

| Kulcs vagy konfiguráció | Fájl és hely | Mi szükséges? | Adatgazda |
|---|---|---|---|
| `adatvedelem-cimzettek` | adatvedelem.html | címzettek vagy címzetti kategóriák, adatfeldolgozók neve, harmadik országbeli továbbítás és annak megfelelő garanciái, ha van ilyen. | üzemeltető |
| `adatvedelem-email` | adatvedelem.html | végleges adatvédelmi e-mail-cím, jóváhagyás után kattintható e-mail-link | üzemeltető |
| `adatvedelem-foglalas-jogalap` | adatvedelem.html | pontos jogalap és megőrzési idő. | üzemeltető |
| `adatvedelem-frissites` | adatvedelem.html | utolsó frissítés és a változások közzétételének módja | üzemeltető |
| `adatvedelem-hatalybalepes` | adatvedelem.html | hatálybalépés dátuma | üzemeltető |
| `adatvedelem-jogok` | adatvedelem.html | joggyakorláshoz használható végleges kapcsolattartási cím és az esetleges automatizált döntéshozatal / profilalkotás ténye vagy hiánya. | üzemeltető |
| `adatvedelem-jogorvoslat` | adatvedelem.html | a bírósági jogorvoslat pontos tájékoztatása és a felügyeleti hatóság végleges elérhetőségei. | üzemeltető |
| `adatvedelem-kapcsolat-jogalap` | adatvedelem.html | cél, pontos jogalap és megőrzési idő. | üzemeltető |
| `adatvedelem-megorzes` | adatvedelem.html | folyamatonként pontos megőrzési idő vagy annak meghatározási szempontjai, tényleges technikai és szervezési védelmi intézkedések. | üzemeltető |
| `adatvedelem-suti-lista` | adatvedelem.html | minden tényleges süti és hasonló technológia neve, szolgáltatója, célja és élettartama, a döntés megőrzésének és visszavonásának módja. | üzemeltető |
| `adatvedelem-tarolas-jogalap` | adatvedelem.html | jogalap és pontos tárolási szabály. | üzemeltető |
| `adatvedelem-tisztviselo` | adatvedelem.html | adatvédelmi tisztviselő elérhetősége, ha kijelölése szükséges vagy történt. | üzemeltető |
| `adatvedelem-verzio` | adatvedelem.html | verziószám | üzemeltető |
| `ellenorizendo-foglalas` | adatvedelem.html | a végleges foglalási folyamat, az összegyűjtött adatok és a kérés célja. | üzemeltető |
| `ellenorizendo-kapcsolat` | adatvedelem.html | marad-e ez a működés, és lesz-e további kapcsolatfelvételi csatorna. | üzemeltető |
| `ellenorizendo-kulso-eroforras` | adatvedelem.html | a végleges oldal külső erőforrásai és az azokkal kapcsolatos adatáramlás. | üzemeltető |
| `ellenorizendo-naplo` | adatvedelem.html | tárhelyszolgáltató, naplózott adatok, cél, jogalap és megőrzés. | üzemeltető |
| `ellenorizendo-sutik` | adatvedelem.html | a végleges oldalon alkalmazott analitikai, marketing és egyéb opcionális technológiák, valamint a hozzájárulás tényleges hatása. | üzemeltető |
| `ellenorizendo-tarolas` | adatvedelem.html | a végleges oldalon használt tárolási kulcs és működés. | üzemeltető |
| `ellenorizendo-urlap` | adatvedelem.html | a végleges űrlap mezői, a kötelező adatszolgáltatás és az elmaradás következményei. | üzemeltető |
| `etterem-cim` | foglalas.html, kapcsolat.html | irányítószám, település, utca és házszám | étterem |
| `etterem-email` | foglalas.html, kapcsolat.html | e-mail-cím | étterem |
| `etterem-nyitvatartas` | foglalas.html, kapcsolat.html | hétfőtől vasárnapig napi nyitás és zárás, illetve zárva tartás | étterem |
| `etterem-parkolas` | kapcsolat.html | parkolási lehetőségek | étterem |
| `etterem-telefon` | index.html, foglalas.html, kapcsolat.html | telefonszám | étterem |
| `facebook-link` | kapcsolat.html | hivatalos Facebook-oldal | étterem |
| `foglalasi-email` | foglalas.html | foglalási e-mail-cím | étterem |
| `instagram-link` | kapcsolat.html | hivatalos Instagram-profil | étterem |
| `tarhely-email` | adatvedelem.html | e-mail-cím | tárhelyszolgáltató |
| `tarhely-honlap` | adatvedelem.html | honlap | tárhelyszolgáltató |
| `tarhely-nev` | adatvedelem.html | szolgáltató neve | tárhelyszolgáltató |
| `tarhely-szekhely` | adatvedelem.html | székhely | tárhelyszolgáltató |
| `uzemelteto-adoszam` | adatvedelem.html | adószám | üzemeltető |
| `uzemelteto-cegjegyzekszam` | adatvedelem.html | cégjegyzékszám és bejegyző cégbíróság | üzemeltető |
| `uzemelteto-cegnev` | adatvedelem.html | cégnév vagy egyéni vállalkozó neve | üzemeltető |
| `uzemelteto-email` | adatvedelem.html | üzemeltető e-mail-címe | üzemeltető |
| `uzemelteto-kepviselo` | adatvedelem.html | képviselő neve | üzemeltető |
| `uzemelteto-szekhely` | adatvedelem.html | székhely | üzemeltető |
| `uzemelteto-telefon` | adatvedelem.html | üzemeltető telefonszáma | üzemeltető |
| JS `RESTAURANT_PHONE` | index.html, 5133. sor | a chathez nemzetközi telefonszám, szóköz megengedett | étterem |
| JS `BOOKING_EMAIL` | foglalas.html, 873. sor | a foglalásokat fogadó jóváhagyott postafiók | étterem |
| JS `CONTACT` | kapcsolat.html, 387. sor | phone, email, facebook, instagram, address, parking és openingHours. Az utóbbi hét sor, hétfővel kezdve, a JS-karakterláncban `\n` választja el a napokat. | étterem |
| `domain` (komment) | mind a négy HTML, robots.txt, sitemap.xml | végleges HTTPS-hostnév, a sablonokban a protokoll már szerepel | domain kezelője |

A foglalási oldalsáv statikus mezőit külön kell cserélni. A telefonszámot és e-mailt jóváhagyás után tel és mailto linkként is be lehet kötni. A konfigurációk között nincs automatikus szinkron. A két `N8N_WEBHOOK_URL` értéke üres, maradjon így az AI-funkció külön jóváhagyásáig.

## 4. Döntést igényel

- A foglalási kérés levelezőprogrammal induljon, vagy készüljön később valódi szerveroldali foglalás?
- Az „AI segítségével” opció maradjon a „hamarosan” állapottal, vagy kerüljön le az indulásig?
- A „Telefonon, online vagy itt a chatben” állítást pontosítsátok a ténylegesen működő csatornákra, vagy csak azok elkészülése után induljon a honlap?
- A sütiválasztó a jelenlegi puszta helyi tárolást ismertesse, vagy jóváhagyott opcionális szolgáltatás is indul majd kifejezett választás után? A főoldali szöveget nem írtam át önállóan.
- Az étterem jóváhagyja a meglévő Budapest megjelölést, a termékállításokat, az árakat, az étlapot és a 17:00–21:00 közti választható időpontokat, vagy módosítani kell ezeket?
- A széles fejléc két Kapcsolat hivatkozása maradjon ugyanarra az oldalra, vagy a bal oldali később külön Rólunk tartalomra mutasson?
- A két közösségi csatornához van igazolt hivatalos profil, vagy az adott kártyát el kell hagyni?
- Milyen tárhelyen és gyökérútvonalon fut majd az oldal, és ott hogyan biztosítható a 404-es státusz, a naplózás és a fejlécek beállítása?
- A jelenlegi magas álló hero legyen a megosztási kép, vagy készüljön külön fekvő kivágás?
- Ki hagyja jóvá az adatkezelési időket, a címzetteket, a jogalapokat és a jogorvoslati tájékoztatást?

## 5. Élesítési ellenőrzőlista

1. A fenti táblázat szerint töltsétek ki a konfigurációkat és a statikus mezőket. A hiányzó szolgáltatásokat rejtsétek el, ha nem indulnak. Ellenőrizzétek a magyar ékezeteket és a valós telefonszámot, címet, térképet, nyitvatartást és foglalási postafiókot.
2. Jóváhagyás után zárjátok le az összes ellenőrzendő pontot. A közzététel előtti figyelmeztetést csak az adatvédelmi szöveg véglegesítése után vegyétek le. Az éles felületen ne maradjon látható helyőrző.
3. **A robots.txt és sitemap.xml fájlokban a DOMAIN-KITOLTENDO összes előfordulását cseréljétek ki.** A négy HTML-ben a domain-kommentekből emeljétek ki az érvényes canonical, og:url, og:image és twitter:image elemeket, valós hostnévvel. A főoldal kanonikus útvonala a gyökér. Almappás telepítésnél a 404 gyökérrel kezdődő útvonalait is igazítsátok. A robots fájl nem hozzáférés-védelem.
4. Állítsátok be a tárhelyen a HTTPS-átirányítást és a 404.html kiszolgálását valódi HTTP 404 státusszal, majd ellenőrizzétek egy nem létező mély útvonalon is. Csak a webes fájlokat és fontlicenceket publikáljátok, a jelentést, teszteket és a Git-könyvtárat ne.
5. Ellenőrizzétek az alábbi fejléceket a tényleges válaszokban. A CSP-t először jelentési módban próbáljátok ki, a végleges HTML alapján számolt hashekkel. Az inline szkriptek egyszerű letiltása megszakítaná a foglalást és a navigációt.
6. A valós adatok jóváhagyása után érdemes Schema.org Restaurant strukturált adatot felvenni. Most nem került ki fiktív adat.
7. Ellenőrizzétek WebKitben és valódi Safariban is a négy oldalt, különösen a dátummezőt, a párbeszédablakokat és a mobilos navigációt. Ismételjétek meg a billentyűzetes és képernyőolvasós próbát, a valódi levelezőprogramos tesztet és a hálózati ellenőrzést.
8. Az éles HTTPS-címeken újra fusson le a HTML-validátor, az axe és a nyolc Lighthouse-mérés. Ellenőrizzétek a megosztási előnézetet és az oldaltérképet. A pontcél 90 vagy jobb teljesítmény és 100 a másik három kategóriában.

### Tárhelyre javasolt beállítások

- HTTP-ről a végleges HTTPS-címre egyetlen 301-es vagy 308-as átirányítás. A HSTS csak működő HTTPS után, először rövid próbával, majd például `Strict-Transport-Security: max-age=31536000`. Az aldomain-kiterjesztésről külön döntsetek.
- A Content-Security-Policy kiinduló direktívái legyenek `default-src 'self'`, `base-uri 'none'`, `object-src 'none'`, `frame-ancestors 'none'`, `img-src 'self'`, `font-src 'self'`, `connect-src 'self'` és `form-action 'self'`. A script-src és style-src direktívákban a helyi források mellett az inline blokkok tényleges SHA-256 hashértékei szükségesek. A meglévő stílusattribútumokat külön teszteljétek. Ez tervezési javaslat, nem kész konfiguráció.
- `X-Content-Type-Options: nosniff`, megfelelő MIME-típusokkal. `Referrer-Policy: strict-origin-when-cross-origin`. `Permissions-Policy: camera=(), microphone=(), geolocation=()` a jelenlegi funkciókhoz.
- A javaslatok háttere az [OWASP HTTP Headers útmutatója](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html) és az [MDN CSP útmutatója](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP). Szerverkonfiguráció nem készült.

## 6. Új fájlok

A hat JPG és a README korábbi munkához tartozik. Az alábbi lista az audit során hozzáadott webes fájlokat tartalmazza. A helyi jelentés neve `elesitesi-jelentes.md`.

| Fájl | Bájt |
|---|---:|
| 404.html | 2338 |
| apple-touch-icon.png | 2578 |
| cormorant-garamond-latin-300-normal.woff2 | 21908 |
| cormorant-garamond-latin-ext-300-normal.woff2 | 19080 |
| dm-sans-latin-400-normal.woff2 | 14200 |
| dm-sans-latin-500-normal.woff2 | 14304 |
| dm-sans-latin-600-normal.woff2 | 14144 |
| dm-sans-latin-700-normal.woff2 | 14348 |
| dm-sans-latin-ext-400-normal.woff2 | 7364 |
| dm-sans-latin-ext-500-normal.woff2 | 7432 |
| dm-sans-latin-ext-600-normal.woff2 | 7420 |
| dm-sans-latin-ext-700-normal.woff2 | 7452 |
| favicon.svg | 270 |
| font-licenses.txt | 22881 |
| italiana-latin-400-normal.woff2 | 10100 |
| italianno-latin-400-normal.woff2 | 36948 |
| italianno-latin-ext-400-normal.woff2 | 17872 |
| lora-latin-400-italic.woff2 | 22756 |
| lora-latin-400-normal.woff2 | 21148 |
| lora-latin-ext-400-italic.woff2 | 12460 |
| lora-latin-ext-400-normal.woff2 | 12016 |
| robots.txt | 73 |
| sitemap.xml | 364 |

## Demó-döntések végrehajtása

**2026. december 18.** A FORNERIVA fiktív étterem. A bemutatóra az alábbi döntések érvényesek, a korábbi élesítési lista valódi ügyféloldalhoz használható.

**Rólunk.** A törlések és átnevezések Git-naplója, az összes ág fájltörténete, a reflog, az üres stash és a 404.html külön változástörténete nem adott visszaállítható oldalt. A projektben, a levi-norbi-projekt, a Projektek és az Asztal mappafáiban a rolunk, rólunk és about nevű HTML-ek és mentések keresése sem hozott találatot. Az eredeti index.html láblécében a „Rólunk” a kapcsolat.html-re mutatott. A 404.html-nek nincs korábbi Git-verziója. Külön Rólunk oldal nem készült, a fejlécben a bal oldali Kapcsolat maradt.

**Módosított fájlok.** Az index.html, foglalas.html, kapcsolat.html, adatvedelem.html és 404.html demósávot és `noindex, follow` jelölést kapott. A robots.txt változatlan. Az űrlap demóüzenetet ad, a közösségi kártyák inaktívak, az adatvédelmi figyelmeztetés mintaszöveg. Az axe miatt a főoldali foglalási lépések kisbetűs sorainak kontrasztja is javult. A sütiválasztó és az AI bemutatója megmaradt, a foglalási cím és a webhookok üresek.

**Új fájl.** Az og-image.jpg a galéria pizzafotója alapján, generatívan kibővített kompozícióval készült. Mérete 1200 × 630 px, JPEG 82, 197 087 bájt. A négy tartalmi oldal mindkét képsablonja ezt használja.

**Kitöltendő lista frissítése.** A grep 40 kulcsot és 56 előfordulást talált. A 3. fejezet többi kulcsa változatlan.

| Kulcs | Hely | Aktuális jelölés |
|---|---|---|
| `sandigital-weboldal` | mind az öt demósáv | Kitöltendő: a készítő weboldala. Jóváhagyott URL-ig a cégnév inaktív. |
| `facebook-link` | kapcsolat.html | Ide kerül az étterem Facebook-oldala |
| `instagram-link` | kapcsolat.html | Ide kerül az étterem Instagram-profilja |

Az aktuális konfigurációs helyek az index.html 5140. sora (RESTAURANT_PHONE), a foglalas.html 882. sora (BOOKING_EMAIL) és a kapcsolat.html 398. sora (CONTACT).

**Teszt.** Mind az öt oldalon 0 HTML-hiba és 0 figyelmeztetés, Chromium alatt 0 serious vagy critical axe-találat. Chromium és Firefox alatt 390 és 1366 px-en 0 konzolhiba. A lebegő gombok a lap alján nem takarták a demósávot. A közösségi kártyák és a foglalási üzenet ellenőrzése sikerült.

**Nyitott pontok.** A készítő URL-je, az eredeti Rólunk fájl, az adatkezelő jóváhagyott adatai, a tárhely és a domain még hiányoznak. Az éttermi mezők szándékosan minták. A korábbi WebKit-próba nyitott maradt. Valódi ügyféloldalnál a demósáv és a noindex eltávolítása előtt a tartalmat és a működő csatornákat újra ellenőrizni kell.


## A 404-es oldal visszaállítása és az öt oldal újraellenőrzése

A hibás 404.html a Git HEAD-ben tárolt kapcsolat.html pontos másolata volt, a jelenlegi kapcsolat.html-től eltért. A 404.html-hez nem tartozott korábbi commit. Az auditkor mentett eredeti hibaoldalt állítottam vissza, kiegészítve a demósávval, a noindex, follow jelöléssel és a főoldali animációt használó Főoldal és Adatvédelem láblécgombokkal. A helyi útvonalak a webhely gyökeréből indulnak. A Gitben előkészített hibás példányt is lecseréltem.

| Ellenőrzés | Eredmény | Megjegyzés |
|---|---|---|
| HTML és axe-core | ✅ | html-validate 0 hiba, 0 figyelmeztetés. Chromium alatt mindkét szélességen 0 serious és 0 critical találat. |
| Chromium és Firefox | ✅ | 0 konzolhiba és 0 figyelmeztetés. Öt oldal, 390 és 1366 px, 20 teljes oldalas PNG a helyi ideiglenes sandigital-qa mappában, recheck- előtaggal. |
| Linkek, horgonyok, erőforrások | ✅ | 0 hibás belső cél, 0 HTTP 404, 0 külső kérés. A NAIH külső linkjét nem követtem. A data:image találatok száma mindegyik HTML-ben 0. |
| Interakciók | ✅ | Chat nyitás, X, Esc és fókusz, űrlap-validálás és demóüzenet, galéria és lapozás, mobilmenü, fejezetnavigáció és sütiválasztás működött. A lábléc animációja a főoldal 5, a kapcsolatoldal 2 és a hibaoldal 2 gombján lefutott. |
| Demó és jelölések | ✅ | Mindenhol demósáv és noindex. A közösségi kártyák inaktívak, a BOOKING_EMAIL, a CONTACT mezői és mindkét N8N_WEBHOOK_URL üres. Az előző jelentéssel egyezően 40 kulcs, 56 előfordulás. |
| Fájlkészlet | ✅ | 5 különböző HTML, 7 JPG, 17 WOFF2, font-licenses.txt, favicon.svg, apple-touch-icon.png, robots.txt és sitemap.xml hiánytalanul megvan. |
| Éles 404-kiszolgálás | ⚠️ | A helyi szerveren a 404.html fájlt közvetlenül teszteltem. A tárhelyen külön ellenőrizendő, hogy nem létező útvonalon ez az oldal jelenik-e meg HTTP 404 státusszal. |
