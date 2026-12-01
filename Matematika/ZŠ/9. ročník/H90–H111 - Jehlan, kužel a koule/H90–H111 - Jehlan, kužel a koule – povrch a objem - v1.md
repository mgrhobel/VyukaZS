# Příprava na hodinu – Jehlan, kužel, koule – povrch a objem


> **Návaznost na tematický plán:** H90–H111 · povinná část
> **RVP/ŠVP:** M-9-3-09 až M-9-3-12; ŠVP 9. GRP. **Cíl:** Žák předvede alespoň jeden konkrétní výsledek s postupem, jednotkou a kontrolou. **Časování:** 45 min. **SVP:** kratší zadání, méně kroků, vzor a o 10 min více času. **Rozšíření:** kvalitativně těžší varianta bez nahrazení povinného ověření. **Reflexe:** doplnit, co se podařilo, kde nastala chyba a co bude další krok.

---
## Matematika 9. ročník | Příprava č. 19

---

| Položka | Hodnota |
|---|---|
| **Předmět** | Matematika |
| **Ročník** | 9. |
| **Téma hodiny** | Povrch a objem jehlanu, kužele a koule |
| **Číslo hodiny v sekvenci** | H53–H54 (ze Sekvence 9. ročník – JPZ Blok 4: Tělesa) |
| **Časová dotace** | 45 minut (+ případně 2. hodina na procvičování) |
| **Cíle hodiny** | Žák pojmenuje a popíše jehlan, kužel a kouli; odvodí vzorce pro objem; vypočítá objem a povrch ze zadaných rozměrů; řeší slovní úlohy |
| **Výstup RVP ZV** | M-9-3-10 Geometrie v rovině a prostoru – objem a povrch jehlanu, kužele, koule |
| **Metody** | Vizuální odvození, výklad, frontální procvičování, skupinová práce se vzorci |
| **Pomůcky** | Modely těles (nebo vytisknuté sítě), tabule, sešit, kalkulačka |
| **Návaznost** | Předchozí: H53 – Hranol a jehlan (JPZ opakování). Příští: H55–H56 – kombinované slovní úlohy s tělesy |

---

## PRŮBĚH HODINY

### 1. ÚVOD – Opakování (5 min)

Rychlé opakování z 8. ročníku:

> *„Kdo si vzpomene na vzorec pro objem válce? A hranolu?"*

```
Hranol:  V = S_z × v     (S_z = obsah základny, v = výška)
Válec:   V = π r² × v
```

Dnes přidáme: **jehlan, kužel, koule** – tělesa se „špičkou" nebo zakřiveným povrchem.

---

### 2. VÝKLAD – Jehlan (12 min)

**Popis jehlanu:**
- Základna: libovolný mnohoúhelník (trojúhelník, čtverec, šestiúhelník...)
- Boční stěny: trojúhelníky sbíhající se v **vrcholu**
- Výška: kolmá vzdálenost vrcholu od základny

```
         *          ← vrchol (V)
        /|\
       / | \
      /  |h \       ← výška h (kolmá k základně)
     /   |   \
    /    |    \
   *─────────*      ← základna (čtverec se stranou a)
```

**Vzorce pro jehlan se čtvercovou základnou:**
```
Objem:   V = (1/3) × S_z × h
             S_z = a² (obsah čtverce)

Povrch:  P = S_z + 4 × S_bok
             S_bok = (a × v_s) / 2   (v_s = výška boční stěny = apotéma)
```

**Proč 1/3?** – Démonstrace: 3 jehlany = 1 hranol (ukázka na modelech nebo animaci).

**Příklad:**
Jehlan s čtvercovou základnou: a = 6 cm, h = 8 cm, apotéma v_s = 10 cm.

```
S_z = 6² = 36 cm²
V = (1/3) × 36 × 8 = (1/3) × 288 = 96 cm³

S_bok (1 trojúhelník) = (6 × 10) / 2 = 30 cm²
P = 36 + 4 × 30 = 36 + 120 = 156 cm²
```

---

### 3. VÝKLAD – Kužel (8 min)

**Popis kužele:**
- Základna: kruh (poloměr r)
- Plášť: vytváří „špičku" – **vrchol**
- Výška h: kolmá vzdálenost vrcholu od středu základny
- Strana (apotéma): s = √(r² + h²)  ← Pythagorova věta!

```
         *          ← vrchol
        /|\
       / | \
      / h|  \ s     ← strana (šikmá)
     /   |   \
    /    |    \
   (──── r ────)    ← základna (kruh)
```

**Vzorce:**
```
Objem:   V = (1/3) × π r² × h
         (opět 1/3 oproti válci!)

Povrch:  P = π r² + π r s
              └──┘   └──┘
           základna  plášť

kde s = √(r² + h²)
```

**Příklad:**
Kužel: r = 3 cm, h = 4 cm.

```
s = √(3² + 4²) = √(9 + 16) = √25 = 5 cm

V = (1/3) × π × 9 × 4 = 12π ≈ 37,7 cm³

P = π × 9 + π × 3 × 5 = 9π + 15π = 24π ≈ 75,4 cm²
```

---

### 4. VÝKLAD – Koule (5 min)

**Popis koule:**
- Všechny body ve vzdálenosti r od středu
- Poloměr r; průměr d = 2r

**Vzorce:**
```
Objem:   V = (4/3) × π r³

Povrch:  P = 4 × π r²
         (4× obsah kruhu se stejným poloměrem)
```

**Příklad:**
Koule: r = 5 cm.

```
V = (4/3) × π × 125 = (500/3)π ≈ 523,6 cm³

P = 4 × π × 25 = 100π ≈ 314,2 cm²
```

---

### 5. SOUHRNNÁ TABULKA (zapsat do sešitu)

| Těleso | Objem | Povrch |
|--------|-------|--------|
| **Jehlan** (základ S_z, výška h) | V = (1/3) S_z h | P = S_z + součet bočních stěn |
| **Kužel** (poloměr r, výška h) | V = (1/3) π r² h | P = π r² + π r s; kde s = √(r² + h²) |
| **Koule** (poloměr r) | V = (4/3) π r³ | P = 4 π r² |

---

### 6. PROCVIČOVÁNÍ – Skupinová práce (10 min)

Žáci pracují ve dvojicích. Každá dvojice dostane 2 příklady, výsledky se sdílí.

**Sada A (jehlan):**
1. Jehlan: čtvercová základna a = 4 cm, h = 6 cm. Najdi V a P (apotéma = 6,3 cm).
2. Jehlan: V = 48 cm³, h = 9 cm, základ = čtverec. Jaká je strana základny?

**Sada B (kužel):**
3. Kužel: r = 5 cm, h = 12 cm. Najdi V, s a P.
4. Kužel: V = 75π cm³, r = 5 cm. Jaká je výška?

**Sada C (koule):**
5. Koule: r = 6 cm. Najdi V a P.
6. Koule: P = 100π cm². Jaký je poloměr a objem?

---

### 7. REFLEXE + EXIT TICKET (5 min)

**Exit ticket** (na lístek):

> Narýsuj kužel se schématem, napiš vzorec pro jeho objem a vypočítej V pro r = 2 cm, h = 6 cm.

---

## DIFERENCIACE

**Pomalejší žáci:**
- Dostanou laminovanou kartu se vzorci (smí ji používat)
- Pracují pouze s jehlanem (čtvercová základna)
- Kužel a koule – jen V, ne P

**Nadaní žáci:**
- Slovní úloha: kulová nádrž má objem 1 m³ – jaký je poloměr?
- Zmrzlinový kornout: kužel + polokoule nahoře – celkový povrch
- Srovnání: válec vs. kužel se stejným r a h – který má větší objem? Kolikrát?

---

## HODNOCENÍ V HODINĚ

- ✓ Skupinová práce (správnost výsledků, spolupráce)
- ✓ Exit ticket (výpočet objemu kužele – 3 body)
- ✓ Domácí úkol: 2 úlohy ze sady C (koule) + 1 slovní úloha

---

## REFLEXE PO HODINĚ

Co se povedlo:    _____________________________________
Co příště jinak:  _____________________________________
Tempo / nestihli: _____________________________________
Typické chyby žáků: _________________________________

---

## PŘÍLOHA – Pracovní list: Jehlan, kužel, koule

**Jméno:** _________________________ **Třída:** _______ **Datum:** _______

**Vzorce (přehled):**

| Těleso | Objem | Povrch |
|--------|-------|--------|
| Jehlan | V = ⅓ S_z h | P = S_z + boční stěny |
| Kužel | V = ⅓ π r² h | P = π r² + π r s |
| Koule | V = ⁴⁄₃ π r³ | P = 4 π r² |

### Úloha 1 – Jehlan

Jehlan má čtvercovou základnu se stranou a = 5 cm a výšku h = 12 cm.
Apotéma boční stěny v_s = 12,5 cm.

a) Objem: _______________________________________

b) Povrch: ______________________________________

### Úloha 2 – Kužel

Kužel má poloměr základny r = 4 cm a výšku h = 3 cm.

a) Vypočítej stranu s (použij Pythagorovu větu):

   s = √(r² + h²) = √(___² + ___²) = √____ = ____ cm

b) Objem: _______________________________________

c) Povrch: ______________________________________

### Úloha 3 – Koule

Volejbalový míč má poloměr 10,5 cm.

a) Jaký je povrch míče (v cm²)?

   P = 4πr² = _______________________

b) Jaký je objem míče (v cm³)?

   V = (4/3)πr³ = ___________________

### Úloha 4 – Slovní úloha

Zmrzlinový kornout má tvar kužele: průměr 6 cm, výška 12 cm.
Jaký objem zmrzliny se do něj vejde? (Výsledek zaokrouhli na celé cm³.)

Postup:

_______________________________________________

Výsledek: ____________ cm³

