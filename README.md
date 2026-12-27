# Maintenance Logbook

Náhrada pôvodnej aplikácie (VB.NET WinForms + MS Access `.mdb`) na vedenie údržbovej dokumentácie leteckej techniky.
Letecká technika nie je v kóde, je v databáze: pridáva, archivuje a maže sa v aplikácii.

> Tento verejný repozitár obsahuje len popis projektu (README), zoznam testov pre beta testerov (BETA_TESTY) a licenciu. Zdrojové kódy, testy a interná dokumentácia sú v súkromnom repozitári.

## Stav projektu (27. 12. 2026)
- **Aktuálna verzia 0.212.3** (build a testy potvrdené).
- **Upozornenie:** verzie 0.178 až 0.181, 0.186 až 0.188, 0.201 až 0.203, 0.209 a 0.212 menia schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.
- **Platforma:** jeden súbor `MaintenanceLogbook.exe`, .NET Framework 4.8 x64, WinForms, SQLite zo System32 (`winsqlite3.dll`), bez knižníc tretích strán a bez sieťovej komunikácie (okrem zdieľaného disku).
- **Databáza je lokálna** (per účet Windows, WAL); kópia sa synchronizuje cez zdieľaný disk medzi 2–3 PC (prevzatie novšej kópie, zápis počas práce na pozadí, konflikt sa uloží bokom). Databáza priamo na sieťovom disku sa nepoužíva.
- **Bezpečnosť:** databáza je **šifrovaná** (AES-256 s kontrolou integrity; súbor na disku aj kópie na share a zálohy, počas práce sa databáza drží v pamäti), prístup chráni **heslo databázy** a **heslo používateľa**, audit log len na pridávanie s hash-reťazcom (kontroluje ho Verify database), oprávnenia kontrolované aj v dátovej vrstve. Podpis exe je odložený (chýba certifikát).
- Pôvodná Python verzia bola ukončená a z repozitára odstránená (0.48.4).

## Funkcie aplikácie (stručne)
| Časť | Čo robí |
|---|---|
| **Fleet overview** | Prehľad všetkej leteckej techniky: trupové číslo, sériové číslo (SN), typ a verzia, **stav prevádzkyschopnosti** (SERVICEABLE / LIMITED / UNSERVICEABLE), nálet, zvyšok do PMS a PMI, Next PMD, vybavenie (Installed / Not installed), crew chief; farebné upozornenie na blížiace sa termíny. **Súhrnné dlaždice** SERVICEABLE / LIMITED / UNSERVICEABLE / OVERDUE s počtami fungujú ako filter tabuľky. Dôvody stavu ukazuje okno Aircraft info a tooltip v stĺpci Serviceability. |
| **Operations – Flight log** | Denník letov: dátum, počet letov, nálet, priebežný súčet letov a náletu, štarty a hodiny APU, pristátia, štarty motorov, TGT / MARGIN ako čísla, technik. |
| **Operations – Maintenance records** | Záznamy porúch a údržby, uzavretie poruchy (Close fault), **odklad poruchy podľa MEL** (Defer – kategória, termín dátumom a / alebo náletom), história záznamu, technik (PID). Porucha má nepovinný názov (**Fault title**), vzor sa do novej poruchy vkladá tlačidlom **Use Template**. Tlačidlo **Print 781A** vytlačí vybranú poruchu na formulár AFTO FORM 781A, **Print open 781A** všetky otvorené poruchy lietadla. Vykonané plánované prehliadky sa tu zapisujú ako uzavreté záznamy (filter All records / Faults / Planned inspections); dvojklik na uzavretý záznam otvorí okno **Record info** len na čítanie. |
| **Operations – Flight log: Add multiple** | Hromadné zadanie letov: tabuľka (riadok = let), vloženie riadkov skopírovaných z Excelu, import zo súboru .xlsx podľa vzoru; kontrola ako pri jednom lete, varovanie pri dátume v budúcnosti a duplicitnom lete, uloženie všetkého naraz. |
| **Inspections** | **Planned inspections** – jedna tabuľka plánovaných prác (podľa hodín, podľa dní aj kombinované – Combi) s filtrom typu, zostatok do termínu v jednom stĺpci s farbami, tolerancie +/−, dvojité limity (hodiny aj kalendár), vykonanie tlačidlom Complete s históriou a upozornením na predčasné vykonanie, **hromadné vykonanie** viacerých prác (Complete multiple), Technician 1 / 2, tlačidlo **History** so všetkými vykonanými prehliadkami lietadla. **PMD / PMS / PMI** (opis nižšie). **Service bulletins** (Bulletiny; SOF, ASAM, AMAM, AD, SB, TCTO, AWR) – správy vytvorené zo šablóny pre každé lietadlo zvlášť, filter Open / Closed / All, vykonané správy ostávajú v zozname ako história. Otvorená správa po termíne alebo po vyčerpaní limitu hodín robí lietadlo neprevádzkyschopným. |
| **Components** | Výmeny komponentov: dátum montáže, nálet komponentu (rastie s letmi od montáže, nový komponent má 0), **termín výmeny v dňoch aj v hodinách** (platí, čo nastane skôr), zostatok, Next date a Rem. days; NSN a P/N sa dajú vybrať z katalógu NSN. Hoist (cykly). Tlačidlá **Install** (montáž) a **Remove from aircraft** (demontáž; aj pri batériách a vybavení HOIST / IAFTS / FRIESBAR) presúvajú diely medzi lietadlom a skladom; nový diel sa pridáva tlačidlom **Create new**; názov (Item name) a S/N sú povinné, prázdny názov sa doplní z NSN. S/N je jedinečné v rámci NSN (vybavenie: medzi vybavením); S/N bez NSN sa uloží s upozornením. Hoist: v prehľade vybavenia hore je aj aktuálny počet udalostí. Tlačidlo **Component info** (aj dvojklik na riadok) otvorí okno dielu s jeho údajmi a históriou pohybov; **Aircraft history** ukazuje montáže a demontáže na lietadle. Komponent môže mať **stav RED X** (neprevádzkyschopný) s dátumom zmeny – nastavuje sa pri Remove from aircraft, Install alebo v sklade. Tlačidlo **Replace** vymení komponent za nový kus (nové S/N, dátum výroby, dátum montáže, nálet; názov, NSN, P/N a termíny výmeny sa preberú zo starého) a starý ide do skladu so stavom RED X. Karta **Batteries** je v tejto skupine a funguje rovnako (Install, Replace, Remove from aircraft). Karta **Engine** obsahuje HIT a ENG / APU history. Karta **Engine > Engines**: motor je samostatný diel s jedinečným S/N (pozícia 1 / 2 alebo sklad), hodiny, pristátia a štarty sa počítajú od montáže; Install, Replace, Remove from aircraft a History. |
| **Store** | Každá organizácia má **vlastný sklad**; zo skladov nadriadených organizácií sa dá montovať, susedné nie je vidieť. **Transfer** presunie jednu alebo viac položiek do iného skladu, diel môže mať typ lietadla. **Component list** (Item name, S/N, NSN s výberom z katalógu, P/N, Component hours, termíny výmeny, In store since, Removed from, Last installed, Last removed), tlačidlá **Create new** a **Delete (scrap)**, tlačidlá **Component info**, **Store history** (každý pohyb do skladu a zo skladu s dátumom, dielom a lietadlom; filter podľa NSN a názvu ukazuje aj počet položiek, ktoré sú teraz v sklade) a **Store overview** (počty, sumy, pohyby), stĺpce **Status code** a **Status since** (neprevádzkyschopný diel je červený) a **Tool list** s kartami Tools a Calibration (kalibrácie sú tu; nástroj sa tlačidlami Send to calibration / Return to tool list presúva medzi kartami; upozornenie na nezmyselné alebo chýbajúce dátumy kalibrácie). |
| **Reports** (SK Zoznamy) | Formátované **hlásenia** na tlač / PDF / Excel (stav lietadla, prehľad za obdobie, plnenie prehliadok, stav flotily), vyberajú sa v tabuľke s názvom a vysvetlením; Due list vybraného lietadla alebo celej flotily, dvojklik otvorí prácu na jej karte; **Forecast** termínov celej flotily na 30 / 60 / 90 dní podľa priemerného náletu; **Work orders** – zoznam všetkých čísel WO No. s filtrami a otvorením práce. Formuláre **AFTO FORM 781A** (poruchy lietadla) a **AFTO FORM 781K** (prehliadky, motory, termíny, odložené poruchy a bulletiny) a **AFTO FORM 781, 781H a 781J** (nálet, pristátia a motory za obdobie) na tlač a do PDF. |
| **Operations – Maintenance calendar** | Grafický **kalendár údržby** celej flotily (časová os po dňoch alebo týždňoch, horizont 30 / 60 / 90 / 180 dní): termín každej prehliadky, batérie a komponentu ako značka (odhad z priemerného náletu je šrafovaný), položky po termíne červené; lietadlá sa dajú zbaliť, filter All aircraft / Selected aircraft (predvolene Selected aircraft, mení sa v Settings > General). **Plánovanie:** plánovaný dátum a trvanie práce ťahaním myšou alebo v okne Plan (termín sa nikdy nemení), upozornenie na plán po termíne + tolerancia, plánovanie viacerých prác naraz (Plan together with), pás „lietadlo v údržbe“; vykonanie prehliadky plán zruší. Plánovať môžu mtx_eng, head_eng a admin; plánovaný dátum je aj v tabuľkách prehliadok, batérií a komponentov. |
| **Inspections – PMD / PMS / PMI** | PMD (povinný čas, platnosť 7 dní vrátane času, dvaja technici); **PMS / PMI** sa počítajú zo šablóny prehliadok: hore práce daného druhu so zostatkom a farbami, dole história vykonaní, tlačidlo Perform PMS / Perform PMI (PMI pokrýva PMS a PMD). |
| **Templates** | Vzory prác (Work template): v novej poruche tlačidlo Save as template, pri ďalšej poruche výber vzoru v poli Template. **NSN list** (od 0.105 v skupine Records pod Code lists; NSN vľavo 2/3, P/N varianty vpravo 1/3) – katalóg dielov spoločný pre celú flotilu (NSN, VČM, P/N, CAGE, výrobca, názov dielu, životnosť / interval; jedno NSN môže mať viac variantov P/N + CAGE, vyhľadávanie, import a export). Šablóna prehliadok (pre každú verziu leteckej techniky) a šablóna bulletinov (druh správy, číslo, evidenčné číslo, popis, dátum prijatia a termín; správa sa pridá naraz); položka platí pre všetky lietadlá verzie alebo **len pre vybrané lietadlá**; tlačidlo „Aktualizovať na lietadlách“. |
| **Records** | Referencie, Journal (zoznam poznámok s časom a autorom), NSN list, zoznam kódov (Code lists vrátane AWR types, Deferral categories, Counters a Inspection kinds). |
| **Administration** | Letecká technika (typy, verzie, pridanie, archivácia), **strom organizácií** (Organisations), používatelia, **roly a oprávnenia** (Roles), audit log, Data transfer (export / import databázy cez Excel s kontrolou všetkých hárkov, export / import kópie súboru databázy, import pôvodnej `.mdb` s kontrolou hodnôt, export / import šablóny plánovaných prác a prázdny vzor na nahrávanie nových prác; export / import katalógu NSN a prázdny vzor; zoznam chýb sa dá uložiť do textového súboru), **Verify database** (kontrola integrity, schémy, hash-reťazca audit logu a duplicitných S/N). |
| **Ďalšie** | **Work Order No. (WO No.)** – každá práca (porucha, prehliadka, práca hoistu, komponent, batéria, bulletin, PMD) má jedinečné 7-miestne číslo, ktoré prideľuje aplikácia. **Globálne hľadanie (Ctrl+K)** v lietadlách, záznamoch, sklade, náradí, NSN, Journal, referenciách, šablónach a letoch s poznámkou, aj podľa WO No. alebo jeho časti, Settings v záložkách, záznam chýb (fault log), export do Excelu (.xlsx) a PDF, tlač (široké tabuľky sa prispôsobia strane), okno s termínmi všetkých lietadiel po prihlásení (dá sa vypnúť), návod (Guide / F1), slovenské a anglické UI, automatické odhlásenie po nečinnosti, **toast hlásenia** vpravo dole, zálohy, indikátor stavu databázy a zdieľaného disku, okná s meniteľnou veľkosťou, **limity textových polí**, **tmavý režim** (Settings alebo tlačidlá slniečko / mesiac), oznámenie novšej verzie aplikácie na inom PC, **demo databáza** s fiktívnymi údajmi pre beta testerov, **šifrovanie databázy heslom** (zmena hesla, zobrazenie technického kľúča, zmazanie kľúča na PC). |

Osoby (crew chief, technik, PID) sa vyberajú zo zoznamu používateľov (user name veľkými písmenami).

## Prihlásenie
- Prihlasuje sa menom (**user name**, vždy veľkými písmenami) a **heslom** (Password; veľké a malé písmená sa rozlišujú).
- Heslo musí mať aspoň 6 znakov, aspoň jedno písmeno a jednu číslicu a nesmie byť rovnaké ako user name.
- Nový používateľ a používateľ po **Reset password** dostane **dočasné náhodné heslo**, ktoré administrátor uvidí raz a odovzdá mu ho; pri prvom prihlásení si musí nastaviť nové heslo (od 0.91).
- Používatelia po aktualizácii na verziu 0.90 (aj po importe pôvodnej `.mdb`) sa prvýkrát prihlásia **heslom rovnakým ako user name** a hneď potom si musia nastaviť nové heslo.
- Pred zobrazením technického kľúča a zmenou hesla databázy aplikácia znova overí heslo administrátora.
- Demo databáza (fiktívne údaje, postup nižšie): účty `ADMIN`, `HEADENG`, `MTXENG`, `TECH`, `HEADENG2`, `MTXENG2`, `TECH2`, prvé heslo = user name.

## Demo databáza (beta testovanie)
Demo databáza obsahuje len **fiktívne údaje** (20 lietadiel 9001–9020, lety za 36 mesiacov, 100 záznamov údržby na lietadlo, výmeny komponentov, montáž a demontáž so Store a jeho históriou, prehliadky, bulletiny, katalóg NSN, vzory prác, kalibrácie, referencie, demo používatelia pre každú rolu; v tabuľkách s údajmi je najmenej 20 riadkov). Lietadlá dvoch typov sú v dvoch krídlach so štyrmi letkami, každá organizácia má vlastný sklad. Časť položiek je po termíne alebo tesne pred ním, lietadlá 9005, 9010, 9015 a 9020 sú bez problémov. Termíny platia ku dňu vytvorenia, preto si databázu pred testovaním vytvorte nanovo. Vytvoríte si ju sami z aplikácie:

1. Otvorte príkazový riadok (`cmd`) v priečinku s `MaintenanceLogbook.exe`.
2. Spustite príkaz (cesta je ľubovoľná, existujúci súbor sa nikdy neprepíše):
   ```
   MaintenanceLogbook.exe --make-demo-db demo\logbook.db
   ```
   Po vytvorení sa zobrazí okno s počtom lietadiel, letov a záznamov a so zoznamom demo účtov.
3. Ak aplikáciu na PC ešte nemáte spustenú, skopírujte vytvorený `logbook.db` do `%APPDATA%\MaintenanceLogbook\database\` (priečinok vytvorte, ak neexistuje). Ak tam už databáza je, najprv ju presuňte inam – súbor sa nahrádza celý.
4. Spustite `MaintenanceLogbook.exe`. Demo databáza nie je šifrovaná: aplikácia si pri prvom spustení vyžiada **heslo databázy** (aspoň 8 znakov, písmeno, číslica a špeciálny znak), zadajte ho dvakrát a uložte – databáza sa zašifruje.
5. Prihláste sa demo účtom: user name podľa tabuľky, heslo = rovnaký text ako user name. Potom si nastavíte vlastné heslo.

| Účet | Rola | Organizácia | Vidí |
|---|---|---|---|
| `ADMIN` | admin | DEMO (hlavná) | všetko |
| `HEADENG` | head_eng | WING-A | lietadlá 9001–9010 |
| `MTXENG` | mtx_eng | SQN-1 | lietadlá letky SQN-1 |
| `TECH` | user | SQN-2 | lietadlá letky SQN-2 |
| `HEADENG2` | head_eng | WING-B | lietadlá 9011–9020 |
| `MTXENG2` | mtx_eng | SQN-3 | lietadlá letky SQN-3 |
| `TECH2` | user | SQN-4 | lietadlá letky SQN-4 |

Prihlásenie s heslom = user name platí od verzie 0.90; demo databáza vytvorená staršou verziou sa pri otvorení vo verzii 0.90 prevedie automaticky.

## Roly v aplikácii
Roly a ich oprávnenia sú uložené v databáze a spravuje ich administrátor v Administration > Roles: pre každú obrazovku View / Add / Edit / Delete a osobitné akcie (napr. vrátenie vykonania, Data transfer). Používateľ má jednu rolu.
- `admin` – systémová rola, jediná administrátorská; má vždy všetky oprávnenia. Rolu admin môže prideliť, odobrať alebo zmeniť len admin (tvrdo blokované) a vždy musí ostať aspoň jeden aktívny admin.
- Predvolené upraviteľné roly: `user` (údaje, lety, údržba, vykonanie prehliadky), `mtx_eng` (maintenance engineer; navyše vrátenie vykonania, interval a ručný termín prehliadky, Data transfer), `head_eng` (navyše letecká technika, používatelia, šablóna). Administrátor môže pridať vlastné roly (aj kópiou existujúcej).
- Zmena oprávnení sa prejaví bez odhlásenia (po prevzatí novšej kópie databázy).
- **Organizácie:** rola určuje, čo smie používateľ robiť, organizácia určuje kde. Každý vidí lietadlá a používateľov svojej organizácie a podriadených, admin a používatelia hlavnej organizácie všetko. Šablóny mení len organizácia s voľbou **Can change templates**, export a import celej databázy robí len ten, kto vidí všetko. Organizácie sú filter v aplikácii, nie ochrana údajov.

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
| 0.51 | **Predčasné vykonanie (tolerance −):** upozornenie a potvrdenie pri vykonaní skôr než termín − tolerancia; od 0.134 sa ďalší termín počíta vždy od skutočného vykonania (aj v tolerancii). |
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
| 0.68 | Podnety testera: zmrazený stĺpec trupového čísla vo Fleet overview, výraznejšie označená platná hodnota Hoist events, stránka SAF / AWR premenovaná na SOF / AMAM / ASAM. |
| 0.69 | **PMD:** zrušený stĺpec „PMD Next date“, čas je povinný, stĺpce Technician 1 / Technician 2, výber technika v okne Add, oznam s vypočítanou platnosťou (Valid until). |
| 0.70–0.71 | **Planned inspections:** tabuľky prehliadok podľa dátumu a podľa hodín zlúčené do jednej tabuľky s filtrom (All / Hours / Days / Combi), usporiadanie podľa karty Rem.Pot (jeden riadok = jeden limit, zostatok v jednom stĺpci). |
| 0.72 | Nový oddiel **Templates** (šablóna prehliadok presunutá z Records, šablóna SOF / AMAM / ASAM, šablóna prác). |
| 0.73–0.75 | **SOF / AMAM / ASAM zo šablóny:** správa s termínom sa pridá všetkým lietadlám verzie naraz, na karte SOF / AMAM / ASAM sa vedie pre každé lietadlo zvlášť (Open / Closed / All, Complete, Reopen), vykonané ostávajú ako história; stĺpce Druh správy, Č. prehl., Ev. číslo, Popis, Prijaté, Splatné dňa, Vykonal. |
| 0.76–0.77 | **Data transfer:** export a import šablóny plánovaných prác, prázdny vzor na nahrávanie nových prác. |
| 0.78 | Funkcie Data transfer premenované (EXPORT_DB_XLSX, IMPORT_DB_XLSX, IMPORT_MDB_DB, EXPORT_PLAN_TEMPLATE, IMPORT_PLAN_TEMPLATE, …); nové **EXPORT_DB** a **IMPORT_DB** (kópia súboru databázy); tlačidlo Reopen na karte SOF / AMAM / ASAM. |
| 0.79 | **Správy a prevádzkyschopnosť:** otvorená správa SOF / AMAM / ASAM / TCTO (aj AD, SB, AWR) po termíne alebo s vyčerpaným limitom hodín (lietové hodiny od dátumu prijatia; termín, limit alebo oboje – platí, čo nastane skôr) robí lietadlo neprevádzkyschopným, kým sa nevykoná. Nový druh správy TCTO; stĺpce Hours limit a Hours left. |
| 0.80 | **Work template:** vzory záznamov údržby – tlačidlo Save as template v dialógoch novej poruchy, úpravy a uzavretia poruchy, výber vzoru (Template) pri novej poruche, správa vzorov v Templates > Work template; výbery kódov v dialógoch zobrazujú aj význam kódu. |
| 0.81 | Staré správy SOF / AMAM / ASAM bez lietadla sa presunuli do šablóny ako neaktívne položky (používatelia si ich aktivujú); import šablóny plánovaných prác sa najprv celý skontroluje a zapíše sa naraz (všetko alebo nič); opravené názvy v hláseniach. |
| 0.82 | Pravidlo „admin chráni admin“: rolu admin môže prideliť alebo zmeniť len admin (tvrdo blokované aj pri importe). |
| 0.83–0.84 | **Roly a oprávnenia v databáze**, nová obrazovka **Administration > Roles** (pridanie, úprava, kópia a odstránenie roly, oprávnenia na obrazovky a osobitné akcie); skupina Administration presunutá na koniec bočného zoznamu. |
| 0.85 | Tlačidlá Add / Edit / Remove a ďalšie zapisovacie akcie sa riadia oprávnením roly na danej obrazovke (bez oprávnenia sa tlačidlo nezobrazí). |
| 0.86 | Administrátorská rola je len jedna – `admin`. |
| 0.87 | Zmena oprávnení roly sa prejaví bez odhlásenia (bočný zoznam a obrazovky sa obnovia). |
| 0.88–0.89 | **Toast hlásenia** vpravo dole: Information (zelené, 5 s), Warning (žlté, 8 s), Error (červené, do zatvorenia); po uložení súboru toast s tlačidlom Open file namiesto informačného okna. Otázky a chyby zastavujúce akciu ostávajú ako okná. |
| 0.90 | **Heslo namiesto PIN-u:** aspoň 6 znakov, písmeno aj číslica, iné ako user name; reset hesla = prvé prihlásenie heslom rovnakým ako user name a povinná zmena; user name sa píše a ukladá veľkými písmenami. Po aktualizácii (aj po importe pôvodnej `.mdb`) majú všetci používatelia resetované heslo. |
| 0.90.6–0.91 | Opravy z bezpečnostného auditu kódu: zo zdieľaného disku sa pri šifrovanej databáze prijme len šifrovaná kópia so správnym kľúčom; **dočasné náhodné heslo** pre nového používateľa a po Reset password (administrátor ho uvidí raz); opätovné overenie hesla pred zobrazením kľúča a zmenou hesla databázy. |
| 0.92–0.93 | Oprávnenia na obrazovky (Add / Edit / Remove) kontrolované aj v dátovej vrstve, nielen skrytím tlačidiel; **ochrana proti vráteniu staršej kópie databázy** na zdieľaný disk (staršia kópia sa neprevezme a aktuálna sa zapíše znova); ak sa oprávnenia nedajú načítať, prístup má len admin; najmenšia veľkosť okien podľa veľkosti písma. |
| 0.94 | Uzavretie staršieho auditu kódu: **audit log ukladá pôvodnú aj novú hodnotu** (pri odstránení obsah záznamu) a zobrazuje **miestny čas**; záznamy archivovaného lietadla sa nedajú meniť; Journal pri otvorení nič nezapisuje; opravené prihlásenie používateľov s diakritikou v mene po aktualizácii na 0.90; vnútorné rozdelenie importu `.mdb` na menšie časti. |
| 0.95–0.97 | **NSN list** (Templates): katalóg NSN – NSN (13 číslic, zápis aj bez pomlčiek), VČM, názov dielu (najviac 400 znakov), životnosť / interval a **varianty P/N + CAGE + výrobca** (jedno NSN môže mať viac variantov; CAGE = 5 písmen alebo číslic); vyhľadávacie pole (aj podľa NSN bez pomlčiek, CAGE alebo P/N); v dialógoch Batteries a Component changes tlačidlo **Select...** na výber NSN (a P/N) z katalógu. |
| 0.98 | **Import a export katalógu NSN:** funkcie EXPORT_NSN, EXPORT_NSN_BLANK a IMPORT_NSN v Data transfer a tlačidlá Import / Export na karte NSN list; import najprv celý súbor skontroluje, nové NSN pridá, existujúce prepíše vyplnenými bunkami a nové P/N + CAGE pridá ako varianty (nič nemaže, zápis všetko alebo nič). |
| 0.99 | Podnety testera: **Show password** vo všetkých oknách s heslom, **Change password** v bočnom paneli, „Working offline“ pri nedostupnom share, v poruche **Technician 1 / 2**, výbery osôb ako „Priezvisko, Meno“, Journal ako zoznam poznámok (New note), **Date of manufacture** lietadla (od neho sa počítajú termíny nových lietadiel), uvoľnenie zámku po zatvorení prihlásenia. |
| 0.100 | Limity textových polí; povinné polia majú názov tučný a podčiarknutý (bez hviezdičky). |
| 0.101 | Správy v dialógoch len ako **toast** vpravo dole (nad dialógom). |
| 0.102–0.103 | Data transfer: **RECALC_AIRCRAFT** – prepočet plánovaných prác na všetkých lietadlách (doplnenie položiek zo šablóny, základných dátumov a Aircraft Hours). |
| 0.104 | Stavový riadok ukazuje len problémy v jednom indikátore; prihlasovacie okno „Local database: OK“; varovanie, ak sa počet letov a pristátí líši; stĺpce „Termín (nálet)“ / „Termín (dátum)“; príručka SK / EN prekontrolovaná. |
| 0.105 | **NSN list** v skupine Records, NSN vľavo a P/N vpravo; **Add NSN** s aspoň jedným P/N v jednom okne; výber NSN (Select…) s poľom Filter a jedným zoznamom. |
| 0.106–0.107 | **Výmeny komponentov:** dátum montáže, nálet komponentu (nový = 0, ručne meniteľný, rastie s letmi od montáže), zostatok = termín výmeny v hodinách − nálet; **dva termíny výmeny [dni] a [hodiny]** (dni od dátumu montáže, platí skorší), stĺpce Next date a Rem. days. |
| 0.108 | **Batérie** s modelom komponentu (rovnaké stĺpce + Remark, staré batérie sa prevedú); nová skupina **Store** (Component list, Tool list). |
| 0.109 | **Montáž a demontáž cez Store:** tlačidlá Mount / Dismount pri výmenách komponentov, batériách a vybavení (HOIST, IAFTS, FRIESBAR; hoist si so skladom nesie počet udalostí); odňatý diel ide do Store > Component list s náletom k dátumu demontáže, termínmi výmeny a lietadlom, z ktorého pochádza; montáž zo skladu vezme prázdne polia z položky skladu. Tlačidlo Installed / Not installed je nahradené. |
| 0.110 | Store > Component list: výber NSN (Select…) doplní názov a P/N, hlavička Item name, povinné S/N a názov, predvolený nálet 0. |
| 0.111 | **História skladu** (Store > History s filtrom: pohyby do skladu a zo skladu vrátane lietadla), diel si pamätá poslednú montáž a demontáž, v Component changes a Batteries povinný názov a S/N (názov sa dopĺňa z NSN), tlačidlo **Create new** v okne Mount (nový diel priamo do skladu). |
| 0.112 | **Väčšia demo databáza:** 20 lietadiel, lety za 36 mesiacov, 100 záznamov údržby na lietadlo a hodnoty v každej tabuľke (NSN, vzory prác, kalibrácie, referencie, Journal, batérie, HIT, PMS, PMI, Store a jeho história). |
| 0.113 | Oprava náletu komponentu pri demontáži a montáži v ten istý deň (nálet sa počíta od náletu lietadla pri montáži). |
| 0.114 | Otvorené správy SOF / AMAM / ASAM v Due list a stĺpec Open messages vo Fleet overview; tlačidlo History pri komponentoch a batériách (história s tlačou). |
| 0.115–0.118 | **Hoist:** plánované práce hoistu na stránke Hoist (rovnaké stĺpce ako Planned inspections, filter vrátane Cycles), prehľad vybavenia lietadla (HOIST, IAFTS, FRIESBAR so S/N); práce idú s vybavením do skladu a späť na lietadlo (FH práce si zachovajú zostávajúci potenciál). Každé okno sa otvára v strede obrazovky. |
| 0.119–0.120 | Okno demontáže: názov, S/N a NSN ako informácia, Technician (predvolene prihlásený), nálet komponentu sa počíta živo so vzorcom; **Close fault** v novej poruche; tooltips v poliach; tlačidlá **New fault**, **Add flight**, **Add multiple flights**; terminológia **Install / Remove from aircraft**. |
| 0.121 | Tolerancia v jednom stĺpci **Tolerance -/+** (napr. -2/+5); Remove v Special inspections; výber položky skladu v okne Install tlačidlom (okno skladu s filtrom); **S/N musia byť jedinečné** (hláška „S/N already exists“). |
| 0.122 | Tlačidlá mazania sa volajú **Delete**; okno Install (Select item, N/A pri prázdnych údajoch); **Create new** pri komponentoch, batériách a v sklade, **Delete (scrap)** v sklade; NSN list a Roles v pomere 2/3 : 1/3 (Add / Edit / Delete NSN a P/N); **S/N jedinečné v rámci NSN** (hoist a ostatné vybavenie samostatne, S/N bez NSN sa uloží s upozornením); kontrola duplicitných S/N vo Verify database; veľkosť databázy v MB v Audit logu; Settings > Security: **Delete** (zmazanie kľúča na PC) a **New db password** (zmena hesla databázy). |
| 0.123 | Hoist: v prehľade vybavenia hore sa zobrazuje aj aktuálny počet udalostí hoistu. |
| 0.124 | **Demo databáza priamo v aplikácii** (Settings > Security > Create demo db, aj pri prvom spustení); tlačidlo Delete key v Settings > Security; oprava New db password. |
| 0.125 | S/N „temporary“ pre agregát bez sériového čísla (nepovažuje sa za duplicitu); **PMD / PMS / PMI presunuté do Operations**; Inspection template s filtrom a zmrazeným názvom. |
| 0.128 | **Počítadlá** (Code lists > Counters: hours, day, month, year, year360 a vlastné) a **Inspection kinds** (PMD, PMS, PMI + vlastné, PMI pokrýva PMS a PMD); interval položky šablóny sa zadáva v jednotke počítadla. |
| 0.129 | **PMS / PMI zo šablóny:** karty PMS a PMI ukazujú práce zo šablóny prehliadok a históriu vykonaní; tlačidlá Perform PMS / Perform PMI. |
| 0.130 | Inspection Record Number v dialógu Complete; v Perform PMS / PMI Technician 1 / 2 a Remark; história s technikmi. |
| 0.131 | **Dvojklik na prácu PMS / PMI a na riadok PMD = Perform**; farby riadkov bez prekrytia výberom; nové poradie a zmrazené stĺpce v Planned / Special inspections, SOF / AMAM / ASAM a Batteries; **kalibrácie presunuté do Store > Tool list** (Send to calibration / Return to tool list); Journal so všetkými poznámkami; stĺpec System v Counters; karta Engine (zatiaľ prázdna). |
| 0.132 | **Dvojklik na riadok = vykonanie, nie úprava:** Close fault (Maintenance records), Complete (Planned / Special inspections, Hoist, otvorená správa SOF / AMAM / ASAM); Batteries, Component changes a Flight log ostávajú s Edit. |
| 0.133 | Tlačidlá, ktoré vykonávajú, sa nevolajú Save (Complete, Perform PMS / PMI, Defer, Remove from aircraft); **Hoist:** Install bez S/N, predvolené Hoist events a nové pole Hoist cycles (predvolene z položky skladu, inak 0), cykly v prehľade vybavenia vedľa udalostí, Add cycles bez S/N, tooltips. **Add dialógy majú tlačidlo Add** (Edit dialógy ostávajú Save). |
| 0.133.3 | Podnety testera: **Add multiple** – obyčajný text zo schránky sa nevloží do dátumu (Paste berie len bunky z Excelu); okno **Informácie o lietadle** sa posúva, takže neorezáva spodok karty Aircraft; v šablónach prehliadok a SOF / AMAM / ASAM vysvetlenie, že tlačidlá správy šablón vidia len roly s oprávnením. |
| 0.134 | **Ďalší termín prehliadky sa vždy počíta od skutočného vykonania** (aj pri vykonaní v tolerancii mínus; pravidlo z 0.51 zrušené). |
| 0.135 | **Batteries:** tlačidlo **Replace** (výmena bez demontáže a montáže – nastaví dátum výmeny a vynuluje počítanie hodín), História výmen; pri vykonaní hodinovej práce sa dá nálet vykonania zadať ručne (oprava chyby pri odpise). |
| 0.136 | Stĺpce prác **Aircraft hours done / Aircraft hours actual** (Hoist: Done / Actual v FH / cykloch); pri **Edit** poslednej výmeny sa dá opraviť aj nálet / cykly vykonania; na stránke Hoist upozornenie, že montáž FRIES / IAFTS je v Install. |
| 0.137 | Close fault ostáva bez náletu a pristátí (Disc hours a Landings sa zapisujú pri vzniku poruchy); interná migrácia schémy V50 (nepoužitý stĺpec). |
| 0.138 | **Component info** (údaje dielu a história jeho pohybov; v Store aj vo Výmenách komponentov), **Store history** a **Aircraft history** (premenované tlačidlá History), **Store overview** (počty a sumy skladu); skupina Schedules zrušená, HIT a ENG / APU history sú v Components > Engine. |
| 0.139 | **Stav komponentu RED X** s dátumom zmeny (Remove from aircraft, Install, Store > Component list, Component info); filter v Store history s počtom položiek, ktoré sú teraz v sklade. |
| 0.139.2–0.139.8 | Drobné opravy ovládania: počet riadkov sa prepočíta po filtri, vybraný farebný riadok si ponechá farbu stavu, polia len na čítanie sú viditeľne šedé, **Edit / Delete / Complete / History sú vypnuté, kým nie je vybraný riadok**, lepší kontrast stavových farieb, záložiek a filtrov v tmavom režime. |
| 0.140 | **Klávesové skratky v tabuľkách** (Enter = Edit, Insert = Add, Delete = Delete, F5 = obnoviť, Ctrl+F = filter, Esc = vymazať filter) a **kontextové menu riadka** (pravé tlačidlo); skratky stlačia tlačidlo lišty, takže platia rovnaké oprávnenia ako pri kliknutí. |
| 0.141 | **Ctrl+Enter = Save** v dialógoch (aj z viacriadkového poľa). |
| 0.142 | Vlastné okno správ a potvrdení vo vzhľade aplikácie (svetlý aj tmavý režim). |
| 0.143 | Pri chybe v dialógu sa **zameria a zvýrazní chybné pole**; toast s textom chyby ostáva. |
| 0.144 | **Filter** tabuliek: popis „Search…“, tlačidlo × na vymazanie a počet „12 / 340 rows“. |
| 0.145 | Triedenie klikom na hlavičku zachová vybraný riadok a **uloží sa** pre ďalšie otvorenie. |
| 0.146–0.147 | Prázdna tabuľka ukáže „No rows“ (alebo „No rows match the filter“); v dialógoch sa neopakuje nadpis rovnaký ako titulok okna. |
| 0.148 | **Fleet overview:** tlačidlá **Columns...** (výber viditeľných stĺpcov) a **Reset layout**; export ostáva úplný. |
| 0.149 | **Popisky (tooltipy)** tlačidiel líšt s klávesovou skratkou. |
| 0.150 | **Odznak s počtom splatných položiek** pri karte Due list a trupové číslo vybraného lietadla v titulku okna. |
| 0.151 | **Legenda farieb riadkov** pod tabuľkami s termínmi (červená, žltá, fialová, šedá podľa pravidiel a prahov aplikácie). |
| 0.152 | Hlavné okno si po zrušení maximalizácie pamätá poslednú normálnu veľkosť a polohu. |
| 0.153 | **Odznaky pri kartách** Planned inspections, Special inspections, Batteries, SOF / AMAM / ASAM, Maintenance records a PMD / PMS / PMI (počet položiek po termíne). |
| 0.154 | Odznaky aj pri kartách Components a Hoist; **nový prepínač svetlý / tmavý režim** (jeden spojený prepínač s ikonami slnka a mesiaca), menší v prihlasovacom okne. |
| 0.155 | **Code lists > Status symbols:** nové stĺpce **Description**, **Row colour** a **Affects serviceability** (Yes / No). Prevádzkyschopnosť sa riadi týmto nastavením (predvolene len RED X robí lietadlo neprevádzkyschopným; symbol „+“ už nespôsobuje LIMITED) a riadky záznamov údržby sa farbia podľa nastavenia (predtým boli všetky otvorené červené). Vypnuté tlačidlá sú výraznejšie zosivené; Edit / Delete sú bez vybraného riadka vypnuté aj v Code lists, typoch a verziách lietadiel a v šablónach. Odznak pri Maintenance records počíta len otvorené poruchy RED X (karta Engine odznak zatiaľ nemá). |
| 0.156–0.157 | **Undo:** malé tlačidlo so šípkou späť v hlavičke (vľavo od prepínača svetlý / tmavý režim) vráti **poslednú zmenu** (1 krok, len vlastná zmena, len počas otvorenia aplikácie a len na stránke, kde zmena vznikla). Nevracia sa používatelia, roly, heslá a hromadný import. |
| 0.158 | Popisky tlačidiel References, Update on aircraft, Import from aircraft data, Copy from version, Activate a Import / Export v NSN list. |
| 0.158.6–0.158.7 | Opravy: **batéria a komponent s kalendárnym limitom** (dni) sa už nefarbí podľa hodinových prahov (batéria s 90 dňami do výmeny svietila červená); **legenda farieb** pod tabuľkou sa po spustení alebo Complete zobrazí hneď, nie až po prepnutí karty. |
| 0.159 | **Export a tlač vpravo v tom istom riadku lišty** na všetkých stránkach (Export CSV, Print preview, Print, Save as PDF; Save as PDF je vždy úplne vpravo), od ľavých tlačidiel oddelené zvislou čiarou; ak sa nezmestia, idú do vlastného riadka vpravo. |
| 0.160 | **Code lists > Colour limits:** farebné limity (červená / žltá) všetkých stránok v jednej tabuľke (Planned inspections, Batteries a Components v hodinách aj dňoch, Due list, Fleet overview, Calibrations, SOF / AMAM / ASAM) s tlačidlami Edit, Default a Default all. **Code lists > Row colours:** odtiene farieb riadkov pre svetlý aj tmavý režim (text musí ostať čitateľný). Meniť ich môže len head engineer a administrátor, platia pre všetkých používateľov a idú do auditu. **Settings:** tlačidlo **Default** na kartách General a Backup vráti hodnoty danej karty na predvolené (nie cesty ani Security; uloží sa až cez Save). |
| 0.161 | **Hodinový limit batérií a komponentov:** červená len pri zostatku 0 FH alebo po termíne, žltá do 100 FH (predtým červená pod 100 FH, žltá do 200 FH); dá sa zmeniť v Code lists > Colour limits. **Legenda farieb na SOF / AMAM / ASAM** (červená, zlatá, svetlozelená podľa limitov). Popis pri kalibráciách berie limit z Colour limits. |
| 0.162 | **Kalendár údržby** (časová os termínov celej flotily, len na čítanie): mierka deň / týždeň, horizont 30 – 180 dní, farby ako vo Forecaste, tooltip, dvojklik otvorí kartu položky, tlač a PDF graficky. |
| 0.163 | **Plánovanie v kalendári:** plánovaný dátum, trvanie a poznámka k položke; presun ťahaním myšou po dňoch, okno Plan, stav OK / po termíne / príliš skoro (podľa tolerancií), potvrdenie plánu po termíne; Complete plán zruší; nové oprávnenie na plánovanie (mtx_eng, head_eng, admin), audit zmien. |
| 0.164 | **Plan together with:** naplánovanie ďalších prác toho istého lietadla, ktoré sú v termíne v okolí plánu, naraz (všetko alebo nič); **pás „lietadlo v údržbe“** zo zlúčených plánov a súčet plánovaných dní pri lietadle. |
| 0.165 | Kalendár údržby presunutý do skupiny **Operations**, lietadlá pri otvorení zbalené, filter **All aircraft / Selected aircraft**; stĺpec **Planned date** v Planned inspections, Special inspections, Batteries, Component changes a pri prácach na hoiste. |
| 0.166 | **Replace** pri komponentoch (Components > Component changes): výmena za nový kus v jednom kroku – povinné S/N, dátum výroby a dátum montáže, nálet predvolene 0, NSN, P/N a termíny výmeny zo starého komponentu; starý komponent ide do skladu. Nový stĺpec **Manufacture date** (aj v sklade). |
| 0.167 | **Batteries** presunuté do skupiny **Components** s rovnakým rozložením tlačidiel ako Component changes a s tlačidlom **Replace** (stará batéria ide do skladu; pôvodná výmena na mieste zrušená). Vymenený diel dostane v sklade **stav RED X** – dá sa vypnúť v Settings. Výber dielu pri Install ukazuje aj stav. Výraznejšie tlačidlo **Undo**. |
| 0.168 | Tlačidlo **Refresh** v hlavičke (vľavo od Undo): okamžité načítanie novšej kópie databázy zo zdieľaného disku bez čakania na automatické obnovenie; ak sa nedá (otvorené okno, neuložené zmeny, zmeny ešte nezapísané na zdieľaný disk, nedostupný disk), zobrazí sa dôvod. Oprava tlačidla **Undo** na starších Windows 10. |
| 0.168.5–0.168.20 | **Opravy:** nálet pri Replace a pri demontáži / montáži vybavenia (polia Aircraft hours; lety v deň výmeny sa nepočítajú dvakrát), Inspection Record Number a technici sa pri presune vybavenia nestratia; pri dvojitom limite sa hodiny a kalendár posudzujú zvlášť; Flight log odmietne záporné počty a hodiny a upozorní na dátum v budúcnosti; Undo last completion vráti aj ručný Next due; sprísnené oprávnenia pri demontáži / montáži vybavenia a hromadnom uložení šablóny; spoľahlivejší import; hlásenia: otvorené správy SOF / AMAM / ASAM v Aircraft status, archivované lietadlá v Period overview, dlhé riadky pokračujú na ďalšej strane. |
| 0.169 | **Import z Excelu:** náhľad ukáže čas exportu súboru a upozorní, ak sa databáza po exporte menila (import by novšie zmeny prepísal). |
| 0.170 | **Kalibrácie náradia:** upozornenie, ak nasledujúca kalibrácia nie je po poslednej; pri Return to tool list pripomienka zadať nové dátumy. |
| 0.171 | **Hash-reťazec audit logu** a jeho kontrola vo Verify database. **Mení schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.** |
| 0.172 | Po prihlásení okno **Due items of all aircraft** – splatné položky všetkých lietadiel, tlačidlo Open Due list; dá sa vypnúť; okno Verify database zalamuje dlhé riadky. |
| 0.173 | **Kalendár údržby** má predvolene Selected aircraft (voľba v Settings > General); **Reports** s výberom hlásenia v tabuľke a s tlačidlom **Save as Excel**; Save as Excel (.xlsx) nahradil tlačidlá Export CSV. |
| 0.174 | **Tlač a PDF tabuliek:** dlhý text sa zalamuje; pri širokých tabuľkách (napr. Tool list) sa prispôsobia šírky a písmo a hlavičky sa podľa potreby otočia zvislo; skryté stĺpce sa netlačia (do Excelu idú všetky). |
| 0.175 | **Otvorenie práce** z Due list a Forecast (dvojklik, Enter alebo Open work): vyberie sa lietadlo, karta aj riadok. **Due list** pre vybrané lietadlo alebo celú flotilu. **Filter tabuliek** hľadá všetky slová vo všetkých stĺpcoch a bez diakritiky. Klávesy Ctrl+PgUp / PgDn (karty) a Ctrl+Shift+PgUp / PgDn (lietadlá). |
| 0.176 | **Globálne hľadanie (Ctrl+K):** lietadlá, poruchy, prehliadky, hoist, komponenty, batérie, bulletiny, sklad, náradie a NSN v jednom okne. |
| 0.177 | SOF / AMAM / ASAM premenované na **Service bulletins** (Bulletiny); druhy správ ostávajú. |
| 0.178 | Položka šablóny platí pre všetky lietadlá verzie alebo **len pre vybrané lietadlá** (pole Applies to). **Mení schému databázy.** |
| 0.179 | **Strom organizácií** (Administration > Organisations), lietadlo a používateľ patria do organizácie. **Mení schému databázy.** |
| 0.180 | **Viditeľnosť podľa organizácie:** používateľ vidí svoju organizáciu a podriadené; voľba **Can change templates**. **Mení schému databázy.** |
| 0.181 | **Sklady podľa organizácií**, presun medzi nimi (Transfer), typ lietadla na diele. **Mení schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.** |
| 0.182 | **Hromadný presun** viacerých položiek medzi skladmi; zástupné S/N „temporary“, „temp“ a „t“ sa smú opakovať. |
| 0.183–0.184 | **Demo databáza:** dva typy lietadiel v dvoch krídlach so štyrmi letkami, sklad v každej organizácii, najmenej 20 riadkov v tabuľkách s údajmi, položky po termíne aj pred termínom, viac otvorených porúch. |
| 0.185 | **Fleet overview – súhrnné dlaždice** SERVICEABLE / LIMITED / UNSERVICEABLE / OVERDUE ako filter; dôvody stavu v tooltipe. |
| 0.186–0.187 | **Work Order No. (WO No.):** každá práca má jedinečné číslo; po Complete dostane prehliadka nové. Číslo je v tabuľkách, histórii, Due list, Forecast, kalendári, hláseniach a v hľadaní Ctrl+K. Oprava: nová prehliadka už nezdedí históriu zmazanej. **Mení schému databázy.** |
| 0.188 | **WO No. je 7-miestne** (od 1000001; staré čísla sa posunuli o 900000), zobrazuje sa navrchu okien a Ctrl+K nájde aj časť čísla (od 3 číslic). **Mení schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.** |
| 0.189 | **Reports > Work orders:** zoznam všetkých pridelených čísel WO No. s filtrami, exportom a otvorením práce. |
| 0.190 | **AFTO FORM 781A:** tlač porúch lietadla na formulár (Reports alebo Print 781A v Maintenance records), náhľad a PDF. |
| 0.191 | **AFTO FORM 781K:** tlač prehliadok, údajov motorov, termínov, odložených porúch a otvorených bulletinov (Reports alebo Print 781K v Planned inspections), náhľad a PDF. |
| 0.192 | **Ctrl+K** prehľadáva aj Journal, referencie, šablóny a lety s poznámkou; **pohľady stĺpcov** vo Fleet overview (All columns / Operations / Planning / Custom). |
| 0.193–0.195 | **Complete multiple** v Planned inspections (spoločný dátum a technici, všetko alebo nič, voľba Overdue only); **Print open 781A** v Maintenance records; skupina a obrazovky hlásení v slovenčine premenované na Zoznamy, Zoznam hlásení a Zoznamy WO. |
| 0.196 | Jednotný zápis mien vo výberoch osôb (hodnosť, iniciála, priezvisko), predvyplnenie prihláseného používateľa, tlačidlo na skopírovanie WO No. |
| 0.197–0.199 | **Use Template** v okne novej poruchy, zvýraznenie všetkých nevyplnených povinných polí, polia **End date** a **Action repair code**, Journal **Save as text**, vysvetlenia v okne Complete sú v tooltipoch; oprava: kalendárny termín po zmene položky šablóny na Combi. |
| 0.200 | **PMD / PMS / PMI** presunuté do skupiny Inspections. |
| 0.201 | Nepovinný názov poruchy **Fault title**. **Mení schému databázy.** |
| 0.202 | **Special inspections zrušené** – práce aj s históriou sú v Planned inspections. **Mení schému databázy.** |
| 0.203 | **Technician 1 / 2** pri vykonaní prehliadky a pri výmene komponentu alebo batérie, tooltipy v oknách Planned inspections. **Mení schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.** |
| 0.204–0.205 | V histórii a audite sa namiesto user ID zobrazuje skrátené meno (iniciála a priezvisko). |
| 0.206 | Šablóna prehliadok: nové poradie stĺpcov a polí v okne, zalamovanie dlhého textu; v slovenčine „Kalendárny interval“. |
| 0.207 | **Zjednotené okná na zadávanie údajov** podľa okna novej poruchy (šírka polí, oddelené skupiny, otázka na neuložené zmeny, kurzor v prvom povinnom poli); **Narrative** premenované na **Inspection name**. |
| 0.208 | Pri pridaní Combi práce na lietadlá (Update on aircraft) sa prázdny kalendárny dátum doplní dátumom výroby. |
| 0.209 | **History** v Planned inspections a Hoist: všetky vykonané prehliadky s filtrami, exportom a vrátením posledného vykonania; **Complete** vytvorí aj uzavretý záznam údržby s rovnakým WO No. **Mení schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.** |
| 0.210 | Dvojklik na uzavretý záznam údržby otvorí okno **Record info** len na čítanie. |
| 0.211 | **AFTO FORM 781, 781H a 781J:** tlač náletu, pristátí a údajov motorov za zvolené obdobie (Reports), náhľad a PDF. |
| 0.212 | **Motory ako samostatné diely** s históriou, skladom a montážou na iné lietadlo; užšie okná, technici naspodku. **Mení schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.** |

## Testovanie
Zoznam testov pre beta testerov od verzie 0.70.0 je v dokumente [BETA_TESTY.md](BETA_TESTY.md).

## Plán ďalšej práce
Šifrovanie databázy heslom je dokončené a overené (0.63–0.67); zjednotenie plánovaných prác a šablón dokončené (0.70–0.78); audity kódu sú spracované (0.90–0.94). Ďalej: vnútorné zjednodušenie kódu (bez zmeny správania) a funkcie podľa podnetov testerov; odznak pri karte Engine (pravidlo sa určí neskôr). Organizácie, viditeľnosť a sklady podľa organizácií sú dokončené (0.179–0.182), rovnako čísla prác WO No. (0.186–0.189) a tlač formulárov AFTO FORM 781A, 781K, 781, 781H a 781J (0.190–0.191, 0.211).

Návrhy bez implementácie: upozornenie na opakované poruchy, pracovný list z vybraných prác, veľkosť písma. Odložené: prílohy k záznamom (sken protokolu, foto poruchy, PDF), životnosť komponentov (LLP / TBO / TSN / CSN).

## Známe obmedzenia
- Exe nie je podpísané (certifikát zatiaľ nie je).
- DPI „system aware“ – pri presune okna medzi monitormi s rôznym DPI sa neprepočíta.
- Heslo databázy sa neukladá – bez neho (alebo bez technického kľúča z PC, ktoré databázu už otvára) sa databáza na novom PC neotvorí; treba ho mať bezpečne zapísané.
- Súčasná práca viacerých klientov nie je chránená zámkom, len upozornením a automatickou synchronizáciou.
