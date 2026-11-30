# Příprava na hodinu – Finanční matematika: úrok, DPH, sleva


> **Návaznost na tematický plán:** H1–H16 · povinná část
> **RVP/ŠVP:** M-9-1-06; ŠVP 9. ČaP – finanční matematika. **Cíl:** Žák předvede alespoň jeden konkrétní výsledek s postupem, jednotkou a kontrolou. **Časování:** 45 min. **SVP:** kratší zadání, méně kroků, vzor a o 10 min více času. **Rozšíření:** kvalitativně těžší varianta bez nahrazení povinného ověření. **Reflexe:** doplnit, co se podařilo, kde nastala chyba a co bude další krok.

---
## Matematika 9. ročník | Příprava č. 21

---

| Položka | Hodnota |
|---|---|
| **Předmět** | Matematika |
| **Ročník** | 9. |
| **Téma hodiny** | Finanční matematika – DPH, sleva, úrok, složené procento |
| **Číslo hodiny v sekvenci** | H34 (ze Sekvence 9. ročník – JPZ Blok 1: Procenta a finanční matematika) |
| **Časová dotace** | 45 minut |
| **Cíle hodiny** | Žák vypočítá cenu s DPH a bez DPH; spočítá výslednou cenu po slevě; určí roční úrok z vkladu; porozumí rozdílu jednoduchý vs. složený úrok |
| **Výstup RVP ZV** | M-9-1-06 Číslo a proměnná – finanční matematika, procenta v praxi |
| **Metody** | Výklad s reálnými příklady, individuální práce, simulace nákupu |
| **Pomůcky** | Tabule, sešit, kalkulačka, vzorový „účet z obchodu" (viz příloha) |
| **Návaznost** | Předchozí: H33 – Základy procent a procentová část (JPZ Blok 1). Příští: H35 – Finanční plánování, úvěry |

---

## PRŮBĚH HODINY

### 1. ÚVOD – Reálná situace (5 min)

Promítni nebo napiš na tabuli účtenku z obchodu:

```
┌─────────────────────────────────────┐
│  SUPERMARKET ALFA  – ÚČTENKA        │
│                                     │
│  Televize Samsung   9 900 Kč        │
│  DPH 21 %                           │
│  Sleva věrnostní -10 %              │
│  ─────────────────────────          │
│  CELKEM K PLATBĚ:   ??? Kč          │
└─────────────────────────────────────┘
```

> *„Kolik zaplatíme? Jak se DPH počítá? Je výhodnější sleva 10 % nebo sleva 1 000 Kč?"*

---

### 2. VÝKLAD – DPH (daň z přidané hodnoty) (8 min)

**Co je DPH:**
- Daň, kterou stát vybírá při prodeji zboží a služeb
- V ČR: základní sazba **21 %** (elektronika, oblečení), snížená **12 %** (potraviny, léky)
- Cena bez DPH = základ; cena s DPH = základ + daň

**Výpočet:**

```
Cena s DPH = Cena bez DPH × (1 + sazba/100)
           = Cena bez DPH × koeficient

Koeficient 21 %:  1 + 0,21 = 1,21
Koeficient 12 %:  1 + 0,12 = 1,12
```

**Příklady:**

| Cena bez DPH | Sazba | Cena s DPH |
|-------------|-------|------------|
| 1 000 Kč | 21 % | 1 000 × 1,21 = **1 210 Kč** |
| 500 Kč | 12 % | 500 × 1,12 = **560 Kč** |
| 2 480 Kč | 21 % | 2 480 × 1,21 = **2 980,80 Kč** |

**Zpětný výpočet (cena s DPH → bez DPH):**
```
Cena bez DPH = Cena s DPH ÷ koeficient

Příklad: Cena s DPH = 726 Kč, sazba 21 %
→ Cena bez DPH = 726 ÷ 1,21 = 600 Kč
```

---

### 3. VÝKLAD – Sleva (7 min)

**Výpočet slevy:**
```
Cena po slevě = Původní cena × (1 - sleva/100)

Příklady:
  Sleva 20 %: cena × 0,80
  Sleva 30 %: cena × 0,70
  Sleva 5 %:  cena × 0,95
```

**Příklady:**

| Původní cena | Sleva | Cena po slevě | Ušetřeno |
|-------------|-------|---------------|---------|
| 3 200 Kč | 25 % | 3 200 × 0,75 = 2 400 Kč | 800 Kč |
| 1 500 Kč | 15 % | 1 500 × 0,85 = 1 275 Kč | 225 Kč |

**Kombinace DPH + sleva (pořadí záleží!):**
```
Původní cena (bez DPH): 9 900 Kč
Krok 1: DPH 21 %  →  9 900 × 1,21 = 11 979 Kč
Krok 2: Sleva 10 % →  11 979 × 0,90 = 10 781,10 Kč

Nebo: sleva na základ, pak DPH → výsledek stejný!
```

> *„Je výhodnější sleva 1 000 Kč nebo 10 %? Závisí na ceně zboží!"*

---

### 4. VÝKLAD – Bankovní úrok (8 min)

**Jednoduchý úrok:**
```
Úrok = Jistina × sazba × čas
U = J × p% × t

kde: J = vložená částka (jistina)
     p% = roční úroková sazba (v %)
     t = čas v letech

Příklad: Vložím 50 000 Kč na 3 roky, sazba 3 % ročně.
U = 50 000 × 0,03 × 3 = 4 500 Kč
Celkem: 54 500 Kč
```

**Složený úrok (úrok z úroku):**
```
K_n = J × (1 + p/100)ⁿ

kde: n = počet let (nebo period)
     p = sazba v %

Příklad: 50 000 Kč, 3 % ročně, 3 roky
K_3 = 50 000 × 1,03³ = 50 000 × 1,0927 = 54 636 Kč

Porovnání:
  Jednoduchý: 54 500 Kč
  Složený:    54 636 Kč  ← o 136 Kč více (vliv roste s časem!)
```

---

### 5. FRONTÁLNÍ PROCVIČOVÁNÍ (8 min)

Žáci počítají do sešitu:

1. Notebook stojí 18 000 Kč bez DPH. Jaká je cena s DPH (21 %)?
2. Cena trika s DPH je 484 Kč (sazba 21 %). Jaká je cena bez DPH?
3. Džíny stojí 1 200 Kč. Obchod poskytuje slevu 30 %. Kolik zaplatím?
4. Nejprve sleva 20 %, pak DPH 21 %. Původní cena 2 000 Kč. Výsledná cena?
5. Vkladní knížka: 10 000 Kč, 2 % ročně, 5 let – jednoduchý úrok. Kolik celkem?
6. Totéž – složený úrok. O kolik více?

---

### 6. REFLEXE + EXIT TICKET (4 min)

**Exit ticket:**
> *„Televize stojí 15 000 Kč bez DPH. Je na ni sleva 15 %. Kolik zaplatím s DPH 21 %?"*

---

## DIFERENCIACE

**Pomalejší žáci:**
- Kalkulačka od začátku
- Jen DPH a sleva (bez úroků)
- Zaokrouhlují na celé Kč

**Nadaní žáci:**
- Úvěr: žáci vypočítají celkové přeplacení u půjčky 100 000 Kč, 8 %, 5 let
- Inflace: pokud inflace je 5 % a úrok na spoření 3 % – ztrácíme nebo vyděláváme?
- Srovnání nabídek: Obchod A: -20 %; Obchod B: sleva 500 Kč + cashback 5 %. Zboží 3 500 Kč. Kde je výhodněji?

---

## HODNOCENÍ V HODINĚ

- ✓ Exit ticket (1 komplexní příklad – 3 body: správný postup, správné mezivýsledky, správný výsledek)
- ✓ Frontální procvičování (ústní)
- ✓ Domácí úkol: 2 složené příklady + 1 úrok

---

## REFLEXE PO HODINĚ

Co se povedlo:    _____________________________________
Co příště jinak:  _____________________________________
Tempo / nestihli: _____________________________________
Typické chyby žáků: _________________________________

---

## PŘÍLOHA – Pracovní list: Finanční matematika

**Jméno:** _________________________ **Třída:** _______ **Datum:** _______

**Vzorce:**
```
DPH:         Cena s DPH = Cena bez DPH × (1 + sazba)
Zpět:         Cena bez DPH = Cena s DPH ÷ (1 + sazba)
Sleva:        Cena po slevě = Původní cena × (1 – sleva/100)
Jednoduchý úrok: U = J × p% × t
Složený úrok:    K_n = J × (1 + p/100)ⁿ
```

### ČÁST A – DPH

| Cena bez DPH | Sazba DPH | Cena s DPH |
|-------------|----------|------------|
| 800 Kč | 21 % | |
| 250 Kč | 12 % | |
| 4 200 Kč | 21 % | |

Zpětný výpočet (cena s DPH → bez DPH):

| Cena s DPH | Sazba | Cena bez DPH |
|-----------|-------|-------------|
| 1 452 Kč | 21 % | |
| 448 Kč | 12 % | |

### ČÁST B – Sleva

| Původní cena | Sleva | Cena po slevě |
|-------------|-------|--------------|
| 2 000 Kč | 30 % | |
| 750 Kč | 15 % | |
| 5 600 Kč | 40 % | |

### ČÁST C – Slovní úloha

Tablet stojí 12 000 Kč bez DPH. V e-shopu je sleva 10 %.

a) Jaká je cena po slevě (stále bez DPH)?

   ___________________________________

b) Jaká je finální cena s DPH 21 %?

   ___________________________________

c) Je výhodnější nejprve odečíst slevu a pak přidat DPH, nebo nejprve přidat DPH a pak odečíst slevu?

   ___________________________________

### ČÁST D – Úrok

Na spořicím účtu mám 20 000 Kč. Roční úroková sazba je 4 %.

a) Kolik získám jednoduchým úrokem za 2 roky?

   ___________________________________

b) Kolik mám po 2 letech se složeným úrokem?

   ___________________________________

c) Jaký je rozdíl?

   ___________________________________

