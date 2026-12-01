> **Novější alternativa — ne další hodina.** Tento soubor zachovává novější návrh odděleně od původní přípravy. Použij jej místo ní pro hodiny uvedené v tomto souboru; nekombinuj obě varianty ani jejich hodinovou dotaci.
> Původní příprava: [H36–H70 - Algoritmy – porovnání a ladění – rozšíření v1.md](<../H36–H70 - Python/H36–H70 - Algoritmy – porovnání a ladění – rozšíření v1.md>).

# Příprava na hodinu – Porovnání a ladění algoritmů

**Hodiny:** H11–H12  
**Ročník:** 7.  
**Časová dotace:** 2 × 45 minut  
**Nástroje:** Papírové karty, Scratch bloky nebo jejich tištěná podoba; Python je pouze nepovinné rozšíření  
**RVP vazba:** I-9-2-03, I-9-2-06

## H11 – Porovnání algoritmů vyhledávání

### Pozorovatelný cíl
Žák porovná postupné a půlení intervalu při hledání hodnoty `7` v seřazené řadě `[2, 4, 7, 9, 12]` a zdůvodní, proč binární vyhledávání vyžaduje seřazená data.

| Čas | Činnost |
|---|---|
| 0–5 min | Motivace: najdi číslo 7 mezi kartami `[2, 4, 7, 9, 12]`. |
| 5–13 min | Demo: postupné hledání kontroluje hodnoty zleva; binární hledání nejprve porovná prostřední hodnotu. |
| 13–28 min | Dvojice ručně provedou oba postupy a zaznamenají kontrolované hodnoty. Oba skončí na pozici 3; počet kontrol je v tomto příkladu 3 u postupného a 1 u binárního hledání. |
| 28–38 min | Procvičení: najdi `12` a potom `3`; u každého zaznamenej počet kontrol a výsledek „nalezeno/nenalezeno“. |
| 38–45 min | Ověření a reflexe: žák vysvětlí, co by se stalo, kdyby seznam nebyl seřazen. Výstup uloží do pracovního listu. |

**Klíč:** `7` je na pozici 3; `12` na pozici 5; `3` v seznamu není. Binární vyhledávání nelze bezpečně použít na neseřazený seznam.

## H12 – Úprava algoritmu pro trojúhelník

### Pozorovatelný cíl
Žák upraví algoritmus pro čtverec na rovnostranný trojúhelník a ověří jej testem tří stran délky 100 kroků a otočení 120°.

| Čas | Činnost |
|---|---|
| 0–5 min | Motivace: porovnej počet stran a vnější otočení u čtverce a trojúhelníku. |
| 5–13 min | Demo: čtverec používá 4 opakování a otočení 90°; trojúhelník používá 3 opakování a otočení 120°. |
| 13–28 min | Žáci upraví blokový plán: `opakuj 3 krát → jdi 100 kroků → otoč se o 120°`. |
| 28–38 min | Testování: trasují tři kroky a kontrolují, zda se tvar uzavře; opraví chybnou variantu s otočením 60°. |
| 38–45 min | Ověření cíle, reflexe a uložení: žák uvede změněné bloky a výsledek testu. |

**Klíč:** 3 strany po 100 krocích, 3 otočení po 120°; celkové otočení je 360° a pravidelný trojúhelník se uzavře.

## SVP diferenciace
- Předvyplněné karty a číslovaný postup; H11 začíná seznamem tří hodnot `[2, 7, 12]`.
- H12 poskytuje hotový cyklus; žák doplní pouze počet opakování a úhel.
- Více času nebo ústní vysvětlení místo souvislého textu.

## Rozšíření
H11: porovnej vyhledávání v seřazeném seznamu o 5 a 100 položkách. H12: změň délku strany na 50 kroků a ověř, že se změní pouze délka, nikoli úhel.

## Reflexe
Učitel zaznamená, zda žák rozlišuje podmínky použití algoritmu a ověřuje výsledek konkrétním testem.

## DÚ
Bez počítače napiš, kterou metodu zvolíš pro hledání `9` v seřazené řadě `[1, 3, 5, 7, 9, 11, 13]` a proč. Klíč: binární vyhledávání; kontroluje prostřední hodnoty a řada je seřazená.
