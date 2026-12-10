# Maintenance Logbook

Náhrada pôvodnej aplikácie (VB.NET WinForms + MS Access `.mdb`) na vedenie údržbovej dokumentácie leteckej techniky.
Letecká technika nie je v kóde, je v databáze: pridáva, archivuje a maže sa v aplikácii.

> Tento verejný repozitár obsahuje len popis projektu (README) a licenciu. Zdrojové kódy, testy a interná dokumentácia sú v súkromnom repozitári.

## Stav projektu (10. 12. 2026)
- **Aktuálna verzia 0.67.4** (build a testy potvrdené).
- **Platforma:** jeden súbor `MaintenanceLogbook.exe`, .NET Framework 4.8 x64, WinForms, SQLite zo System32 (`winsqlite3.dll`), bez knižníc tretích strán a bez sieťovej komunikácie (okrem zdieľaného disku).
- **Databáza je lokálna** (per účet Windows, WAL); kópia sa synchronizuje cez zdieľaný disk medzi 2–3 PC (prevzatie novšej kópie, zápis počas práce na pozadí, konflikt sa uloží bokom). Databáza priamo na sieťovom disku sa nepoužíva.
- **Bezpečnosť:** databáza je **šifrovaná** (AES-256 s kontrolou integrity; súbor na disku aj kópie na share a zálohy, počas práce sa databáza drží v pamäti), prístup chráni **heslo databázy**, audit log len na pridávanie, oprávnenia kontrolované aj v dátovej vrstve. Podpis exe je odložený (chýba certifikát).
- Pôvodná Python verzia bola ukončená a z repozitára odstránená (0.48.4).

## Funkcie aplikácie (stručne)
| Časť | Čo robí |
|---|---|
| **Fleet overview** | Prehľad všetkej leteckej techniky: trupové číslo, sériové číslo (SN), typ a verzia, **stav prevádzkyschopnosti** (SERVICEABLE / LIMITED / UNSERVICEABLE), nálet, zvyšok do PMS a PMI, Next PMD, vybavenie (Installed / Not installed), crew chief; farebné upozornenie na blížiace sa termíny. Dôvody stavu ukazuje okno Aircraft info. |
| **Operations – Flight log** | Denník letov: dátum, počet letov, nálet, priebežný súčet letov a náletu, štarty a hodiny APU, pristátia, štarty motorov, TGT / MARGIN ako čísla, technik. |
| **Operations – Maintenance records** | Záznamy porúch a údržby, uzavretie poruchy (Close fault), **odklad poruchy podľa MEL** (Defer – kategória, termín dátumom a / alebo náletom), história záznamu, technik (PID). |
| **Operations – Flight log: Add multiple** | Hromadné zadanie letov: tabuľka (riadok = let), vloženie riadkov skopírovaných z Excelu, import zo súboru .xlsx podľa vzoru; kontrola ako pri jednom lete, varovanie pri dátume v budúcnosti a duplicitnom lete, uloženie všetkého naraz. |
| **Inspections** | Prehliadky podľa dátumu, hodín, špeciálne prehliadky, batérie a SAF / AWR; zostatok do termínu s farbami, tolerancie +/−, dvojité limity (hodiny aj kalendár), vykonanie tlačidlom Complete s históriou a upozornením na predčasné vykonanie. SAF / AWR: druhy správ AWR, SOF, ASAM, AMAM, AD, SB z číselníka. |
| **Components** | Výmeny komponentov a Hoist (cykly); nastavenie vybavenia HOIST / IAFTS / FRIESBAR (Installed / Not installed). |
| **Reports** | Formátované **hlásenia** na tlač / PDF (stav lietadla, prehľad za obdobie, plnenie prehliadok, stav flotily); Due list; **Forecast** termínov celej flotily na 30 / 60 / 90 dní podľa priemerného náletu. |
| **Schedules** | PMD (platnosť 7 dní vrátane času) / PMI / PMS, HIT, história ENG / APU. |
| **Records** | Kalibrácie, referencie, Journal, šablóna prehliadok, zoznam kódov (Code lists vrátane AWR types a Deferral categories). |
| **Administration** | Letecká technika (typy, verzie, pridanie, archivácia), používatelia a roly, audit log, Data transfer (export / import databázy cez Excel s kontrolou všetkých hárkov, import pôvodnej `.mdb` s kontrolou hodnôt; zoznam chýb sa dá uložiť do textového súboru), **Verify database** (kontrola integrity a schémy). |
| **Ďalšie** | Settings v záložkách, záznam chýb (fault log), export do CSV a PDF, tlač, návod (Guide / F1), slovenské a anglické UI, automatické odhlásenie po nečinnosti, zálohy, indikátor stavu databázy a zdieľaného disku, okná s meniteľnou veľkosťou, **tmavý režim** (Settings alebo tlačidlá slniečko / mesiac), oznámenie novšej verzie aplikácie na inom PC, **demo databáza** s fiktívnymi údajmi pre beta testerov, **šifrovanie databázy heslom** (zmena hesla, zobrazenie technického kľúča). |

Osoby (crew chief, technik, PID) sa vyberajú zo zoznamu používateľov (user name veľkými písmenami).

## Roly v aplikácii
`user` (údaje, lety, údržba, vykonanie prehliadky), `mtx_eng` (maintenance engineer; navyše vrátenie vykonania, interval a ručný termín prehliadky, Data transfer), `head_eng` a `admin` (rovnaké oprávnenia: letecká technika, používatelia, šablóna, audit).

## Prehľad zmien
| Verzia | Zmena |
|---|---|
| 0.21–0.23 | **Data transfer:** export celej databázy do Excelu, import späť s náhľadom zmien, import pôvodnej `.mdb` priamo v aplikácii. |
| 0.24 | **Fault log:** každá chyba sa zapíše do súboru (rotácia, bez PIN-ov a hesiel). |
| 0.25 | **Settings v záložkách.** |
| 0.26 | Súbory a nastavenia aplikácie v app data (predvolené umiestnenie). |
| 0.27–0.32 | **Synchronizácia databázy cez zdieľaný disk:** prevzatie novšej kópie pri štarte, indikátor dostupnosti share, automatické obnovenie z novšej kópie, zápis zmien na pozadí počas práce, bez zatvorenia okna. |
| 0.33 | Zakrytie kópií DB na zdieľanom disku; terminológia „letecká technika“. |
| 0.34 | Nová ikona aplikácie. |
| 0.35 | **Typy a verzie leteckej techniky** (šablóna prehliadok pre každú verziu). |
| 0.37–0.38 | Šablóna prehliadok v Records; **tolerancie** +/− položiek šablóny. |
| 0.39 | Prvé spustenie s výberom zdieľaného priečinka; PMS / PMI vo Fleet overview z prehliadok. |
| 0.40–0.41 | Podnety testera: priebežný nálet k dátumu vo Flight log, PMD s časom, interval prehliadok len pre inžinierov. |
| 0.42 | Vybavenie HOIST / IAFTS / FRIESBAR: Installed / Not installed (práce na nenamontovanom vybavení sú sivé). |
| 0.43 | **Dvojité limity** (hodiny aj kalendárny limit, platí skorší). |
| 0.44 | Prehliadka vykonaná každým letom (z Flight logu); názov „Interval“ v celom UI. |
| 0.45 | Ručný Next due a Edit template; opravy z bezpečnostného auditu (audit log len na pridávanie, kontrola integrity kópií, ochrana pred ZIP bombou v .xlsx, čistenie logov). |
| 0.46 | TGT1/2 a MARGIN1/2 vo Flight logu ako desatinné čísla. |
| 0.47–0.48 | **AMAM / ASAM** a stĺpec Type v SAF / AWR; druhy správ ako upraviteľný číselník (AWR types). Test úplnosti slovenského prekladu, upratanie repozitára. |
| 0.49 | **Verify database** – kontrola súboru, integrity, cudzích kľúčov, schémy, triggrov a admin účtu s uložením správy. |
| 0.50 | **Forecast** – termíny celej flotily na 30 / 60 / 90 dní podľa priemerného náletu (nastaviteľné obdobie), export CSV / PDF. |
| 0.51 | **Predčasné vykonanie (tolerance −):** upozornenie a potvrdenie pri vykonaní skôr než termín − tolerancia; v tolerancii sa ďalší termín počíta od pôvodného termínu. |
| 0.52 | **Stav prevádzkyschopnosti lietadla** (RED X, CIRCLED RED X, položky po termíne, neplatné PMD); PMD platí 7 dní vrátane času. |
| 0.53 | **MEL / odklady porúch:** kategórie s limitom v dňoch (A, B 3, C 10, D 120 – upraviteľné), termín dátumom a / alebo náletom; platný odklad = LIMITED, prekročený = UNSERVICEABLE. |
| 0.54 | Odklad v samostatnom okne (tlačidlo Defer); všetky okná s meniteľnou veľkosťou a maximalizáciou (okrem prihlásenia). |
| 0.55 | **AD / SB** ako druhy správ v SAF / AWR. |
| 0.56 | **PDF hlásenia** – stránka Reports so štyrmi hláseniami (stav lietadla, prehľad za obdobie, plnenie prehliadok, stav flotily). |
| 0.57 | **Hromadné zadanie letov** (Add multiple, vloženie z Excelu, import .xlsx a vzor). |
| 0.58 | **Kontrola aktualizácie** – oznámenie, že iný PC používa novšiu verziu aplikácie (cez kópiu na zdieľanom disku; nič sa nesťahuje). |
| 0.59–0.60 | **Tmavý režim** (Settings > Appearance; tlačidlá slniečko / mesiac v hlavnom a prihlasovacom okne). Tlač a PDF ostávajú svetlé. |
| 0.61 | Usporiadanie bočného panela (SAF / AWR v Inspections, Due list a Forecast v Reports), Installed / Not installed na stránke Hoist. |
| 0.62 | **Demo databáza pre beta testerov** – generátor fiktívnych údajov (10 lietadiel, lety, 50 záznamov údržby na lietadlo, výmeny komponentov, montáž / demontáž vybavenia, prehliadky, SAF / AWR, demo používatelia pre každú rolu), aby sa na testovanie nemusela posielať skutočná databáza. Refaktoring kódu bez zmeny správania: rozdelenie veľkých tried na menšie súbory, stav synchronizácie ako samostatný objekt (lepšia testovateľnosť), spoločné jadro zápisu a ovládania tabuliek. |
| 0.63–0.65 | **Šifrovanie databázy:** súbor databázy, zálohy a kópie na zdieľanom disku sú zašifrované (AES-256 s kontrolou integrity); počas práce je databáza v pamäti a ukladá sa priebežne; kľúč chránený na úrovni PC, okno na zadanie kľúča pri prvom spustení. |
| 0.66 | **Zmena kľúča databázy** (aj s novou kópiou na zdieľanom disku pre ostatné PC); nové usporiadanie prihlasovacieho okna. |
| 0.67 | **Heslo databázy** namiesto dlhého technického kľúča (min. 8 znakov, aspoň jedno písmeno, číslica a špeciálny znak; podmienky sa vyhodnocujú priamo v okne). Import z Excelu kontroluje všetky hárky naraz a uvádza nájdenú chybnú hodnotu; náhľad importu sa dá uložiť do textového súboru. Import pôvodnej `.mdb` kontroluje číselné hodnoty a priraďuje stĺpce podľa názvov (aj pri inom poradí stĺpcov v tabuľkách). |

## Plán ďalšej práce
Šifrovanie databázy heslom je dokončené a overené (0.63–0.67). Ďalšie funkcie podľa podnetov testerov.

Návrh bez implementácie: prílohy k záznamom (sken protokolu, foto poruchy, PDF). Odložené: životnosť komponentov (LLP / TBO / TSN / CSN), upozornenia pri štarte.

## Známe obmedzenia
- Exe nie je podpísané (certifikát zatiaľ nie je).
- DPI „system aware“ – pri presune okna medzi monitormi s rôznym DPI sa neprepočíta.
- Heslo databázy sa neukladá – bez neho (alebo bez technického kľúča z PC, ktoré databázu už otvára) sa databáza na novom PC neotvorí; treba ho mať bezpečne zapísané.
- Súčasná práca viacerých klientov nie je chránená zámkom, len upozornením a automatickou synchronizáciou.
