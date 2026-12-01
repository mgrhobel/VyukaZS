# Rozšiřující test – Python základy

## Rozšiřující test – Python základy
> 🧩 **PT: OSV** – Osobnostní a sociální výchova: logické a systematické myšlení; žáci rozepisují vlastní uvažování při ladění kódu a učí se přijímat chyby jako součást procesu učení.
**Termín:** Po prosinci
**Délka:** 40–45 minut  
**Max bodů:** 14 b + 2 b bonus

---

### Instrukce pro žáky
Pracuj samostatně. Nepoužívej počítač. Čas: 40 minut.  
Hodnocení: 14–13 b = 1, 12–10 b = 2, 9–7 b = 3, 6–4 b = 4, méně = 5.

---

### ČÁST A – Čtení kódu (6 b)

**1. (3 b)** Co vypíše tento program? Napiš výstup řádek po řádku.

```python
for i in range(1, 6):
    if i % 2 == 0:
        print(i, "je sudé")
    else:
        print(i, "je liché")
```

**2. (3 b)** Co dělá funkce `f`? Napiš, co vrátí `f(4, 3)`.

```python
def f(x, y):
    vysledek = 0
    for i in range(x):
        vysledek += y
    return vysledek
```

---

### ČÁST B – Hledání chyb (4 b)

**3. (2 b)** Tento kód má 2 chyby. Najdi je a oprav:

```python
def pozdrav(jmeno)
    print("Ahoj, " + jmeno)

pozdrav("Anna)
```

**4. (2 b)** Co se stane, když spustíš tento kód? Proč?

```python
cislo = input("Zadej číslo: ")
vysledek = cislo + 5
print(vysledek)
```

---

### ČÁST C – Psaní kódu (4 b)

**5. (2 b)** Napiš program, který:
- Zpracuje fiktivní věk `12`
- Vypíše „Jsi nezletilý", pokud je věk < 18, jinak vypíše „Jsi zletilý"

**6. (2 b)** Napiš smyčku, která vypíše všechna čísla od 1 do 10, která jsou dělitelná 3.  
*(Nápověda: použij operátor % pro zbytek po dělení)*

---

### BONUS (2 b)

**7.** Napiš funkci `je_palindrom(slovo)`, která vrátí `True` pokud je slovo stejné pozpátku.  
Příklad: `je_palindrom("kajak")` → `True`, `je_palindrom("ahoj")` → `False`

---

### 🔑 Klíč – Test č. 1

**1.**
```
1 je liché
2 je sudé
3 je liché
4 je sudé
5 je liché
```
**2.** Funkce násobí x × y přes cyklus (sčítá y x-krát). `f(4, 3)` = 12  
**3.** Chyba 1: chybí `:` za `def pozdrav(jmeno)`. Chyba 2: chybí uzavírací `"` v `pozdrav("Anna)`  
**4.** TypeError – `input()` vrátí `str`, nelze sčítat řetězec s číslem. Oprava: `cislo = int(input(...))`  
**5.**
```python
vek = 12  # fiktivní testovací vstup
if vek < 18:
    print("Jsi nezletilý")
else:
    print("Jsi zletilý")
```
**6.**
```python
for i in range(1, 11):
    if i % 3 == 0:
        print(i)
```
**7.** `def je_palindrom(slovo): return slovo == slovo[::-1]`

---
