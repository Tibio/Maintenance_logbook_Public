# Maintenance Logbook

Náhrada pôvodnej aplikácie (VB.NET WinForms + MS Access `.mdb`) na vedenie údržbovej dokumentácie leteckej techniky.
Letecká technika nie je v kóde, je v databáze: pridáva, archivuje a maže sa v aplikácii.

## Stav projektu (4. 12. 2026)
- **Produkčná verzia je C#** (`cs/`): jeden súbor `MaintenanceLogbook.exe`, .NET Framework 4.8 x64, WinForms, SQLite zo System32 (`winsqlite3.dll`), bez knižníc tretích strán a bez sieťovej komunikácie. Aktuálna verzia je v `cs/src/MaintenanceLogbook/MaintenanceLogbook.csproj` (`<Version>`), história zmien v `cs/POKRACOVANIE.md`.
- Databáza je **lokálna** (per účet Windows, WAL); na zdieľaný disk sa pri zatvorení posiela uložená kópia a pri štarte sa novšia kópia automaticky prevezme (synchronizácia 2–3 PC, `logbook.inuse`, konflikt sa uloží bokom; od 0.27.0). Databáza priamo na sieťovom disku sa nepoužíva.
- **Ponechané na audit:** podpis exe (Authenticode alebo povolenie hashom v AppLocker/WDAC – `cs/docs/audit/PODPIS.md`) a ochrana databázy v pokoji (DB nie je šifrovaná; odporúčanie BitLocker + práva NTFS – `cs/docs/audit/NBU_MAPOVANIE.md`, `cs/docs/audit/BEZPECNOST.md`).
- **Aktuálna verzia 0.24.2.** Hotové: Data transfer (export a import databázy cez Excel, import pôvodnej `.mdb` priamo v aplikácii) a fault logger (`%APPDATA%\MaintenanceLogbook\fault.log`, rotácia).
- **Ďalšia práca:** vylepšenie nastavení (Settings), presun súborov a nastavení aplikácie do app data.

## Funkcie aplikácie (stručne)
| Časť | Čo robí |
|---|---|
| **Fleet overview** | Prehľad všetkej leteckej techniky: trupové číslo, sériové číslo (SN), nálet, zvyšok do PMS a PMI, crew chief; farebné upozornenie na blížiace sa termíny. |
| **Operations – Flight log** | Denník letov: dátum, počet letov, nálet, štarty a hodiny APU, pristátia, štarty motorov, technik. |
| **Operations – Maintenance records** | Záznamy porúch a údržby, uzavretie poruchy (Close fault), stav systému (symbol – názov), technik (PID). |
| **Inspections** | Prehliadky podľa dátumu, hodín, špeciálne prehliadky, batérie a Due list; zostatok do termínu s farbami, vykonanie prehliadky tlačidlom Complete s históriou. |
| **Components** | Výmeny komponentov a Hoist (cykly). |
| **Schedules** | PMD / PMI / PMS, HIT, história ENG / APU. |
| **Records** | Kalibrácie, referencie, SAF / AWR, Journal, Zoznam kódov (Code lists). |
| **Administration** | Letecká technika (pridanie, archivácia), používatelia a roly, šablóna prehliadok (import, aplikovanie na lietadlá), audit log, Data transfer (export / import databázy cez Excel, import pôvodnej `.mdb` s heslom). |
| **Ďalšie** | Záznam chýb do `fault.log`, export do CSV a PDF (tlač), návod (Guide / F1), slovenské a anglické UI, automatické odhlásenie po nečinnosti, zálohy, indikátor stavu databázy vpravo dole (zelená = načítaná, červená = problém). |

Osoby (crew chief, technik, PID) sa vyberajú zo zoznamu používateľov (user name veľkými písmenami).

## Štruktúra repozitára
| Priečinok | Obsah |
|---|---|
| `cs/` | C# verzia – zdrojáky (`src/`), testy MSTest (`tests/`), zostavenie (`build_release.bat`, `build/build_release.ps1`), paritné nástroje (`tools/parity/`), dokumentácia (`docs/`, `docs/audit/`), pilot (`pilot/`), screenshoty. Podrobnosti: `cs/README.md`, stav a rozhodnutia: `cs/POKRACOVANIE.md` |
| `app/` | Python verzia (PySide6 + SQLite) – historická referencia pre výpočty (nepoužíva sa a neudržiava sa). Migrácia z `.mdb` je od 0.23.0 priamo v aplikácii (Administration > Data transfer > IMPORT_MDB). Podrobnosti: `app/README.md` |
| `analysis/` | Analýza pôvodnej aplikácie (pravidlá, obrazovky, rozdiely medzi lietadlami) a plány prepisu |
| `PROMPT_*.md` | Zadania pre Python a C# verziu |

## Rýchly štart (C#)
Potrebné: Windows 10/11 x64, .NET SDK 10.0.403 (`cs/global.json`), Python (paritné nástroje).
```powershell
powershell -ExecutionPolicy Bypass -File cs\build\build_release.ps1
```
Alebo dvojklikom na `cs\build_release.bat` (parametre, napr. `-SkipTests`, sa predávajú skriptu):
```powershell
cs\build_release.bat
```
Skript obnoví balíky, zostaví, spustí testy a výsledok uloží do `cs\dist\` (exe, SHA-256, SBOM).
Ak je aplikácia spustená, `build_release.bat` na to upozorní a ponúkne jej zatvorenie (automaticky, alebo počká, kým ju zatvoríte sami).
Diagnostika hotového exe: `MaintenanceLogbook.exe --selfcheck`. Nasadenie a prvé spustenie: `cs/README.md`.

Niektoré skripty majú pevné cesty `D:\tibio\Documents\Claude\CODE\MLS` – pri klonovaní inam ich upraviť.

## Čo nie je v repozitári
Reálne dáta a citlivé súbory sú v `.gitignore`: všetky `*.db` / `*.mdb`, pôvodné zdrojáky (`source/`), pôvodný exe, zálohy, `cs/dist`, `config.toml`, `settings.json`, `window.json`, certifikáty (`*.pfx`, `*.p12`).
Konce riadkov sú LF (`.gitattributes`) – test schémy ich vyžaduje.

## Roly v aplikácii
`user` (údaje, lety, údržba, vykonanie prehliadky), `mtx_eng` (maintenance engineer, nahradil rolu `ti`; navyše vrátenie vykonania prehliadky), `head_eng` a `admin` (rovnaké oprávnenia: letecká technika, používatelia, šablóna, audit).
