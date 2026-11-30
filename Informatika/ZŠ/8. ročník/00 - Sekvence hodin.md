# Informatika 8. ročník – Sekvence hodin
## Co učit kterou hodinu – celý školní rok

**Hodinová dotace:** 1 h/týden · ~34 týdnů = ~34 hodin celkem  
**Prostředí:** Python (Thonny), VS Code, HTML/CSS/JS, Excel / LibreOffice Calc

> 📌 **8. ročník:** Povinné jádro tvoří tabulkový procesor, evidence dat, řazení, filtrování, funkce a vzorce.
> Python, web, Turtle, soubory, chyby a API jsou rozšiřující bloky, pokud to potvrdí ŠVP konkrétní školy.

> **Povinné jádro:** tabulkový procesor, řazení, filtrování, funkce/vzorce, návrh evidence a ověření její funkčnosti. **Rozšiřující:** pokročilé soubory, výjimky, SQL, API a pokročilé webové technologie, pokud nejsou potvrzené školním ŠVP.

---

## 8. ROČNÍK (~34 hodin)

### BLOK 1 – Python pokročileji (12 hodin)

#### H1 – Diagnostika + Opakování Python základů
```
Vstupní test (20 min):
  1. Co vypíše: for i in range(3): print(i*2)
  2. Napiš funkci ktera(x): vrátí "kladné" / "záporné" / "nula"
  3. Co je seznam (list)? Uveď příklad.
  4. Rozdíl while vs for?

Zbytek: řešení chyb z testu, plán roku
```

#### H2 – Řetězce (string) pokročile
```python
text = "Hello, world!"
print(len(text))           # 13
print(text.upper())        # HELLO, WORLD!
print(text.lower())        # hello, world!
print(text[0])             # H
print(text[7:12])          # world
print(text.replace("Hello", "Ahoj"))  # Ahoj, world!
print("world" in text)     # True

# Rozdělení a spojení
slova = "Anna Bořek Cyril".split()   # ["Anna", "Bořek", "Cyril"]
print(", ".join(slova))              # Anna, Bořek, Cyril

Projekt: Šifrovač – Caesarova šifra plně implementovaná
```

#### H3 – Slovníky (dictionary)
```python
ziak = {
    "jmeno": "Anna",
    "vek": 14,
    "trida": "8A"
}

print(ziak["jmeno"])          # Anna
ziak["znamky"] = [1, 2, 1]   # přidat klíč
del ziak["vek"]               # odstranit klíč

for klic, hodnota in ziak.items():
    print(klic, ":", hodnota)

Projekt: Telefonní seznam (CRUD – add, remove, find, list)
```

#### H4 – Funkce pokročile: výchozí parametry a více návratových hodnot
```python
# Výchozí hodnota parametru
def pozdrav(jmeno, titul=""):
    if titul:
        return f"Dobrý den, {titul} {jmeno}"
    return f"Ahoj, {jmeno}"

print(pozdrav("Anna"))           # Ahoj, Anna
print(pozdrav("Novák", "Pan"))   # Dobrý den, Pan Novák

# Více návratových hodnot (vrací tuple)
def min_max(seznam):
    return min(seznam), max(seznam)

nejmensi, nejvetsi = min_max([3, 1, 4, 1, 5, 9])
print(f"Min: {nejmensi}, Max: {nejvetsi}")

# Funkce jako argument (higher-order functions – přehled)
data = [5, 2, 8, 1, 9, 3]
setrizena = sorted(data, key=lambda x: -x)  # sestupně
print(setrizena)

Projekt: Funkce na zpracování slovníku – seřaď žáky dle bodů, najdi průměr
```

#### H5 – Comprehensions: elegantní práce se seznamy a slovníky
```python
# List comprehension
sudá = [x for x in range(20) if x % 2 == 0]
print(sudá)  # [0, 2, 4, 6, 8, 10, 12, 14, 16, 18]

# List comprehension s transformací
velka = [slovo.upper() for slovo in ["ahoj", "světe", "python"]]
print(velka)  # ['AHOJ', 'SVĚTE', 'PYTHON']

# Dict comprehension
druhé_mocniny = {x: x**2 for x in range(1, 6)}
print(druhé_mocniny)  # {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}

# Filtrace slovníku
body = {"Anna": 85, "Bořek": 52, "Cyril": 91, "Dana": 61}
vybrani = {jm: b for jm, b in body.items() if b >= 75}
print(vybrani)  # {'Anna': 85, 'Cyril': 91}

Projekt: Comprenhension challenge – 5 úloh s filtrací a transformací dat
```

> 📎 *Práce se soubory (`open/with`) a `try/except`: viz Střední Škola/Sekvence hodin/ – jsou SŠ témata.*

#### H6 – Moduly a knihovny
```python
import random
print(random.randint(1, 100))   # náhodné číslo 1–100
print(random.choice(["A", "B", "C"]))  # náhodný výběr

import math
print(math.sqrt(16))   # 4.0
print(math.pi)         # 3.14159...
print(math.floor(3.7)) # 3

import datetime
ted = datetime.datetime.now()
print(ted.strftime("%d.%m.%Y"))  # dnes

Projekt: Generátor losovacích skupin ze seznamu jmen
```

#### H7–H8 – Turtle graphics: animace a kreativní vzory
```python
import turtle

# H7: Základní Turtle animace
t = turtle.Turtle()
t.speed(0)
screen = turtle.Screen()
screen.bgcolor("black")
t.color("cyan")

# Spirála
for i in range(200):
    t.forward(i * 0.5)
    t.right(91)

# Hvězda
t.reset()
t.color("yellow")
for i in range(5):
    t.forward(100)
    t.right(144)

# H8: Kaleidoskop – opakování bez rekurze
t.reset()
colors = ["red", "orange", "yellow", "green", "blue", "purple"]
for i in range(360):
    t.color(colors[i % len(colors)])
    t.forward(i * 0.3)
    t.left(59)

# Mnohoúhelník funkcí
def polygon(t, strany, delka, barva):
    t.color(barva)
    uhel = 360 / strany
    for _ in range(strany):
        t.forward(delka)
        t.right(uhel)

polygon(t, 6, 80, "cyan")   # šestiúhelník
polygon(t, 8, 60, "magenta") # osmiúhelník

# Projekt H7: Žáci kreslí vlastní vzor (spirála, kaleidoskop, …)
# Projekt H8: Kreativní abstraktní obraz pomocí polygon() a smyček
```

> 📎 *Rekurzivní fraktál (strom – funkce volající sama sebe): viz Střední Škola/ – rekurze je SŠ téma.*

#### H9 – Šifry a kryptografie (Pythonová kryptografie)
🧩 **PT: VDO** – VDO: šifrování jako nástroj ochrany soukromí, právo na bezpečnou komunikaci; historický kontext (válečná kryptografie)
```python
# Caesarova šifra
def zasifruj(zprava, posun):
    vysledek = ""
    for znak in zprava.upper():
        if znak.isalpha():
            # Posun v abecedě (modulo 26)
            zasifrovany = chr((ord(znak) - ord('A') + posun) % 26 + ord('A'))
            vysledek += zasifrovany
        else:
            vysledek += znak
    return vysledek

def desifruj(zprava, posun):
    return zasifruj(zprava, 26 - posun)

print(zasifruj("AHOJ SVETE", 3))   # DKRM VYHWH
print(desifruj("DKRM VYHWH", 3))  # AHOJ SVETE

# Lámání šifry – zkus všechny posuny
def lam_caesara(zasifrovano):
    for posun in range(26):
        pokus = desifruj(zasifrovano, posun)
        print(f"Posun {posun:2d}: {pokus}")

# Vigenèrova šifra (H9 rozšíření)
def vigenere(zprava, klic):
    vysledek = ""
    klic = klic.upper()
    i = 0
    for znak in zprava.upper():
        if znak.isalpha():
            posun = ord(klic[i % len(klic)]) - ord('A')
            zasifrovany = chr((ord(znak) - ord('A') + posun) % 26 + ord('A'))
            vysledek += zasifrovany
            i += 1
        else:
            vysledek += znak
    return vysledek

# Aktivita: Žáci si navzájem pošlou zašifrované zprávy a lámou je
```

#### H10 – Turtle graphics + vizualizace (sloupcový graf)
```python
import turtle

t = turtle.Turtle()
t.speed(0)

for i in range(360):
    t.forward(i)
    t.right(59)

# Turtle sloupcový graf (bez rekurze)
def sloupcovy_graf(data, sirka=40, mezera=10):
    """data = [(popisek, hodnota), ...]"""
    screen = turtle.Screen()
    t = turtle.Turtle()
    t.speed(0)
    t.up()
    x = -len(data) * (sirka + mezera) // 2
    for popisek, hodnota in data:
        t.goto(x, 0)
        t.down()
        t.begin_fill()
        for _ in range(2):
            t.forward(sirka)
            t.left(90)
            t.forward(hodnota)
            t.left(90)
        t.end_fill()
        t.up()
        t.goto(x + sirka // 2, -20)
        t.write(popisek, align="center")
        x += sirka + mezera

mes = [("led", 30), ("úno", 50), ("bře", 80), ("dub", 110)]
sloupcovy_graf(mes)
turtle.done()
```

> 📎 *Rekurzivní fraktál strom: viz Střední Škola/ – rekurze je SŠ téma.*

#### H11 – Písemka č. 1 – Python pokročile
```
ČÁST A – Čtení kódu (8b):
1. (4b) Co vypíše tento kód? (slovník + for + podmínka)
   body = {"Anna": 85, "Bořek": 62, "Cyril": 91}
   for jmeno, b in body.items():
       if b >= 75:
           print(f"{jmeno}: PROŠEL ({b} b)")
       else:
           print(f"{jmeno}: neprošel")

2. (4b) Co vypíše tento kód? (comprehension + slovník)
   vety = ["python je super", "informatika je super", "python je jazyk"]
   slova_pocty = {}
   for veta in vety:
       for slovo in veta.split():
           slova_pocty[slovo] = slova_pocty.get(slovo, 0) + 1
   casta = {s: p for s, p in slova_pocty.items() if p > 1}
   print(casta)

ČÁST B – Psaní kódu (8b):
3. (4b) Máš slovník produkty = {"Jablko": 15, "Hruška": 4, "Banán": 22, "Třešeň": 0}
        Napiš program, který:
        - Vytiskne produkty s méně než 10 ks ("dochází!")
        - Přidá "Švestka": 8
        - Vypočítá celkový počet kusů

4. (4b) Napiš funkci top_troje(slovnik), která přijme slovník jmeno→body
        a vrátí seznam tří jmen s nejvyšším počtem bodů (sestupně).
        Příklad: top_troje({"Anna":85,"Bořek":62,"Cyril":91,"Dana":74}) → ["Cyril","Anna","Dana"]

Max: 16 b
```

#### H12 – Projekt: Python dle volby
```
Žáci pracují 2 hodiny na projektu (1 hodina nyní + DÚ):
Volby:
  A) Hra v konzoli (RPG, kvíz, had, …)
  B) Správce dat (kontakty, inventář – data v paměti jako slovník)
  C) Algoritmus (šifry, generátor, statistiky)

Požadavky: min 50 řádků, funkce (min 3), slovník nebo seznam, validace vstupů (isdigit(), prázdný řetězec)
Hodnocení: kód (5b), funkčnost (3b), dokumentace komentáři (2b) = 10b
```

---

### BLOK 2 – Datová analýza bez databáze (8 hodin)

> ✅ **ZŠ-vhodný blok** – žáci se naučí pracovat s tabulkovými daty v Excelu i Pythonu bez databází.  
> Cíl: zpracovat reálná data, provést průzkum a vizualizovat výsledky.

#### H13 – Excel pokročile: podmíněné vzorce a filtrování
```
Opakování: SUMA, PRŮMĚR, COUNTIF z předchozích ročníků

Nové funkce:
  SVYHLEDAT / XLOOKUP – najdi hodnotu v jiné tabulce
    =SVYHLEDAT(A2; Produkty!A:B; 2; 0)
  COUNTIFS – počítání s více podmínkami
    =COUNTIFS(B:B; "Praha"; C:C; ">100")
  Podmíněné formátování:
    - Barevná škála pro čísla
    - Zvýraznění buněk nad průměrem
    - Ikony (semafory) pro hodnocení

Aktivita: Tabulka s výsledky ankety (Excel) → obarvi sloupce dle hodnot
```

#### H14 – Excel: kontingenční tabulky a grafy
```
Kontingenční tabulka (Pivot):
  - Vložit → Kontingenční tabulka
  - Řádky: kategorie (třída, pohlaví)
  - Hodnoty: SUMA nebo PRŮMĚR
  - Filtry: slicer (výseč)

Grafy v Excelu:
  Sloupcový: porovnání skupin
  Spojnicový: vývoj v čase
  Koláčový: podíly (max 5-7 kategorií)
  Kombinovaný: teplota + srážky na jedné ose

Projekt: Žáci sami navrhnou otázku, seberou data (anketa ve třídě),
         zpracují v Excelu a prezentují graf = ZŠ datová gramotnost
```

#### H15 – Python: datové struktury v paměti (slovníky + seznamy)
🧩 **PT: VDO · OSV** – VDO: žáci pracují s osobními údaji (jméno, třída, body) → diskuse o ochraně dat; OSV: skupinová analýza vlastních dat
```python
# Práce s daty bez souboru – data jako seznam slovníků
studenti = [
    {"jmeno": "Anna",  "trida": "8A", "body": 85},
    {"jmeno": "Bořek", "trida": "8B", "body": 62},
    {"jmeno": "Cyril", "trida": "8A", "body": 91},
    {"jmeno": "Dana",  "trida": "8B", "body": 74},
]

# Výpis
for s in studenti:
    print(f"{s['jmeno']}: {s['body']} bodů")

# Filtrování: úspěšní žáci
uspesni = [s for s in studenti if s["body"] >= 75]
print(f"Úspěšných: {len(uspesni)}")

# Průměr
prumer = sum(s["body"] for s in studenti) / len(studenti)
print(f"Průměr: {prumer:.1f}")

# Seřazení dle bodů sestupně
serazeni = sorted(studenti, key=lambda s: s["body"], reverse=True)
for i, s in enumerate(serazeni, 1):
    print(f"{i}. {s['jmeno']}: {s['body']} b")

Aktivita: Žáci vytvoří vlastní seznam slovníků (filmy, hry, knížky) a analyzují ho
```

#### H16 – Python: skupinová analýza + statistiky
```python
studenti = [...]  # z H15

# Statistiky
body_list = [s["body"] for s in studenti]
print(f"Min: {min(body_list)}, Max: {max(body_list)}")
print(f"Průměr: {sum(body_list)/len(body_list):.1f}")

# Medián (bez import statistics)
serazene = sorted(body_list)
n = len(serazene)
median = serazene[n//2] if n % 2 else (serazene[n//2-1] + serazene[n//2]) / 2
print(f"Medián: {median}")

# Skupinování dle třídy (dict of lists)
dle_tridy = {}
for s in studenti:
    trida = s["trida"]
    dle_tridy.setdefault(trida, []).append(s["body"])

for trida, body in dle_tridy.items():
    print(f"{trida}: průměr {sum(body)/len(body):.1f} ({len(body)} žáků)")

Projekt: Analýza ankety – žáci seberou data od spolužáků a analyzují je v Pythonu
```

> 📎 *CSV modul (`csv.DictReader`) a matplotlib: viz Střední Škola/ – jsou SŠ témata.*

#### H17 – Excel: pokročilé grafy + Google Sheets datová analýza
```
Rozšíření Excel práce z H13-H14:

Google Sheets specifika (alternativa k Excelu):
  - Funkce QUERY: =QUERY(A:C; "SELECT A, B WHERE C > 70")
  - IMPORTRANGE: propojení tabulek
  - Sdílení a spolupráce v reálném čase

Pokročilé grafy v Excelu:
  - Kombinovaný graf (sloupcový + spojnicový) – dvě osy Y
  - Sparklines (minigrafy v buňkách)
  - Dynamický název grafu propojený s buňkou
  - Export grafu jako obrázek pro prezentaci

Aktivita: Žáci vylepší svoji analýzu z H14 o kombinovaný graf
```

#### H18–H19 – Projekt: Datový průzkum (Excel + Python)
🧩 **PT: EV · MV** – EV: žáci mohou zkoumat klimatická nebo enviro data; MV: práce s reálnými daty, interpretace a kritické vyhodnocení výsledků
```
Projekt (2 hodiny): Žáci provedou datový průzkum na reálných datech

Kroky:
  H18 – Výběr tématu, sběr dat:
    A) Výsledky ankety ve třídě (oblíbená hudba, sport, filmy)
    B) Klimatická data (ČHMÚ, open data) – stažení CSV a import do Excelu
    C) Vlastní data (výdaje kapesného, čas u obrazovky, kroky za den)

  H19 – Analýza:
    Možnost A) Excel: pivot tabulka + 2 grafy + závěr
    Možnost B) Python: seznam slovníků + výpočty (průměr, medián, filtr) + textový výstup

Hodnocení:
  2b – smysluplná data (aspoň 20 záznamů)
  3b – min. 2 výpočty (průměr, filtrace, skupinování)
  3b – vizualizace (graf nebo tabulka) srozumitelná spolužákům
  2b – závěr – co jsi zjistil/a?
  = 10 b
```

#### H20 – Prezentace projektů + reflexe BLOK 2
```
Každý žák/pár prezentuje svůj datový průzkum (3–5 min):
  - Co jsem zkoumal/a?
  - Jak jsem data získal/a?
  - Co mě překvapilo?
  - Ukázka grafu nebo výsledků

Reflexe:
  ✅ Umím analyzovat data v Pythonu (filtrování, průměr, medián)
  ✅ Umím vytvořit smysluplný graf v Excelu nebo Google Sheets
  ✅ Znám rozdíl mezi průměrem, mediánem, modem
  ✅ Umím pracovat se seznamem slovníků v Pythonu
  ✅ Vím, kde hledat reálná otevřená data (data.gov.cz, Eurostat)
```

---

### BLOK 3 – Web: HTML/CSS/JavaScript (10 hodin)

#### H21 – Opakování HTML+CSS + nová témata
🧩 **PT: VDO** – HTML formuláře sbírají osobní data → diskuse o GDPR: co musí formulář obsahovat (souhlas), co smí server uložit

```html
<!-- Formuláře -->
<form action="#" method="post">
    <label for="jmeno">Jméno:</label>
    <input type="text" id="jmeno" name="jmeno" required>
    
    <label for="vek">Věk:</label>
    <input type="number" id="vek" min="0" max="120">
    
    <select name="trida">
        <option>8A</option>
        <option>8B</option>
    </select>
    
    <button type="submit">Odeslat</button>
</form>
```

---

#### 🧩 PT aktivita – Výchova demokratického občana: „GDPR simulace" (VDO)
> *Zařadit v návaznosti na H21 (HTML formuláře) nebo jako samostatnou hodinu před BLOK 3.*

**Cíl:** Žáci jako digitální občané poznají svá práva subjektu údajů, pochopí, co GDPR chrání a jak se bránit.

**Průběh (45 min):**
1. **Úvod – Co Google ví o mně? (10 min):**
   - Učitel živě ukáže Google Activity (myaccount.google.com/data-and-privacy)
   - Diskuse: Co vás překvapuje? Co byste chtěli smazat?
2. **Pojmy GDPR (10 min):**
   - **Subjekt údajů** = žák (nebo kdokoli, o kom se data shromažďují)
   - **Správce dat** = škola, Google, Instagram…
   - **Práva:** právo na přístup, právo na výmaz (být zapomenut), právo na opravu, právo na přenositelnost
3. **Skupinová aktivita (15 min):** Skupiny obdrží scenáře – co je/není GDPR problém?
   - Škola zveřejní fotky ze školního výletu bez souhlasu rodičů.
   - Instagram zaznamenává polohu, i když žák sdílení polohy nevypnul.
   - Žák chce smazat svůj profil, ale sociální síť to znemožňuje.
   - Kamarád sdílí screenshot soukromé konverzace.
4. **Jak podat námitku? (5 min):** uoou.gov.cz (Úřad pro ochranu osobních údajů) – co a jak nahlásit
5. **Reflexe (5 min):** Co z mých dat je nejcennější? Jak ho ochráním?

**Výstup:** infografika nebo plakát „Moje práva v digitálním světě" (6 práv subjektu dat)

#### H22–H23 – JavaScript: základy
```javascript
// H22: proměnné, podmínky, funkce
let jmeno = prompt("Jak se jmenuješ?");
alert("Ahoj, " + jmeno);

let vek = parseInt(prompt("Věk?"));
if (vek >= 15) {
    document.getElementById("zprava").textContent = "Dospívající";
} else {
    document.getElementById("zprava").textContent = "Dítě";
}

// H23: smyčky, DOM manipulace
function vypisNasobilku(n) {
    let vysledek = "";
    for (let i = 1; i <= 10; i++) {
        vysledek += `${n} × ${i} = ${n*i}\n`;
    }
    return vysledek;
}

// Změna CSS z JS
document.getElementById("btn").addEventListener("click", function() {
    document.body.style.backgroundColor = "lightblue";
});
```

#### H24 – JavaScript: události a interaktivita
```javascript
// Reakce na tlačítko
document.getElementById("pocitej").addEventListener("click", function() {
    let a = parseFloat(document.getElementById("a").value);
    let b = parseFloat(document.getElementById("b").value);
    document.getElementById("vysledek").textContent = a + b;
});

// Projekt: Interaktivní kvíz (otázka → klikni odpověď → feedback + skóre)
```

#### H25–H26 – Projekt: Webová stránka s JS
```
Projekt (dle volby):
  A) Interaktivní kvíz (min. 5 otázek, bodování, zpětná vazba)
  B) Kalkulátor (pokročilý: vědecké funkce, history)
  C) Mini hra v prohlížeči (had, pong v Canvas, …)

Technologie: HTML + CSS + JavaScript (žádné knihovny)

Hodnocení:
  3b – validní HTML struktura
  3b – vlastní CSS
  4b – JavaScript funkčnost
  = 10 b
```

#### H27 – Přístupnost a standardy webu
🧩 **PT: VDO · OSV** – VDO: inkluzivní design jako právo na přístup k informacím pro všechny; OSV: empatie vůči uživatelům s různými potřebami
```
Témata:
  - WCAG (Web Content Accessibility Guidelines): alt text, kontrast, navigace
  - SEO základy: title, meta description, h1 hierarchie
  - Responzivní design (viewport, media queries)
  - Výkon stránky (proč se načítá pomalu?)

Aktivita: Zkontrolovat vlastní projekt z H25-H26 pomocí Chrome DevTools
```

#### H28–H30 – Rezerva / Projekt dle volby
```
H28: Záložní hodina – dokončení projektů nebo exkurze (IT firma, datové centrum)
     Pozvání hosta (programátor, IT specialista, bezpečnostní expert)

H29 – Fotografování a postprodukce (příprava 18):
  Digitální fotografie a kompozice:
    Pravidlo třetin, hloubka ostrosti, světlo (přirozené vs. umělé)
    Formáty: RAW vs. JPEG – co je lepší a proč
    Metadata EXIF: co fotka prozradí (poloha, čas, zařízení)

  Postprodukce (základy):
    Nástroj: GIMP (zdarma) nebo Photopea (online, zdarma)
    Operace: ořez, vyvážení bílé, kontrast/jas, odstranění pozadí
    Export pro různé účely: web (komprese), tisk (vysoké DPI)

  Projekt – Fotografování a postprodukce:
    Zadání: Žáci vyfotí sérii 3–5 fotek na téma dle volby
    → Upraví v editoru (min. 3 různé úpravy)
    → Prezentují výsledek + popíší postup (viz Projekty a testy 8.r.)
    Hodnocení: kompozice (3b), postprodukce (3b), prezentace (2b) = 8b

H30: Opakování slabých míst dle žákovských dotazů + příprava na 9.r.
     Dotazník: Co bylo nejtěžší? Co bych chtěl umět lépe?
```

---

### BLOK 4 – Micro:bit a fyzické programování [ŠVP: AP] *(ŠVP Starkov – alternativa nebo doplněk k BLOK 3)*

> ⚡ **Tento blok odpovídá ŠVP Starkov 8. ročník** – *Programování robotické stavebnice* a *Programování hardwarové desky*.  
> Pokud má škola Micro:bity nebo roboty Photon, **zařaďte BLOK 4 místo nebo vedle BLOK 3 (JavaScript).**  
> IDE: [makecode.microbit.org](https://makecode.microbit.org/) (zdarma, funguje i bez fyzické desky – simulátor v prohlížeči)

#### H31 – Micro:bit: první program – LED displej a animace *(příprava 20)*
```
Cíl: Žák spustí první program na Micro:bitu; ovládá LED displej a vytvoří animaci

Prostředí: makecode.microbit.org – bloková editace (jako Scratch, ale pro HW)
  Přihlášení není nutné; uložit jako .hex soubor

LED displej 5×5:
  Blok "zobraz obrázek" → srdce, šipka, smajlík
  Blok "zobraz text" → scrollující text
  Blok "zobraz číslo"

Animace:
  "při spuštění" → opakuj stále → zobraz obrázek A → pauza → zobraz obrázek B

Vstup – tlačítka:
  "když je stisknuto A" → zobraz "Ahoj"
  "když je stisknuto B" → zobraz "Čau"
  "když je stisknuto A+B" → zobraz číslo 42

Projekt 1: Vytvoř animaci (min. 5 snímků) + reaguj na obě tlačítka

Příprava: 20 – Micro:bit základy (LED, tlačítka, animace)
```

#### H32 – Micro:bit: proměnné, podmínky, senzory
```
Cíl: Žák používá proměnné a podmínky v Micro:bitu; čte hodnoty ze senzorů

Proměnné v Makecode:
  Vytvořit proměnnou "skóre"
  skóre = 0; při stisku A → skóre += 1; zobraz skóre

Podmínky:
  pokud skóre > 10 → zobraz hvězdu (hráč vyhrál)

Senzory Micro:bitu:
  Akcelerometr (náklon):
    "při zatřepání" → animace + zvuk
    Zjistit náklon ve směru X a Y (hodnota -1024 až 1024)
  Kompas (magnetometr):
    "při spuštění" → zobraz směr severu (hodnota stupňů)
  Teplotní senzor:
    "zobraz číslo teplota" → teplota v místnosti

Projekt 2: Digitální kostka
  Při zatřepání → náhodné číslo 1–6 → zobraz jako tečky nebo číslo
  Bonus: udrž skóre přes více hodů
```

#### H33 – Micro:bit: zvuk, propojení dvou desek, projekt robotika
```
Cíl: Žák přidá zvukový výstup; propojí dvě Micro:bit desky bezdrátově; navrhne projekt robota

Zvuk (pokud má Micro:bit v2 nebo připojené sluchátka):
  "přehraj melodii" – vestavěné melodie
  "přehraj tón 440 Hz po dobu 500 ms" – vlastní tóny
  Projekt: hudební nástroj (různé tóny na tlačítka A, B, nakloněním)

Bezdrátová komunikace (radio):
  Nastav skupinu (radio set group 7)
  Odešli číslo nebo text (radio send number, radio send string)
  Přijmi zprávu (on radio received)

  Projekt 3 – Digitální walkie-talkie:
    Deska A: tlačítko A → odešli "POMOC!"
    Deska B: přijmi zprávu → zobraz na displeji

Robotika (robot Photon nebo stavebnice):
  Sestavení robota podle návodu (20 min)
  Základní pohyb: dopředu, dozadu, otočení
  Senzory: vzdálenost (vyhni se překážce), světlo, barva

Závěrečný projekt Micro:bit (vybrat 1):
  A) Meteostanice: každých 10s zobraz teplotu + náklon
  B) Step counter: počítej kroky pomocí akcelerometru
  C) Hra: dva hráči, bezdrátový souboj (kdo dříve stiskne tlačítko)
  D) Robotický projekt: robot reaguje na překážky nebo sleduje čáru

Hodnocení:
  3b – funkční program (odpovídá zadání)
  3b – použití senzorů nebo komunikace
  2b – prezentace a vysvětlení kódu
  Max: 8 b

Příprava: 21 – Micro:bit robotika (senzory, rádio, projekt)
```

---

## NÁPADY NA PROCVIČOVÁNÍ – Informatika 8. ročník

| Aktivita | Téma | Popis |
|---|---|---|
| **LeetCode easy** | Python | Každý týden 1 jednoduchá úloha z LeetCode |
| **Code golf** | Python | Napsat co nejkratší funkční kód |
| **SQL Murder Mystery** | Databáze | Herní SQL cvičení: mystery.knightlab.com |
| **GitHub Pages** | Web | Nasadit projekt online zdarma |
| **Hackathon** | Vše | 3-hodinový maratón: jeden problém, jedno řešení |
| **Technické čtení** | Vše | Přečíst open-source kód + vysvětlit spolužákovi |
| **checkio.org** | Python | Gamifikované Python úlohy |

---

## DOPORUČENÉ ZDROJE – 8. ROČNÍK

| Zdroj | Použití |
|---|---|
| thonny.org | Python IDE |
| replit.com | Python online, bez instalace |
| developer.mozilla.org (MDN) | HTML/CSS/JS reference |
| checkio.org | Python úlohy s příběhem |
| cs50.harvard.edu | Harvard online kurzy (zdarma) |
| docs.google.com/spreadsheets | Google Sheets – datová analýza ZŠ |
| SciLab – Informatika 8 | Učebnice |
| Programujeme v Pythonu (Fraus) | Alternativní učebnice s projekty |

> 📎 *matplotlib: SŠ nástroj – viz Střední Škola/Sekvence hodin/Datová věda – CSV a matplotlib.md*
