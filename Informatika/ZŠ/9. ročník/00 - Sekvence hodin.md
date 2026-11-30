# Informatika 9. ročník – Sekvence H1–H70

**Dotace:** H1–H35 je povinné jádro pro 1 hodinu týdně; H36–H70 je rozšíření pro 2 hodiny týdně. Každá položka je samostatná 45minutová hodina.

> V povinném jádru jsou algoritmizace, sítě/web, bezpečnost, informační systém, typické závady, 3D model a export a závěrečný projekt podle ověřeného `INF_osnovy.md`. Fyzický 3D tisk, Python, API, SQL, webové programování a pokročilé síťové nástroje jsou rozšíření. Bez účtů, instalací a skutečných adres/hesel; offline alternativa je povinná. **SVP:** kratší zadání, modelový vstup, méně kroků, více času nebo ústní/papírový výstup.

| H | Stav | Téma | RVP | Konkrétní vstup, výstup a testovací případ | Ověření cíle |
|---|---|---|---|---|---|
| H1 | povinná | Diagnostika algoritmu a odpovědnosti | I-9-2-01, I-9-2-02 | Vstup: 7krokový postup. Výstup: problém, vstup, 3 části a důsledek řešení. | Test: 6 ze 7 kroků žák vysvětlí; uvede riziko nevhodného použití. |
| H2 | povinná | Dekompozice a pořadí kroků | I-9-2-02 | Vstup: plán rezervačního systému s fiktivními daty. Výstup: 5 podúloh. | Každá podúloha má jasný začátek, vstup a pozorovatelný výstup. |
| H3 | povinná | Výběr algoritmu | I-9-2-03 | Vstup: 2 postupy kontroly 12 údajů. Výstup: výběr a 2 důvody. | Případ: rychlejší postup je vybrán pro 1000 záznamů, s odkazem na počet kontrol. |
| H4 | povinná | Blokový program: podmínka | I-9-2-05 | Vstup: hodnoty 10, 15, 20; práh 15. Výstup: pod/přesně/nad. | Případ 15 respektuje deklarovanou podmínku >=15. |
| H5 | povinná | Blokový program: cyklus | I-9-2-05 | Vstup: 6 hodnot. Výstup: součet a počet průchodů. | Pro [1,2,3,4,5,6] je součet 21 a 6 průchodů. |
| H6 | povinná | Blokový program: proměnná | I-9-2-05, I-9-2-06 | Vstup: 4 události. Výstup: proměnná 0→4 a reset na start. | Druhý běh znovu skončí 4; stará hodnota se nepřenáší. |
| H7 | povinná | Vlastní bloky a parametry | I-9-2-05 | Vstup: opakující se sekvence. Výstup: vlastní blok s parametrem 3 a 5. | Test: stejný blok správně reaguje na 3 i 5 bez kopírování kódu. |
| H8 | povinná | Ladění blokového programu | I-9-2-06 | Vstup: součet s inicializací 1. Výstup: nalezená chyba a oprava na 0. | Pro [2,3,4] má být 9; chybný stav vrací 10. |
| H9 | povinná | Testovací tabulka a odpovědnost programu | I-9-2-06 | Vstup: normální, hraniční, chybný případ. Výstup: 3 očekávané výsledky. | Program se pro každý případ otestuje a chyba je zaznamenána beze skrývání. |
| H10 | povinná | T1 – algoritmizace v blokovém prostředí | I-9-2-01 až I-9-2-06 | Vstup: 2 skripty, jeden projektový návrh. Výstup: vysvětlení, test a oprava. | Klíč obsahuje konkrétní výstup pro všechny 3 vstupy a kontrolu důsledků. |
| H11 | povinná | Síť: klient, server a switch | I-9-4-03 | Vstup: schéma 5 zařízení. Výstup: role 2 klientů, serveru a switche. | Test: balíček jde klient→switch→server a ne každému náhodně. |
| H12 | povinná | IP adresa jako síťová adresa | I-9-4-03 | Vstup: 4 fiktivní adresy v dokumentaci. Výstup: přiřazení zařízení a cesty. | Případ používá vyhrazené fiktivní adresy; žádná skutečná adresa počítače se neukládá. |
| H13 | povinná | DNS a překlad názvu | I-9-4-03 | Vstup: název ukázka.invalid a připravený záznam 192.0.2.10. Výstup: cesta jméno→adresa. | Kontrola: žák nakreslí dotaz DNS před spojením k serveru. |
| H14 | povinná | URL, webový prohlížeč a server | I-9-4-03 | Vstup: https://ukazka.invalid/kniha?strana=2. Výstup: schéma URL a 5 kroků požadavku. | Žák správně rozliší schéma, doménu, cestu a nezapočítá lokální soubor. |
| H15 | povinná | HTTP a HTTPS | I-9-4-03, I-9-4-05 | Vstup: dvě modelové komunikace. Výstup: rozdíl v ochraně a omezení. | Případ: HTTPS chrání cestu, neprokazuje pravdivost každého obsahu. |
| H16 | povinná | Cloud: služba, data, riziko | I-9-4-03, I-9-4-05 | Vstup: 3 situace lokální/cloud/učení. Výstup: vhodná volba a riziko. | Test: bez účtu se vyřeší lokální diagramem; sdílení s veřejným odkazem je riziko. |
| H17 | povinná | Volba připojení zařízení | I-9-4-03 | Vstup: učebna, mobilní hotspot a dvě zařízení. Výstup: volba, důvod a omezení. | Žák vybere školní síť pro tiskárnu a uvede, že heslo se nesděluje. |
| H18 | povinná | Typické síťové závady | I-9-4-04 | Vstup: 4 symptomy v papírových kartách. Výstup: checklist od jednoduchého k systémovému. | Test: nezobrazená stránka → ověř jiné zařízení, režim letadla, jméno sítě, teprve pomoc. |
| H19 | povinná | Aktualizace, antivirus a firewall | I-9-4-05 | Vstup: 4 oznámení systému. Výstup: bezpečné opatření a případ, kdy vyžádat pomoc. | Případ: falešné okno „virus nalezen, zaplať“ je ignorováno a oznámeno. |
| H20 | povinná | Zálohování a obnova | I-9-4-05 | Vstup: 3 verze projektu. Výstup: plán 3-2-1 v rozsahu školy a test obnovy. | Kontrola: stará verze se obnoví lokálně ze zálohy; nevyžaduje cloudový účet. |
| H21 | povinná | Dvoufaktorové ověření a přístupová práva | I-9-4-05, I-9-3-01 | Vstup: 3 role a 4 přístupy. Výstup: práva, rizika a použití 2FA. | Test: druhý faktor není sdílen; žák vidí jen vlastní výsledky. |
| H22 | povinná | Šifrování a jeho omezení | I-9-4-05 | Vstup: fiktivní zpráva a veřejný/soukromý klíč. Výstup: model výměny bez skutečných klíčů. | Žák vysvětlí HTTPS a uvede, že šifrování samo neověří obsah. |
| H23 | povinná | Digitální identita, stopa a cookies | I-9-4-05 | Vstup: 5 fiktivních situací. Výstup: rozhodnutí co sdílet a pravidla cookies. | Případ: nutný soubor cookies a sledovací cookies mají odlišné volby; osobní foto se nepřikládá. |
| H24 | povinná | Informační systém školy | I-9-3-01 | Vstup: model žák–učitel–data–aplikace. Výstup: účel, 4 prvky, 3 vztahy a 2 rizika. | Test: možnost změny známky není přidělena roli žáka; útok na sdílené heslo je popsán. |
| H25 | povinná | Rizika IS a reakční postup | I-9-3-01, I-9-4-05 | Vstup: přístup po odchodu žáka, veřejná tabule, neoprávněný export. Výstup: plán nápravy. | Každá situace má vlastnictví, omezení rizika a cestu nahlášení. |
| H26 | povinná | Typické závady počítače | I-9-4-04 | Vstup: pomalý počítač, žádný zvuk, zamrzlá aplikace. Výstup: bezpečný checklist 5 kroků. | Žák ukládá, nezasahuje do systémových instalací a žádá pomoc při nejasném zásahu. |
| H27 | povinná | 3D model: požadavek a skica | I-9-4-02, I-9-1-03 | Vstup: úkol vytvořit držák štítku 40×20×5 mm. Výstup: rozměrová skica a 3 dílčí kroky. | Kontrola rozměrů 40 mm, 20 mm a 5 mm; modelová situace je popsána bez tisku. |
| H28 | povinná | 3D model: základní tělesa a rozměry | I-9-4-02 | Vstup: skica z H27. Výstup: model ze 3 těles s přesnými rozměry. | Test: součet těles a výřezů respektuje 40×20×5 mm; offline papírová alternativa. |
| H29 | povinná | 3D model: kontrola geometrie | I-9-1-04, I-9-4-02 | Vstup: model s jednou mezerou nebo neplatným výřezem. Výstup: nalezení chyby a oprava. | Test: uzavřený objem, bez otevřené stěny a bez protínajícího se nadbytečného tělesa. |
| H30 | povinná | 3D model: export vhodného formátu | I-9-4-02 | Vstup: schválený model. Výstup: STL/OBJ dle dostupného lokálního nástroje a popis jednotek. | Soubor se znovu načte a rozměry zůstanou 40×20×5 mm; tisk není povinný. |
| H31 | povinná | 3D tisk: volitelné přípravy a výstup procesu | I-9-4-02 | Vstup: hotový STL model. Výstup: plán orientace, materiálu a času — pouze jako rozšíření tisku. | Testovací případ je připravený G-kód nebo papírový slicer; zařízení ani tiskárna nejsou podmínkou. |
| H32 | povinná | Závěrečný projekt: zadání a výběr | I-9-2-02, I-9-3-01 | Vstup: 3 bezpečné varianty Scratch/projekt IS/3D. Výstup: zvolený problém a 3 cíle. | Projekt nepoužívá osobní údaje a nevyžaduje API, účet ani instalaci. |
| H33 | povinná | Závěrečný projekt: návrh a testy | I-9-2-03, I-9-2-06 | Vstup: zvolený problém. Výstup: algoritmus, datový/technologický model, 3 testy. | Plán má 1 normální, 1 hraniční a 1 chybný případ s očekáváním. |
| H34 | povinná | Závěrečný projekt: realizace a T2 | I-9-2-05, I-9-2-06, I-9-4-02 | Vstup: návrh. Výstup: funkční minimální verze, lokální uložení a testovací protokol. | T2 hodnotí funkční vstup/výstup, ladění a schématické vysvětlení; ne závislosti na síti. |
| H35 | povinná | Závěrečný projekt: prezentace a reflexe | I-9-2-06, I-9-3-01, I-9-4-05 | Vstup: funkční projekt. Výstup: 4minutová ukázka, obhajoba rizik a reflexe. | Žák popíše 1 vstup, 1 důvod rozhodnutí, 1 test a 1 bezpečnostní volbu. |
| H36 | rozšíření | Rozšíření: Python – opakování syntaktického základu | I-9-2-05 | Vstup: 4 a 6. Výstup: součet 10 v připraveném lokálním prostředí. | Test 0+5→5; bez prostředí se zadání převede na bloky nebo pseudokód. |
| H37 | rozšíření | Rozšíření: funkce a návrat | I-9-2-05 | Vstup: seznam [2,5,8]. Výstup: součet 15. | Případ [] vrátí 0; závěr je popsán před implementací. |
| H38 | rozšíření | Rozšíření: seznam slovníků | I-9-1-03 | Vstup: 3 fiktivní knihy. Výstup: vyhledání jedné knihy podle ID. | Hledání neexistujícího ID vrátí „nenalezeno“ bez osobních údajů. |
| H39 | rozšíření | Rozšíření: Python a validace vstupu | I-9-2-06 | Vstup: „abc“, −1, 5. Výstup: chyba, chyba, přijetí 5. | Žádný vstup nezpůsobí pád a očekávání chování jsou zapsána. |
| H40 | rozšíření | Rozšíření: soubory a pokračování projektu | I-9-4-02 | Vstup: 3 fiktivní záznamy. Výstup: lokální textový soubor a čtení zpět. | Test: vrácený obsah se rovná třem řádkům; soubor je školní. |
| H41 | rozšíření | Rozšíření: API a JSON jako datový formát | I-9-1-02, I-9-4-03 | Vstup: připravená odpověď {teploty:[5,7,9]}. Výstup: maximum 9 bez sítě. | Používá se pouze rozšířeně; učitel dodá lokální ukázku, nepřipojuje se ke službě. |
| H42 | rozšíření | Rozšíření: filtrování JSON dat | I-9-1-01 | Vstup: 5 fiktivních položek, status=true/false. Výstup: 2 položky false. | Kontrola počtu 2 a identifikátorů odpovídá vstupu. |
| H43 | rozšíření | Rozšíření: jednoduchá datová analýza | I-9-1-01, I-9-3-02 | Vstup: 7 hodnot 2,4,6,8,10,12,14. Výstup: průměr 8, min 2, max 14. | Ruční výpočet potvrdí průměr; data nejsou z osobního účtu. |
| H44 | rozšíření | Rozšíření: graf dat v Pythonu nebo tabulce | I-9-1-03, I-9-3-02 | Vstup: 7 hodnot. Výstup: trendový graf popsaný v lokálním nástroji. | Test: stejné hodnoty lze zadat do tabulky; externí knihovna není požadavek. |
| H45 | rozšíření | Rozšíření: datový projekt – plán | I-9-1-03, I-9-2-02 | Vstup: otázka a lokální data. Výstup: 4 dílčí kroky a 2 verifikace. | Plán nevylučuje žáka bez internetu ani nevyžaduje osobní data. |
| H46 | rozšíření | Rozšíření: datový projekt – zpracování | I-9-1-01, I-9-2-05 | Vstup: 12 fiktivních měření. Výstup: filtrovaný a seřazený seznam. | Test: původních 12 hodnot zůstane beze změny v archivu vstupu. |
| H47 | rozšíření | Rozšíření: datový projekt – interpretace | I-9-1-04 | Vstup: graf se záměrně špatnou osou. Výstup: nalezená chyba a opravené tvrzení. | Žák zdůvodní, proč zkrácená osa mění vizuální dojem. |
| H48 | rozšíření | Rozšíření: web – lokální HTML/CSS | I-9-4-02 | Vstup: texty o modelu projektu. Výstup: lokální přístupná stránka. | Stránka se otevře offline a každý obrázek má popis. |
| H49 | rozšíření | Rozšíření: JavaScript – vstup a výstup | I-9-2-05 | Vstup: klik na tlačítko. Výstup: změna zprávy o stavu. | Test: první klik má stálý očekávaný výstup; žádná data se neodesílají. |
| H50 | rozšíření | Rozšíření: web – test událostí | I-9-2-06 | Vstup: dva nové kliky. Výstup: skóre 0→1→2 a reset 0. | Očekávání je ve stejné tabulce jako skutečný stav. |
| H51 | rozšíření | Rozšíření: cookies a lokální stav | I-9-4-05 | Vstup: model návštěvníka se zapnutým a vypnutým sledováním. Výstup: volby a rizika. | Test je konceptuální/offline; žádné skutečné cookies ani účty se nezaznamenávají. |
| H52 | rozšíření | Rozšíření: pokročilá struktura sítě | I-9-4-03 | Vstup: 2 podsítě a router. Výstup: cesta a záměr rozdělení. | Přiřazené fiktivní adresy zůstávají jen v papírovém schématu. |
| H53 | rozšíření | Rozšíření: diagnostika DNS a ping jako model | I-9-4-03, I-9-4-04 | Vstup: 2 připravené ukázky výsledků. Výstup: rozhodnutí, zda chyba je DNS, spojení či služba. | Případ: ping na IP uspěje a název selže → problém DNS; příkaz se nemusí spouštět. |
| H54 | rozšíření | Rozšíření: základy TLS a certifikátu | I-9-4-05 | Vstup: 3 fiktivní certifikační stavy. Výstup: spojit, ověřit nebo zastavit. | Certifikát platný/žádný/nesoulad je správně rozlišen bez reálného webu. |
| H55 | rozšíření | Rozšíření: firewall a pravidla | I-9-4-05 | Vstup: 4 požadavky aplikací. Výstup: povolit/zakázat/zeptat se s důvodem. | Žák nevejde do nastavení školního PC; používá schéma. |
| H56 | rozšíření | Rozšíření: pokročilé sítě – OSI přehled | I-9-4-03 | Vstup: 7 názvů vrstev a 7 činností. Výstup: přiřazení. | Úspěch: alespoň 5 správných; jde o orientaci, ne memorování konfigurace. |
| H57 | rozšíření | Rozšíření: SQL jako výběr a filtr | I-9-3-02 | Vstup: tabulka 6 knih. Výstup: 2 tituly splňující rok>2020 seřazené vzestupně. | Test je možné vyřešit papírově; SQL je volitelné a nehrazuje povinnou tabulku. |
| H58 | rozšíření | Rozšíření: datový model evidence | I-9-3-03 | Vstup: knihy, výpůjčky, žáci-ID. Výstup: 3 tabulky a 2 vazby bez osobních údajů. | Kontrola: každý záznam vazby odkazuje na existující ID. |
| H59 | rozšíření | Rozšíření: testování evidence | I-9-3-04 | Vstup: 3 testovací záznamy. Výstup: přijat/hraniční/odmítnut a návrh úpravy. | Případ: neexistující kniha je odmítnuta referenčním pravidlem. |
| H60 | rozšíření | Rozšíření: API projekt – offline plán | I-9-1-03, I-9-4-03 | Vstup: uložená JSON data 5 dní. Výstup: dotaz, maximum a grafový závěr. | Žák nepoužívá přímý internet; vstupní soubor obsahuje čísla 1,3,2,6,4 → max 6. |
| H61 | rozšíření | Rozšíření: 3D model – parametrický variant | I-9-4-02 | Vstup: rozměr 40/20/5 mm. Výstup: model se změnou šířky na 25 mm. | Po změně parametru se zkontroluje 40×25×5 mm; povinnost H27–H30 zůstává. |
| H62 | rozšíření | Rozšíření: 3D tisk jako simulace | I-9-4-02 | Vstup: model a tabulka materiálů. Výstup: volba PLA/PETG a dvě rizika tisku. | Nástroj i tisk jsou nepovinné; papírový test zahrne orientaci a podporu. |
| H63 | rozšíření | Rozšíření: uživatelské rozhraní projektu | I-9-2-05, I-9-3-01 | Vstup: 3 cílové role. Výstup: prototyp se dvěma pravidly přístupu. | Test: host vidí jen veřejný panel, správce editaci. |
| H64 | rozšíření | Rozšíření: etické důsledky projektu | I-9-2-05, I-9-4-05 | Vstup: návrh doporučovací funkce. Výstup: 2 rizika a opatření. | Žák popíše falešné doporučení a možnost opt-out; skutečná profilace se neprovádí. |
| H65 | rozšíření | Rozšíření: licence projektu a zdrojů | I-9-4-02 | Vstup: 3 fiktivní licence. Výstup: označení použitelné/nejisté/nepoužitelné. | CC-BY má uvedený autor; „licence neznámá“ se nepoužije. |
| H66 | rozšíření | Rozšíření: testovací projekt A | I-9-2-06 | Vstup: hotový výstup. Výstup: 5 testovacích případů včetně chyby. | Pro všech 5 případů jsou očekávání, skutečnost a stav shoda/neshoda. |
| H67 | rozšíření | Rozšíření: testovací projekt B a oprava | I-9-2-06, I-9-4-04 | Vstup: 2 neuspělé testy z H66. Výstup: 2 opravy a opakovaný test. | Po opravě oba neuspělé testy projdou; jiné scénáře se nesmí zhoršit. |
| H68 | rozšíření | Rozšíření: T3 – sítě, bezpečnost, datové formáty | I-9-4-03 až I-9-4-05 | Vstup: schéma a připravené situace. Výstup: řešení a bezpečný postup. | Klíč obsahuje správnou cestu, jednu podmínku HTTPS a 3 kroky diagnostiky. |
| H69 | rozšíření | Rozšíření: rozšířený projekt – prezentace | I-9-2-05, I-9-4-02 | Vstup: lokální projekt. Výstup: 5minutová ukázka a srovnání s plánem. | Žák uvede, které požadavky H36–H68 jsou volitelné a které povinné H1–H35 splněny. |
| H70 | rozšíření | Rozšíření: portfolio, archiv a závěrečná reflexe | I-9-2-06, I-9-4-05 | Vstup: 3 výstupy ZŠ. Výstup: archiv bez osobních dat, test obnovení a reflexe. | Test: 3/3 soubory se znovu otevřou a student uvede 1 dovednost a 1 bezpečnostní pravidlo. |

**Kontrola posloupnosti:** 70 různých H; H1–H35 povinné, H36–H70 rozšíření. 3D model H27–H30 je povinný; fyzický tisk pouze H31 jako rozšíření.
