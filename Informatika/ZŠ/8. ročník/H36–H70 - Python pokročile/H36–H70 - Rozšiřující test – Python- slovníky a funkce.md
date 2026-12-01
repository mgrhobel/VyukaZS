# Rozšiřující test – Python: slovníky a funkce

## Rozšiřující test – Python: slovníky a funkce
> 🧩 **PT: OSV** – Osobnostní a sociální výchova: abstrakce a dekompozice problému; žáci se učí strukturovat řešení a přijímat zpětnou vazbu z chybových hlášení.
**Termín:** Po prosinci
**Délka:** 45 minut  
**Max bodů:** 16 b

---

### Instrukce pro žáky
Pracuj samostatně. Nepoužívej počítač. Čas: 45 minut.  
Hodnocení: 16–14 b = 1, 13–11 b = 2, 10–8 b = 3, 7–5 b = 4, méně = 5.

---

### ČÁST A – Čtení kódu (8 b)

**1. (4 b)** Co vypíše tento kód? Napiš přesný výstup.

```python
body = {"Anna": 85, "Bořek": 62, "Cyril": 91, "Dana": 74}

for jmeno, b in body.items():
    if b >= 75:
        print(f"{jmeno}: PROŠEL ({b} b)")
    else:
        print(f"{jmeno}: neprošel")

print("Průměr:", sum(body.values()) / len(body))
```

**2. (4 b)** Popiš, co dělá tato funkce (aspoň 3 věty). Co vrátí při volání `statistika(body)`?

```python
def statistika(body):
    celkem = 0
    for b in body.values():
        celkem += b
    prumer = celkem / len(body)
    uspesni = 0
    for b in body.values():
        if b >= 75:
            uspesni += 1
    return prumer, uspesni
```

---

### ČÁST B – Psaní kódu (8 b)

**3. (4 b)** Máš slovník `produkty` kde klíč je název produktu a hodnota je počet kusů:

```python
produkty = {"Jablko": 15, "Hruška": 4, "Banán": 22, "Třešeň": 0}
```

Napiš program, který:
- Vytiskne všechny produkty, kde počet kusů je menší než 10 (upozornění: "dochází!")
- Přidá nový produkt `"Švestka": 8`
- Vypočítá a vytiskne celkový počet kusů všech produktů

**4. (4 b)** Napiš funkci `nejlepsi(slovnik)`, která:
- Přijme neprázdný slovník `{jmeno: body}` (jméno = string, body = číslo)
- Vrátí **jméno** žáka s nejvyšším počtem bodů
- Příklad: `nejlepsi({"Anna":85,"Bořek":62,"Cyril":91,"Dana":74})` → `"Cyril"`
- Nesmíš použít `max()` – použij cyklus `for`

---

### 🔑 Klíč – Test č. 1

**1.**
```
Anna: PROŠEL (85 b)
Bořek: neprošel
Cyril: PROŠEL (91 b)
Dana: neprošel
Průměr: 78.0
```
**2.** Funkce projde slovník `body` a spočítá průměr (součet / počet). Pak projde znovu a spočítá, kolik žáků má ≥ 75 bodů. Vrátí dvojici: `(průměr, počet úspěšných)`. Při volání s `{"Anna": 85, "Bořek": 62, "Cyril": 91, "Dana": 74}` vrátí `(78.0, 2)`.  
**3.**
```python
produkty = {"Jablko": 15, "Hruška": 4, "Banán": 22, "Třešeň": 0}

for nazev, kusy in produkty.items():
    if kusy < 10:
        print(f"{nazev}: dochází! ({kusy} ks)")

produkty["Švestka"] = 8

celkem = sum(produkty.values())
print(f"Celkem kusů: {celkem}")
```
*Výstup:*
```
Hruška: dochází! (4 ks)
Třešeň: dochází! (0 ks)
Celkem kusů: 49
```
**4.**
```python
def nejlepsi(slovnik):
    nejlepsi_jmeno = None
    nejvetsi = None
    for jmeno, body in slovnik.items():
        if nejvetsi is None or body > nejvetsi:
            nejvetsi = body
            nejlepsi_jmeno = jmeno
    return nejlepsi_jmeno

# Test
print(nejlepsi({"Anna":85,"Bořek":62,"Cyril":91,"Dana":74}))
# → "Cyril"
```

---
