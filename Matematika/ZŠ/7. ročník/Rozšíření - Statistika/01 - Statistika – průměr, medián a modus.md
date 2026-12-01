# Příprava na hodinu – Statistika: průměr, medián, modus


> **Návaznost na tematický plán:** rozšíření/cílený přesah do 9. ročníku · ROZŠÍŘENÍ – mimo povinnou sekvenci 7. ročníku
> **RVP/ŠVP:** ŠVP zařazuje statistiku do 9. ročníku. **Cíl:** Žák předvede alespoň jeden konkrétní výsledek s postupem, jednotkou a kontrolou. **Časování:** 45 min. **SVP:** kratší zadání, méně kroků, vzor a o 10 min více času. **Rozšíření:** kvalitativně těžší varianta bez nahrazení povinného ověření. **Reflexe:** doplnit, co se podařilo, kde nastala chyba a co bude další krok.

---
## Matematika 7. ročník | Příprava č. 08

---

| Položka | Hodnota |
|---|---|
| **Předmět** | Matematika |
| **Ročník** | 7. |
| **Téma hodiny** | Statistika – průměr, medián, modus, variační rozpětí |
| **Zařazení** | Samostatná 45minutová rozšiřující příprava; nepřiřazuje se k povinné sekvenci 7. ročníku. |
| **Časová dotace** | 45 minut |
| **Cíle hodiny** | Žák vypočítá průměr, medián a modus ze souboru dat; zvolí vhodnou charakteristiku; interpretuje výsledky |
| **Výstup RVP ZV** | M-9-2-01 Závislosti, vztahy a práce s daty – vyhledává, vyhodnocuje a zpracovává data; M-9-2-02 porovnává soubory dat |
| **Metody** | Práce s modelovým souborem, výklad, skupinová analýza, diskuse o interpretaci |
| **Pomůcky** | Tabule, pracovní list, kalkulačky, (volitelně: Excel/tabulkový procesor) |
| **Návaznost** | Volitelný přesah k učivu statistiky v 9. ročníku podle ŠVP; nezařazovat do hodin H45–H48 7. ročníku. |

---

## PRŮBĚH HODINY

### 1. ÚVOD – Práce s modelovým souborem (5 min)

Učitel použije předpřipravená fiktivní data o počtu sourozenců; žáci nesdělují ani nezapisují vlastní rodinné údaje.

> „Kolik záznamů má hodnotu 0, kolik hodnotu 1 a jakým číslem popíšeme celý soubor?"

Učitel zapíše na tabuli (příklad fiktivních dat pro 20 záznamů):
```
0, 1, 2, 1, 3, 1, 0, 2, 1, 1, 4, 2, 1, 0, 1, 2, 3, 1, 1, 2
```

„Co nám tato čísla říkají? Jak popsat celou skupinu jedním číslem?"

---

### 2. VÝKLAD – Průměr (aritmetický) (8 min)

**Definice:**
```
průměr x̄ = (součet všech hodnot) / (počet hodnot)
```

**Výpočet z modelových dat:**
```
Součet: 0+1+2+1+3+1+0+2+1+1+4+2+1+0+1+2+3+1+1+2 = 29
Počet: 20
Průměr: 29 / 20 = 1,45
```

**Interpretace:** „V modelovém souboru připadá průměrně 1,45 sourozence na záznam."

**Výhody a nevýhody průměru:**
- Využívá všechna data ✓
- Citlivý na extrémy! (jedna hodnota 10 by průměr výrazně zvedla) ✗

**Variační rozpětí:**
```
R = x_max − x_min = 4 − 0 = 4
```
(jak moc jsou data „roztažená")

---

### 3. VÝKLAD – Medián (7 min)

**Definice:** Prostřední hodnota po seřazení dat.

**Postup:**
1. Data seřadíme od nejmenšího k největšímu
2. Najdeme prostřední hodnotu (pro lichý počet), resp. průměr dvou prostředních (pro sudý počet)

**Výpočet:**
```
Seřazeno: 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 3, 3, 4
                                         ↑                    ↑
                             10. hodnota = 1  |  11. hodnota = 1

Medián = (1 + 1) / 2 = 1
```

**Výhoda mediánu:** Není ovlivněn extrémními hodnotami!

**Příklad odolnosti:**
```
Platy v firmě: 20 000, 22 000, 23 000, 25 000, 150 000 Kč (ředitel)
Průměr: 48 000 Kč  ← zkreslený!
Medián: 23 000 Kč  ← věrohodný
```

---

### 4. VÝKLAD – Modus (5 min)

**Definice:** Hodnota, která se v souboru vyskytuje **nejčastěji**.

**Výpočet:**
```
Data: 0, 0, 0, 1, 1, 1, 1, 1, 1, 1, 1, 1, 2, 2, 2, 2, 2, 3, 3, 4
Četnosti: 0→3×, 1→9×, 2→5×, 3→2×, 4→1×

Modus = 1  (nejčastější hodnota)
```

**Kdy použít modus?**
- Velikost bot/oblečení (jakou velikost vyrábět nejvíce)
- Nejoblíbenější barva, produkt, odpověď v anketě

**Shrnutí – kdy co použít:**

| Charakteristika | Kdy použít |
|---|---|
| **Průměr** | Data bez extrémů, chceme přesný výsledek |
| **Medián** | Data s extrémy, příjmy, ceny nemovitostí |
| **Modus** | Nejčastější kategorie, volba výrobku |

---

### 5. SKUPINOVÁ ANALÝZA (12 min)

**Každá skupina dostane jiný předpřipravený fiktivní soubor dat; nepoužívají se skutečné údaje žáků:**

**Skupina A – Teploty v červenci (°C):**
```
22, 28, 31, 24, 19, 35, 26, 28, 30, 22, 28, 25
```
Úkoly: Vypočítejte průměr, medián, modus a variační rozpětí. Který ukazatel nejlépe popisuje typické léto?

**Skupina B – Počet přečtených knih za rok:**
```
0, 0, 1, 2, 1, 0, 3, 1, 2, 1, 12, 1, 0, 2, 1
```
Úkoly: Průměr, medián, modus. Proč je průměr „zavádějící"?

**Skupina C – Výsledky testu (body z 50):**
```
34, 42, 48, 38, 50, 35, 42, 44, 42, 40, 37, 48, 42
```
Úkoly: Vypočítejte průměr, medián a modus. Jaký závěr lze z těchto modelových výsledků vyvodit?

Skupiny prezentují výsledky a svoji interpretaci (2 min / skupina).

---

### 6. ZÁVĚR + DOMÁCÍ ÚKOL (8 min)

**Shrnutí:**
- Průměr / medián / modus – definice a kdy použít
- Variační rozpětí

**Domácí úkol:** SÚ str. 70, č. 1–8 (orientační; vydání neověřeno).

**Exit ticket:**
```
Soubor dat: 5, 8, 3, 8, 7, 4, 8, 6
a) Průměr = ?        (6,125)
b) Medián = ?        (6,5)  ← seřadit: 3,4,5,6,7,8,8,8 → (6+7)/2 = 6,5
c) Modus = ?         (8)
d) Variační rozpětí? (5)
```
**Reflexe:** Který ukazatel nejlépe vystihuje jeden z dnešních fiktivních souborů a proč? Odpověz jednou větou.

---

## DIFERENCIACE

| Skupina | Přístup |
|---|---|
| **Rychlí žáci** | Porovnání souborů: „Která třída má lepší výsledky? Proč?" (2 soubory) |
| **Průměrní žáci** | Standardní výuka dle přípravy |
| **Žáci s obtížemi** | Vždy pracují se seřazenými daty; mají vzorec průměru před sebou; jen 6 hodnot |

---

## POZNÁMKY A REFLEXE (vyplnit po hodině)

**Co fungovalo:**

**Co bych příště změnil/a:**

**Individuální poznámky k žákům:**

---

## SEBEHODNOCENÍ HODINY (1–5)

| Kritérium | Hodnocení |
|---|---|
| Splnění cílů | /5 |
| Časové zvládnutí | /5 |
| Zapojení žáků | /5 |
| Srozumitelnost výkladu | /5 |

