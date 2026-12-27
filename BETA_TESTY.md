# Maintenance Logbook – zoznam testov pre beta testerov (od verzie 0.70.0)

Dokument je kontrolný zoznam toho, čo sa od verzie 0.70.0 zmenilo a čo má tester vyskúšať. Platí pre verziu **0.212**. Časti 1 – 20 sú z predchádzajúcich verzií (opravené podľa 0.133), nové funkcie 0.124 – 0.133 sú v častiach 21 – 27, zmeny 0.133.3 – 0.137 v častiach 28 – 31, nové funkcie 0.138 – 0.139 v častiach 32 – 33, ovládanie tabuliek a okien 0.139.2 – 0.152 v častiach 34 – 36, odznaky, prepínač vzhľadu a Status symbols 0.153 – 0.155 v častiach 37 – 38, Undo a popisky 0.156 – 0.158 v častiach 39 – 40, farebné limity a rozloženie exportu 0.158.6 – 0.161 v časti 41, kalendár údržby a plánovanie 0.162 – 0.165 v časti 42, Replace komponentov a batérií 0.166 – 0.167 v časti 43, tlačidlo Refresh 0.168 v časti 44, opravy 0.168.5 – 0.168.20 v častiach 45 – 47, import z Excelu, kalibrácie, hash-reťazec audit logu, okno s termínmi po prihlásení, kalendár, Reports a export do Excelu 0.169 – 0.173 v častiach 47 – 51, tlač tabuliek 0.174 v časti 52 a zmeny 0.175 – 0.184 (otvorenie práce, hľadanie, vybrané lietadlá, organizácie, sklady, demo databáza) v častiach 53 – 59, súhrnné dlaždice, čísla prác WO No. a formuláre AFTO FORM 781A a 781K 0.185 – 0.191 v častiach 60 – 64 a zmeny 0.192 – 0.205 v častiach 65 – 72 a zmeny 0.206 – 0.210 v častiach 73 – 76 a zmeny 0.211 – 0.212 v častiach 77 – 79. Od 0.207 sa stĺpec a pole **Narrative** volá **Inspection name**. Od 0.202 nie je karta **Special inspections** (práce sú v Planned inspections) a od 0.200 je **PMD / PMS / PMI** v skupine Inspections.
Názvy obrazoviek, tlačidiel a stĺpcov sú v anglickom znení (v slovenskom UI sú preložené).

## Ako testovať

- Používajte **demo databázu** s fiktívnymi údajmi (postup je v [README](README.md), časť Demo databáza); je väčšia (20 lietadiel 9001–9020, lety za 36 mesiacov, 100 záznamov údržby na lietadlo) a v tabuľkách s údajmi má najmenej 20 riadkov vrátane Store a jeho histórie. Vytvorte si ju nanovo, staršie demo súbory sa nezmenia a termíny platia ku dňu vytvorenia. Skutočné údaje na testovanie nepoužívajte.
- Demo účty: `ADMIN` (všetko), `HEADENG` (krídlo WING-A), `MTXENG` (letka SQN-1), `TECH` (letka SQN-2), `HEADENG2` (krídlo WING-B), `MTXENG2` (letka SQN-3), `TECH2` (letka SQN-4). Prvé heslo je rovnaké ako user name, potom si nastavíte vlastné.
- Od verzie 0.180 vidí každý účet len lietadlá svojej organizácie a podriadených. Testy šablón robte ako `HEADENG` alebo `ADMIN` (letka šablóny nemení), export a import celej databázy ako `ADMIN`.
- Test označte ✔ (v poriadku) alebo ✘ (chyba). Pri chybe napíšte: verziu, obrazovku, čo ste urobili, čo ste očakávali a čo sa stalo (pomôže screenshot).
- Kde je uvedená rola, test urobte s účtom danej roly (kontrola, že tlačidlo alebo obrazovka sa správne zobrazí / skryje).

## 1. Planned inspections (0.70 – 0.71)

- [ ] Inspections > **Planned inspections** je jedna tabuľka (nie dve samostatné pre dátum a hodiny).
- [ ] Filter typu: **All / Hours / Days / Combi** – tabuľka ukazuje len vybraný typ.
- [ ] Jeden riadok = jeden limit; zostatok do termínu je v jednom stĺpci **Rem.Pot** s farbami (červená / žltá).
- [ ] Práca s limitom v hodinách aj dňoch (Combi) má dva riadky; platí limit, ktorý nastane skôr.
- [ ] **Complete** na riadku (alebo dvojklik na riadok): vyberte dátum vykonania a potvrďte tlačidlom **Complete**; termín sa posunie, vykonanie sa zapíše do histórie. V dialógu je aj pole **Inspection Record Number**.

## 2. Templates (0.72, 0.80)

- [ ] Skupina **Templates** obsahuje: Inspection template, Service bulletin template, Work template.
- [ ] **Work template:** v novej poruche (Operations > Maintenance records) vyplňte polia a kliknite **Save as template**; pri ďalšej poruche vyberte vzor v poli **Template** – polia sa vyplnia.
- [ ] Správa vzorov v Templates > Work template (Add, Edit, Delete).
- [ ] Výbery kódov v dialógoch ukazujú aj význam kódu.

## 3. Service bulletins – SOF, ASAM, AMAM, AD, SB, TCTO (0.73 – 0.75, 0.79, 0.81)

- [ ] V Service bulletin template pridajte správu s termínom – objaví sa **všetkým lietadlám** danej verzie (ak je v poli Applies to celá verzia; pozri časť 55).
- [ ] Karta **Service bulletins** (skupina Inspections) ukazuje správy len vybraného lietadla; filter **Open / Closed / All**.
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

- [ ] Administration > **Roles**: pridanie, úprava, kópia a zmazanie vlastnej roly; oprávnenia View / Add / Edit / Delete pre každú obrazovku a osobitné akcie.
- [ ] Rolu `admin` môže prideliť alebo zmeniť len admin; musí ostať aspoň jeden aktívny admin.
- [ ] Rola bez oprávnenia Add / Edit / Delete na obrazovke nemá príslušné tlačidlo.
- [ ] Zmena oprávnení v databáze sa prejaví bez odhlásenia (bočný zoznam a tlačidlá sa obnovia).
- [ ] Skupina **Administration** je na konci bočného zoznamu.
- [ ] Oprávnenia platia aj mimo tlačidiel: rola bez práva nemôže riadok pridať, upraviť ani zmazať (ani cez inú obrazovku alebo dialóg).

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

- [ ] **Audit log** ukazuje pôvodnú aj novú hodnotu zmeny (pri zmazaní obsah záznamu) a miestny čas.
- [ ] Záznamy archivovaného lietadla sa nedajú meniť.
- [ ] **Journal** je zoznam poznámok (čas a user ID, najnovšia hore); tlačidlo **New note** (najviac 4000 znakov); poznámky sa nedajú upraviť ani zmazať; vybraná poznámka sa ukáže celá pod zoznamom.
- [ ] Limity textových polí: popis poruchy a práce 4000 znakov, Remark a Inspection name 500, názvy 100, S/N 40, Tail number / Insp # / Reg. no. 20.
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

## 12. Component changes (0.106 – 0.123)

- [ ] Poradie stĺpcov: **Item name**, S/N, NSN, P/N, Install date, Component hours, Replacement due [days], Replacement due [hours], Rem. potential, Next date, Rem. days.
- [ ] Tlačidlo **Create new** (v lište vľavo hore; predtým Add): okno **Add part** má tlačidlo **Create new** (predtým Save); nový komponent má Install date = dnes a Component hours = 0; nálet pri montáži sa dá ručne zmeniť (pole Component hours at install date).
- [ ] **Item name** a **S/N** sú povinné (názov tučný a podčiarknutý); bez S/N sa uloženie nepodarí.
- [ ] Prázdny Item name sa pri uložení doplní z NSN (nomenclature z NSN list); tlačidlo **Select…** pri NSN doplní NSN, P/N aj názov dielu.
- [ ] Po zadaní nového letu v Flight log sa **Component hours** zvýši (počíta sa od dátumu montáže vrátane toho dňa).
- [ ] Rem. potential = Replacement due [hours] − Component hours.
- [ ] Komponent len s hodinami: Next date a Rem. days sú prázdne.
- [ ] Komponent len s dňami: Next date = Install date + dni, Rem. days sa znižuje s dátumom, Rem. potential je prázdny.
- [ ] Komponent s oboma termínmi: farba riadku a Due list idú podľa toho, čo nastane skôr.
- [ ] Komponent bez termínu výmeny sa nepočíta.
- [ ] Staré komponenty sa po aktualizácii správne previedli (zostatok sa nezmenil).
- [ ] Tlačidlo **Delete** zmaže vybraný riadok (po potvrdení) a zapíše ho do Audit logu; tlačidlá Create new / Edit / Delete majú rovnakú výšku a šírku.
- [ ] **Remove from aircraft** (vyberte riadok; predtým Dismount): hore je tučným písmom (len na čítanie) názov, S/N a NSN dielu; ďalej **Removal date** (predvolene dnes, nie v budúcnosti, nie pred Install date), **Technician** (nepovinný, predvolene prihlásený používateľ), **Component hours at removal** (len na čítanie, počíta sa živo pri zmene dátumu alebo náletu lietadla), **Aircraft hours at removal** a Remark; hlavné tlačidlo okna sa volá **Remove from aircraft** (nie Save). Komponent zmizne z lietadla a objaví sa v Store > Component list s náletom k dátumu demontáže, termínmi výmeny a lietadlom v stĺpci Removed from.
- [ ] V okne Remove from aircraft má každé pole **tooltip**; pod poľami je oznam a **vzorec** s dosadenými číslami (nálet komponentu pri montáži + (nálet lietadla pri demontáži − nálet lietadla pri montáži)); Technician sa uloží (Store > **History**, stĺpec Technician).
- [ ] **Aircraft hours at install** (nový stĺpec a pole v oknách Install / Remove from aircraft): predvolene aktuálny nálet lietadla, dá sa upraviť; pri demontáži nesmie byť nálet lietadla menší než pri montáži.
- [ ] Scenár: demontujte blok, zalietajte (nový let), nainštalujte iný blok – jeho nálet sa **nezvýši** o nálet toho istého dňa (oprava z 0.113).
- [ ] **Install** (predtým Mount): okno má tlačidlo **Select item** (bez textového poľa) – otvorí výber dielu zo skladu; pod ním je tučne Item name, S/N, NSN a P/N vybranej položky, ak nie je nič vybrané alebo údaj chýba, zobrazí sa **N/A**; riadky majú rovnakú výšku; **Install date** (predvolene dnes); hlavné tlačidlo okna sa volá **Install** (nie Save); po výbere sa predvyplnia nálet a termíny výmeny z položky skladu; diel zo skladu zmizne a v lietadle vznikne riadok.
- [ ] Okno výberu zo skladu: zoznam dielov s poľom Filter; dvojklik alebo Select vyberie diel a vráti sa do okna Install.
- [ ] **Create new** (v okne Install): vytvorí nový diel v sklade (Item name, S/N povinné, NSN so Select…, P/N, nálet) a vráti sa do okna Install s novým dielom vybratým.
- [ ] Po vytvorení dielu bez NSN sa zobrazí upozornenie **Missing NSN**; uloženie sa napriek tomu podarí.
- [ ] Tlačidlo **History** pri Component changes a Batteries: okno s históriou vybraného dielu podľa S/N (pohyby do / zo skladu, aktuálna montáž, nálet dielu teraz); tlačidlá **Print** a **Save as**… fungujú. Úplne prvá ručná montáž, ktorá nešla cez sklad, má len záznam „Installed on aircraft“.

## 13. Batteries (0.108 – 0.123)

- [ ] Batteries majú rovnaké stĺpce ako Component changes plus **Remark** na konci.
- [ ] **Create new**: Install date = dnes, Component hours = 0; Select… pri NSN dopĺňa aj názov; Item name a S/N sú povinné.
- [ ] Termíny (dni, hodiny, obe) sa počítajú rovnako ako pri komponentoch.
- [ ] Tlačidlo Complete pri batériách nie je (batéria sa vymieňa novým riadkom alebo novým Install date).
- [ ] Staré batérie sú prevedené: Component = Type + System, Install date = pôvodný Date, Replacement due [days] = pôvodný Interval, Remark = pôvodná poznámka.
- [ ] **Install** a **Remove from aircraft** fungujú rovnako ako pri komponentoch (batéria ide do skladu a zo skladu); tlačidlo **Delete** zmaže riadok po potvrdení.

## 14. Store (0.108 – 0.123)

- [ ] Skupina **Store** pod Components (nepotrebuje vybrané lietadlo).
- [ ] **Component list**: stĺpce Item name, S/N, NSN, P/N, Component hours, Equipment, Events, Replacement due [days] / [hours], In store since, Removed from, Last installed, Last removed, Remark; zoznam je spoločný pre všetky lietadlá.
- [ ] Tlačidlá v lište: **Create new** (predtým Add; In store since = dnes), **Edit**, **Delete (scrap)** (predtým Remove; po potvrdení sa diel zo skladu vyradí; zápis sa objaví v History).
- [ ] **Create new / Edit:** Item name a S/N sú povinné; **Select…** pri NSN doplní Item name a P/N; prázdny Item name sa doplní z NSN; Component hours je pri Create new predvolene 0; okno sa volá **New store item**.
- [ ] **History** (tlačidlo v lište): okno s každým pohybom do skladu (Into store – demontáž z lietadla, ručné vytvorenie) a zo skladu (From store – montáž na lietadlo, vyradenie) s dátumom, dielom, S/N, NSN, P/N, náletom, **lietadlom**, poznámkou a používateľom; najnovšie hore; pole **Filter** zúži zoznam.
- [ ] Po Remove from aircraft a Install sa v History objavia zodpovedajúce riadky s trupovým číslom lietadla; ručné vytvorenie a vyradenie v sklade sa zapíšu bez lietadla.
- [ ] Diel po demontáži z lietadla má vyplnené **Last installed** (Install date) a **Last removed** (Removal date).
- [ ] **Tool list**: karty **Tools** a **Calibration** (pozri časť 25).
- [ ] Roly: v Administration > Roles sú obe karty; rola bez oprávnenia ich nevidí.

## 15. Hoist, IAFTS a FRIESBAR (0.109 – 0.123)

- [ ] Tlačidlo Installed / Not installed už neexistuje; na stránke **Components > Hoist** (aj pri lietadle bez hoistu) sú **Install equipment** a **Remove equipment**.
- [ ] **Remove equipment:** výber Equipment (len z namontovaných), Removal date, Remark (pole S/N už nie je – berie sa S/N zapísané pri lietadle); hlavné tlačidlo okna sa volá **Remove from aircraft**; vybavenie sa uloží do Store > Component list (stĺpec Equipment, pri hoiste aj Events), príznak lietadla sa vypne.
- [ ] **Install equipment:** tlačidlo **Select item** (alebo výber Equipment pre nové vybavenie), Install date, Hoist events a Hoist cycles (pozri časť 27; pole S/N nového vybavenia už nie je – dá sa doplniť cez Edit S/N); príznak lietadla sa zapne a udalosti sa zapíšu; tlačidlo OK sa volá **Install**.
- [ ] **Create new** v okne Install equipment založí nové vybavenie v sklade (Equipment, S/N povinné, pri hoiste Events a Hoist cycles) a vráti sa do okna Install equipment s ním vybratým.
- [ ] Demontáž hoistu na jednom lietadle a montáž toho istého kusa na druhé: udalosti sa prenesú so skladom.
- [ ] IAFTS a FRIESBAR sa montujú a demontujú rovnako.
- [ ] Horná tabuľka **Equipment on this aircraft** (vybavenie na tomto lietadle) má štyri stĺpce; pri namontovanom hoiste je v štvrtom stĺpci aktuálny počet udalostí (**Events: N**); ak nie sú zapísané, zobrazí sa „not recorded“.
- [ ] Po zadaní nových udalostí hoistu (alebo po výmene kusa) sa údaj Events v hornej tabuľke aktualizuje.
- [ ] Pod prehľadom vybavenia je mriežka **plánovaných prác na hoiste** s rovnakými stĺpcami ako Planned inspections; filter Type: All / Hours / Days / Combi / **Cycles**; Planned inspections práce hoistu nezobrazujú.
- [ ] Tlačidlo **Edit S/N** doplní S/N namontovaného vybavenia (HOIST, IAFTS, FRIESBAR); S/N vybavenia sa pri Remove equipment / Install equipment prenáša so skladom.
- [ ] **Práce idú s vybavením:** po **Remove equipment** hoistu práce (vrátane cyklov a histórie vykonaní) zmiznú z lietadla a uložia sa k položke skladu; v okne Install equipment je pri položke „N works“; po **Install equipment** na ktorékoľvek lietadlo sa práce vrátia. Práce v hodinách si zachovajú zostávajúci potenciál (Rem. potential rovnaký ako pred demontážou); práce podľa dátumu a cyklov sa nemenia.
- [ ] To isté platí pre **IAFTS** a **FRIESBAR** (práce s týmto slovom v Insp # alebo Inspection name idú s vybavením).
- [ ] Nové vybavenie bez uložených prác dostane z aktívnych položiek šablóny tie, ktoré lietadlo ešte nemá.
- [ ] Tlačidlá v lištách sú v skupinách oddelených zvislou čiarou (Create new / Edit / Delete | Complete / History | Install / Remove | …).

## 16. Karty, okná a tlačidlá (0.114 – 0.122)

- [ ] **Overview** má stĺpec **Open messages** (počet otvorených bulletinov; žltá, červená pri omeškaní); otvorené správy sú aj v **Due list** (podľa dátumu alebo limitu hodín, platí skorší).
- [ ] **Aircraft info** je v strede obrazovky; **Prevádzkyschopnosť** je karta na celú šírku s dôvodmi v dvoch stĺpcoch a nič sa neorezáva; tabuľka **Najbližšia práca** vypĺňa šírku; pri vybavení (Hoist / IAFTS / FRIESBAR) je „Installed · S/N …“ (alebo „S/N not recorded“), pri nenamontovanom „Not installed“ so S/N a počtom prác v sklade.
- [ ] **Planned inspections** a stránka Hoist: stĺpce Tolerance - a Tolerance + sú zlúčené do jedného **Tolerance -/+** v tvare „-2/+5“ (chýbajúca hodnota = 0, „-0/+0“).
- [ ] Všetky dialógy sa otvárajú **v strede obrazovky**, dajú sa zväčšiť a maximalizovať; polia a poznámky sa pri zväčšení rozťahujú. Výnimka: prihlasovacie okno má pevnú veľkosť.
- [ ] Všetky tlačidlá majú rovnakú výšku a štandardnú šírku; text sa nikdy neorezáva. Farby: Add / Create new / Save zelené, Edit modré, Delete červené.
- [ ] Všetky tlačidlá, ktoré mažú riadok alebo údaje, sa volajú **Delete** (slovensky Zmazať). Výnimky: **Remove from aircraft** (Demontovať) a v sklade **Delete (scrap)**.
- [ ] Terminológia: montáž sa v UI volá **Install** (slovensky Montovať), demontáž **Remove from aircraft** (Demontovať); nikde sa nezobrazuje starý názov Mount / Dismount.

## 17. Poruchy a lety (0.120)

- [ ] **Maintenance records**: tlačidlo **New fault** (predtým Add) otvorí okno novej poruchy; **Technician** (PID) je predvolene prihlásený používateľ.
- [ ] V okne novej poruchy je vedľa **Save as template** tlačidlo **Close fault**: poruchu rovno uzavrie a uloží ako uzavretú (Date action = dnes, ak nie je vyplnený; Technician 1 = prihlásený, ak nie je vyplnený); chýbajúce povinné polia (dátum zápisu, status, systém, popis poruchy, popis vykonanej práce, Technician 1) sa nahlásia a nič sa neuloží.
- [ ] **Flight log**: tlačidlo **Add flight** (predtým Add) a hneď vedľa **Add multiple flights**; v okne hromadného zadania funguje Paste z Excelu, import `.xlsx` a vzor.
- [ ] Polia v dialógoch letu a poruchy (Nový / Upraviť let, Nová porucha, Upraviť záznam, Uzavrieť poruchu) majú **tooltip**.

## 18. Duplicitné S/N a NSN (0.122)

Pravidlo: **S/N je jedinečné v rámci jedného NSN** (iné NSN môže mať rovnaké S/N). Vybavenie (hoist, IAFTS, FRIESBAR…) je jedinečné podľa S/N medzi vybavením.

- [ ] Vytvorte komponent (Component changes, Batteries, Store) s S/N, ktoré už existuje pri tom istom NSN – zobrazí sa **S/N already exists** a uloženie sa nepodarí.
- [ ] Rovnaké S/N pri **inom** NSN sa dá uložiť.
- [ ] S/N bez NSN sa dá uložiť, ale zobrazí sa upozornenie **Missing NSN** (varovanie, záznam sa uloží).
- [ ] NSN s pomlčkami aj bez nich (a bez ohľadu na veľkosť písmen) sa považuje za to isté NSN.
- [ ] Zmena S/N alebo samotného NSN v Edit sa kontroluje rovnako; presun dielu medzi lietadlom a skladom (Install / Remove from aircraft) duplicitu nehlási (je to ten istý kus).
- [ ] Hoist / IAFTS / FRIESBAR (aj vybavenie v sklade): S/N musí byť jedinečné medzi vybavením bez ohľadu na NSN.
- [ ] S/N **temporary** (bez ohľadu na veľkosť písmen) – pre agregát bez sériového čísla: dá sa zadať pri ľubovoľnom počte kusov, nepovažuje sa za duplicitu (ani vo VERIFY_DB) a nehlási chýbajúce NSN.
- [ ] Administration > Data transfer > **VERIFY_DB**: pribudla ôsma kontrola **Duplicate serial numbers (S/N)**; staré duplicity v databáze sa vypíšu (neopravujú sa automaticky); bez duplicít je výsledok OK.

## 19. NSN list a Roles – rozloženie a tlačidlá (0.122)

- [ ] **NSN list**: ľavá tabuľka (NSN) zaberá približne **2/3** šírky, pravá (P/N varianty) približne **1/3**; pomer ostáva po otvorení stránky, zmene veľkosti okna aj po prepnutí kariet; po ručnom posunutí deliča sa pomer drží podľa novej polohy.
- [ ] Nad tabuľkami sú popisy: **NSN list** a **P/N variants of the selected NSN**.
- [ ] Tlačidlá majú jasné názvy: **Add NSN**, **Edit NSN**, **Delete NSN**, **Add P/N**, **Edit P/N**, **Delete P/N**.
- [ ] **Delete NSN** zmaže NSN aj s P/N po potvrdení; **Delete P/N** zmaže len vybraný variant.
- [ ] **Roles**: horná a dolná tabuľka sú v pomere približne 2/3 a 1/3 (rovnako sa chovajú po zmene veľkosti okna).

## 20. Audit log a nastavenia bezpečnosti (0.122)

- [ ] **Audit log**: nad tabuľkou je počet riadkov a **veľkosť databázy v MB** (Database size: X.X MB).
- [ ] **Settings > Security**: tlačidlo **Show key** (po zadaní hesla administrátora zobrazí technický kľúč).
- [ ] **Settings > Security > Delete key** (predtým Delete; zmaže súbor `db.key`) a **New db password** (nové heslo databázy; aplikácia sa zatvorí, prešifruje databázu a spustí znova; oprava v 0.124 – predtým sa po potvrdení nič nestalo). **Tieto dve funkcie skúšajte len na kópii demo databázy** – po zmazaní kľúča je potrebné heslo databázy; po zmene hesla si ho zapíšte.
- [ ] Po **Delete key** je tlačidlo zablokované (súbor už neexistuje); akcia sa zapíše do Audit logu (`security.key_deleted`).
- [ ] Po **New db password** sa databáza otvorí s novým heslom; so starým heslom sa neotvorí.

## 21. Demo databáza priamo v aplikácii (0.124)

- [ ] **Settings > Security > Create demo db**: okno s výberom miesta (predvolene priečinok Exports, `demo_logbook.db`); existujúci súbor sa nahradí len po potvrdení; po vytvorení sa zobrazí súbor a demo prihlásenia. Akcia sa zapíše do Audit logu.
- [ ] Pri prvom spustení (nová inštalácia bez databázy) je v okne prvého spustenia tlačidlo **Create demo database**: možnosť použiť ju ako databázu tohto PC (aplikácia sa reštartuje) alebo ju len uložiť do súboru.
- [ ] Demo databáza nie je šifrovaná; po použití ako databázy PC si aplikácia vyžiada heslo databázy a zašifruje ju.

## 22. PMD, PMS a PMI (0.125, 0.129 – 0.131)

- [ ] **PMD / PMS / PMI** sú v skupine **Operations** (za Maintenance records), v poradí PMD, PMS, PMI.
- [ ] **PMD:** tlačidlo **Perform PMD** (predtým Add) – čas je povinný, dvaja technici (Technician 1 predvolene prihlásený, Technician 2 voliteľný), oznam s platnosťou (Valid until, 7 dní vrátane času). Dvojklik na riadok PMD = Perform PMD; úprava záznamu ostáva tlačidlom **Edit**.
- [ ] **PMS / PMI:** hore sú práce zo šablóny prehliadok daného druhu (Insp #, Inspection name, Last done, Next, Rem. potential, Next date, Rem. days) s farbami ako v Planned inspections (červená do 5, žltá 5 – 10); dole je história vykonaní (Date, Work, Hours at completion, Technician 1, Technician 2, Inspection Record Number, Remark). Po otvorení karty nie je vybraný žiadny riadok (farba nie je prekrytá výberom).
- [ ] Tlačidlo **Perform PMS** / **Perform PMI** (dvojklik na prácu robí to isté): dialóg s prácou, dátumom vykonania, Inspection Record Number, Technician 1 / 2 a Remark; hlavné tlačidlo sa volá Perform PMS / Perform PMI (nie Save).
- [ ] **Pokrytie:** po vykonaní PMI sa k rovnakému dátumu vykonajú aj práce PMS a PMD (v histórii poznámka „Covered by PMI“); pri PMD sa zapíše záznam do tabuľky PMD.
- [ ] Staré ručné záznamy PMS / PMI sú v histórii s poznámkou „Manual record“.

## 23. Counters a Inspection kinds (0.128)

- [ ] **Records > Code lists > Counters**: stĺpce Name, Note, Formula [days], **System**; systémové počítadlá (hours, day, month, year, special) sa nedajú upraviť ani zmazať; `year360` má upraviteľný vzorec (predvolene 360); vlastné počítadlo sa dá pridať, upraviť a zmazať, kým ho nepoužíva položka šablóny.
- [ ] **Code lists > Inspection kinds**: PMD, PMS, PMI + vlastné, stĺpec **Covers** (PMI pokrýva PMS a PMD); používaný druh sa nedá zmazať, premenovanie sa prenesie do šablóny.
- [ ] **Templates > Inspection template**: pole **Counter** (nahrádza pôvodný Type) – interval sa zadáva v jednotke počítadla (hours = FH, day / month / year / year360 = čas); u hodinových prác je **Calendar limit counter** a **Inspection kind**; stĺpec Sort je skrytý, prvý stĺpec (názov) je zmrazený; v lište je textový **Filter** (aj v Service bulletin template).
- [ ] Mesiace a roky sa počítajú kalendárne (31. v mesiaci → koniec kratšieho mesiaca).
- [ ] **Planned inspections:** filter Kind; stĺpec Counter ukazuje Days / Months / Years; poradie stĺpcov Insp #, Inspection name, Type (zmrazené Insp # a Inspection name).
- [ ] Export a import šablóny plánovaných prác má stĺpce Calendar limit counter a Inspection kind; starý súbor (Days / Hours / Special) sa načíta.

## 24. Dvojklik = vykonanie (0.131 – 0.132)

- [ ] **Maintenance records:** dvojklik na otvorenú poruchu otvorí **Close fault**; dvojklik na uzavretý záznam otvorí Edit.
- [ ] **Planned inspections**, práce na stránke **Hoist:** dvojklik = **Complete**.
- [ ] **Service bulletins:** dvojklik na otvorenú správu = Complete; uzavretá správa sa dvojklikom nemení.
- [ ] **PMD / PMS / PMI:** dvojklik = Perform (časť 22).
- [ ] **Batteries** a **Component changes:** dvojklik = **Component info** (od 0.167 aj pri batériách; predtým pri batériách Replace). **Flight log** a ostatné tabuľky: dvojklik = **Edit** (bez zmeny).

## 25. Store > Tool list, Journal, Engine a poradie stĺpcov (0.131)

- [ ] Karta **Calibrations** v Records už neexistuje; kalibrácie sú v **Store > Tool list** na karte **Calibration**, nástroje na karte **Tools** (rovnaké stĺpce, ten istý zoznam).
- [ ] **Add** je len na karte Tools; tlačidlo **Send to calibration** presunie vybraný riadok z Tools do Calibration, **Return to tool list** ho vráti; presun sa zapíše do Audit logu; **Save as Excel** uloží zobrazené riadky zobrazenej karty.
- [ ] Rola, ktorá mala oprávnenie na Calibrations, ho má teraz na Tool list.
- [ ] **Journal:** všetky poznámky pod sebou v jednom posúvateľnom poli (najnovšia hore; čas, user, celý text), bez zoznamu a detailu.
- [ ] **Components > Engine:** nová karta, zatiaľ iba „Under construction“.
- [ ] Poradie a zmrazenie stĺpcov: **Planned inspections** a **Hoist** (Insp #, Inspection name, Type; Kind a Counter sa nezobrazujú), **Service bulletins** (Insp. no. a Description zmrazené, potom Type), **Batteries** (Item name zmrazený). Pri vodorovnom posune ostanú zmrazené stĺpce na mieste.

## 26. Názvy tlačidiel akcií a Add (0.133)

- [ ] Tlačidlá, ktoré niečo vykonávajú, sa nevolajú Save: **Complete** (prehliadky aj Service bulletins), **Perform PMS / Perform PMI**, **Defer** (odklad poruchy), **Close fault**, **Remove from aircraft** (aj pri vybavení), **Install**.
- [ ] Dialógy pridania majú tlačidlo **Add**, nie Save: nová porucha (**New fault**), Add flight, Add multiple flights, Add aircraft, Add aircraft type / version, Add code, Add user, Add role (aj kópia roly), Add template item, Add NSN, Add P/N, New note, New store item, Add row v tabuľkách. Výnimky: **Create new** (komponenty, batérie, sklad) a **Save as template**.
- [ ] Dialógy úpravy (**Edit**) majú tlačidlo **Save** a ukladajú len zmenené polia.
- [ ] **Close fault:** povinné pole Description work carried out / Corrective action má názov tučný a podčiarknutý.

## 27. Hoist – Install, cykly a prehľad (0.133)

- [ ] **Remove equipment (Remove from aircraft)** hoistu: v okne nie je pole S/N.
- [ ] **Install equipment** hoistu: pole **Hoist events** je predvolene z položky skladu, inak **0**; nové pole **Hoist cycles** je predvolene z položky skladu, inak **0**; pole S/N nového vybavenia nie je (doplní sa cez Edit S/N). Hodnota cyklov sa zapíše do práce hoistu (stĺpec Cycles v tabuľke Hoist).
- [ ] Horná tabuľka **Equipment on this aircraft** ukazuje vedľa udalostí aj cykly, napr. `Events: 3500   Cycles: 10.00`.
- [ ] Tlačidlo **Add cycles**: okno nemá pole Hoist S/N (berie sa S/N namontovaného hoistu); polia majú **tooltip** (aj v Edit).
- [ ] Scenár: odmontujte hoist, namontujte ho na iné lietadlo – udalosti aj cykly sa prenesú so skladom.

## 28. Ďalší termín od vykonania a oprava náletu pri vykonaní (0.134 – 0.136)

- [ ] **Planned inspections:** vykonajte prácu s intervalom 40 FH o hodinu skôr (v tolerancii mínus) – ďalší termín je **vykonanie + 40 FH**, nie pôvodný termín + 40. Rovnako pri dátumových prácach (dátum vykonania + interval).
- [ ] V dialógu Complete je text „The next due is calculated from the date of completion.“
- [ ] Pri hodinových prácach je v dialógu Complete pole **Set aircraft hours (optional)**: ak ho vyplníte, nálet vykonania je vaša hodnota (nie nálet z Flight logu); prázdne pole = nálet k dátumu vykonania. Pri práce na Hoist ide o cykly (**Set hoist cycles**).
- [ ] Tlačidlo **Edit** poslednej výmeny: pole Set aircraft hours / hoist cycles je predvyplnené uloženou hodnotou a dá sa opraviť; zmena sa zapíše do histórie.
- [ ] Stĺpce v tabuľke prác sa volajú **Aircraft hours done** (nálet pri poslednom vykonaní) a **Aircraft hours actual** (aktuálny nálet lietadla); na stránke Hoist **Done (FH / cycles)** a **Actual (FH / cycles)**.

## 29. Batteries – Replace a História výmen (0.135; od 0.167 nahradené, pozri časť 43)

> Výmena batérie na mieste (nálet späť na nulu) sa od 0.167 už nepoužíva: **Replace** pri batérii teraz vymení batériu za nový kus a stará ide do skladu (časť 43). Body nižšie už neplatia.

- [ ] Karta **Batteries** (Inspections) má tlačidlo **Replace**: vyberte batériu, dátum výmeny a potvrďte – **Date of replacement** sa nastaví, nálet batérie sa vynuluje a riadok už nie je červený (po výmene sa prepočíta termín).
- [ ] Dvojklik na riadok batérie otvorí **Replace**; úprava batérie je tlačidlom Edit.
- [ ] **History** pri batérii ukazuje históriu výmen (dátum, S/N, názov, poznámka) a nepýta S/N; **Undo** pri batériách nie je.
- [ ] Batéria s dvojitým limitom (dni aj hodiny): po Replace platí nový termín od dátumu výmeny aj nový nálet 0.

## 30. Add multiple flights – Paste a okno Informácie o lietadle (0.133.3)

- [ ] **Flight log > Add multiple**, tlačidlo **Paste**: skopírujte obyčajný text (nie bunky z Excelu) – zobrazí sa hlásenie „The clipboard does not contain table rows. Copy cells from Excel first.“ a dátum zostane nezmenený. Skopírované bunky z Excelu sa vložia ako riadky; riadok bez dátumu dostane predvolený dátum okna.
- [ ] **Aircraft info:** kartu Aircraft vidíte celú (aj spodné riadky Engine S/N); pri malom okne sa obsah posúva a tlačidlá nič neprekrývajú.
- [ ] **Templates > Inspection template** a **Service bulletin template**: roly bez oprávnenia na správu šablón (napr. `user`) tlačidlá Add / Edit / Import nevidia a pod tabuľkou je vysvetľujúci text; `mtx_eng`, `head_eng` a `admin` ich vidia, ak má ich organizácia voľbu Can change templates (od 0.180).

## 31. Hoist a vybavenie (0.136)

- [ ] **Hoist:** pod prehľadom vybavenia je upozornenie, že sivé riadky sú práce na nenamontovanom vybavení a FRIES / IAFTS sa montuje v **Components > Hoist (Install)**.
- [ ] **Close fault:** Disc hours a Landings sa zapisujú pri vzniku poruchy (predvyplnené aktuálnymi súčtami lietadla); pri uzavretí poruchy sa nálet ani pristátia nezadávajú.

## 32. Component info, História skladu a lietadla, Store overview, Engine (0.138)

- [ ] **Store > Component list:** dvojklik na riadok alebo tlačidlo **Component info** otvorí okno s údajmi dielu (Item name, S/N, NSN, P/N, kde je, hodiny, termíny výmeny, Remark) a pod nimi históriou pohybov dielu (vstup do skladu, montáže, demontáže); históriu možno vytlačiť alebo uložiť ako PDF. Úprava riadka je tlačidlom Edit.
- [ ] **Components > Component changes:** dvojklik na riadok alebo tlačidlo **Component info** otvorí to isté okno pre namontovaný diel (s aktuálnym náletom komponentu).
- [ ] Tlačidlo **History** v Store sa volá **Store history**, vo Výmenách komponentov **Aircraft history** (montáže a demontáže dielov vybraného lietadla, najnovšie navrchu).
- [ ] Tlačidlo **Store overview** ukáže počty a sumy skladu (kusy, rôzne položky, kusy bez NSN, súčet hodín, najstarší kus, pohyby za posledných 30 dní) a karty By item / By aircraft; zobrazenú kartu možno vytlačiť alebo uložiť ako PDF.
- [ ] Skupina **Schedules** už neexistuje; **HIT** a **ENG / APU history** sú v **Components > Engine** (karty). Role s oprávnením na ne ich vidia aj tam.

## 33. Stav komponentu RED X a filter v Store history (0.139)

- [ ] **Remove from aircraft** (komponent alebo batéria): nepovinné pole **Status code** s voľbou prázdne / RED X. Po uložení je diel v sklade s týmto stavom, riadok je červený a **Status since** = dátum demontáže.
- [ ] **Install** (montáž zo skladu): po výbere položky sa **Status code** predvyplní jej stavom; zmenou stavu (prázdne ↔ RED X) sa Status since nastaví na dátum montáže; ak stav nezmeníte, dátum ostane pôvodný.
- [ ] **Store > Component list > Edit:** stĺpec Status code ponúka len prázdne a X; zmena stavu nastaví Status since na dnešný dátum; iná úprava (napr. S/N) dátum nemení. Stĺpec Status since sa neupravuje.
- [ ] **Component info** ukazuje Status code a Status since (červene pri RED X) v sklade aj na lietadle.
- [ ] **Store history:** do poľa Filter zadajte NSN (aj bez pomlčiek) a / alebo názov – tabuľka sa zúži a vedľa počtu riadkov je **In store now**: počet položiek, ktoré sú teraz v sklade a filtru zodpovedajú (v zátvorke počet neprevádzkyschopných). Pri **Aircraft history** sa počet „v sklade“ nezobrazuje.

## 34. Tabuľky: tlačidlá bez výberu, skratky, filter, triedenie (0.139.2 – 0.146)

- [ ] Po otvorení karty (napr. Planned inspections, Maintenance records, Code lists) sú **Edit / Delete / Complete / History** vypnuté a **jasne zosivené**; po výbere riadka sa zapnú. Rola bez práva tlačidlo nevidí.
- [ ] Skontrolujte aj **Code lists** (Edit / Delete), **Aircraft types / versions** a **Templates** (Edit, Deactivate, Activate): bez vybraného riadka sú vypnuté.
- [ ] Skratky v tabuľke: **Enter** = Edit, **Insert** = Add, **Delete** = Delete (s potvrdením), **F5** = obnoviť, **Ctrl+F** = skok do filtra, **Esc** = vymaže filter. Skratka nefunguje, ak je tlačidlo skryté alebo vypnuté.
- [ ] **Pravé tlačidlo** na riadku vyberie riadok a ukáže menu s akciami lišty (nedostupné sú sivé).
- [ ] Filter: popis **Search…**, tlačidlo **×** vymaže text, vedľa poľa je počet **12 / 340 rows** (aktualizuje sa pri písaní).
- [ ] Klik na hlavičku stĺpca zmení triedenie, **vybraný riadok ostane vybraný**; po zatvorení a otvorení karty (aj po reštarte) sa triedenie pamätá.
- [ ] Prázdna tabuľka ukáže **No rows**; ak riadky skryl filter, **No rows match the filter**.
- [ ] Vybraný červený / žltý riadok si ponechá farbu stavu (je len tmavší); polia len na čítanie v dialógoch sú viditeľne šedé.

## 35. Dialógy a hlásenia (0.141 – 0.143, 0.147)

- [ ] **Ctrl+Enter** v dialógu (aj z viacriadkového poľa) uloží ako tlačidlo Save / Add.
- [ ] Potvrdenia a hlásenia sú v okne vo vzhľade aplikácie (svetlý aj tmavý režim).
- [ ] Pri chybe v dialógu (napr. prázdne povinné pole) sa **zameria a zvýrazní chybné pole**; toast s textom chyby ostáva.
- [ ] V dialógoch sa neopakuje nadpis rovnaký ako titulok okna.

## 36. Fleet overview, tooltipy, farby a okno (0.148 – 0.152)

- [ ] **Fleet overview > Columns...**: odškrtnite stĺpce – po OK zmiznú a po reštarte ostanú skryté; Tail number sa skryť nedá. **Reset layout** vráti šírky, poradie, skryté stĺpce aj triedenie. **Save as Excel** obsahuje všetky stĺpce, **Save as PDF** a tlač len zobrazené (od 0.174, časť 52).
- [ ] Popisky tlačidiel (podržte myš): Add, Edit, Delete, Refresh majú skratku; Save as Excel / Save as PDF, Close fault, Defer, History, Complete, Reopen, Set role, Reset password, Deactivate / Activate, Archive / Unarchive majú vysvetlenie.
- [ ] **Due list** má pri karte červený odznak s počtom splatných položiek; v titulku okna je trupové číslo vybraného lietadla (po prepnutí lietadla sa mení).
- [ ] Pod tabuľkami s termínmi (Planned inspections, Hoist, komponenty, Due list, Forecast) je **legenda farieb** a zodpovedá farbám riadkov.
- [ ] Okno zväčšite / zmenšite, maximalizujte a zrušte maximalizáciu: **vráti sa na poslednú normálnu veľkosť a polohu**.

## 37. Odznaky pri kartách a prepínač vzhľadu (0.153 – 0.154)

- [ ] Odznak (červené číslo) sa ukáže pri kartách **Planned inspections, Batteries, Components, Hoist, Service bulletins** (počet položiek po termíne alebo v tolerancii plus) a pri **PMD / PMS / PMI** (práce po termíne + neplatné PMD). Po vykonaní práce sa číslo zmenší, karta bez položiek odznak nemá; popisok ukáže počet.
- [ ] Pri **Maintenance records** sa počítajú **len otvorené poruchy RED X** (otvorená porucha so symbolom „+“ sa nepočíta). Karta **Engine** odznak zatiaľ nemá.
- [ ] **Prepínač svetlý / tmavý režim** (v hlavičke vedľa tlačidla Mode a na prihlasovacom okne) je jeden spojený prvok s ikonami slnka a mesiaca; aktívna polovica je zvýraznená; kliknutie na druhú polovicu prepne vzhľad. Na prihlasovacom okne je menší. Skontrolujte pri 100 %, 125 % a 150 % škálovania.

## 38. Status symbols – popis, farba riadku, vplyv na prevádzkyschopnosť (0.155)

- [ ] **Records > Code lists > Status symbols** má stĺpce **Description**, **Row colour** a **Affects serviceability**; Add / Edit ich ponúkne (farba: None, Red, Yellow, Gold, Light green, Purple; vplyv: No / Yes).
- [ ] Predvolene má **Yes len RED X** (červená); symbol „+“ má žltú farbu a vplyv No.
- [ ] **Operations > Maintenance records:** otvorené poruchy sa farbia podľa nastavenia symbolu (nie všetky červené); uzavreté poruchy bez farby; odložená porucha (Defer) je žltá, po prekročení odkladu červená.
- [ ] Zmeňte pre symbol „+“ vplyv na Yes – lietadlo s otvorenou poruchou „+“ je **UNSERVICEABLE** (Aircraft info / Fleet overview uvádza dôvod); po návrate na No sa stav vráti. Otvorená porucha „+“ už nespôsobuje LIMITED.
- [ ] Na existujúcej databáze po aktualizácii zostanú ostatné údaje nezmenené a nové stĺpce majú predvolené hodnoty.

## 39. Undo (0.156 – 0.157)

- [ ] V hlavičke je **malé tlačidlo so šípkou späť**, vľavo od prepínača svetlý / tmavý režim; na všetkých stránkach je na rovnakom mieste. Bez zmeny je vypnuté (tlmené).
- [ ] Uložte novú zmenu (napr. **Add** letu, **Edit** záznamu údržby, **Delete** riadka) – tlačidlo sa zapne **len na tejto stránke a pri tomto lietadle**; na inej stránke je vypnuté. Popisok ukáže, čo sa vráti.
- [ ] Klik vráti **poslednú zmenu** (pridaný riadok zmizne, upravené hodnoty sa vrátia, zmazaný riadok sa obnoví – aj lietadlo s jeho letmi) a v stavovom riadku je hlásenie. Druhý krok späť **nie je** (len 1 krok).
- [ ] Po zatvorení a opätovnom otvorení aplikácie ani po prihlásení iného používateľa sa nedá vrátiť zmena z predchádzajúceho behu.
- [ ] Nevracia sa: používatelia, roly a heslá, nastavenia, hromadný import a obnova zo zálohy. Ak sa údaje medzitým zmenili tak, že zmenu nejde vrátiť, zobrazí sa upozornenie a nič sa nezmení.

## 40. Popisky šablón a NSN list (0.158)

- [ ] **References** (Planned inspections, Due list): popisok vysvetľuje, že otvorí tabuľku referencií len na čítanie.
- [ ] **Templates > Inspection template:** popisky tlačidiel **Update on aircraft**, **Import from aircraft data**, **Copy from version** a **Activate** zodpovedajú tomu, čo tlačidlo robí; pri **Service bulletin template** má Update on aircraft popisok o aktualizácii otvorených správ.
- [ ] **Records > NSN list:** popisky tlačidiel **Import** a **Export** (Excel, hárok nsn_list).

## 41. Farebné limity, odtiene a export vpravo (0.158.6 – 0.161)

- [ ] **Batérie:** v Batteries vykonajte **Replace** (od 0.167 výmena za nový kus, časť 43) s termínom výmeny v dňoch (napr. 90 dní) – nová batéria je **žltá**, nie červená. Pri 0 dňoch alebo po termíne je červený. Legenda pod tabuľkou sa zobrazí hneď po vykonaní.
- [ ] **Hodinový limit batérie / komponentu:** zostatok do 100 FH je žltý, červený až pri 0 FH alebo po termíne.
- [ ] **Export a tlač vpravo:** na stránkach s exportom (Flight log, Planned inspections, Due list, Reports, …) sú Save as Excel, Print preview, Print a Save as PDF **vpravo v prvom riadku lišty**, vždy v tomto poradí, Save as PDF úplne vpravo. V úzkom okne idú do vlastného riadka vpravo, text tlačidiel sa neskracuje.
- [ ] **Code lists > Colour limits** (ako head engineer alebo admin): tabuľka pravidiel so stĺpcami Used on, Red below, Yellow up to. **Edit** zmení vybrané pravidlo (zadajte napr. Red below 10) – po uložení sa farby riadkov a legenda na príslušných stránkach zmenia. Neplatná hodnota (záporná, druhý limit pod prvým) sa odmietne.
- [ ] **Default** vráti vybrané pravidlo na predvolené hodnoty, **Default all** všetky. Ako bežný používateľ (user, mtx_eng) tlačidlá Edit / Default nie sú dostupné a limity sa nedajú meniť.
- [ ] **Code lists > Row colours:** zmeňte odtieň farby (napr. červenú) pre svetlý a tmavý režim; odtieň, na ktorom by text nebol čitateľný, sa odmietne. Po opätovnom zobrazení stránky sú riadky v novom odtieni; tlač a PDF ostávajú vždy vo svetlých odtieňoch.
- [ ] **Service bulletins:** pod tabuľkou je legenda (červená, zlatá, svetlozelená); po zmene limitu AWR v Colour limits sa legenda aj farby riadkov zmenia.
- [ ] **Settings > General** a **Settings > Backup:** tlačidlo **Default** vráti hodnoty karty na predvolené (nie cesty a nie Security); zmena sa uloží až tlačidlom Save, po Cancel nič.

## 42. Kalendár údržby a plánovanie (0.162 – 0.165)

- [ ] **Operations > Maintenance calendar** je na konci skupiny Operations. Predvolený filter je od 0.173 **Selected aircraft** (lietadlo z bočného panela, rozbalené; časť 51). Pre kroky s celou flotilou zvoľte **All aircraft**: lietadlá sú **zbalené** (okrem už rozbalených); kliknutím na +/- sa lietadlo rozbalí (pod ním riadok na každú položku), po Refresh ostane rozbalené.
- [ ] Filter **Day / Week** zmení mierku (dni, ISO týždne W51), horizont **30 / 60 / 90 / 180** dní. Dnešok je zvislá čiara, víkendy sú podfarbené. Položky po termíne sú červené v stĺpci dnešného dňa.
- [ ] Termín je **kosoštvorec** vo farbe ako vo Forecaste; pri hodinovej položke (odhad z priemerného náletu) je šrafovaný s čiarkovaným obrysom. Tooltip nad značkou ukáže Aircraft, Type, Item, Next, Remaining FH, FH/day, Forecast date, Days, Basis.
- [ ] Filter **All aircraft / Selected aircraft:** Selected ukáže len lietadlo vybrané v bočnom paneli (rozbalené); po zmene lietadla v paneli sa kalendár zmení. Bez vybraného lietadla sa zobrazí Select an aircraft.
- [ ] Dvojklik na **názov položky** vľavo otvorí kartu, kde položka je (Planned inspections, Batteries, Component changes) pre jej lietadlo.
- [ ] **Plánovanie (MTXENG):** vyberte riadok položky a kliknite **Plan** (alebo dvojklik v časovej osi) – zadajte Planned date, Duration [days], Note, Save. Na riadku je pruh plánu; **termín (kosoštvorec) sa nezmení**.
- [ ] **Ťahanie myšou:** pruh plánu sa dá posunúť po dňoch; ťahaním na prázdnom riadku sa vytvorí nový plán; Esc ťahanie zruší. Plán, ktorý končí po termíne (+ Tolerance +), je **červený** a pred uložením sa pýta potvrdenie; plán skôr ako termín − Tolerance − je **žltý**.
- [ ] **Delete** zruší plán vybranej položky (po potvrdení). Po **Complete** prehliadky plán zmizne.
- [ ] **Plan together with:** v okne Plan je pole Window [days] a zoznam ďalších prác toho istého lietadla s termínom v okolí plánu; začiarknuté práce dostanú po Save rovnaký dátum a trvanie (všetky naraz). Zoznam sa mení pri zmene dátumu, trvania a okna.
- [ ] V riadku lietadla je šrafovaný **pás „lietadlo v údržbe“** (zlúčené plány); tooltip ukáže obdobie, počet dní a prác, pri lietadle vľavo je súčet plánovaných dní (napr. – 12 d).
- [ ] Stĺpec **Planned date** je v Planned inspections, Batteries, Component changes a pri prácach na Hoist (pri viacdňovom pláne s počtom dní, napr. 15.01.2027 (3 d)); po zmene plánu v kalendári sa obnoví.
- [ ] Účet **TECH** (user) plány vidí, ale tlačidlá Plan a Delete nie sú dostupné a ťahanie nefunguje.
- [ ] **Print preview / Save as PDF** vytlačí zobrazený kalendár (na šírku, svetlé farby, pruhy plánov aj pás údržby).

## 43. Replace komponentov a batérií, Batteries v Components (0.166 – 0.167)

- [ ] **Components > Batteries:** karta je v skupine **Components** hneď pod Component changes (nie v Inspections). Tlačidlá majú rovnaké rozloženie ako pri Component changes: Create new, Edit, Delete | Install, **Replace**, Remove from aircraft | Component info, Aircraft history. Dvojklik na riadok otvorí Component info.
- [ ] **Replace – komponent** (Component changes, vyberte riadok): okno ukazuje hore Item name, NSN, P/N a S/N vymieňaného dielu. Povinné polia (tučné a podčiarknuté): **S/N**, **Manufacture date** (predvolene dnes) a **Install date** (predvolene dnes). **Component hours at install date** je predvolene 0; **Replacement due [days]** a **[hours]** sú predvyplnené zo starého dielu a dajú sa zmeniť.
- [ ] Po **Replace**: v tabuľke je nový riadok (rovnaký názov, NSN, P/N, nové S/N, dátum výroby a montáže, nálet) a starý komponent je v **Store > Component list** (Removed from = lietadlo, Last removed = dátum montáže nového). Zápis je v Aircraft history a v Store history.
- [ ] **Kontroly:** prázdne S/N, prázdny dátum výroby alebo montáže, dátum výroby po dátume montáže, dátum v budúcnosti, dátum montáže pred montážou starého dielu a S/N, ktoré už existuje pri tom istom NSN, sa odmietnu s hláškou; nič sa nezapíše (starý diel ostane na lietadle).
- [ ] **Replace – batéria** (Batteries): rovnaké okno a polia ako pri komponente; stará batéria ide do skladu, nová sa namontuje na jej miesto. Pôvodné „Replace“ batérie na mieste (vynulovanie náletu) už nie je.
- [ ] **Stav RED X:** vymenený diel je v sklade so stavom **RED X** (Status code X, Status since = dátum montáže nového) a v zozname je červený. V okne Replace je o tom poznámka.
- [ ] **Settings > General** (admin): začiarkavacie pole **Replaced parts get the status RED X in the store** (predvolene zapnuté); po vypnutí a uložení má vymenený diel v sklade stav prázdny. Ako bežný používateľ je pole vypnuté (nedá sa zmeniť). **Default** ho vráti na zapnuté.
- [ ] **Manufacture date:** nový stĺpec v Component changes, Batteries a Store > Component list; dá sa zadať aj v Create new / Edit. Dátum výroby ostáva dielu pri odobratí do skladu aj pri ďalšej montáži (Install).
- [ ] **Install – výber dielu:** v okne Select store item je nový stĺpec **Status code**; diely so stavom RED X sú červené.
- [ ] **Undo:** tlačidlo v hlavičke je výraznejšie – ikona šípky a text **Undo** na žltooranžovej výplni (svetlý aj tmavý režim), výška a šírka ako ostatné tlačidlá. Bez zmeny na stránke je vypnuté (tlmené); po zmene sa zapne a vráti poslednú zmenu. Hlavička sa pri zúženom okne nezalamuje.
- [ ] **Oprávnenia:** účet bez práva upravovať údaje (napr. rola bez Add / Remove na karte) Replace nevykoná.

## 44. Refresh – ručné načítanie novšej kópie zo zdieľaného disku (0.168)

Test vyžaduje dva PC (alebo dva účty Windows) so zapnutou synchronizáciou cez zdieľaný disk; nazvime ich **PC A** a **PC B**.

- [ ] V hlavičke je vľavo od tlačidla **Undo** tlačidlo **Refresh** (rovnaká výška a šírka ako ostatné tlačidlá; v svetlom aj tmavom režime). V režime **TEST** tlačidlo nie je viditeľné.
- [ ] **Bez novších údajov:** na PC A kliknite **Refresh** – v stavovom riadku sa zobrazí, že databáza je aktuálna a na zdieľanom disku sa nenašli novšie údaje.
- [ ] **Novšia kópia:** na PC B zmeňte údaj (napr. pridajte let) a počkajte pár sekúnd na zápis na zdieľaný disk. Na PC A kliknite **Refresh** – údaj sa načíta hneď (bez čakania 10 s nečinnosti); zostane vybrané lietadlo aj stránka a v stavovom riadku je správa o aktualizácii databázy.
- [ ] **Neuložené zmeny:** na PC A otvorte stránku s rozpracovanou zmenou, ktorá nie je uložená, a (po zmene na PC B) kliknite **Refresh** – zobrazí sa okno, že novšiu kópiu nemožno načítať, s dôvodom (neuložené zmeny na stránke). Po uložení alebo zahodení zmien a opakovaní **Refresh** sa kópia načíta.
- [ ] **Zmeny ešte nezapísané na zdieľaný disk:** na PC A urobte zmenu a hneď (pred zápisom na zdieľaný disk) kliknite **Refresh**, kým je na PC B novšia kópia – ak sa kópia nedá načítať, okno vysvetlí, že by sa vaše zmeny prepísali, že sa zapíšu automaticky do niekoľkých sekúnd a že treba skúsiť znova. Vaše zmeny sa **nestratia**.
- [ ] **Nedostupný zdieľaný disk:** odpojte sieť alebo disk a kliknite **Refresh** – okno oznámi, že zdieľaný priečinok nie je dostupný (a čo skontrolovať). Po pripojení **Refresh** funguje.
- [ ] **Undo na Windows 10:** po prihlásení a migrácii databázy zo zdieľaného disku sa aplikácia spustí bez chyby a tlačidlo **Undo** funguje (oprava 0.167.3).

## 45. Opravy – nálet pri výmene a montáži, dvojité limity (0.168.5 – 0.168.7)

- [ ] **Components > Component changes > Replace:** okno má pole **Aircraft hours at install** (predvolene aktuálny nálet). Vymeňte komponent s dnešným dátumom v deň, keď má lietadlo let, a zadajte nálet pred týmto letom: nálet starého dielu (v Store) a nového dielu sa delí na tejto hodnote, let sa nezapočíta obom.
- [ ] **Components > Hoist > Remove from aircraft / Install:** okná majú polia **Aircraft hours at removal / at install**. Pri staršom dátume a nezmenenom poli sa zostatok hodinových prác vybavenia počíta od náletu lietadla k tomuto dátumu.
- [ ] **Hoist – história po presune:** vykonajte prácu hoistu (**Complete**) s vyplneným **Inspection Record Number**, hoist demontujte a znova namontujte. Vykonanie ostane v **History**; v exporte databázy (Administration > Data transfer > **EXPORT_DB_XLSX**) sa pri ňom nestratilo ani Inspection Record Number.
- [ ] **Dvojitý limit (Combi):** hodinový a kalendárny limit sa posudzujú zvlášť a platí prísnejší; **Tolerance +** sa vzťahuje len na hodinový limit. Práca po kalendárnom termíne je červená (aj v Due list a v stave lietadla), aj keď hodiny ešte zostávajú.

## 46. Opravy – Flight log, záznamy, Undo vykonania, oprávnenia (0.168.7 – 0.168.15)

- [ ] **Flight log > Add flight:** záporný počet letov alebo hodín sa odmietne (hlásenie „a non-negative number is expected“); TGT a MARGIN môžu byť záporné.
- [ ] **Flight log:** let s dátumom v budúcnosti sa uloží s upozornením „The date of the flight is in the future - check the entry.“
- [ ] **Maintenance records:** záporné číslo (napr. Disc hours, Landings) sa odmietne; pri uzavretej poruche sa nedá vymazať **Technician 1**.
- [ ] **Undo last completion (MTXENG):** v Planned inspections pri dátumovej práci cez **Edit** začiarknite **Next due (manual)**, zadajte dátum a uložte; potom **Complete** a v **History** zvoľte **Undo last completion**. Vráti sa dátum vykonania aj ručný Next due; okno pred potvrdením vypíše, čo sa nevracia (plán v kalendári a spolu vykonané práce).
- [ ] **Oprávnenia:** vytvorte vlastnú rolu (kópia roly) a odoberte jej Add / Edit / Delete na Planned inspections (práva na Hoist ponechajte). S ňou sa demontáž ani montáž vybavenia IAFTS / FRIESBAR, ktoré má práce na tejto karte, nevykoná (hlásenie, nič sa nezmení). Rovnako hromadné uloženie šablóny vyžaduje oprávnenia podľa toho, čo mení. Predvolené roly pracujú ako doteraz.
- [ ] **Settings > Security > Create demo db:** za cieľ nie je možné vybrať databázu, s ktorou aplikácia práve pracuje.

## 47. Hlásenia a import z Excelu (0.168.18 – 0.169)

- [ ] **Reports > Aircraft status:** sekcia **Open service bulletins** obsahuje len otvorené správy vybraného lietadla (aj prekročené) so stĺpcami **Days left**, **Hours limit** a **Hours left**.
- [ ] **Reports > Period overview:** v Administration > Aircraft dajte jednému lietadlu s letmi v období **Archive**; pri **All aircraft** ostane v hlásení označené **(archived)**, rovnako v **Inspection completions**. Potom ho vráťte cez **Unarchive**.
- [ ] **Print preview / Save as PDF** hlásenia s veľmi dlhým textom (napr. Fault remarks): riadok, ktorý sa nezmestí na stranu, pokračuje na ďalšej.
- [ ] **Import z Excelu – starší export:** spustite **EXPORT_DB_XLSX**, potom zmeňte údaj (napr. pridajte let) a spustite **IMPORT_DB_XLSX** s tým súborom. Náhľad ukáže čas exportu a upozornenie „WARNING: the database was changed after this export. The import overwrites these newer changes.“ s počtom zmien a poslednou z nich; potvrdzovacia otázka to zopakuje. Ak nechcete zmeny prepísať, import nepotvrďte.

## 48. Kalibrácie náradia (0.170)

- [ ] **Store > Tool list > Add / Edit:** zadajte dátum nasledujúcej kalibrácie rovnaký alebo starší ako dátum poslednej – okno upozorní „Check the dates: the next calibration is not after the last calibration.“; uložiť sa dá aj tak.
- [ ] **Return to tool list:** pri nástroji, ktorému nasledujúca kalibrácia chýba, je po termíne alebo v červenom limite, sa zobrazí upozornenie, aby ste zadali nové dátumy kalibrácie.

## 49. Hash-reťazec audit logu (0.171)

**Verzia 0.171 mení schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.**

- [ ] Po aktualizácii existujúcej databázy sa aplikácia spustí a údaje aj Audit log ostanú zachované.
- [ ] Urobte niekoľko zmien a spustite Administration > Data transfer > **VERIFY_DB**: kontrola **Audit log hash chain** je v poriadku a uvádza počet riadkov (staršie riadky spred aktualizácie sú uvedené zvlášť).
- [ ] Dlhé riadky v okne **Verify database** sa zalamujú (bez vodorovného posuvníka).

## 50. Okno s termínmi po prihlásení (0.172)

- [ ] Po prihlásení sa zobrazí okno **Due items of all aircraft** so stĺpcami Aircraft, Type, Item, Next, Rem. potential, Unit (splatné položky všetkých nearchivovaných lietadiel podľa pravidiel Due list; kalibrácie náradia v ňom nie sú).
- [ ] **Open Due list** alebo dvojklik na riadok vyberie lietadlo daného riadka a otvorí **Due list**; **Close** okno len zavrie.
- [ ] Odškrtnite **Show due items after login** – pri ďalšom prihlásení sa okno nezobrazí; zapnúť ho možno v **Settings > General**.
- [ ] Prepnutie svetlého / tmavého režimu okno znova nezobrazí. Rola bez karty Due list ho nevidí.

## 51. Kalendár, Reports a Save as Excel (0.173)

- [ ] **Operations > Maintenance calendar:** po prihlásení je predvolený filter **Selected aircraft** (bez vybraného lietadla „Select an aircraft.“).
- [ ] **Settings > General > Maintenance calendar: default view** nastavte na **All aircraft**, odhláste sa a prihláste – kalendár sa otvorí s celou flotilou.
- [ ] **Reports:** hlásenie sa vyberá v tabuľke (názov a vysvetlenie, vybrané je označené bodkou); dvojklik otvorí **Print preview**.
- [ ] **Reports > Save as Excel:** prvý hárok obsahuje nadpis, hlavičku a súhrn, každá tabuľka hlásenia má vlastný hárok.
- [ ] Na stránkach s tabuľkou je **Save as Excel** namiesto Export CSV: súbor .xlsx obsahuje riadky podľa aktuálneho filtra a triedenia, čísla a dátumy sú v Exceli čísla a dátumy.

## 52. Tlač a PDF tabuliek (0.174)

- [ ] **Store > Tool list > Save as PDF:** všetky stĺpce sa zmestia na stranu a text je čitateľný; slová sa nelámu po písmenách, hlavičky môžu byť otočené zvislo.
- [ ] Tabuľka s dlhým textom (napr. **Maintenance records**) – **Print preview / Save as PDF:** text v bunkách aj hlavičke sa zalamuje, nič sa neorezáva.
- [ ] **Fleet overview > Columns...:** skryte niekoľko stĺpcov – v **Save as PDF** a tlači chýbajú, v **Save as Excel** sú. Potom použite **Reset layout**.

## 53. Otvorenie práce, Due list a filter (0.175)

- [ ] **Reports > Due list:** voľba **Selected aircraft / All aircraft**; pri All aircraft sú v tabuľke všetky lietadlá, ktoré účet vidí. Tlač aj export idú podľa zvoleného rozsahu.
- [ ] Dvojklik, Enter alebo **Open work** v **Due list** a **Forecast** vyberie lietadlo, otvorí kartu práce a označí jej riadok; skúste aj prácu na hoiste a bulletin.
- [ ] Na karte Planned inspections nastavte filter, ktorý prácu skryje, a otvorte ju z Forecast – filter sa zruší a riadok je označený.
- [ ] **Filter tabuľky:** zadajte dve slová z rôznych stĺpcov, aj bez diakritiky – ostanú riadky, ktoré obsahujú obe.
- [ ] **Ctrl+PgUp / PgDn** prepína karty, **Ctrl+Shift+PgUp / PgDn** lietadlá.

## 54. Globálne hľadanie (0.176)

- [ ] **Ctrl+K** alebo tlačidlo **Search (Ctrl+K)** pod Aircraft info otvorí okno hľadania, aj bez vybraného lietadla.
- [ ] Nájdite podľa S/N komponent na lietadle, diel v sklade a náradie; Enter alebo dvojklik otvorí kartu a označí správny riadok.
- [ ] Zadajte číslo lietadla a slovo, napr. „9001 hoist“ – výsledky sú len z tohto lietadla.
- [ ] Otvorte z výsledkov uzavretú poruchu a uzavretý bulletin – karta sa prepne na zobrazenie All.
- [ ] Rola bez niektorej karty jej záznamy nenájde.

## 55. Service bulletins a položky pre vybrané lietadlá (0.177 – 0.178)

- [ ] Karta sa volá **Service bulletins** (slovensky Bulletiny) a šablóna **Service bulletin template**; druhy správ (AWR, SOF, ASAM, AMAM, AD, SB, TCTO) ostali.
- [ ] **Templates > Inspection template > Add:** v poli **Applies to** vyberte **Selected aircraft only** a jedno lietadlo – prácu dostane len ono. To isté vyskúšajte pri bulletine.
- [ ] **Edit** tej istej položky: pridajte ďalšie lietadlo – prácu dostane po potvrdení. Odoberte lietadlo – okno ukáže, koľko záznamov sa odstráni; história vykonaní a uzavreté bulletiny ostanú.
- [ ] Stĺpec **Applicability** ukazuje čísla vybraných lietadiel.
- [ ] Nové lietadlo položky pre vybrané lietadlá nedostane, zobrazí sa upozornenie s ich počtom.

## 56. Organizácie (0.179)

**Verzie 0.178 až 0.181 menia schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.**

- [ ] **Administration > Organisations (ADMIN):** vľavo je strom, vpravo lietadlá a používatelia vybranej organizácie vrátane podriadených. Pridajte, premenujte a presuňte organizáciu.
- [ ] Organizácia sa nedá presunúť pod vlastnú podriadenú a nedá sa zmazať, kým nie je prázdna.
- [ ] V dialógu lietadla aj používateľa je povinné pole **Organisation**; stĺpec Organisation je v Aircraft, Users a Fleet overview, v Aircraft a Users aj filter.
- [ ] Po aktualizácii staršej databázy sú všetky lietadlá a používatelia v hlavnej organizácii a každý vidí to, čo predtým.

## 57. Viditeľnosť podľa organizácie (0.180)

- [ ] `TECH` vidí len lietadlá letky SQN-2, `HEADENG` lietadlá 9001 – 9010, `HEADENG2` lietadlá 9011 – 9020, `ADMIN` všetky. Skontrolujte výber lietadla, Fleet overview, kalendár, Forecast, hlásenia, okno po prihlásení aj hľadanie (Ctrl+K).
- [ ] `HEADENG` spravuje len používateľov svojho krídla a nového používateľa nezaradí mimo neho.
- [ ] `HEADENG` šablónu upraví, `MTXENG` nie (jeho letka nemá voľbu **Can change templates**).
- [ ] Export a import celej databázy a prepočet všetkých lietadiel spustí `ADMIN`, `HEADENG` nie.

## 58. Sklady podľa organizácií a presun (0.181 – 0.182)

- [ ] `TECH` vidí v **Store** sklad svojej letky, krídla WING-A a hlavný sklad; sklad druhej letky ani krídla WING-B nevidí.
- [ ] `TECH` diel zo skladu krídla namontuje na lietadlo svojej letky, ale nemôže ho upraviť ani zmazať.
- [ ] **Remove from aircraft:** diel ide predvolene do skladu organizácie, ktorej patrí lietadlo, s vyplneným typom lietadla; sklad sa dá v okne zmeniť.
- [ ] **Install:** ponúkajú sa diely typu lietadla a diely bez typu, ostatné až po začiarknutí **Show parts for other aircraft types**.
- [ ] **Transfer (HEADENG):** v Component list začiarknite viac položiek, zvoľte cieľový sklad a potvrďte – presunú sa naraz a sú v **Store history**. To isté vyskúšajte v Tool list.
- [ ] V okne Transfer začiarknite položku a zmeňte filter – ostane vybraná; **Select all** vyberie len zobrazené položky, **Clear selection** výber zruší.
- [ ] Organizácia s položkami v sklade sa nedá zmazať.
- [ ] Dva diely s rovnakým NSN a S/N „temporary“, „temp“ alebo „t“ sa dajú uložiť; iné S/N sa opakovať nesmie.

## 59. Demo databáza (0.183 – 0.184)

- [ ] Vytvorte novú demo databázu. **Fleet overview (ADMIN):** lietadlá 9005, 9010, 9015 a 9020 sú SERVICEABLE, ostatné LIMITED alebo UNSERVICEABLE.
- [ ] Na lietadle 9001 a 9002 sú položky po termíne alebo tesne pred termínom v prehliadkach, komponentoch, batériách aj na karte **Hoist**; farby zodpovedajú zostatku.
- [ ] **Maintenance records:** každé lietadlo má 2 až 6 otvorených porúch; odklady (Defer) sú platné aj po termíne.
- [ ] **Store** má položky v každej organizácii, NSN list, Tool list, Journal aj šablóny sú naplnené.

## 60. Fleet overview – súhrnné dlaždice (0.185)

- [ ] Nad tabuľkou **Fleet overview** sú dlaždice **SERVICEABLE / LIMITED / UNSERVICEABLE / OVERDUE** s počtami lietadiel, ktoré účet vidí.
- [ ] Klik na dlaždicu vyfiltruje tabuľku, ďalší klik filter zruší; zapnutá je najviac jedna. Vyskúšajte aj spolu s textovým filtrom.
- [ ] Postupne prepnite všetky dlaždice – aplikácia nehlási chybu.
- [ ] Podržte myš nad stĺpcom **Serviceability** – tooltip ukáže dôvody stavu.

## 61. Work Order No. (0.186 – 0.188)

**Verzie 0.186 až 0.188 menia schému databázy – na všetkých PC so spoločným zdieľaným diskom musí byť rovnaká verzia.**

- [ ] Poruchy, prehliadky, práce hoistu, komponenty, batérie, bulletiny a PMD majú v tabuľke stĺpec **WO No.** so 7-miestnym číslom (od 1000001); žiadne číslo sa neopakuje.
- [ ] Pridajte poruchu – po uložení dostane nové, najvyššie číslo. Číslo sa nedá prepísať.
- [ ] **Complete** na prehliadke: staré číslo ostane v histórii, práca má nové. Po vrátení posledného vykonania má práca opäť pôvodné číslo.
- [ ] Číslo práce je navrchu okien, napr. **Edit**, **Close fault**, **Complete** a **History**.
- [ ] **Ctrl+K:** zadajte celé číslo aj len jeho poslednú časť (najmenej 3 číslice) – práca sa nájde a otvorí.
- [ ] Zmažte prehliadku a pridajte novú – nová nemá históriu zmazanej.

## 62. Reports > Work orders (0.189)

- [ ] **Reports > Work orders** ukazuje čísla od najnovšieho; predvolený stav je **Open**.
- [ ] Vyskúšajte filtre: lietadlo (vybrané / všetky), stav, typ, obdobie a text.
- [ ] Dvojklik alebo Enter otvorí prácu na jej karte. Pri zrušenom čísle sa zobrazí upozornenie.
- [ ] `TECH` vidí len čísla prác lietadiel svojej letky.
- [ ] **Save as Excel**, **Save as PDF** a **Print preview** obsahujú riadky podľa filtra.

## 63. AFTO FORM 781A (0.190)

- [ ] **Reports > AFTO FORM 781A:** vyberte lietadlo a **Open faults** – v náhľade sú otvorené poruchy od najstaršej, tri na stranu. JCN = WO No.
- [ ] Zvoľte obdobie (**Period**) – sú tam poruchy zistené alebo odstránené v ňom.
- [ ] **Maintenance records > Print 781A:** vytlačí vybranú poruchu, otvorenú aj uzavretú.
- [ ] Odložená otvorená porucha má začiarknuté políčko **XF 781K**.
- [ ] Porucha s veľmi dlhým textom pokračuje v ďalšom bloku s poznámkou „(continued)“, nič sa neodreže.
- [ ] **Save as PDF** a tlač na A4: čiary a texty sú na svojom mieste, nič nie je orezané.

## 64. AFTO FORM 781K (0.191)

- [ ] **Reports > AFTO FORM 781K** aj **Planned inspections > Print 781K** otvoria náhľad pre vybrané lietadlo; formulár má prednú a zadnú stranu.
- [ ] Časť **A:** termíny PMS, PMI a PMD sú rovnaké ako vo **Fleet overview**.
- [ ] Časť **B:** sériové čísla motorov; termín výmeny len ak je motor s rovnakým S/N v komponentoch s termínom výmeny.
- [ ] Časť **C:** prehliadky, práce hoistu, batérie a komponenty s intervalom a termínom; pri dvojitom limite hodiny aj dátum. Nenamontované vybavenie (Not installed) chýba.
- [ ] Časť **D:** odložené poruchy a otvorené bulletiny s WO No. a termínom.
- [ ] Lietadlo s veľa prácami má viac strán, nič nechýba.
- [ ] **Save as PDF** a obojstranná tlač na A4 sú čitateľné a úplné.

## 65. Hľadanie a pohľady stĺpcov (0.192)

- [ ] **Ctrl+K** nájde aj text z Journal, referencií, šablón a z letu s vyplneným **Remark**; položka sa otvorí na svojej obrazovke.
- [ ] **Fleet overview > Column view:** prepnite All columns / Operations / Planning; po úprave cez **Columns...** platí Custom.

## 66. Complete multiple (0.193, 0.195)

- [ ] **Planned inspections > Complete multiple:** začiarknite viac prác, zadajte dátum a technikov – všetky sa vykonajú naraz a majú záznam v histórii.
- [ ] **Overdue only** vyberie len práce po termíne.
- [ ] Jedno **Undo** vráti celú dávku.

## 67. AFTO FORM 781A zo záznamov, osoby a WO No. (0.194, 0.196)

- [ ] **Maintenance records > Print open 781A** ukáže všetky otvorené poruchy vybraného lietadla, aj pri zapnutom filtri.
- [ ] Vo výberoch osôb je jednotný zápis (hodnosť, iniciála, priezvisko); prihlásený používateľ je predvyplnený.
- [ ] Malé tlačidlo vedľa WO No. v okne skopíruje číslo do schránky.

## 68. Nová porucha, Journal a okno Complete (0.197 – 0.199, 0.201)

- [ ] V novej poruche **Use Template** otvorí výber vzoru a vyplní polia.
- [ ] Uložte poruchu s prázdnymi povinnými poľami – zvýraznia sa všetky naraz.
- [ ] **Fault title** je nepovinný, je v tabuľke Maintenance records a nájde ho Ctrl+K.
- [ ] **Journal > Save as text** uloží poznámky do textového súboru.
- [ ] V okne **Complete** sú vysvetlenia v tooltipoch.
- [ ] Zmeňte položku šablóny z hodinovej na Combi s kalendárnym limitom – lietadlá dostanú aj kalendárny termín.

## 69. PMD / PMS / PMI a zrušenie Special inspections (0.200, 0.202)

- [ ] **PMD / PMS / PMI** je v skupine Inspections za Planned inspections a oprávnenia rolí platia ako predtým.
- [ ] Karta **Special inspections** už neexistuje; jej práce sú v **Planned inspections** (Hours / Combi) s históriou a WO No.

## 70. Technician 1 / 2 (0.203)

- [ ] Vykonajte prehliadku s dvoma technikmi a skontrolujte históriu.
- [ ] Vymeňte komponent alebo batériu s dvoma technikmi – obaja sú v **Store > History**.

## 71. Tooltipy (0.203)

- [ ] V oknách otvorených z Planned inspections a nad filtrami stránky sa zobrazujú tooltipy.

## 72. Mená v histórii a audite (0.204 – 0.205)

- [ ] V audit logu, histórii záznamu, histórii skladu, Journal a v hlásení vykonaných prehliadok je iniciála a priezvisko namiesto user ID.
- [ ] Filter a export audit logu fungujú s týmito menami.

## 73. Šablóna prehliadok a zjednotené okná (0.206 – 0.207)

- [ ] **Templates > Inspection template:** dlhý text sa zalamuje a riadok sa zvýši; pri kalendárnom počítadle je pole počítadla kalendárneho intervalu prázdne a sivé.
- [ ] Okná na zadávanie údajov majú rovnakú šírku polí, skupiny oddelené čiarou a Technician 1 / 2 na konci.
- [ ] Po otvorení okna je kurzor v prvom prázdnom povinnom poli; pri zatvorení s neuloženými zmenami (aj v novej poruche) sa aplikácia opýta.
- [ ] V **Edit last completion** a pri úprave odkladu je tlačidlo **Save**.
- [ ] V tabuľkách, oknách a hláseniach je **Inspection name** namiesto Narrative.

## 74. Kalendárny termín Combi práce (0.208)

- [ ] Pridajte do šablóny Combi prácu a dajte **Update on aircraft** – lietadlá majú aj kalendárny termín od dátumu výroby.

## 75. História prehliadok a záznamy údržby (0.209)

- [ ] **Planned inspections > History** (aj na Hoist) ukáže vykonané prehliadky lietadla; vyskúšajte filtre, export a vrátenie posledného vykonania.
- [ ] Po **Complete** je v **Maintenance records** uzavretý záznam s rovnakým WO No.; po vrátení vykonania zmizne.
- [ ] **Edit last completion** upraví v zázname dátum a nálet.
- [ ] Filter **All records / Faults / Planned inspections** ukazuje správne záznamy; prehliadky sa nerátajú medzi poruchy (hlásenia, AFTO FORM 781A).
- [ ] Po prvom spustení sú záznamy doplnené aj k starším vykonaniam.
- [ ] **Ctrl+K** nájde vykonanú prehliadku podľa WO No.

## 76. Record info (0.210)

- [ ] Dvojklik na uzavretú poruchu alebo vykonanú prehliadku otvorí **Record info** len na čítanie; text sa dá skopírovať.
- [ ] Pri odloženej (MEL) poruche okno ukazuje aj údaje o odklade.
- [ ] Uzavretú poruchu upravíte tlačidlom **Edit**; dvojklik na otvorenú poruchu otvorí **Close fault**.

## 77. AFTO FORM 781, 781H a 781J (0.211)

- [ ] **Reports > AFTO FORM 781, 781H, 781J:** vyberte lietadlo a obdobie From – To; náhľad zodpovedá letom v období.
- [ ] Súčty letov, hodín a pristátí sedia s **Flight log**.
- [ ] Dlhšie obdobie s veľa letmi má viac listov, nič nechýba.
- [ ] **Save as PDF** a skutočná tlač: orientácia a mierka sú správne, nič nie je orezané. Niektoré polia ostávajú prázdne na ručné vyplnenie.

## 78. Motory (0.212)

- [ ] **Components > Engine > Engines:** doterajšie S/N motorov sú v tabuľke; hodiny, pristátia a štarty doplňte cez **Edit**.
- [ ] Po pridaní letu pribudnú namontovanému motoru hodiny, pristátia a štarty.
- [ ] **Remove from aircraft** presunie motor do skladu, **Install** ho namontuje na iné lietadlo; hodnoty sa zachovajú.
- [ ] **Replace** vymení motor za nový; **History** ukazuje pohyby motora.
- [ ] Dva motory nemôžu mať rovnaké S/N.

## 79. Užšie okná (0.212)

- [ ] Okná na zadávanie údajov nie sú zbytočne široké a nič sa v nich neorezáva (aj pri väčšej mierke Windows).
- [ ] Technician 1 / 2 sú naspodku aj pri výmene a demontáži dielu, Perform PMS / PMI a pri motoroch.

## Nahlásenie chýb

Chyby posielajte vývojárovi s verziou aplikácie, názvom obrazovky, postupom a, ak je to možné, so screenshotom. Súbor záznamu chýb (fault log) priložte len po kontrole, že neobsahuje citlivé údaje.
