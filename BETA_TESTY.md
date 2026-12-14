# Maintenance Logbook – zoznam testov pre beta testerov (od verzie 0.70.0)

Dokument je kontrolný zoznam toho, čo sa od verzie 0.70.0 zmenilo a čo má tester vyskúšať. Platí pre verziu **0.112.0**.
Názvy obrazoviek, tlačidiel a stĺpcov sú v anglickom znení (v slovenskom UI sú preložené).

## Ako testovať

- Používajte **demo databázu** s fiktívnymi údajmi (postup je v [README](README.md), časť Demo databáza); od verzie 0.112 je väčšia (20 lietadiel 9001–9020, lety za 36 mesiacov, 100 záznamov údržby na lietadlo) a má hodnoty v každej tabuľke vrátane Store a jeho histórie. Skutočné údaje na testovanie nepoužívajte.
- Demo účty: `ADMIN`, `HEADENG`, `MTXENG`, `TECH`. Prvé heslo je rovnaké ako user name, potom si nastavíte vlastné.
- Test označte ✔ (v poriadku) alebo ✘ (chyba). Pri chybe napíšte: verziu, obrazovku, čo ste urobili, čo ste očakávali a čo sa stalo (pomôže screenshot).
- Kde je uvedená rola, test urobte s účtom danej roly (kontrola, že tlačidlo alebo obrazovka sa správne zobrazí / skryje).

## 1. Planned inspections (0.70 – 0.71)

- [ ] Inspections > **Planned inspections** je jedna tabuľka (nie dve samostatné pre dátum a hodiny).
- [ ] Filter typu: **All / Hours / Days / Combi** – tabuľka ukazuje len vybraný typ.
- [ ] Jeden riadok = jeden limit; zostatok do termínu je v jednom stĺpci **Rem.Pot** s farbami (červená / žltá).
- [ ] Práca s limitom v hodinách aj dňoch (Combi) má dva riadky; platí limit, ktorý nastane skôr.
- [ ] **Complete** na riadku: vyberte dátum vykonania a uložte; termín sa posunie, vykonanie sa zapíše do histórie.

## 2. Templates (0.72, 0.80)

- [ ] Skupina **Templates** obsahuje: Inspection template, SOF / AMAM / ASAM template, Work template.
- [ ] **Work template:** v novej poruche (Operations > Maintenance records) vyplňte polia a kliknite **Save as template**; pri ďalšej poruche vyberte vzor v poli **Template** – polia sa vyplnia.
- [ ] Správa vzorov v Templates > Work template (Add, Edit, Remove).
- [ ] Výbery kódov v dialógoch ukazujú aj význam kódu.

## 3. SOF / AMAM / ASAM, AD, SB, TCTO (0.73 – 0.75, 0.79, 0.81)

- [ ] V SOF / AMAM / ASAM template pridajte správu s termínom – objaví sa **všetkým lietadlám** danej verzie.
- [ ] Karta **SOF / AMAM / ASAM** (skupina Inspections) ukazuje správy len vybraného lietadla; filter **Open / Closed / All**.
- [ ] Stĺpce: Message type, Insp. no., Reg. no., Description, Received, Due date, Done, Done by.
- [ ] **Complete** správu uzavrie (ostane v zozname ako história); **Reopen** ju otvorí späť.
- [ ] Druh správy **TCTO** je v zozname druhov.
- [ ] Otvorená správa po termíne alebo po vyčerpaní limitu hodín (Hours limit / Hours left) robí lietadlo **UNSERVICEABLE**; po uzavretí sa stav vráti.
- [ ] Stav lietadla vo Fleet overview a v okne Aircraft info ukazuje dôvod.
- [ ] Staré správy bez lietadla sú v šablóne ako neaktívne – dajú sa aktivovať.

## 4. Data transfer (0.76 – 0.78, 0.98, 0.102 – 0.103)

- [ ] Administration > **Data transfer**: zoznam funkcií (EXPORT_DB_XLSX, IMPORT_DB_XLSX, IMPORT_MDB_DB, EXPORT_DB, IMPORT_DB, EXPORT_PLAN_TEMPLATE, IMPORT_PLAN_TEMPLATE, EXPORT_NSN, EXPORT_NSN_BLANK, IMPORT_NSN, RECALC_AIRCRAFT, VERIFY_DB, …).
- [ ] **EXPORT_PLAN_TEMPLATE** a prázdny vzor: vyplňte nové práce vo vzore a nahrajte cez **IMPORT_PLAN_TEMPLATE** – najprv sa zobrazí kontrola celého súboru; pri chybe sa nezapíše nič.
- [ ] **EXPORT_DB / IMPORT_DB** (kópia súboru databázy) – export a následný import do inej (demo) databázy funguje.
- [ ] **EXPORT_NSN_BLANK**, vyplnenie a **IMPORT_NSN**: nové NSN sa pridajú, existujúce sa doplnia vyplnenými bunkami, nové P/N + CAGE sa pridajú ako varianty, nič sa nemaže.
- [ ] **RECALC_AIRCRAFT** (Recalculate planned work on all aircraft): najprv náhľad a potvrdenie; potom sa doplnia chýbajúce položky zo šablóny, prázdne základné dátumy sa nastavia na dátum výroby a prázdne Aircraft Hours hodinových prác na 0; lietadlá bez dátumu výroby sa vypíšu v správe. Po novom lete sa Rem. potential hodinových prác zmení.

## 5. Roly a oprávnenia (0.82 – 0.87, 0.92 – 0.93)

- [ ] Administration > **Roles**: pridanie, úprava, kópia a odstránenie vlastnej roly; oprávnenia View / Add / Edit / Remove pre každú obrazovku a osobitné akcie.
- [ ] Rolu `admin` môže prideliť alebo zmeniť len admin; musí ostať aspoň jeden aktívny admin.
- [ ] Rola bez oprávnenia Add / Edit / Remove na obrazovke nemá príslušné tlačidlo.
- [ ] Zmena oprávnení v databáze sa prejaví bez odhlásenia (bočný zoznam a tlačidlá sa obnovia).
- [ ] Skupina **Administration** je na konci bočného zoznamu.
- [ ] Oprávnenia platia aj mimo tlačidiel: rola bez práva nemôže riadok pridať, upraviť ani odstrániť (ani cez inú obrazovku alebo dialóg).

## 6. Toast hlásenia a okná (0.88 – 0.89, 0.101)

- [ ] Hlásenia sa zobrazujú vpravo dole: **Information** (zelené, 5 s), **Warning** (žlté, 8 s), **Error** (červené, do kliknutia).
- [ ] Po uložení súboru (export, PDF) sa zobrazí toast s tlačidlom **Open file**.
- [ ] Chyba v dialógu (napr. Add aircraft bez verzie, zlé heslo, prázdny Code, import zlého súboru) sa zobrazí ako toast vpravo dole nad dialógom, dialóg ostane otvorený.
- [ ] Otázky Yes / No a chyby zastavujúce akciu ostávajú ako okná.

## 7. Heslá a prihlásenie (0.90 – 0.91, 0.99)

- [ ] Heslo má aspoň 6 znakov, aspoň jedno písmeno a jednu číslicu a nesmie byť rovnaké ako user name.
- [ ] **Reset password**: používateľ dostane dočasné náhodné heslo (admin ho vidí raz), pri prvom prihlásení si musí nastaviť nové.
- [ ] User name sa píše a ukladá veľkými písmenami; prihlásenie funguje aj s diakritikou v mene.
- [ ] Tlačidlo **Show password** je vo všetkých oknách s heslom (prihlásenie, Change password, prvé spustenie, import `.mdb`, Show key).
- [ ] **Change password** v bočnom paneli nad Log out.
- [ ] Pred zobrazením technického kľúča a zmenou hesla databázy aplikácia znova vyžiada heslo administrátora.
- [ ] Po viacerých zlých heslách sa účet na 5 minút zamkne.
- [ ] Zlé heslá a zatvorenie prihlasovacieho okna – aplikácia sa uzavrie bez zvyškov (po opätovnom spustení sa neobjaví hlásenie, že beží inde).

## 8. Audit, journal, bezpečnosť (0.94, 0.99 – 0.100)

- [ ] **Audit log** ukazuje pôvodnú aj novú hodnotu zmeny (pri odstránení obsah záznamu) a miestny čas.
- [ ] Záznamy archivovaného lietadla sa nedajú meniť.
- [ ] **Journal** je zoznam poznámok (čas a user ID, najnovšia hore); tlačidlo **New note** (najviac 4000 znakov); poznámky sa nedajú upraviť ani zmazať; vybraná poznámka sa ukáže celá pod zoznamom.
- [ ] Limity textových polí: popis poruchy a práce 4000 znakov, Remark a Narrative 500, názvy 100, S/N 40, Tail number / Insp # / Reg. no. 20.
- [ ] **Povinné polia** majú názov tučný a podčiarknutý (bez hviezdičky) v dialógoch Nová porucha, Add flight, Add aircraft, Flight log > Add multiple a Template import.
- [ ] Viacriadkové polia v dialógoch (popis poruchy a práce) majú plnú šírku a 3 – 5 riadkov.

## 9. Maintenance records a Aircraft (0.99)

- [ ] Dialóg poruchy: pole Hours action zmizlo; pribudli **Technician 1** (predvolene prihlásený používateľ, povinný pri uzavretí poruchy) a **Technician 2** (voliteľný).
- [ ] Výbery osôb ukazujú „Priezvisko, Meno“; crew chief „Priezvisko, Meno, Hodnosť“ (Aircraft, Fleet overview, Aircraft info).
- [ ] **Aircraft > Date of manufacture** (Add / Edit, tabuľka Aircraft, Fleet overview, Aircraft info).
- [ ] Nové lietadlo s dátumom výroby: prehliadky podľa dní (Days) a Combi majú termín = dátum výroby + interval.
- [ ] Pri nedostupnom zdieľanom disku stavový riadok ukáže **Working offline**.

## 10. Flight log a stavový riadok (0.104)

- [ ] Ak sa počet letov a počet pristátí líši, po uložení sa zobrazí žlté varovanie, záznam sa uloží aj tak; v **Add multiple** je taký riadok označený žltou.
- [ ] Stĺpce Planned inspections sa volajú **Due** („Termín (nálet)“) a **Due date** („Termín (dátum)“).
- [ ] Stavový riadok dole vľavo ukazuje len problémy v jednom indikátore (offline, novšia kópia na zdieľanom disku, problém s databázou, dostupná novšia verzia); bez problému je prázdny.
- [ ] Prihlasovacie okno ukazuje „Local database: OK“ alebo „Working offline“.

## 11. NSN list (0.95 – 0.98, 0.105)

- [ ] **Records > NSN list** (pod Code lists): vľavo zoznam NSN, vpravo P/N varianty vybraného NSN.
- [ ] **Add NSN**: v jednom okne NSN a aspoň jedno P/N (CAGE, Manufacturer); bez P/N sa nezapíše; s viacerými P/N sa zapíšu spolu.
- [ ] NSN sa dá zadať aj bez pomlčiek (13 číslic); CAGE má 5 znakov; názov dielu najviac 400 znakov.
- [ ] Vyhľadávanie (NSN aj bez pomlčiek, VČM, názov, P/N, CAGE, výrobca).
- [ ] **Select…** pri poli NSN (Batteries, Component changes): okno s poľom Filter a zoznamom (NSN, VČM, Nomenclature, P/N); dvojklik alebo Select vloží NSN a P/N; ak je NSN už vložené, ďalší Select ho dá do filtra; okno je dosť vysoké.

## 12. Component changes (0.106 – 0.111)

- [ ] Poradie stĺpcov: **Item name**, S/N, NSN, P/N, Install date, Component hours, Replacement due [days], Replacement due [hours], Rem. potential, Next date, Rem. days.
- [ ] **Add** (okno sa volá **Add part**): nový komponent má Install date = dnes a Component hours = 0; nálet pri montáži sa dá ručne zmeniť (pole Component hours at install date).
- [ ] **Item name** a **S/N** sú povinné (názov tučný a podčiarknutý); bez S/N sa Save nepodarí.
- [ ] Prázdny Item name sa pri uložení doplní z NSN (nomenclature z NSN list); tlačidlo **Select…** pri NSN doplní NSN, P/N aj názov dielu.
- [ ] Po zadaní nového letu v Flight log sa **Component hours** zvýši (počíta sa od dátumu montáže vrátane toho dňa).
- [ ] Rem. potential = Replacement due [hours] − Component hours.
- [ ] Komponent len s hodinami: Next date a Rem. days sú prázdne.
- [ ] Komponent len s dňami: Next date = Install date + dni, Rem. days sa znižuje s dátumom, Rem. potential je prázdny.
- [ ] Komponent s oboma termínmi: farba riadku a Due list idú podľa toho, čo nastane skôr.
- [ ] Komponent bez termínu výmeny sa nepočíta.
- [ ] Tlačidlo Set Aircraft Hours = total už neexistuje.
- [ ] Staré komponenty sa po aktualizácii správne previedli (zostatok sa nezmenil).
- [ ] **Dismount** (vyberte riadok): okno Removal date (predvolene dnes, nie v budúcnosti, nie pred Install date) a Remark; komponent zmizne z lietadla a objaví sa v Store > Component list s náletom k dátumu demontáže, termínmi výmeny a lietadlom v stĺpci Removed from; toast „Dismounted to the store“.
- [ ] **Mount**: výber položky zo skladu (Store item), Install date (predvolene dnes); prázdne polia (nálet, termíny) sa vezmú z položky skladu; diel zo skladu zmizne a v lietadle vznikne riadok.
- [ ] **Create new** (vľavo od Save v okne Mount): vytvorí nový diel v sklade (Item name, S/N povinné, NSN so Select…, P/N, nálet) a vráti sa do okna Mount s novým dielom vybratým.

## 13. Batteries (0.108 – 0.111)

- [ ] Batteries majú rovnaké stĺpce ako Component changes plus **Remark** na konci.
- [ ] Add: Install date = dnes, Component hours = 0; Select… pri NSN dopĺňa aj názov; Item name a S/N sú povinné.
- [ ] Termíny (dni, hodiny, obe) sa počítajú rovnako ako pri komponentoch.
- [ ] Tlačidlo Complete pri batériách nie je (batéria sa vymieňa novým riadkom alebo novým Install date).
- [ ] Staré batérie sú prevedené: Component = Type + System, Install date = pôvodný Date, Replacement due [days] = pôvodný Interval, Remark = pôvodná poznámka.
- [ ] **Mount** a **Dismount** fungujú rovnako ako pri komponentoch (batéria ide do skladu a zo skladu).

## 14. Store (0.108 – 0.111)

- [ ] Skupina **Store** pod Components (nepotrebuje vybrané lietadlo).
- [ ] **Component list**: stĺpce Item name, S/N, NSN, P/N, Component hours, Equipment, Events, Replacement due [days] / [hours], In store since, Removed from, Last mounted, Last dismounted, Remark; Add (In store since = dnes), Edit, Remove; zoznam je spoločný pre všetky lietadlá.
- [ ] **Add / Edit:** Item name a S/N sú povinné; **Select…** pri NSN doplní Item name a P/N; prázdny Item name sa doplní z NSN; Component hours je pri Add predvolene 0.
- [ ] **History** (tlačidlo v lište): okno s každým pohybom do skladu (Into store – demontáž z lietadla, ručné Add) a zo skladu (From store – montáž na lietadlo, ručné Remove) s dátumom, dielom, S/N, NSN, P/N, náletom, **lietadlom**, poznámkou a používateľom; najnovšie hore; pole **Filter** zúži zoznam.
- [ ] Po Dismount a Mount sa v History objavia zodpovedajúce riadky s trupovým číslom lietadla; ručné Add / Remove v sklade sa zapíšu bez lietadla.
- [ ] Diel po demontáži z lietadla má vyplnené **Last mounted** (Install date) a **Last dismounted** (Removal date).
- [ ] **Tool list**: karta zatiaľ len s poznámkou (tabuľka sa doplní neskôr).
- [ ] Roly: v Administration > Roles sú obe karty; rola bez oprávnenia ich nevidí.

## 15. Hoist, IAFTS a FRIESBAR (0.109)

- [ ] Tlačidlo Installed / Not installed už neexistuje; na stránke **Components > Hoist** (aj pri lietadle bez hoistu) sú **Mount** a **Dismount**.
- [ ] **Dismount:** výber Equipment (len z namontovaných), Removal date, S/N, Remark; vybavenie sa uloží do Store > Component list (stĺpec Equipment, pri hoiste aj Events), príznak lietadla sa vypne; prázdne S/N hoistu sa vezme zo stĺpca Hoist S/N v tabuľke.
- [ ] **Mount:** výber Store item (alebo Equipment pre nové vybavenie), Install date, Hoist events (prázdne = zo skladu; hoist vždy potrebuje udalosti); príznak lietadla sa zapne a udalosti sa zapíšu.
- [ ] **Create new** v okne Mount equipment založí nové vybavenie v sklade (Equipment, S/N povinné, pri hoiste Events) a vráti sa do okna Mount s ním vybratým.
- [ ] Demontáž hoistu na jednom lietadle a montáž toho istého kusa na druhé: udalosti sa prenesú so skladom.
- [ ] IAFTS a FRIESBAR sa montujú a demontujú rovnako.

## Nahlásenie chýb

Chyby posielajte vývojárovi s verziou aplikácie, názvom obrazovky, postupom a, ak je to možné, so screenshotom. Súbor záznamu chýb (fault log) priložte len po kontrole, že neobsahuje citlivé údaje.
