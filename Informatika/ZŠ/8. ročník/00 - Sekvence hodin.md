# Informatika 8. ročník – Sekvence H1–H70

**Dotace:** H1–H35 je povinné jádro pro 1 hodinu týdně; H36–H70 je rozšíření pro 2 hodiny týdně. Každá položka je samostatná 45minutová hodina.

> Školní `INF_osnovy.md` řadí do 8. ročníku IS školy, řazení a filtrování, funkce a vzorce, evidenci, grafy, ověření funkčnosti a fotografii. Python, soubory/chyby, Turtle, Micro:bit, web, API, CSV a SQL jsou jen H36–H70. Bez instalací a účtů; vše má papírovou nebo lokální variantu. **SVP:** menší tabulka, předvyplněný vzor, méně kroků nebo více času.

| H | Stav | Téma | RVP | Konkrétní vstup, výstup a testovací případ | Ověření cíle |
|---|---|---|---|---|---|
| H1 | povinná | Informační systém školy a účel | I-9-3-01 | Vstup: 4 typy činností v systému. Výstup: popis uživatelů, dat, aplikace a vazeb. | Test: žák správně určí 4 role a jednu aktivitu, kterou musí mít omezenou. |
| H2 | povinná | Role, práva a rizika IS | I-9-3-01, I-9-4-05 | Vstup: matice 4 rolí a 8 práv. Výstup: povolení/zakázání s důvodem. | Žák správně přiřadí alespoň 7 z 8 práv; cizí účet ani heslo se nepoužívá. |
| H3 | povinná | Správa přístupu a hesla | I-9-4-05 | Vstup: 5 fiktivních situací přihlášení. Výstup: bezpečný postup a důvod. | Test: sdílený účet a veřejné heslo jsou odmítnuty; doporučeno odhlášení a 2FA. |
| H4 | povinná | Datová otázka a požadavky evidence | I-9-1-03, I-9-3-03 | Vstup: otázka „které knihy jsou po termínu“. Výstup: 5 polí a 2 omezení. | Test: záznam potřebuje knihu, čtenáře-ID, datum výpůjčky, termín a stav. |
| H5 | povinná | Struktura tabulky a typy dat | I-9-3-03 | Vstup: 10 fiktivních výpůjček. Výstup: tabulka s textem, číslem, datem a stavem. | Kontrola: každý sloupec má 1 typ a 10 záznamů je zachováno. |
| H6 | povinná | Jedinečný identifikátor a pravidla | I-9-3-03 | Vstup: 6 záznamů, 1 duplicitní ID. Výstup: opravené ID a dvě validační podmínky. | Případ: ID 105 se vyskytuje jednou; termín nesmí být před datem výpůjčky. |
| H7 | povinná | Zadání, třídění a formátování dat | I-9-3-02, I-9-3-03 | Vstup: neformátovaný soubor 12 záznamů. Výstup: čitelná tabulka bez změny dat. | Ověření: počet 12 zůstane a datumy mají jednotný tvar. |
| H8 | povinná | Řazení dat | I-9-3-02 | Vstup: 12 knih s datem a stavem. Výstup: vzestupné řazení podle data s celými řádky. | Test: záznam s nejstarším datem zůstane spojen se svým názvem. |
| H9 | povinná | Filtrování dat | I-9-3-02 | Vstup: 12 záznamů, stav „po termínu“ a datum před 1. 6. Výstup: 3 výsledky. | Po vypnutí filtru je znovu 12; 3 vybrané splní obě podmínky. |
| H10 | povinná | Vzorce: součet a počet | I-9-3-02 | Vstup: výpůjčky 2, 4, 3, 1. Výstup: součet 10 a počet 4. | Případ: změna 1 na 5 změní součet na 14 a počet zůstane 4. |
| H11 | povinná | Funkce: průměr, minimum a maximum | I-9-3-02 | Vstup: 4, 6, 8, 10. Výstup: PRŮMĚR 7, MIN 4, MAX 10. | Po vložení 12 se MIN nemění, PRŮMĚR je 8 a MAX 12. |
| H12 | povinná | Logická funkce KDYŽ | I-9-3-02 | Vstup: stav 5, 12, 0 kusů a hranice 5. Výstup: doplnit/doplnit/vyřadit dle pravidla. | Případ: přesně 5 spadá podle deklarovaného pravidla do „doplnit“. |
| H13 | povinná | Podmíněné formátování a chyby | I-9-3-02, I-9-3-04 | Vstup: 10 stavů, jeden záporný. Výstup: zvýraznění záporné hodnoty a oprava. | Ověření: hodnota −2 je odmítnuta, ne jen barevně označena. |
| H14 | povinná | Vhodná vizualizace dat | I-9-1-03, I-9-3-03 | Vstup: měsíční počty 10, 12, 15, 14, 18. Výstup: spojnicový graf s osami a jednotkou. | Test: trend od 10 do 18 je viditelný a osa nezačíná záměrně zkresleně. |
| H15 | povinná | Sloupcový a koláčový graf | I-9-1-01, I-9-3-02 | Vstup: 4 kategorie se součtem 100. Výstup: volba grafu a slovní závěr. | Koláč je schválen jen pro podíly 40/30/20/10, ne pro trend. |
| H16 | povinná | Pravidla práce se záznamy evidence | I-9-3-03 | Vstup: přidání, oprava, smazání a archivace. Výstup: postup ve 4 krocích. | Případ: vrácená položka se označí „vráceno“, ne smaže její historie. |
| H17 | povinná | Testování evidence: tři záznamy | I-9-3-04 | Vstup: běžný, hraniční a chybný záznam. Výstup: očekávání a skutečnost. | Přijato/přijato/odmítnuto musí souhlasit s pravidly a není záměna pořadí. |
| H18 | povinná | Oprava struktury evidence | I-9-3-04 | Vstup: 2 záměrné chyby v tabulce. Výstup: návrh opravy a ověření 5 záznamů. | Test: oprava neodstraní žádný platný řádek a zabrání opakování chyby. |
| H19 | povinná | Důvěryhodnost dat a zdroj | I-9-1-01, I-9-1-04 | Vstup: dvě tabulky se stejným tématem, jedna chybí 3 řádky. Výstup: nalezená mezera. | Žák porovná počet 12/9 a popíše dopad na průměr. |
| H20 | povinná | Správa školního IS a ztráta dat | I-9-3-01, I-9-4-05 | Vstup: zapomenuté heslo, omylem smazaný záznam. Výstup: postup pomoci a nahlášení. | Test: žák nepoužije cizí účet a nikdy nezapisuje skutečné přihlašovací údaje. |
| H21 | povinná | T1 – evidence, funkce a ověření | I-9-3-02 až I-9-3-04 | Vstup: tabulka 12 řádků. Výstup: řazení, filtr, funkce, graf a 3 testy. | Klíč má konkrétní 3 výsledky, 1 graf a opravu neplatného řádku. |
| H22 | povinná | Digitální fotografie: formáty a metadata | I-9-4-02 | Vstup: stejné fiktivní foto jako JPEG a PNG. Výstup: volba formátu a popis dat. | Test: JPEG se vybere pro běžnou fotku s ohledem na velikost; PNG pro grafiku s průhledností. |
| H23 | povinná | Pořízení fotografie a souhlas | I-9-4-02, I-9-4-05 | Vstup: 3 situační karty. Výstup: zda fotografovat a jak chránit ostatní. | Kontrola: bezdůvodná fotka osoby či dokumentu je odmítnuta; lze použít předmět ve škole. |
| H24 | povinná | Kompozice: rámování a světlo | I-9-4-02 | Vstup: 4 fotografie školního předmětu. Výstup: volba a 2 důvody úpravy kompozice. | Ověření: pravidlo třetin je použito v novém ořezu minimálně u 1 obrázku. |
| H25 | povinná | Postprodukce: ořez, jas a kontrast | I-9-4-02 | Vstup: originál 800×600 a stínovaný obrázek. Výstup: dvě verze a záznam změn. | Test: originál zůstane zachován; upravený soubor se otevře a je čitelnější. |
| H26 | povinná | Bezpečný přenos a pojmenování fotek | I-9-4-02, I-9-4-05 | Vstup: 5 souborů IMG_*. Výstup: popisné názvy a lokální kopie. | Kontrola: názvy neobsahují osobní údaje; 5/5 souborů je znovu otevřeno. |
| H27 | povinná | Fotografický projekt: plán | I-9-4-02, I-9-1-03 | Vstup: téma „předmět ve škole“. Výstup: 5 snímků, účel, souhlas a metoda. | Plán obsahuje offline výstup z papírového storyboardu. |
| H28 | povinná | Fotografický projekt: tvorba | I-9-4-02 | Vstup: bezpečné místo nebo připravené vzorové obrázky. Výstup: 3–5 fotografií či jejich upravených protějšků. | Test: 2 fotky mají jasné záměrné řešení kompozice. |
| H29 | povinná | Fotografický projekt: úprava | I-9-4-02 | Vstup: 3 originály. Výstup: originál + 3 upravené verze a stručná změna. | Ověření: žádný upravený soubor nepřepisuje originál. |
| H30 | povinná | Prezentace a kritická reflexe fotografie | I-9-1-01, I-9-4-02 | Vstup: série 3 fotek. Výstup: 2minutová obhajoba záměru a 1 omezení úpravy. | Žák rozliší pozorování, domněnku a záměrný zásah do obrazu. |
| H31 | povinná | Typické závady tabulky a souboru | I-9-4-04 | Vstup: nesprávný formát, neuložená změna, filtr skrytý. Výstup: checklist oprav. | Případ: obnova 2/2 lokálních kopií a odstranění filtru umožní vidět 12 řádků. |
| H32 | povinná | Datová bezpečnost a záloha | I-9-4-05 | Vstup: 3 fiktivní soubory. Výstup: plán zálohy a oprávnění přístupu. | Test po simulovaném smazání obnoví 3 ze 3 bez skutečného cloudového účtu. |
| H33 | povinná | Souhrn projektu evidence a fotografie | I-9-3-04, I-9-4-02 | Vstup: evidence nebo fotosérie. Výstup: kontrolní zpráva s testem a závěrem. | Žák uvede vstup, 1 pravidlo, skutečný výstup a jednu opravu. |
| H34 | povinná | T2 – bezpečnost, závady a IS | I-9-3-01, I-9-4-04, I-9-4-05 | Vstup: 4 situační úkoly. Výstup: ochranná opatření a pořadí diagnostiky. | Klíč hodnotí správné role, bezpečný postup, zálohu a nesdílení údajů. |
| H35 | povinná | Prezentace výstupů a reflexe povinného jádra | I-9-3-04, I-9-4-02 | Vstup: tabulka, graf nebo foto. Výstup: 3 důvody funkčnosti a 1 změna. | Odborné kroky lze ukázat offline; žák definuje, co se zachová při dalším roce. |
| H36 | rozšíření | Rozšíření: Python – proměnné a vstup | I-9-2-05 | Vstup: 4 a 7. Výstup: součet 11 a textový popis. | Případ: prázdný vstup nevede k pádu; offline alternativa je pseudokód. |
| H37 | rozšíření | Rozšíření: Python – podmínky | I-9-2-05 | Vstup: body 0, 50, 80. Výstup: neúspěch/hraniční/úspěch dle pravidla. | Přesně 50 je ohodnoceno podle zapsané podmínky >=50. |
| H38 | rozšíření | Rozšíření: Python – cykly a součet | I-9-2-05 | Vstup: 1, 2, 3, 4. Výstup: součet 10. | Test s prázdným seznamem vrátí 0, pokud to zadání vyžaduje. |
| H39 | rozšíření | Rozšíření: seznam a slovník | I-9-2-05 | Vstup: 3 fiktivní produkty. Výstup: seznam záznamů a vyhledání jednoho produktu. | Test: neexistující produkt vrátí jasné „nenalezeno“. |
| H40 | rozšíření | Rozšíření: funkce a parametry | I-9-2-05 | Vstup: funkce průměr([4,6,8]). Výstup: 6. | Průměr [5] je 5; prázdný vstup se ošetří sdělením. |
| H41 | rozšíření | Rozšíření: práce se soubory textově | I-9-4-02 | Vstup: 3 řádky textu. Výstup: lokální soubor a opět načtený obsah. | Test: čtení vrátí přesně 3 řádky; lze nahradit kartami bez instalace. |
| H42 | rozšíření | Rozšíření: ošetření ValueError | I-9-2-06, I-9-4-04 | Vstup: „abc“ tam, kde je čekáno číslo. Výstup: srozumitelné upozornění. | Program pokračuje a přijme další vstup „5“. |
| H43 | rozšíření | Rozšíření: Turtle – pohyb a cyklus | I-9-2-05 | Vstup: 4 strany délky 80. Výstup: čtverec. | Test: 4×80 a 90°; bez knihovny lze kreslit na papír. |
| H44 | rozšíření | Rozšíření: Turtle – funkce obrazce | I-9-2-05 | Vstup: parametry strany 5 a 8. Výstup: dvě správné velikosti. | Žák zdokumentuje vstup a porovná se vzorovou kresbou. |
| H45 | rozšíření | Rozšíření: Micro:bit – vstup a výstup | I-9-2-05, I-9-4-01 | Vstup: tlačítko A. Výstup: znak na LED matici. | Bez zařízení se testuje stavovou tabulkou a simulací na papíře. |
| H46 | rozšíření | Rozšíření: Micro:bit – proměnná počítadla | I-9-2-05 | Vstup: 3 stisky tlačítka. Výstup: proměnná 3. | Test: reset nastaví 0 před dalším během. |
| H47 | rozšíření | Rozšíření: Micro:bit – senzor a podmínka | I-9-2-05 | Vstup: světlo pod/nad 20. Výstup: dvě různé zprávy. | Senzor lze nahradit dvěma kartami hodnot 10 a 40. |
| H48 | rozšíření | Rozšíření: robotický projekt – návrh | I-9-2-02, I-9-2-06 | Vstup: dojeď k označení. Výstup: dekompozice, 2 stavy a 2 testy. | Projekt neváže hodnocení na fyzickou přítomnost robotického vybavení. |
| H49 | rozšíření | Rozšíření: HTML základ | I-9-4-02 | Vstup: nadpis, odstavec a seznam. Výstup: lokální HTML soubor. | Otevření v offline prohlížeči zobrazí všechny 3 prvky. |
| H50 | rozšíření | Rozšíření: CSS a čitelnost | I-9-4-02 | Vstup: neformátovaná stránka. Výstup: kontrastní nadpis a čitelný text. | Kontrola: písmo nejde zmenšit pod čitelnost a kontrastní barvy jsou zřetelné. |
| H51 | rozšíření | Rozšíření: JavaScript – proměnná | I-9-2-05 | Vstup: 4 a 6. Výstup: 10 zobrazených 10 v lokální stránce. | Test: vstup 0 + 5 vede k 5, stránka běží bez internetu. |
| H52 | rozšíření | Rozšíření: JavaScript – událost tlačítka | I-9-2-05 | Vstup: kliknutí. Výstup: změna textu jednou. | Dvojklik znamená dvě změny podle pravidla; test očekávání je zapsán. |
| H53 | rozšíření | Rozšíření: webový formulář bez odeslání | I-9-4-02, I-9-4-05 | Vstup: fiktivní odpověď A/B. Výstup: lokální reakce a žádný síťový požadavek. | Kontrola: nepoužívá se jméno, e-mail ani skutečný účet. |
| H54 | rozšíření | Rozšíření: přístupnost webu | I-9-4-02 | Vstup: stránka se 3 problémy. Výstup: oprava alt textu, popisu a pořadí nadpisů. | Případ: obrázek „graf.png“ má smysluplný popis hodnot 4–8. |
| H55 | rozšíření | Rozšíření: datový export CSV | I-9-4-02, I-9-3-03 | Vstup: tabulka 5×3. Výstup: CSV se 6 řádky včetně záhlaví. | Test po opětovném načtení zachová 5 záznamů a 3 sloupce. |
| H56 | rozšíření | Rozšíření: Python a CSV | I-9-1-01, I-9-3-02 | Vstup: CSV s 5 hodnotami 2,4,6,8,10. Výstup: průměr 6. | Případ lze ověřit ručně; soubor je fiktivní a lokální. |
| H57 | rozšíření | Rozšíření: Python a řazení dat | I-9-2-03, I-9-3-02 | Vstup: 5,1,3,8,2. Výstup: 1,2,3,5,8. | Test duplicitní hodnoty [2,2,1] zachová oba záznamy 2. |
| H58 | rozšíření | Rozšíření: zpracování chyb programu | I-9-2-06, I-9-4-04 | Vstup: 0 dělitel, chybějící soubor, špatný text. Výstup: 3 srozumitelné reakce. | Žádný případ nespadne; protokol uvede činnost, důsledek a opravu. |
| H59 | rozšíření | Rozšíření: datový projekt Python – plán | I-9-1-03, I-9-2-02 | Vstup: otázka a 10 fiktivních měření. Výstup: dekompozice, struktura a testy. | Plán má vstupní data, dva výpočty a očekávaný výstup. |
| H60 | rozšíření | Rozšíření: datový projekt Python – implementace | I-9-2-05 | Vstup: 10 hodnot. Výstup: součet, průměr a filtr. | Ruční kontrola prvních 3 hodnot potvrdí správnost výpočtu. |
| H61 | rozšíření | Rozšíření: datový projekt Python – ladění | I-9-2-06 | Vstup: 1 normální a 2 hraniční případy. Výstup: opravovaný výpis a protokol. | Případ 0 se nezamění za prázdný seznam. |
| H62 | rozšíření | Rozšíření: API pouze jako model | I-9-1-02, I-9-4-03 | Vstup: uložená ukázka odpovědi. Výstup: pole datum–hodnota přečtené bez sítě. | Test: data 5, 7, 9 dají maximum 9; označeno jako rozšíření a bez instalace. |
| H63 | rozšíření | Rozšíření: webový mini projekt – plán | I-9-2-02, I-9-4-02 | Vstup: kvíz se 3 otázkami. Výstup: mapa prvků a vstup/výstup. | Testovací odpověď správně/ne správně se definuje před tvorbou. |
| H64 | rozšíření | Rozšíření: webový mini projekt – tvorba | I-9-2-05 | Vstup: plán z H63. Výstup: lokální interaktivní stránka. | 3/3 otázky mají zpětnou vazbu a žádné externí závislosti. |
| H65 | rozšíření | Rozšíření: webový mini projekt – test | I-9-2-06, I-9-4-04 | Vstup: chybné a správné odpovědi. Výstup: skóre a testovací případ. | Po restartu je skóre 0; skóre nikdy nepřekročí 3. |
| H66 | rozšíření | Rozšíření: fotografie a programový model | I-9-1-02, I-9-4-02 | Vstup: 4×4 rastrová mapa. Výstup: popis 16 pixelů a změna jednoho bitu. | Test: změněný pixel má nový kód jen v jednom prvku. |
| H67 | rozšíření | Rozšíření: SQL jako doplňkový pohled na filtr | I-9-3-02 | Vstup: tabulka 4 řádky a papírový dotaz. Výstup: 2 odpovídající řádky. | Hodina je výslovně rozšiřující; ruční alternativa nevytváří databázi. |
| H68 | rozšíření | Rozšíření: T3 – Python/web/Micro:bit podle volby | I-9-2-05, I-9-2-06 | Vstup: 1 z 3 ukázkových úloh. Výstup: funkční řešení a 3 testy. | Každá varianta má stejnou bodovou váhu a připravenou offline variantu. |
| H69 | rozšíření | Rozšíření: obhajoba projektu a licence | I-9-4-02, I-9-4-05 | Vstup: projekt nebo web. Výstup: 2minutová ukázka, zdroj a bezpečnostní volba. | Použitá data nejsou osobní; autor uvede, co je vlastní a co připravený vzor. |
| H70 | rozšíření | Rozšíření: závěrečné testování a reflexe | I-9-2-06, I-9-3-04 | Vstup: lokální výstup, 3 testy a checklist. Výstup: opravená verze a reflexe. | Všechny 3 testy mají skutečný výstup; povinné jádro z H1–H35 není nahrazeno projektem. |

**Kontrola posloupnosti:** 70 různých H; H1–H35 plní školní ŠVP 8. ročníku, H36–H70 pouze rozšiřují.
