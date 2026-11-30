# Informatika – 8. ročník ZŠ
## Tematický plán

**Hodinová dotace:** 1–2 hodiny týdně · celkem cca **35–70 hodin** za rok  
**Podklad:** Nový RVP ZV – oblast *Informatika* (povinně od **1. 9. 2024** pro 2. stupeň)

> 📌 Povinné jádro 8. ročníku tvoří tabulky a evidence dat, řazení, filtrování, funkce a vzorce.
> Pokročilý Python, Turtle, soubory, výjimky, API a JavaScript jsou rozšiřující, pokud to potvrdí ŠVP konkrétní školy.

> **Obsahová hranice:** Povinné jádro 8. ročníku podle ŠVP tvoří řazení a filtrování dat, funkce a vzorce v tabulkovém procesoru, návrh evidence, ověření funkčnosti a typické závady. Pokročilé soubory, výjimky, Python API, databázové knihovny, SQL a Turtle jsou rozšiřující; zařadit je pouze tehdy, pokud to potvrzuje ŠVP konkrétní školy.

---

## Přehled tematických celků – 8. ročník

| # | Tematický celek | Okruh RVP | Orientační počet hodin |
|---|---|---|---|
| 1 | Opakování a prohloubení 7. ročníku | AP, DIM | 6 |
| 2 | Python pokročile – slovníky, soubory, chyby | AP | 14 |
| 3 | Turtle grafika a kryptografie | AP | 6 |
| 4 | Datová analýza – Excel + CSV + matplotlib | DIM, AP | 10 |
| 5 | Web – HTML, CSS, JavaScript | DIM | 10 |
| **Celkem** | | | **~46** |

*(Při 1 h/týden kombinuj celky 2 a 4 jako základ.)*

---

## Měsíční rozvrh (počítáme s 2 h/týden)

### ZÁŘÍ–ŘÍJEN (cca 16 hodin)

**Celek 1 – Opakování** (6 h)
- Vstupní test: funkce, seznam, podmínky, smyčky z 7. ročníku
- Přechod od funkcionálního k objektovému myšlení (přehled)
- Instalace prostředí: Thonny IDE nebo VS Code + replit.com

**Celek 2 – Python pokročile** (10 h zahájeno v říjnu)
- Řetězce pokročile: indexování, řezy `s[1:4]`, metody `.split()`, `.join()`, `.replace()`
- f-řetězce: `f"Ahoj, {jmeno}!"`
- Slovníky (dict): vytvoření, přístup, přidání, mazání, iterace `.items()`
- Praktický projekt: Telefonní seznam (CRUD operace)

> 🧑‍🏫 **Tip:** Začni s Thonny – má integrovaný debugger „krok za krokem" ideální pro pochopení toku programu.

---

### LISTOPAD–PROSINEC (cca 14 hodin)

**Celek 2 – Python pokročile** (dokončení, 8 h)
- Soubory: čtení (`open()`, `f.read()`, iterace po řádcích) a zápis (`"w"`, `"a"`)
- Klíčové slovo `with`: automatické zavření souboru
- Zpracování chyb: `try`, `except ValueError`, `except ZeroDivisionError`, `finally`
- Proč ošetřovat chyby: robustní programy vs. crashing programs
- Projekt: Deník – záznamy ukládány do souboru, načteny při startu

**Celek 3 – Turtle grafika a kryptografie** (6 h)
- Turtle graphics rozšíření: spirály, hvězdy, animace, fraktály (strom, vločka)
- Kryptografie: Caesarova šifra – šifrování a dešifrování v Pythonu
- Vigenèrova šifra: klíč, modulární aritmetika
- Lámání šifrovaných zpráv: brute-force (zkoušení všech posunů)
- Projekt: Žáci si navzájem posílají zašifrované zprávy a lámají je

```python
# Ukázka: hádání čísla s ošetřením chyb
import random
tajne = random.randint(1, 100)
hadani = 0
while hadani != tajne:
    try:
        hadani = int(input("Hádej číslo (1-100): "))
    except ValueError:
        print("Zadej celé číslo!")
        continue
    if hadani < tajne:
        print("Víc!")
    elif hadani > tajne:
        print("Míň!")
print("Správně! 🎉")
```

---

### LEDEN–ÚNOR (cca 16 hodin)

**Celek 4 – Datová analýza** (12 h zahájeno v lednu)
- Excel pokročile: SVYHLEDAT, COUNTIFS, podmíněné formátování, kontingenční tabulky
- Python + CSV: čtení (`csv.DictReader`), zápis, filtrování a aktualizace záznamů
- Vlastní „databáze" bez SQL: slovník nebo seznam slovníků v Pythonu uložený do CSV
- Vizualizace: matplotlib – sloupcový, spojnicový, koláčový, histogram

**Celek 4 – Projekt: Datový průzkum** (4 h)
- Žáci zpracují reálná data (anketa, otevřená data, vlastní sběr) v Pythonu
- Načtení CSV → statistiky → min. 2 grafy v matplotlib → závěr
- Hodnocení: správné CSV (2b) + výpočty (3b) + grafy (3b) + komentář (2b) = 10 b

> 📝 **Pololetní projekt:** Python program s CSV nebo datový průzkum s matplotlib.

---

### BŘEZEN–DUBEN (cca 14 hodin)

**Celek 5 – Web: HTML/CSS pokročile + JavaScript** (14 h)
- Opakování HTML/CSS z 7. ročníku + formuláře (`<form>`, `<input>`, `<select>`)
- JavaScript základy:
  - `let`, `const`, podmínky, cykly, funkce
  - DOM manipulace: `document.getElementById()`, `.textContent`, `.style`
  - Události: `addEventListener("click", ...)`
- Projekt: Interaktivní kvíz (min. 5 otázek, bodování, zpětná vazba)
  - HTML + CSS + JavaScript, bez knihoven

Hodnocení:
- 3b – validní HTML struktura
- 3b – vlastní CSS
- 4b – JavaScript funkčnost
- = 10 b

---

### KVĚTEN–ČERVEN (cca 10 hodin)

**Přístupnost a standardy webu** (2 h)
- WCAG: alt text, kontrast, navigace
- SEO základy: title, meta description, h1 hierarchie
- Responzivní design (viewport, media queries)

**Závěrečné projekty a rezerva** (8 h)
- Dokončení a prezentace projektů
- Opakování slabých míst
- Exkurze nebo pozvání hosta (IT specialista)

---

## Klíčové dovednosti pro konec 8. ročníku

- [ ] Napsat Python program s ošetřením chyb (try/except), čtením/zápisem do souboru
- [ ] Používat slovník (dict): přidat, odebrat, procházet záznamy
- [ ] Vytvořit animaci nebo fraktál v Turtle graphics
- [ ] Zašifrovat a dešifrovat zprávu Caesarovou šifrou v Pythonu
- [ ] Načíst a zpracovat data z CSV souboru a vizualizovat výsledky v matplotlib
- [ ] Vytvořit interaktivní webovou stránku s JavaScriptem

---

## Typické problémy žáků a prevence

| Problém | Prevence |
|---|---|
| Záměna `list` a `dict` | Analogie: list = řada, dict = karta s popisky |
| CSV DictReader vs. reader | Ukázat konkrétní příklad s header řádkem |
| JS `undefined` při přístupu k DOM | Vždy zkontrolovat ID elementu; ukazovat DevTools Console |

---

## Doporučené nástroje (zdarma)

| Nástroj | Použití | Odkaz |
|---|---|---|
| Thonny / VS Code | Python IDE | thonny.org / code.visualstudio.com |
| replit.com | Python online bez instalace | replit.com |
| Turtle graphics | Vestavěná v Pythonu – viz `import turtle` | – |
| matplotlib | Vizualizace dat – `pip install matplotlib` | matplotlib.org |
| MDN Web Docs | HTML/CSS/JS reference | developer.mozilla.org |
| mystery.knightlab.com | SQL murder mystery (gamifikace – volitelné SŠ) | mystery.knightlab.com |
| checkio.org | Python úlohy s příběhem | checkio.org |

---

## Hodnocení v informatice

- **Praktické úkoly** (projekty, úlohy): klíčový způsob hodnocení
- **Funkčnost > estetika:** program, který funguje správně, je lepší než hezky vypadající, ale rozbité řešení
- **Sebehodnocení a reflexe:** po každém projektu žáci odpoví: co se mi povedlo / co příště udělám jinak

> ⚠️ Pokud žák nedokáže vysvětlit, jak jeho kód funguje, projekt pravděpodobně zkopíroval. Vždy se zeptat na aspoň 1–2 detailní otázky.
