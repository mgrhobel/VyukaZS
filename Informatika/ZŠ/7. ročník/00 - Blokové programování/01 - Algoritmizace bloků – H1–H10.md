# Přípravy – bloková algoritmizace a programování (7. ročník)

Každé H trvá 45 minut. Lze použít školou připravené blokové prostředí; při jeho nedostupnosti žáci skládají bloky z papírových karet. Všechny scénáře jsou fiktivní.

## H1 – Diagnostika programu a algoritmu
**RVP vazba:** I-9-2-01, I-9-2-02. **Cíl:** Žák vysvětlí alespoň 5 ze 6 kroků programu a pojmenuje řešený problém i tři jeho části.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** ukaž robota, který na číselné ose skončil na místě `12`; žáci navrhnou otázku, na kterou odpovídá program. |
| 5–12 | **Ukázka:** projdi šest bloků: start, nastav `x=0`, přičti `10`, přičti `5`, odečti `3`, vypiš `x`. |
| 12–30 | **Aktivita:** dvojice vysvětlí každý blok a rozdělí úlohu na vstup, změnu polohy a výstup. |
| 30–40 | **Procvičení/ověření:** žák samostatně seřadí šest karet a vysvětlí, proč výstup je `12`. |
| 40–45 | **Reflexe:** zapiš, který krok by změnil výsledek, kdyby se přesunul. |

**SVP:** použij 4 kroky místo 6, šipky a hotovou tabulku hodnot. **Rozšíření:** navrhni alternativní posloupnost vedoucí na `12`. **DÚ:** vysvětli na papíře tři kroky fiktivního algoritmu pro robota.

## H2 – Sekvence příkazů a pozorování stavu
**RVP vazba:** I-9-2-01, I-9-2-06. **Cíl:** Žák zaznamená mezistav po každém příkazu a správně určí konečnou polohu.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** robot stojí na `x=0`; předpověz polohu po třech pohybech. |
| 5–12 | **Ukázka:** na tabuli zaznamenej stav před a po každém příkazu. |
| 12–30 | **Aktivita:** projdi `+10`, `+5`, `−3` a doplň sloupce krok, změna, nové `x`. |
| 30–40 | **Procvičení/ověření:** výsledek řádků musí být `0 → 10 → 15 → 12`; žák opraví jednu záměrně chybnou tabulku. |
| 40–45 | **Reflexe:** označ první chybný mezistav v tabulce. |

**SVP:** předvyplň první řádek a používej číselnou osu. **Rozšíření:** přidej pohyb `−7` a ověř nový konečný stav `5`. **DÚ:** vytvoř čtyři příkazy pohybu, jejichž součet je `0`.

## H3 – Podmínka pokud–jinak
**RVP vazba:** I-9-2-05. **Cíl:** Žák sestaví pravidlo sudé/liché a ověří je na třech vstupech.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** roztřiď tři kartičky s čísly `3`, `8`, `11`. |
| 5–12 | **Ukázka:** předveď podmínku „zbytek po dělení dvěma je 0“ a větev jinak. |
| 12–30 | **Aktivita:** dvojice sestaví bloky `pokud–jinak` a označí, která větev vypíše sudé/liché. |
| 30–40 | **Procvičení/ověření:** správné výstupy: `3 → liché`, `8 → sudé`, `11 → liché`. |
| 40–45 | **Reflexe:** žák vysvětlí, proč se při čísle `8` provede první větev. |

**SVP:** použij pouze čísla `3` a `8` a předvyplň podmínku. **Rozšíření:** otestuj `0` a vysvětli jeho zařazení. **DÚ:** napiš pravidlo, které rozdělí fiktivní body na `alespoň 5` a `méně než 5`.

## H4 – Logické operátory A a NEBO
**RVP vazba:** I-9-2-05. **Cíl:** Žák předpoví výsledek dvou podmínek A/NEBO pro fiktivní vstupy.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** fiktivní robot smí vstoupit do místnosti jen při splnění pravidla. |
| 5–12 | **Ukázka:** vysvětli `A` (musí platit obě části) a `NEBO` (stačí jedna) na tabulce pravdivostních hodnot. |
| 12–30 | **Aktivita:** vyhodnoť vstupy věk fiktivní postavy `12`/`17` a povolení `ano`/`ne`; nikdo nezadává svůj věk. |
| 30–40 | **Procvičení/ověření:** `12 A ano` je pravda, `17 A ne` nepravda, `17 NEBO ano` pravda. Žák zdůvodní každý výsledek. |
| 40–45 | **Reflexe:** uveď, který operátor vyžaduje obě podmínky. |

**SVP:** použij dvě kartičky `ano/ne` a řeš jeden vstup společně. **Rozšíření:** vytvoř vlastní čtvrtý případ pro `NEBO`. **DÚ:** vymysli fiktivní pravidlo se dvěma podmínkami spojenými operátorem A.

## H5 – Cyklus s pevným počtem
**RVP vazba:** I-9-2-05. **Cíl:** Žák použije cyklus s pěti opakováními a ověří, že skončí po pátém průchodu.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** místo pěti stejných symbolů nakresli jeden symbol a pokyn k opakování. |
| 5–12 | **Ukázka:** nastav čítač průchodů `1–5`; po pátém se cyklus zastaví. |
| 12–30 | **Aktivita:** sestav bloky, které pětkrát vypíší `★` nebo nakreslí pět stejných značek. |
| 30–40 | **Procvičení/ověření:** sečti pět výstupů a ukaž pořadí čítače `1,2,3,4,5`; šestý výstup nesmí vzniknout. |
| 40–45 | **Reflexe:** pojmenuj počet opakování a příkaz uvnitř cyklu. |

**SVP:** použij tři opakování a předvyplněný blok. **Rozšíření:** změň počet na `8` a vysvětli, co se změnilo. **DÚ:** napiš jeden příklad bezpečné činnosti, kterou lze opakovat přesně pětkrát.

## H6 – Cyklus „opakuj dokud“
**RVP vazba:** I-9-2-05, I-9-2-06. **Cíl:** Žák vysvětlí podmínku ukončení a dosáhne cíle `8` čtyřmi přičteními `2`.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** počítadlo začíná na `0`; cílem je dojít na `8`. |
| 5–12 | **Ukázka:** předveď „opakuj přičti 2, dokud hodnota není 8“. |
| 12–30 | **Aktivita:** dvojice doplní tabulku průchodů a bloky cyklu. |
| 30–40 | **Procvičení/ověření:** očekávané hodnoty jsou `2,4,6,8`, tedy čtyři průchody; program při dosažení `8` skončí. |
| 40–45 | **Reflexe:** vysvětli, co by se stalo, kdyby v cyklu chybělo přičtení. |

**SVP:** dej žákovi tabulku s první hodnotou vyplněnou. **Rozšíření:** porovnej cíl `8` s cílem `10` a popiš počet průchodů. **DÚ:** navrhni konečnou posloupnost přičítání `3` až do cíle `12`.

## H7 – Proměnná čítač
**RVP vazba:** I-9-2-05. **Cíl:** Žák vytvoří čítač událostí od `0` do `4` a při novém spuštění jej resetuje.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** v modelové hře se mají zaznamenat čtyři sebrané předměty. |
| 5–12 | **Ukázka:** vytvoř proměnnou `skóre`, nastav `0` na začátku a při události přičti `1`. |
| 12–30 | **Aktivita:** žák sestaví bloky pro čtyři fiktivní sběry a zaznamená hodnoty. |
| 30–40 | **Procvičení/ověření:** po čtyřech událostech je skóre `4`; při druhém spuštění začíná znovu `0`. |
| 40–45 | **Reflexe:** vysvětli, proč je reset na začátku důležitý. |

**SVP:** předvyplň proměnnou a použij dvě události. **Rozšíření:** přidej konec hry při skóre `4`. **DÚ:** napiš čtyři hodnoty proměnné po událostech 1–4.

## H8 – Vlastní blok bez parametru
**RVP vazba:** I-9-2-05. **Cíl:** Žák nahradí třikrát opakovanou sekvenci vlastním blokem a ověří společnou změnu všech použití.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** ukaž třikrát zapsanou stejnou dvojici příkazů. |
| 5–12 | **Ukázka:** vytvoř blok `kresliL`, který provede dvě předem určené čáry bez parametru. |
| 12–30 | **Aktivita:** žák zavolá blok třikrát a porovná ho s původní dlouhou posloupností. |
| 30–40 | **Procvičení/ověření:** změň jeden příkaz v definici a ověř, že se stejná změna projeví ve všech třech voláních. |
| 40–45 | **Reflexe:** pojmenuj jednu výhodu vlastního bloku. |

**SVP:** připrav hotovou definici; žák doplní tři volání. **Rozšíření:** vytvoř druhý blok pro jiný opakovaný vzor. **DÚ:** označ na papíře opakující se část krátkého algoritmu.

## H9 – Vlastní blok s parametrem
**RVP vazba:** I-9-2-05. **Cíl:** Žák použije jeden blok s parametrem délky pro hodnoty `50` a `100`.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** dvě úsečky mají různou délku, ale vznikají stejným postupem. |
| 5–12 | **Ukázka:** vytvoř blok `usecka(delka)` a předej mu hodnoty `50` a `100`. |
| 12–30 | **Aktivita:** žák sestaví blok a dvě volání; délka je jediná měněná hodnota. |
| 30–40 | **Procvičení/ověření:** ověř, že vzniknou úsečky délky `50` a `100` a definice bloku zůstává stejná. |
| 40–45 | **Reflexe:** vysvětli rozdíl mezi parametrem a hodnotou při volání. |

**SVP:** použij hotovou definici s prázdným místem pro číslo `50`. **Rozšíření:** přidej třetí volání délky `75`. **DÚ:** napiš dva různé argumenty pro stejný fiktivní blok.

## H10 – Dekompozice většího projektu
**RVP vazba:** I-9-2-02. **Cíl:** Žák rozdělí textovou hru se třemi místy na pět pojmenovaných bloků a určí jejich vstupy a výstupy.

| Čas | Činnost |
|---|---|
| 0–5 | **Motivace:** představ textovou hru, ve které hráč navštíví les, jeskyni a hrad. |
| 5–12 | **Ukázka:** rozděl hru na `Start`, `Les`, `Jeskyně`, `Hrad`, `Konec`; každá část řeší jednu činnost. |
| 12–30 | **Aktivita:** dvojice zapíše pořadí pěti bloků a pro každý uvede, jaký text nebo volbu přijímá a co vypíše. |
| 30–40 | **Procvičení/ověření:** spolužák projde trasu; kontrola potvrdí tři místa, pět bloků a dosažitelný konec. |
| 40–45 | **Reflexe:** žák vybere blok, který by šel samostatně otestovat, a řekne proč. |

**SVP:** nabídni pět kartiček s názvy bloků a připravenou trasu. **Rozšíření:** přidej dvě volby a zakresli jejich návrat do hlavní hry. **DÚ:** rozlož fiktivní kvíz se třemi otázkami na vstup, tři části a výstup.
