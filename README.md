# Maintenance Logbook

Náhrada pôvodnej aplikácie (VB.NET WinForms + MS Access `.mdb`) na vedenie údržbovej dokumentácie leteckej techniky.
Letecká technika nie je v kóde, je v databáze: pridáva, archivuje a maže sa v aplikácii.

> Tento verejný repozitár obsahuje len popis projektu (README) a licenciu. Zdrojové kódy, testy a interná dokumentácia sú v súkromnom repozitári.

## Stav projektu (9. 12. 2026)
- **Aktuálna verzia 0.54.4** (build a testy potvrdené).
- **Platforma:** jeden súbor `MaintenanceLogbook.exe`, .NET Framework 4.8 x64, WinForms, SQLite zo System32 (`winsqlite3.dll`), bez knižníc tretích strán a bez sieťovej komunikácie (okrem zdieľaného disku).
- **Databáza je lokálna** (per účet Windows, WAL); kópia sa synchronizuje cez zdieľaný disk medzi 2–3 PC (prevzatie novšej kópie, zápis počas práce na pozadí, konflikt sa uloží bokom). Databáza priamo na sieťovom disku sa nepoužíva.
- **Bezpečnosť:** audit log len na pridávanie, oprávnenia kontrolované aj v dátovej vrstve, kópie DB na share zakryté, ochrana databázy v pokoji organizačne (celodiskové šifrovanie, práva NTFS). Podpis exe je odložený (chýba certifikát).
- Pôvodná Python verzia bola ukončená a z repozitára odstránená (0.48.4).

## Funkcie aplikácie (stručne)
| Časť | Čo robí |
|---|---|
| **Fleet overview** | Prehľad všetkej leteckej techniky: trupové číslo, sériové číslo (SN), typ a verzia, **stav prevádzkyschopnosti** (SERVICEABLE / LIMITED / UNSERVICEABLE), nálet, zvyšok do PMS a PMI, Next PMD, vybavenie (Installed / Not installed), crew chief; farebné upozornenie na blížiace sa termíny. Dôvody stavu ukazuje okno Aircraft info. |
| **Operations – Flight log** | Denník letov: dátum, počet letov, nálet, priebežný súčet letov a náletu, štarty a hodiny APU, pristátia, štarty motorov, TGT / MARGIN ako čísla, technik. |
| **Operations – Maintenance records** | Záznamy porúch a údržby, uzavretie poruchy (Close fault), **odklad poruchy podľa MEL** (Defer – kategória, termín dátumom a / alebo náletom), história záznamu, technik (PID). |
| **Inspections** | Prehliadky podľa dátumu, hodín, špeciálne prehliadky, batérie a Due list; zostatok do termínu s farbami, tolerancie +/−, dvojité limity (hodiny aj kalendár), vykonanie tlačidlom Complete s históriou a upozornením na predčasné vykonanie; **Forecast** termínov celej flotily na 30 / 60 / 90 dní podľa priemerného náletu. |
| **Components** | Výmeny komponentov a Hoist (cykly). |
| **Schedules** | PMD (platnosť 7 dní vrátane času) / PMI / PMS, HIT, história ENG / APU. |
| **Records** | Kalibrácie, referencie, SAF / AWR (druhy správ AWR, SOF, ASAM, AMAM z číselníka), Journal, šablóna prehliadok, zoznam kódov (Code lists vrátane AWR types a Deferral categories). |
| **Administration** | Letecká technika (typy, verzie, pridanie, archivácia), používatelia a roly, audit log, Data transfer (export / import databázy cez Excel, import pôvodnej `.mdb`), **Verify database** (kontrola integrity a schémy). |
| **Ďalšie** | Settings v záložkách, záznam chýb (fault log), export do CSV a PDF, tlač, návod (Guide / F1), slovenské a anglické UI, automatické odhlásenie po nečinnosti, zálohy, indikátor stavu databázy a zdieľaného disku, okná s meniteľnou veľkosťou. |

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

## Plán ďalšej práce
1. Životnosť komponentov (LLP / TBO / TSN / CSN).
2. AD/SB ako druhy správ v SAF / AWR (rovnaká kategória ako SOF, ASAM, AMAM).
3. PDF reporty (formátované zostavy), upozornenia pri štarte, hromadné zadanie letov.
4. Kontrola aktualizácie exe, tmavý režim.
5. Refaktoring kódu (rozdelenie veľkých tried, jednotná generická tabuľka).

Návrh bez implementácie: prílohy k záznamom (sken protokolu, foto poruchy, PDF).

## Známe obmedzenia
- Exe nie je podpísané (certifikát zatiaľ nie je).
- DPI „system aware“ – pri presune okna medzi monitormi s rôznym DPI sa neprepočíta.
- Databáza nie je šifrovaná (chráni ju celodiskové šifrovanie a práva NTFS).
- Súčasná práca viacerých klientov nie je chránená zámkom, len upozornením a automatickou synchronizáciou.
