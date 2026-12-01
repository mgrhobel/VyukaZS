# Rozšiřující projekt – Python správce dat (slovníky, funkce, menu)

## Rozšiřující projekt – Python správce dat (slovníky, funkce, menu)

> 🧩 **PT: VDO · OSV** – VDO: žáci si uvědomují, jaká data o nich aplikace sbírají a jak je spravují (GDPR kontext); OSV: projekt rozvíjí zodpovědnost, plánování a dotažení vlastního záměru.

**Termín odevzdání:** Po březnu
**Délka práce:** 2 hodiny v hodině + domácí dopracování  
**Max bodů:** 10 b

---

### Zadání pro žáky

Vytvoř Python aplikaci, která spravuje fiktivní data **v paměti** (jako seznam slovníků). Nezadávej skutečné kontakty, známky, výsledky spolužáků ani jiné osobní údaje. Vyber si téma:

- **A) Inventář** – fiktivní předměty (ID, název, počet kusů, cena) → přidej, hledej, vypiš
- **B) Knihovna** – fiktivní knihy (ID, název, počet kusů, stav) → přidej, hledej, vypiš

Povinné požadavky:
- ✓ Data uložena v **paměti** jako seznam slovníků (bez souborů)
- ✓ Min. 3 funkce: přidat záznam, zobrazit vše, hledat/filtrovat
- ✓ Menu pro uživatele (nabídka akcí v cyklu while True)
- ✓ Validace vstupů pomocí `if` (ošetření prázdného vstupu, špatného čísla)
- ✓ Komentáře v kódu

> 📎 *Verze s ukládáním dat do souboru: viz Střední Škola/ – soubory a try/except jsou SŠ téma.*

---

### Příklad struktury (varianta B – Inventář)

```python
inventar = []

def pridej_polozku(nazev, pocet, cena):
    inventar.append({"nazev": nazev, "pocet": pocet, "cena": cena})

def zobraz_vse():
    if not inventar:
        print("Inventář je prázdný.")
        return
    for p in inventar:
        print(f"{p['nazev']}: {p['pocet']} ks @ {p['cena']} Kč")

def hledej(nazev):
    vysledky = [p for p in inventar if nazev.lower() in p["nazev"].lower()]
    return vysledky

def celkova_hodnota():
    return sum(p["pocet"] * p["cena"] for p in inventar)

# Menu
while True:
    print("\n1) Přidat  2) Zobrazit  3) Hledat  4) Celková hodnota  0) Konec")
    volba = input("Volba: ")
    if volba == "1":
        n = input("Název: ")
        pocet_str = input("Počet: ")
        cena_str = input("Cena: ")
        if not n:
            print("Název nesmí být prázdný.")
        elif not pocet_str.isdigit():
            print("Počet musí být celé číslo.")
        elif not cena_str.replace(".", "", 1).isdigit():
            print("Cena musí být číslo.")
        else:
            pridej_polozku(n, int(pocet_str), float(cena_str))
    elif volba == "2":
        zobraz_vse()
    elif volba == "3":
        q = input("Hledej: ")
        for p in hledej(q):
            print(p)
    elif volba == "4":
        print(f"Celková hodnota: {celkova_hodnota():.2f} Kč")
    elif volba == "0":
        break
```

---

### Rubrika hodnocení

| Kritérium | Body |
|---|---|
| Správná datová struktura (seznam slovníků) + min. 3 funkce | 4 |
| Menu a interakce s uživatelem fungují správně | 3 |
| Validace vstupů + čitelný kód s komentáři | 3 |
| **Max** | **10** |

---
