> **Novější alternativa — ne další hodina.** Tento soubor zachovává novější návrh odděleně od původní přípravy. Použij jej místo ní pro hodiny uvedené v tomto souboru; nekombinuj obě varianty ani jejich hodinovou dotaci.
> Původní příprava: [01 - Kódování dat – binární soustava – H0a–H0c.md](<./01 - Kódování dat – binární soustava – H0a–H0c.md>).

# Příprava na hodinu – Bit, bajt a binární soustava (6. ročník)

**Hodiny:** H11–H16  
**Časová dotace:** 6 × 45 minut  
**Pomůcky:** Papírové karty s hodnotami 8, 4, 2, 1; pracovní list; tužka  
**RVP vazba:** I-9-1-01, I-9-1-02; H16 také I-9-4-05

## H11 – Bit, bajt a jednotky

### Pozorovatelný cíl
Žák vysvětlí, že bit má hodnotu 0 nebo 1, převede 8 bitů na 1 bajt a vypočítá, že 2048 B = 2 KiB.

| Čas | Činnost |
|---|---|
| 0–5 min | Motivace: učitel ukáže 8 karet s hodnotami 0/1 a zeptá se, kolik různých kombinací mohou vytvořit. |
| 5–12 min | Demo: 1 bit = 0 nebo 1; 8 bitů = 1 bajt; 1024 B = 1 KiB. Učitel s žáky sestaví 2048 ÷ 1024 = 2 KiB. |
| 12–27 min | Aktivita s kartami: skupiny sestaví 8 bitů a přečtou hodnotu. Zkoušejí například `00000001` a `00001010`. |
| 27–40 min | Procvičení: převody jednotek `1024 B = 1 KiB`, `2048 B = 2 KiB`, `3072 B = 3 KiB`; žák doplní, kolik bitů tvoří 2 bajty. |
| 40–45 min | Ověření cíle, reflexe a uložení: každý vysvětlí rozdíl mezi bitem a bajtem a vyřeší `2048 B = ? KiB`. |

**Výstup:** pracovní list s převody a jednou větou vysvětlení.  
**Poznámka k přesnosti:** pixel není automaticky jeden bajt; velikost obrazových dat závisí mimo jiné na barevné hloubce a formátu. Textové znaky také nemají vždy stejnou velikost v bajtech.

## H12 – Binární zápis čísel 0–15

### Pozorovatelný cíl
Žák převede alespoň 5 ze 6 čísel mezi binární a desítkovou soustavou pomocí vah 8, 4, 2, 1.

| Čas | Činnost |
|---|---|
| 0–5 min | Motivace: žáci odhadnou hodnotu karet 8, 4, 2, 1 otočených na stranu „1“. |
| 5–13 min | Demo: váhy `8 4 2 1`; příklad `1010₂ = 8 + 2 = 10`. |
| 13–28 min | Společné převody: `5 = 0101₂`, `9 = 1001₂`, `12 = 1100₂`. |
| 28–40 min | Samostatná práce: převod `3, 6, 10` do binární soustavy a `0111₂, 1010₂, 1100₂` do desítkové. |
| 40–45 min | Ověření, reflexe a uložení: žák vysvětlí jeden převod a zkontroluje opačný převod. |

**Klíč k procvičení:** `3 = 0011₂`, `6 = 0110₂`, `10 = 1010₂`; `0111₂ = 7`, `1010₂ = 10`, `1100₂ = 12`.

## SVP diferenciace
- Začni pouze s kartami 8, 4, 2, 1 a čísly 0–10; pracovní list obsahuje jeden vyřešený vzor.
- Snížit počet převodů na 3 a poskytnout více času nebo možnost odpovídat kartami.
- Nadaní žáci vysvětlí, proč čtyři bity vyjádří hodnoty 0–15.

## H13 – Kódování textu a znaků

**Pozorovatelný cíl:** Žák převede znaky slova `AHOJ` na čísla podle připravené tabulky a dekóduje čtyřčíselný zápis.

| Čas | Činnost |
|---|---|
| 0–5 min | Motivace: jak může počítač uložit písmeno, které nemá vlastní číselnou hodnotu? |
| 5–12 min | Učitel ukáže připravenou tabulku: `A=65`, `H=72`, `O=79`, `J=74`. |
| 12–32 min | Žáci zapíší `AHOJ → 65 72 79 74` a z připravené sady čísel dekódují zprávu. |
| 32–40 min | Ověření: `65 72 79 74` musí dát `AHOJ`; změna jednoho čísla změní dekódovaný znak. |
| 40–45 min | Reflexe a záznam, proč je nutná stejná kódová tabulka. |

## H14 – Kódování rastrového obrázku

**Pozorovatelný cíl:** Žák zakóduje černobílý obraz 8×8 do matice 0/1 a nalezne chybný bit.

| Čas | Činnost |
|---|---|
| 0–5 min | Motivace: zakóduj na mřížce 8×8 jednoduchou šipku. |
| 5–12 min | Učitel vysvětlí legendu `0=bílá`, `1=černá`; jde o model jednoho černobílého formátu, ne o obecné pravidlo pro fotografie. |
| 12–32 min | Žáci převedou vzorovou šipku na 8 řádků po 8 hodnotách a spolužák ji podle matice zrekonstruuje. |
| 32–40 min | Ověření: změň jeden bit, najdi změněnou buňku a oprav ji podle předlohy. |
| 40–45 min | Reflexe: vysvětli, proč tvrzení „každý pixel je jeden bajt“ není obecně pravdivé. |

## H15 – Porovnání způsobů kódování

**Pozorovatelný cíl:** Žák porovná čitelnost, délku a vhodné použití textového, číselného a obrazového zápisu.

| Čas | Činnost |
|---|---|
| 0–5 min | Motivace: porovnej zápisy `AHOJ`, `65 72 79 74` a 8×8 černobílou matici. |
| 5–12 min | Učitel modeluje, že čitelný text, kód znaků a obrazová matice slouží odlišným účelům. |
| 12–32 min | Trojice vyplní srovnávací tabulku: co zápis uchovává, kdo jej snadno přečte a co je nutné k dekódování. |
| 32–40 min | Ověření: zvol způsob pro zprávu určenou člověku a pro obrazovou ikonu; každý výběr zdůvodni dvěma důvody. |
| 40–45 min | Reflexe: co se ztratí, pokud příjemce nezná použitou tabulku nebo legendu? |

## H16 – Jednoduchá šifra a její limity

**Pozorovatelný cíl:** Žák zašifruje a zpětně dekóduje krátké slovo posunem 3 a vysvětlí, proč jednoduchý posun není bezpečná ochrana.

| Čas | Činnost |
|---|---|
| 0–5 min | Motivace: přečti modelové slovo posunuté o 3 písmena. |
| 5–12 min | Učitel ukáže abecedu s cyklickým posunem a rozdíl mezi kódováním a šifrováním. |
| 12–32 min | Žáci převedou `AHOJ` na `DKRM` a zpět posunem −3. |
| 32–40 min | Ověření: spolužák dekóduje `DKRM → AHOJ`; žák uvede, jak lze posun uhádnout. |
| 40–45 min | Reflexe: uveď, proč jednoduchá šifra není vhodná pro ochranu hesla nebo soukromých dat. |

## Rozšíření
Žák vysvětlí, proč různé barevné hloubky a formáty ukládají obraz různě a proč samotné zakódování není bezpečné šifrování.

## Reflexe
Učitel zaznamená, zda žáci zaměňují bit s bajtem nebo s hodnotou pixelu; na začátku další hodiny ověří jeden převod a jeden příklad kódování.

## DÚ
Bez osobních údajů zapiš binárně čísla 6 a 13 pomocí čtyř bitů a ověř je zpětným převodem. Klíč: `6 = 0110₂`, `13 = 1101₂`. Volitelně zakóduj `AHOJ` pomocí tabulky z H13.
