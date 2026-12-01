# Rozšiřující test – Python + web

## Rozšiřující test – Python + web
> 🧩 **PT: MV · VDO** – Mediální výchova: fake news na webu, reklamní manipulace; VDO: digitální občanství, kdo nese odpovědnost za obsah zveřejněný online.
**Termín:** Červen
**Délka:** 45 minut  
**Max bodů:** 20 b

---

### Instrukce pro žáky
Pracuj samostatně. Nepoužívej počítač. Čas: 45 minut.

---

### ČÁST A – Python (12 b)

**1. (3 b)** Co vypíše tento kód? Napiš přesný výstup.

```python
def pocitej(seznam):
    soucet = 0
    for prvek in seznam:
        if prvek > 0:
            soucet += prvek
    return soucet

cisla = [-3, 5, -1, 8, 2, -7]
print(pocitej(cisla))
```

**2. (3 b)** Napiš funkci `obratSlovo(slovo)`, která vrátí slovo pozpátku bez použití `[::-1]`.  
*(Nápověda: procházej slovo od posledního písmene)*

**3. (3 b)** Napiš program: uživatel zadává čísla dokud nezadá 0.  
Na konci vypíše jejich **součet** a **počet** zadaných čísel (0 nepočítej).

**4. (3 b)** Oprav program tak, aby neskončil chybou, pokud uživatel zadá text místo čísla.  
Použij `.isdigit()` pro ověření vstupu – **bez try/except**.

```python
pocet_str = input("Kolik žáků? ")
pocet = int(pocet_str)
for i in range(pocet):
    print(f"Žák {i+1}")
```

---

### ČÁST B – Web (8 b)

**5. (4 b)** Oprav HTML kód – obsahuje 4 chyby:

```html
<html>
<head>
    <title>Moje stránka
</head>
<body>
    <h1>Nadpis<h1>
    <p>Odstavec textu.</p>
    <img src="foto.jpg">
    <a href="https://example.org">Odkaz</a>
</body>
```

**6. (4 b)** K danému HTML napište CSS pravidla:
- Pozadí stránky: světle modrá
- Nadpis `<h1>`: tmavě červená barva, zarovnání na střed
- Odstavce: písmo Arial, velikost 16px
- Třídu `.dulezite`: tučné písmo

---

### 🔑 Klíč – Závěrečný test

**1.** Funkce sečte kladná čísla: 5+8+2 = **15**  
**2.**
```python
def obratSlovo(slovo):
    vysledek = ""
    for i in range(len(slovo)-1, -1, -1):
        vysledek += slovo[i]
    return vysledek
```
**3.**
```python
soucet = 0
pocet = 0
cislo = int(input("Číslo (0=konec): "))
while cislo != 0:
    soucet += cislo
    pocet += 1
    cislo = int(input("Číslo (0=konec): "))
print("Součet:", soucet, "Počet:", pocet)
```
**4.** Ověření pomocí `if` + `.isdigit()`:
```python
pocet_str = input("Kolik žáků? ")
if not pocet_str.isdigit():
    print("Chyba: zadej nezáporné celé číslo!")
else:
    pocet = int(pocet_str)
    for i in range(pocet):
        print(f"Žák {i+1}")
```  
**5.** Chyby: 1) chybí `<!DOCTYPE html>`, 2) chybí `</title>`, 3) `<h1>Nadpis<h1>` → `</h1>`, 4) `<img>` bez `alt` atributu  
**6.**
```css
body { background-color: lightblue; }
h1 { color: darkred; text-align: center; }
p { font-family: Arial; font-size: 16px; }
.dulezite { font-weight: bold; }
```
