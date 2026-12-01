# Přípravy – práce se záznamy a testování evidence (8. ročník)

Každé H trvá 45 minut. Všechny záznamy jsou fiktivní a používají neosobní ID; při opravě se platné řádky neztrácejí. Výstupy ukládej do učitelem připravené lokální složky `Informatika_8`; není-li připravená, použij papírové portfolio. Na konci každé hodiny žák stručně představí výsledek spolužákovi.

## H16 – Pravidla práce se záznamy
**RVP vazba:** I-9-3-03. **Cíl:** Žák popíše bezpečný čtyřkrokový postup pro přidání, opravu, smazání a archivaci záznamu.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** záznam o knize je označen „vypůjčeno“, ale v modelu byla vrácena. |
| 5–12 | **Ukázka:** rozliš přidat nový záznam, opravit chybu, smazat potvrzený duplicitní záznam a archivovat historii. |
| 12–30 | **Aktivita:** dvojice rozhodne o čtyřech kartách: (1) přidat nový záznam `A06, Most, 22. 5., 29. 5., vypůjčeno`; (2) změnit stav existující knihy z „vypůjčeno“ na „vráceno“; (3) najít dva shodné řádky `A02` (`Atlas`, `10. 5.`, `17. 5.`, `vypůjčeno`) a po ověření ponechat jeden; (4) archivovat vrácenou knihu tak, aby zůstalo datum výpůjčky i vrácení. U každé zapíše, kdo změnu požaduje, co se ověří a zda zůstává historie. |
| 30–40 | **Procvičení/ověření:** správné řešení zachová historii u karet 2 a 4; duplicitní řádek smaže pouze po potvrzení, že jde opravdu o kopii; nový řádek doplní jako `A06`. |
| 40–45 | **Reflexe:** pojmenuj případ, kdy je bezpečnější záznam archivovat než smazat. |

**SVP:** použij dvě karty a čtyři očíslované kroky. **Rozšíření:** navrhni, kdy musí změnu schválit druhá role. **DÚ:** na papír sepiš čtyři kroky před opravou fiktivního záznamu.
**Výstup a uložení:** rozhodovací postup `H16_prace_se_zaznamy.txt` do `Informatika_8`; žák obhájí jednu změnu, která zachovává historii.

## H17 – Testování evidence
**RVP vazba:** I-9-3-04. **Cíl:** Žák otestuje běžný, hraniční a chybný záznam a správně předpoví přijetí či odmítnutí.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** může být datum vrácení stejné jako datum výpůjčky? |
| 5–12 | **Ukázka:** stanov pravidla: ID je jedinečné a neprázdné, termín není před datem výpůjčky, stav je z povoleného seznamu. |
| 12–30 | **Aktivita:** žák doplní očekávaný výsledek pro tři testy: běžný `A11, 10. 5., 17. 5., vypůjčeno`; hraniční `A12, 10. 5., 10. 5., vráceno`; chybný `A13, 10. 5., 9. 5., vypůjčeno`. |
| 30–40 | **Procvičení/ověření:** přijmout A11 a A12, odmítnout A13; skutečný výsledek porovnat s očekáváním. |
| 40–45 | **Reflexe:** vysvětli, proč hraniční test není totéž co chybný vstup. |

**SVP:** předvyplň pravidla a použij dvě testovací karty. **Rozšíření:** přidej test prázdného nebo duplicitního ID. **DÚ:** navrhni jeden platný a jeden neplatný fiktivní záznam s očekávaným výsledkem.
**Výstup a uložení:** tři testovací případy `H17_testy_evidence.txt` do `Informatika_8`; žák přečte očekávání a skutečný výsledek jednoho testu.

## H18 – Oprava struktury evidence
**RVP vazba:** I-9-3-04. **Cíl:** Žák v pěti záznamech opraví dvě známé chyby po ověření zdroje a zachová všechny tři platné řádky.

Vstupní tabulka (data jsou fiktivní):

| ID | Kniha | Výpůjčka | Termín |
|---|---|---|---|
| A01 | Atlas | 10. 5. | 17. 5. |
| A02 | Břeh | 11. 5. | 18. 5. |
| A02 | Cesta | 12. 5. | 19. 5. |
| A04 | Dům | 20. 5. | 18. 5. |
| A05 | Ema | 21. 5. | 28. 5. |

Ověřovací list pro opravu uvádí: ID knihy Cesta je `A03` a správný termín knihy Dům je `25. 5.`. Bez tohoto ověřovacího listu se oprava nesmí domýšlet.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** v modelové tabulce jsou dva řádky s ID `A02` a jeden termín před datem výpůjčky. |
| 5–12 | **Ukázka:** vysvětli, proč se správný obsah nedohaduje: nejprve se označí chyba a ověří zdroj. |
| 12–30 | **Aktivita:** žák najde duplicitní `A02` a termín `18. 5.`, který předchází výpůjčce `20. 5.`; podle ověřovacího listu navrhne `A03` a `25. 5.`. |
| 30–40 | **Procvičení/ověření:** výsledek má pět řádků, pět jedinečných ID `A01–A05` a žádný termín před výpůjčkou; tři původně platné řádky zůstávají beze změny. |
| 40–45 | **Reflexe:** uveď, jak poznáš, že oprava nezakryla jinou chybu. |

**SVP:** připrav tabulku se třemi řádky a barevně označenými dvěma chybami. **Rozšíření:** vytvoř pravidlo, které by chybu zachytilo při zadávání. **DÚ:** napiš kontrolní seznam pro ověření pěti fiktivních řádků.
**Výstup a uložení:** opravená tabulka a kontrolní seznam `H18_oprava_evidence.txt` do `Informatika_8`; žák ukáže zdroj ověřené opravy.

## H19 – Důvěryhodnost zdroje a úplnost dat
**RVP vazba:** I-9-1-01, I-9-1-04. **Cíl:** Žák zjistí, že jedna tabulka má 12 a druhá 9 řádků, a popíše dopad na průměr.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** dvě tabulky tvrdí, že popisují stejný soubor hodnot. |
| 5–12 | **Ukázka:** první tabulka obsahuje `1–12`, druhá `1–9`; porovnej počet řádků a zdroj. |
| 12–30 | **Aktivita:** dvojice spočítá průměry: všech 12 hodnot má součet `78` a průměr `6,5`; prvních 9 má součet `45` a průměr `5`. |
| 30–40 | **Procvičení/ověření:** žák pojmenuje chybějící hodnoty `10,11,12` a vysvětlí, že jejich vynechání snížilo průměr. |
| 40–45 | **Reflexe:** napiš jednu otázku, kterou položíš před zveřejněním závěru z neúplné tabulky. |

**SVP:** nabídni řádky sčítání a zvýrazni chybějící tři hodnoty. **Rozšíření:** vypočti, jak se změní medián při zkrácení souboru. **DÚ:** vytvoř dvě fiktivní sady o 4 a 3 hodnotách a napiš, co v kratší sadě chybí.
**Výstup a uložení:** porovnání `H19_uplnost_dat.txt` do `Informatika_8`; žák doloží rozdíl průměrů `6,5` a `5`.

## H20 – Správa školního IS a ztráta dat
**RVP vazba:** I-9-3-01, I-9-4-05. **Cíl:** Žák pro zapomenuté heslo a omylem smazaný záznam zvolí postup bez použití cizího účtu či skutečných přihlašovacích údajů.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** fiktivní uživatel nemůže otevřít svůj modelový účet a omylem smazal pracovní záznam. |
| 5–12 | **Ukázka:** učitel ukáže, komu problém nahlásit, proč se nesdílí heslo a jak se kontroluje oprávněná lokální kopie. |
| 12–30 | **Aktivita:** skupiny seřadí bezpečné kroky pro dvě karty: zapomenuté heslo modelového účtu; omylem smazaný `graf.ods`, pro který existuje lokální `zaloha_graf.ods`. U druhé karty plánují obnovu jako `obnoveno_graf.ods`. |
| 30–40 | **Procvičení/ověření:** u hesla žák použije známý postup školy a nepůjčuje si cizí účet; u souboru zastaví další změny, oznámí problém a ověří obnovenou kopii proti záloze. |
| 40–45 | **Reflexe:** každý pojmenuje jednu věc, kterou by nikdy nezapisoval do hlášení závady. |

**SVP:** použij kartičky se čtyřmi kroky a řeš jeden případ. **Rozšíření:** navrhni, jak se ověří správnost obnoveného záznamu. **DÚ:** napiš tři kroky hlášení modelové ztráty dat bez uvádění hesla či osobních údajů.
**Výstup a uložení:** bezpečný postup `H20_obnova_a_pristup.txt` do `Informatika_8`; žák představí první krok, který problém nezhorší.
