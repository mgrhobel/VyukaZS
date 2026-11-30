# Informatika 7. ročník – Sekvence H1–H70

**Dotace:** H1–H35 je povinné jádro pro 1 hodinu týdně; H36–H70 je rozšíření pro 2 hodiny týdně. Každá položka je samostatná 45minutová hodina.

> H1–H35 používá zejména blokové programování dle školního ŠVP. Python, HTML/CSS a cloud jsou rozšíření, protože je konkrétní používané `INF_osnovy.md` pro 7. ročník nepřiřazuje. Vše má offline variantu; žádná instalace ani účet nejsou podmínkou. **SVP:** menší vstup, kostra, vzorový výsledek, méně kroků nebo více času.

| H | Stav | Téma | RVP | Konkrétní vstup, výstup a testovací případ | Ověření cíle |
|---|---|---|---|---|---|
| H1 | povinná | Diagnostika blokového programu a algoritmu | I-9-2-01, I-9-2-02 | Vstup: 6 kroků programu. Výstup: popis řešené úlohy a 3 dílčí části. | Žák správně vysvětlí 5 ze 6 kroků a pojmenuje vstup/výstup. |
| H2 | povinná | Sekvence příkazů a pozorování stavu | I-9-2-01, I-9-2-06 | Vstup: pozice x=0 a 4 bloky pohybu. Výstup: tabulka mezistavů. | Test: po pohybech +10, +5, −3 je výsledná x=12. |
| H3 | povinná | Opakování podmínky pokud–jinak | I-9-2-05 | Vstup: čísla 3, 8, 11. Výstup: pravidlo „sudé/liché“. | Případ: 3→liché, 8→sudé, 11→liché. |
| H4 | povinná | Logické operátory A a NEBO | I-9-2-05 | Vstup: věk 12 a známý vstup ano/ne. Výstup: správné rozhodnutí pro dvě věty. | Test: 12 A ano uspěje; 17 A ne selže; 17 NEBO ano uspěje. |
| H5 | povinná | Cyklus s pevným počtem | I-9-2-05 | Vstup: požadavek 5 opakování. Výstup: 5 stejných znaků a ukončení. | Čítač ukáže přesně 1, 2, 3, 4, 5 a cyklus skončí. |
| H6 | povinná | Cyklus opakuj dokud | I-9-2-05, I-9-2-06 | Vstup: číslo 2 a cíl 8. Výstup: přičítání po 2 do cíle. | Případ: čtyři průchody, výstup 8; nad 8 program nekontroluje požadovaný stav. |
| H7 | povinná | Proměnná čítač | I-9-2-05 | Vstup: 4 události. Výstup: proměnná 0→4. | Reset na startu zajistí druhý běh začínající znovu 0. |
| H8 | povinná | Vlastní blok bez parametru | I-9-2-05 | Vstup: 3× stejná sekvence. Výstup: vlastní blok použitý třikrát. | Po změně bloku se změní všechny tři použití stejně. |
| H9 | povinná | Vlastní blok s parametrem | I-9-2-05 | Vstup: požadované délky 50 a 100. Výstup: stejný blok se dvěma parametry. | Test: změna argumentu nemění definici, oba tvary mají správnou délku. |
| H10 | povinná | Dekompozice většího projektu | I-9-2-02 | Vstup: textová hra s 3 místy. Výstup: 5 samostatných bloků a pořadí. | Kontrola: každý blok řeší jednu činnost a má určený vstup/výstup. |
| H11 | povinná | Porovnání dvou algoritmů | I-9-2-03 | Vstup: dva postupy hledání čísla 7 v pěti hodnotách. Výstup: výběr s důvodem. | Žák porovná počet kontrol a vybere vhodný pro seřazená data. |
| H12 | povinná | Úprava algoritmu pro nový problém | I-9-2-03 | Vstup: program pro čtverec. Výstup: pravidelný trojúhelník. | Případ: 3 strany a otočení 120°; tvar se uzavře. |
| H13 | povinná | Ladění krokováním | I-9-2-06 | Vstup: program se součtem začínajícím 1 místo 0. Výstup: nalezený řádek a oprava. | Test vstupů 2, 3, 4: očekávaný součet 9, chybná verze 10. |
| H14 | povinná | Ověřování pomocí tabulky testů | I-9-2-06 | Vstup: program nejmenší hodnoty. Výstup: normální, hraniční a chybný vstup. | Pro [3,1,8]→1, [5]→5 a prázdný vstup hlásí jasnou informaci. |
| H15 | povinná | Blokový program s podmínkou, cyklem a proměnnou | I-9-2-05, I-9-2-06 | Vstup: 5 požadavků na hru. Výstup: funkční program se všemi třemi prvky. | Test: 3 sebrané objekty zvýší skóre na 3 a konec se provede po limitu. |
| H16 | povinná | T1 – blokové programování a ladění | I-9-2-01 až I-9-2-06 | Vstup: 2 krátké skripty a 1 zadání pro opravu. Výstup: řešení a jedna testovací sada. | Klíč vyžaduje správný výsledek alespoň pro vstupy 0, 5 a 10. |
| H17 | povinná | Hardware: CPU, RAM a úložiště | I-9-4-01 | Vstup: 4 pracovní situace. Výstup: přiřazení CPU, RAM, SSD/HDD a OS. | Test: výpočet→CPU, otevřená data→RAM, trvalý soubor→SSD. |
| H18 | povinná | Software a operační systém | I-9-4-01 | Vstup: 8 názvů HW/SW/OS. Výstup: tři skupiny a 2 vztahy. | Žák správně roztřídí alespoň 7 z 8 a popíše roli OS. |
| H19 | povinná | Typické závady zařízení | I-9-4-04 | Vstup: nereagující myš, bez zvuku, plný disk. Výstup: bezpečný checklist 4 kroků. | Případ: při bezhlavém zvuku se nejprve zkontroluje hlasitost a výstup. |
| H20 | povinná | Datový problém a požadované informace | I-9-1-03 | Vstup: otázka „kdo přinesl nejvíce balení“. Výstup: seznam potřebných polí a zdrojů. | Test: pojmenuje počet, datum, položku a identifikátor bez zbytečných osobních údajů. |
| H21 | povinná | Model v tabulce | I-9-1-03 | Vstup: 12 fiktivních záznamů. Výstup: tabulka 4 polí s jednotným typem. | Ověření: každý ze 12 záznamů je beze ztráty v jednom řádku. |
| H22 | povinná | Sloupcový graf z tabulky | I-9-1-03, I-9-3-02 | Vstup: 5 kategorií a hodnoty 4, 9, 6, 3, 8. Výstup: graf a věta o maximu. | Test: maximum 9 patří správné kategorii; osy jsou popsány. |
| H23 | povinná | Schéma a myšlenková mapa | I-9-1-03 | Vstup: problém školní akce s 6 prvky. Výstup: model s 7 vztahy. | Kontrola: každý prvek má alespoň jednu vazbu a šipka má smysl. |
| H24 | povinná | Porovnání modelů | I-9-1-03, I-9-2-03 | Vstup: stejný problém v tabulce, grafu a mapě. Výstup: výběr modelu s 2 důvody. | Žák graf vybere pro porovnání a tabulku pro přesné hodnoty. |
| H25 | povinná | Úplnost modelu a oprava chyb | I-9-1-04 | Vstup: tabulka bez jednotky a s jedním nesmyslným údajem. Výstup: doplnění a oprava. | Případ: 500 kg v rozsahu 0–20 kg je označeno a ověřeno podle zadání. |
| H26 | povinná | Informační systém a jeho účel | I-9-3-01 | Vstup: 4 služby používané ve škole. Výstup: rozlišení IS, data, uživatelé, funkce. | Žák správně popíše účel 3 ze 4 systémů a omezení přístupu. |
| H27 | povinná | Role a přístupová práva | I-9-3-01, I-9-4-05 | Vstup: žák, učitel, knihovna, správce a 8 činností. Výstup: matice práv. | Test: žák nemá právo měnit hodnocení; správce nepublikuje data. |
| H28 | povinná | Rizika informačního systému | I-9-3-01, I-9-4-05 | Vstup: sdílené heslo, veřejná obrazovka, chybné právo. Výstup: riziko a 1 opatření. | Každá z 3 situací má vhodné opatření a postup nahlášení. |
| H29 | povinná | Digitální identita a stopa | I-9-4-05 | Vstup: 5 fiktivních zveřejnění. Výstup: co je vhodné sdílet a co ne. | Žák odmítne foto průkazu a veřejnou adresu a doporučí kontrolu publika. |
| H30 | povinná | Hesla a heslové fráze | I-9-4-05 | Vstup: 4 fiktivní fráze bez skutečných přihlašovacích údajů. Výstup: pořadí bezpečnosti. | Případ: dlouhá jedinečná fráze je před kratkým vzorem; žák ji nevkládá na web. |
| H31 | povinná | Typy útoků a obrana | I-9-4-05 | Vstup: phishing, malware a sociální inženýrství. Výstup: znak, důsledek a obrana. | Žák správně přiřadí 5 ze 6 položek v modelových situacích. |
| H32 | povinná | T2 – data, modely, IS a bezpečnost | I-9-1-03, I-9-1-04, I-9-3-01, I-9-4-05 | Vstup: tabulka, schéma, role IS, bezpečnostní situace. Výstup: 4 úkoly s klíčem. | Úspěch: správný model, nalezená chyba, role a opatření proti phishingu. |
| H33 | povinná | Projekt: návrh a testovací plán | I-9-2-02, I-9-2-03, I-9-2-06 | Vstup: volba hry, kvízu nebo simulace. Výstup: 4 kroky a 3 testy. | Plán obsahuje normální vstup, vstup na hranici a očekávání chyby. |
| H34 | povinná | Projekt: implementace a ladění | I-9-2-05, I-9-2-06 | Vstup: plán z H33. Výstup: blokový projekt s vlastním blokem a proměnnou. | Pro 3 testy jsou všechny očekávané výstupy potvrzené nebo opravované. |
| H35 | povinná | Projekt: prezentace, uložení a reflexe | I-9-2-06, I-9-4-02 | Vstup: funkční projekt. Výstup: lokální soubor, 2minutová ukázka a reflexe. | Projekt se otevře bez účtu; žák popíše 1 vstup, 1 algoritmus a 1 nalezenou chybu. |
| H36 | rozšíření | Rozšíření: Python – proměnná a výstup | I-9-2-05 | Vstup: x=4, y=7. Výstup: součet 11 v lokálním editoru. | Test: bez instalace lze použít učitelem připravenou kopii; offline úkol je pseudokód. |
| H37 | rozšíření | Rozšíření: Python – textový vstup | I-9-2-05 | Vstup: „5“ a „3“. Výstup: 8 po převodu na celé číslo. | Test: prázdný vstup je zachycen instrukcí, nikoli pádem. |
| H38 | rozšíření | Rozšíření: Python – podmínka | I-9-2-05 | Vstup: 9, 10, 0. Výstup: liché, sudé, nula. | Případ: tři vstupy mají přesně tři očekávané výstupy. |
| H39 | rozšíření | Rozšíření: Python – cyklus for | I-9-2-05 | Vstup: rozsah 1–5. Výstup: 1 2 3 4 5. | Žák vysvětlí poslední nevypisovanou hodnotu range(1,6). |
| H40 | rozšíření | Rozšíření: Python – cyklus while | I-9-2-05, I-9-2-06 | Vstup: 2, 4, 6, 0. Výstup: součet 12 bez započtení 0. | Test: ukončovací vstup 0 se nezapočítá do součtu. |
| H41 | rozšíření | Rozšíření: funkce a parametry | I-9-2-05 | Vstup: f(4,3). Výstup: 12 a text pro účel funkce. | Funkce vrací 0 pro násobení 0×5. |
| H42 | rozšíření | Rozšíření: návratová hodnota | I-9-2-06 | Vstup: čísla 3, 8, 2. Výstup: maximum 8. | Případ: [5]→5; [−3,−8]→−3 bez předpokladu minima 0. |
| H43 | rozšíření | Rozšíření: seznam a iterace | I-9-2-05 | Vstup: [2,5,−1,8]. Výstup: kladná čísla 2, 5, 8 a jejich součet 15. | Test se shoduje s ručním součtem. |
| H44 | rozšíření | Rozšíření: porovnání Pythonu a bloků | I-9-2-01, I-9-2-03 | Vstup: stejný algoritmus ve Scratchi a Pythonu. Výstup: 4 stejné konstrukce. | Žák vysvětlí stejný vstup a výstup bez tvrzení, že jeden jazyk je povinný. |
| H45 | rozšíření | Rozšíření: ověřování Python programu | I-9-2-06 | Vstup: 0, 1 a 10. Výstup: tabulka očekávání a skutečnosti. | Případ hranice 0 nespadne a vrátí jasnou odpověď. |
| H46 | rozšíření | Rozšíření: textový soubor a formát | I-9-4-02 | Vstup: 3 krátké texty. Výstup: TXT, RTF a PDF s popisem přenositelnosti. | Test: všechny 3 se otevřou na připraveném zařízení; nevyžaduje se vlastnění služby. |
| H47 | rozšíření | Rozšíření: cloudové připojení | I-9-4-02, I-9-4-05 | Vstup: nákres lokální a vzdálené kopie. Výstup: rizika a výhoda synchronizace. | Žák sestaví offline plán bez sdílení skutečných souborů či účtů. |
| H48 | rozšíření | Rozšíření: HTML struktura dokumentu | I-9-4-02 | Vstup: nadpis, 2 odstavce, seznam. Výstup: validní lokální HTML. | Kontrola: soubor se otevře bez internetu a má všechny párové značky. |
| H49 | rozšíření | Rozšíření: CSS – vzhled a čitelnost | I-9-4-02 | Vstup: černobílá stránka. Výstup: kontrastní barvy a čitelný text. | Případ: změna třídy upraví jednu vybranou oblast. |
| H50 | rozšíření | Rozšíření: webová přístupnost | I-9-4-02 | Vstup: obrázek, tlačítko a 2 nadpisy. Výstup: alt text, pořadí nadpisů a popisky. | Kontrola tabulátorem potvrdí 3 dohledatelné prvky. |
| H51 | rozšíření | Rozšíření: formulář s fiktivními daty | I-9-4-02, I-9-4-05 | Vstup: oblíbená barva, ne osobní údaj. Výstup: lokální formulář bez odeslání. | Test: odeslání je zakázáno; údaj se nikam neodesílá. |
| H52 | rozšíření | Rozšíření: Scratch – rozhlas zpráv | I-9-2-05 | Vstup: 2 postavy. Výstup: vyslání a příjem zprávy START. | Případ: příjem nastane jednou a druhá postava začne z pozice x=0. |
| H53 | rozšíření | Rozšíření: Scratch – klonování | I-9-2-05, I-9-2-06 | Vstup: počet 5. Výstup: 5 klonů a po restartu žádné duplicity. | Test: každý restart vytvoří právě 5 klonů. |
| H54 | rozšíření | Rozšíření: datový model vztahů | I-9-1-03 | Vstup: 5 žánrů a 8 vazeb. Výstup: orientovaný graf. | Kontrola: graf má 5 uzlů a 8 hran bez duplicitního významu. |
| H55 | rozšíření | Rozšíření: grafová cesta | I-9-1-03, I-9-2-03 | Vstup: síť 6 uzlů. Výstup: cesta z A do F s 3 hranami. | Případ: nabídnuté dvě cesty, kratší má 3 hrany. |
| H56 | rozšíření | Rozšíření: oprava modelu dat | I-9-1-04 | Vstup: model chybějící dvě podmínky. Výstup: doplněný model a kontrola. | Žák ukáže, které rozhodnutí bylo před doplněním neproveditelné. |
| H57 | rozšíření | Rozšíření: jednoduchá evidence v tabulce | I-9-3-03 | Vstup: 8 fiktivních produktů. Výstup: 5 polí a pravidlo jedinečného ID. | Test: duplicitní ID je odmítnuto. |
| H58 | rozšíření | Rozšíření: pravidla a postupy evidence | I-9-3-04 | Vstup: 3 testovací záznamy. Výstup: protokol přijat/chyba a úprava pravidla. | Případ: záporný počet se zamítne a metoda opraví datový typ. |
| H59 | rozšíření | Rozšíření: filtrování tabulky | I-9-3-02 | Vstup: 15 záznamů. Výstup: 5 položek kategorie B nad 10. | Kontrola vrácení filtru obnoví 15 záznamů. |
| H60 | rozšíření | Rozšíření: mini projekt Python A | I-9-2-02, I-9-2-05 | Vstup: zadání součtu. Výstup: program s funkcí a 3 testy. | Případy: [2,3]→5, [0]→0, [−1,4]→3. |
| H61 | rozšíření | Rozšíření: mini projekt Python B | I-9-2-05, I-9-2-06 | Vstup: plán z H60. Výstup: menu nebo vstupní smyčka. | Test: prázdný vstup vyzve k opakování bez pádu. |
| H62 | rozšíření | Rozšíření: ladění rozšiřujícího projektu | I-9-2-06 | Vstup: 1 program a 1 záměrná chyba. Výstup: diagnóza a protokol testu. | Případ: výstup po opravě odpovídá tabulce všech 3 vstupů. |
| H63 | rozšíření | Rozšíření: lokální webový projekt | I-9-4-02, I-9-4-05 | Vstup: 1 obrázek s licencí, 2 texty. Výstup: lokální stránka se zdroji. | Stránka se otevře bez sítě a neobsahuje osobní údaje. |
| H64 | rozšíření | Rozšíření: datový projekt – výběr modelu | I-9-1-03 | Vstup: otázka a 12 hodnot. Výstup: tabulka nebo graf s odůvodněním. | Žák použije tabulku pro přesné dotazy a graf pro trend. |
| H65 | rozšíření | Rozšíření: datový projekt – zpracování | I-9-3-02 | Vstup: 12 hodnot 2–24. Výstup: řazení, filtr a graf. | Ruční kontrola 3 hodnot potvrdí automatický výpočet. |
| H66 | rozšíření | Rozšíření: datový projekt – interpretace | I-9-1-01, I-9-1-04 | Vstup: výsledný graf. Výstup: 3 tvrzení podložená hodnotami. | Jedno tvrzení o růstu a jedno o maximu musí být číselně ověřeno. |
| H67 | rozšíření | Rozšíření: bezpečnost projektu a dat | I-9-4-05 | Vstup: návrh projektu s 5 datovými poli. Výstup: minimalizace dat a ochranná pravidla. | Kontrola: odstraněna adresa, telefon a volné heslo. |
| H68 | rozšíření | Rozšíření: souhrnné testování algoritmů | I-9-2-03, I-9-2-06 | Vstup: 3 algoritmy a 6 případů. Výstup: výběr, test a oprava. | Dva normální, dva hraniční a dva chybné případy jsou popsány. |
| H69 | rozšíření | Rozšíření: T3 – Python/web podle volby | I-9-2-05, I-9-4-02 | Vstup: krátký úkol v Pythonu nebo HTML/CSS. Výstup: stejného cíle lze dosáhnout offline. | Klíč obsahuje očekávaný text a stav po jedné chybové cestě. |
| H70 | rozšíření | Rozšíření: prezentace a reflexe | I-9-2-06, I-9-4-05 | Vstup: výsledný projekt. Výstup: demonstrace, 3 testy a bezpečnostní kontrola. | Po otevření z lokální kopie projdou všechny 3 testy; reflexe popíše jednu změnu. |

**Kontrola posloupnosti:** 70 různých H; H1–H35 povinně, H36–H70 rozšíření; bez přechodu číslování z 6. ročníku.
