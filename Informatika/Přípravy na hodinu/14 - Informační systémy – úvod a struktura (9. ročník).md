# Příprava na hodinu – Informační systémy – úvod a struktura (9. ročník)

> ⚠️ **Rozšiřující téma – blíže k SŠ úrovni**  
> Konceptuální přehled IS (co je informační systém, prvky, rizika) je na hranici ZŠ a SŠ. Na ZŠ je přijatelné jako diskusní hodina a propojení s digitální gramotností.  
> **Doporučení:** Probrat jen jako „přehled a orientace ve světě IT systémů" – bez technické implementace. Analýza IS, architektura a vývoj patří na SŠ (obor Informatika, Informační služby).

```
═══════════════════════════════════════════════════════
PŘÍPRAVA NA VYUČOVACÍ HODINU – INFORMATIKA
═══════════════════════════════════════════════════════

Datum:          _______________
Třída:          9.
Hodina č.:      H1  (celkové pořadí v tematickém plánu 9. ročníku)
Časová dotace:  45 minut

NÁSTROJ:   ✓ Projektor + diskuse (nepočítačová část)
           ✓ Pracovní listy – analýza IS
           ✓ Volitelně: myšlenková mapa (Miro / papír)

TEMATICKÝ CELEK: Blok 1 – Informační systémy a jejich role ve společnosti
TÉMA HODINY:     Co je informační systém? Prvky, vztahy, rizika – analýza IS ze života
```

---

## CÍLE HODINY

**Kognitivní:**
- Žák **vysvětlí**, co je informační systém a jaký má účel
- Žák **identifikuje** prvky IS (uživatelé, data, procesy, technologie) a vztahy mezi nimi
- Žák **zvažuje** možná rizika při návrhu a užívání IS (bezpečnost, dostupnost, soukromí)

**Procesní:**
- Žák analyzuje reálný IS (školní, komerční, státní) a popíše jeho strukturu
- Žák diskutuje o etice a rizicích IS ve skupině (I-9-3-01)

**Vazba na RVP ZV 2023:** I-9-3-01 (vysvětlení účelu IS, identifikace prvků a vztahů, zvažování rizik)

---

## VÝCHOZÍ ZNALOSTI

- Evidence dat: tabulka, záznamy a pravidla (SQL a relační modelování jsou volitelné rozšíření)
- Uživatelský účet, přihlašování, práva (6./7. ročník)
- Bezpečnost dat (8. ročník)

**Ověření na začátku (2 min):** *„Co je databáze? Uveď příklad, kde ji škola nebo obchod používá."*

---

## POMŮCKY A ZDROJE

- ✓ Projektor pro prezentaci a diskusi
- ✓ Pracovní list – analýza 3 různých IS (viz příloha)
- ✓ Papír + fixy pro skupinovou myšlenkovou mapu
- ✓ Volitelně: miro.com nebo jamboard pro digitální mind map (skupinová práce)

---

## PRŮBĚH HODINY

### 0–5 min: ZAHÁJENÍ

- Přivítání, sdělení cíle: *„Tento rok se zaměříme na to, jak fungují velké systémy, které nás obklopují. Baaka, e-shop, ordinace lékaře – všechno jsou informační systémy."*
- Otázka: *„Vyjmenujte IS, se kterými jste se dnes setkali – od rána."*
  → Baaka, jídelna, eshopping, platba kartou, MHD (čip), záchranáři (GPS)

---

### 5–10 min: MOTIVACE / ZADÁNÍ

**Příběh:** Jana jde k lékaři.

> „Jana si objedná termín přes online systém ordinace. Lékař vidí její historii vyšetření z jiné ordinace (sdílená data IZIP). Recept se přenese elektronicky do lékárny. Lékárna ověří pojišťovnu přes ČPZP databázi. Platba kartou jde přes bankovní IS."

*„Kolik informačních systémů se propojilo, než Jana dostala lék?"*
→ Žáci počítají a pojmenovávají.

*„Dnes se naučíme, co IS jsou, z čeho se skládají a proč může být nebezpečné, když selžou."*

---

### 10–20 min: DEMO (učitel ukazuje, žáci sledují)

**Krok 1 – Definice a prvky IS**

Informační systém = soubor lidí, procesů, dat a technologií, které dohromady shromažďují, zpracovávají, ukládají a distribuují informace za určitým účelem.

Čtyři základní prvky:
| Prvek | Otázka | Příklad (školní IS – Baaka) |
|-------|--------|-----------------------------|
| **Uživatelé** | Kdo IS používá? | Žáci, učitelé, ředitel, rodiče |
| **Data** | Co IS eviduje? | Známky, absence, rozvrh, kontakty |
| **Procesy** | Co IS dělá s daty? | Zadávání absence, výpočet průměru, zasílání zpráv |
| **Technologie** | Na čem IS běží? | Webový server, databáze, mobilní app, přihlašování |

**Krok 2 – Vztahy a práva**

*„Ne každý uživatel vidí vše. Proč?"*

| Uživatel | Co vidí/může |
|----------|-------------|
| Žák | Své známky a absenci |
| Rodič | Omlouvání, zprávy od učitele |
| Učitel | Všichni žáci své třídy, zadávání |
| Ředitel | Celá škola, statistiky |
| Admin | Přidávání uživatelů, záloha |

→ Princip **nejmenšího potřebného přístupu** (least privilege)

**Krok 3 – Rizika IS**

| Riziko | Příklad | Dopad |
|--------|---------|-------|
| Výpadek serveru | Baaka je nedostupná | Učitel nemůže zadat absenci |
| Krádež dat | Únik rodných čísel z nemocnice | Zneužití identity |
| Chybná data | Špatná dávka léku v IS | Ohrožení života |
| Neoprávněný přístup | Žák si změní průměr | Nespravedlnost |
| Ztráta dat | Smazání databáze bez zálohy | Ztráta veškeré evidence |

---

### 20–38 min: SKUPINOVÁ PRÁCE

**Skupiny po 3–4 žácích. Každá skupina dostane jiný IS.**

**IS A – Školní jídelna (objednávkový systém)**
- Kdo jsou uživatelé? Co evidují?
- Jaké procesy probíhají od objednávky k výdeji?
- Kde může systém selhat? Jaká jsou rizika?

**IS B – Bankovní aplikace (internetové bankovnictví)**
- Kdo jsou uživatelé? Co evidují?
- Jak probíhá převod peněz – kolik IS je zapojeno?
- Jaká bezpečnostní opatření musí IS mít?

**IS C – Nemocniční systém (elektronická zdravotní dokumentace)**
- Kdo jsou uživatelé? (pacient, lékař, pojišťovna, záchranář)
- Jaká data eviduje a proč jsou citlivá?
- Co se stane, když IS selže při urgentní operaci?

**IS D – E-shop (nákup online)**
- Kdo jsou uživatelé? Co evidují? (produkt, sklad, zákazník, objednávka, platba, doprava)
- Kolik IS je propojeno při jednom nákupu?
- Jak IS ví, kolik kusů je skladem?

**Výstup skupiny (10 min, napsat na papír nebo do Miro):**
1. Myšlenková mapa: IS v centru → prvky kolem (uživatelé, data, procesy, tech.)
2. Seznam 3 rizik s dopadem
3. Jedno pravidlo, které by IS měl mít, aby byl bezpečnější

---

### 38–43 min: PREZENTACE / SDÍLENÍ

- Každá skupina 2 minuty: popíše svůj IS a jedno klíčové riziko
- Třída: *„Jsou IS propojeny? Jak?"*
- Diskuse: *„Který IS byste nechtěli, aby selhal? Proč?"*

---

### 43–45 min: REFLEXE + EXIT TICKET

**Exit ticket** (ústně nebo lístek):
> *„Pojmenuj 4 prvky IS a jeden příklad rizika spojeného s tvým IS."*

---

## DIFERENCIACE

**Pomalejší žáci:**
- Předpřipravený pracovní list s tabulkou – doplňují jen příklady pro daný IS
- Pracují ve skupině s pomocnou otázkou: „Kdo systém používá? Co v něm hledá?"

**Nadaní žáci:**
- Navrhnou, jak by IS vylepšili (nová funkce, bezpečnostní opatření)
- Najdou skutečný případ úniku dat nebo výpadku IS a analyzují ho (GDPR, kauzy)
- Porovnají dva IS ze stejné oblasti (dvě banky, dvě nemocnice) – co mají společné?

---

## HODNOCENÍ V HODINĚ

- ✓ Skupinová myšlenková mapa (kvalita analýzy)
- ✓ Prezentace – schopnost vysvětlit IS vlastními slovy
- ✓ Exit ticket

---

## REFLEXE PO HODINĚ

Co se povedlo:    _____________________________________
Co příště jinak:  _____________________________________
Tempo / nestihli: _____________________________________
Technické problémy: __________________________________

---

## PŘÍLOHA – Pracovní list: Analýza informačního systému

**Název IS:** _______________________________________

**Účel IS (co dělá):** _______________________________

### Prvky IS

| Prvek | Příklady pro váš IS |
|-------|---------------------|
| Uživatelé | |
| Data (co se eviduje) | |
| Procesy (co se s daty dělá) | |
| Technologie (jak IS funguje) | |

### Práva uživatelů

| Uživatel | Co může vidět / dělat |
|----------|----------------------|
| | |
| | |

### Rizika

| Riziko | Co by se stalo | Jak tomu předejít |
|--------|----------------|-------------------|
| 1. | | |
| 2. | | |
| 3. | | |

### Naše doporučení pro bezpečnější IS:

___________________________________________________

___________________________________________________

### Sebehodnocení skupiny

Naše myšlenková mapa obsahuje všechny 4 prvky IS: ANO / NE

Pojmenovali jsme min. 3 rizika: ANO / NE

Dokázali bychom IS vysvětlit spolužákovi za 1 minutu: ANO / NE
