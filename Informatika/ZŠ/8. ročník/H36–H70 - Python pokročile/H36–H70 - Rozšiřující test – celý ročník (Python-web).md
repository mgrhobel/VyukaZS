# Rozšiřující test – celý ročník (Python/web)

## Rozšiřující test – celý ročník (Python/web)
> 🧩 **PT: VDO · MV** – VDO: otázky na GDPR, osobní data a práva na internetu; Mediální výchova: analýza digitálního obsahu, reklamní manipulace a kybernetická bezpečnost.
**Termín:** Červen
**Délka:** 45 minut  
**Max bodů:** 20 b

---

### Instrukce pro žáky
Pracuj samostatně. Nepoužívej počítač. Čas: 45 minut.

---

### ČÁST A – Python (8 b)

**1. (4 b)** Co vypíše tento kód? Pracuj krok za krokem.

```python
vety = ["Ahoj světe", "Python je skvělý", "Ahoj lidi", "Skvělý den"]

pocty = {}
for veta in vety:
    slova = veta.lower().split()
    for slovo in slova:
        if slovo in pocty:
            pocty[slovo] += 1
        else:
            pocty[slovo] = 1

casta = []
for slovo, pocet in pocty.items():
    if pocet > 1:
        casta.append(slovo)
print("Opakující se slova:", casta)
print("Různých slov:", len(pocty))
```

**2. (4 b)** Napiš funkci `nejlepsi(kontakty)`, která:
- Přijme neprázdný slovník `{jmeno: vek}` (jméno → věk jako číslo)
- Vrátí **jméno** nejstaršího (s nejvyšším věkem)
- Příklad: `nejlepsi({"Anna":15,"Bořek":14,"Cyril":16,"Dana":15})` → `"Cyril"`
- Nesmíš použít `max()` – použij cyklus `for`

---

### ČÁST B – Data a bezpečnost (6 b)

**3. (3 b)** Co dělá tento Python kód? Napiš, co vypíše.

```python
teploty = [
    {"mesic": "Leden", "teplota": -2.5},
    {"mesic": "Únor", "teplota": 0.3},
    {"mesic": "Březen", "teplota": 7.1},
    {"mesic": "Duben", "teplota": 13.4},
    {"mesic": "Květen", "teplota": 18.2},
]

celkem = 0
for zaznam in teploty:
    celkem += zaznam["teplota"]
prumer = celkem / len(teploty)

maximum = teploty[0]["teplota"]
for zaznam in teploty:
    if zaznam["teplota"] > maximum:
        maximum = zaznam["teplota"]

tepla = []
for zaznam in teploty:
    if zaznam["teplota"] > prumer:
        tepla.append(zaznam["mesic"])

print(f"Průměr: {prumer:.1f} °C")
print(f"Maximum: {maximum} °C")
print("Teplejší než průměr:", tepla)
```

(Popiš: co dělá každý výpočet, co vypíše proměnná `tepla`)

**4. (3 b)** Vysvětli tyto pojmy kybernetické bezpečnosti:
- **Phishing** – co to je a jak ho poznám?
- **2FA (dvoufaktorová autentizace)** – jak funguje a proč ji používat?
- **HTTPS** – proč je bezpečnější než HTTP?

---

### ČÁST C – Web (6 b)

**5. (3 b)** Napiš JavaScript funkci `zkontrolujHeslo(heslo)`, která vrátí `true` pokud:
- Heslo má aspoň 8 znaků
- Heslo obsahuje aspoň jedno číslo

**6. (3 b)** Oprav a doplň tento JavaScript kód pro interaktivní kvíz:

```javascript
let skore = 0;

function zkontroluj(odpoved) {
    if (odpoved = "Praha") {  // chyba 1
        skore++;
        document.getElementId("zpetna-vazba").textContent = "Správně!";  // chyba 2
    } else {
        document.getElementById("zpetna-vazba").textContent = "Špatně.";
    }
}
```

---

### 🔑 Klíč – Závěrečný test

**1.**
```
Opakující se slova: ['ahoj', 'skvělý']
Různých slov: 7
```
(Slovník obsahuje: ahoj→2, světe→1, python→1, je→1, skvělý→2, lidi→1, den→1)

**2.**
```python
def nejlepsi(kontakty):
    nejlepsi_jmeno = None
    nejvetsi = None
    for jmeno, vek in kontakty.items():
        if nejvetsi is None or vek > nejvetsi:
            nejvetsi = vek
            nejlepsi_jmeno = jmeno
    return nejlepsi_jmeno

# Test
print(nejlepsi({"Anna":15,"Bořek":14,"Cyril":16,"Dana":15}))
# → "Cyril"
```
**3.** Kód pracuje s listem slovníků v paměti (žádný soubor). Vypočítá průměr teplot ((-2,5+0,3+7,1+13,4+18,2)/5 = 7,3) a maximum (18,2) procházením cyklem. `tepla` = měsíce s teplotou nad průměrem.
```
Průměr: 7.3 °C
Maximum: 18.2 °C
Teplejší než průměr: ['Duben', 'Květen']
```

**4.**
- **Phishing**: podvodný e-mail/stránka, která vypadá jako legitimní (banka, Google…) a chce od tebe heslo/data. Poznáš ho podivnou URL, překlepy, naléhavostí.
- **2FA**: po heslu vyžaduje druhý kód (SMS, app). I kdyby útočník ukradl heslo, bez druhého faktoru se nepřihlásí.
- **HTTPS**: data jsou šifrovaná (TLS), nikdo uprostřed sítě je nepřečte. HTTP posílá vše jako čitelný text.

**5.**
```javascript
function zkontrolujHeslo(heslo) {
    if (heslo.length < 8) return false;
    return /\d/.test(heslo);
}
```
**6.** Chyba 1: `=` → `===` (porovnání). Chyba 2: `getElementId` → `getElementById`
