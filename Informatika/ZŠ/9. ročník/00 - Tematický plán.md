# Informatika – 9. ročník ZŠ
## Tematický plán

**Hodinová dotace:** 1–2 hodiny týdně · celkem cca **35–70 hodin** za rok  
**Podklad:** Nový RVP ZV – oblast *Informatika* (povinně od **1. 9. 2024** pro 2. stupeň)

> 📌 V 9. ročníku žáci završují ZŠ cyklus. Pracují s reálnými API, vizualizují data,  
> realizují závěrečný projekt a reflektují digitální svět kriticky a zodpovědně.

> **Povinné jádro:** blokové opakování algoritmizace, pracovní síťové pojmy (klient, server, switch, IP, DNS, HTTP/HTTPS, URL, cloud), aktualizace, antivir, firewall, zálohování, 2FA, postup řešení typických závad a 3D modelování podle ŠVP 4. ZŠ. **Rozšiřující:** pokročilé Python API a datová knihovna, pokročilé síťové nástroje, SQL a databázový návrh.
>
> **RVP vazby jádra:** I-9-2-02, I-9-2-05, I-9-3-01, I-9-3-02, I-9-3-03, I-9-3-04, I-9-4-03, I-9-4-04, I-9-4-05.

---

## Přehled tematických celků – 9. ročník

| # | Tematický celek | Okruh RVP | Orientační počet hodin |
|---|---|---|---|
| 1 | Python pokročile – API, vizualizace | AP, DIM | 10 |
| 2 | Závěrečný projekt (návrh, vývoj, prezentace) | AP, IS | 12 |
| 3 | Kybernetická bezpečnost | DT, IS | 4 |
| 4 | Informační společnost, AI a etika | IS | 4 |
| 5 | Reflexe a opakování celého ZŠ cyklu | všechny | 4 |
| **Celkem** | | | **~34** |

---

## Měsíční rozvrh (počítáme s 1–2 h/týden)

### ZÁŘÍ–ŘÍJEN (cca 14 hodin)

**Celek 1 – Python pokročile** (10 h)
- Vstupní diagnostika: soubory, CSV, matplotlib, JavaScript z 8. ročníku
- Knihovny třetích stran: `pip install requests matplotlib`
- HTTP API: stažení dat z webu, zpracování JSON odpovědi
- Vizualizace dat (matplotlib):
  - Spojnicový graf, sloupcový graf, bodový diagram
  - Popis os, nadpis, mřížka
- Zpracování JSON: práce s vlastními JSON soubory + API dat
  - `json.load()`, `json.dump()`, filtrování strukturovaných dat

```python
import requests
odpoved = requests.get(
    "https://api.open-meteo.com/v1/forecast"
    "?latitude=50.07&longitude=14.42&current_weather=true"
)
data = odpoved.json()
print("Teplota v Praze:", data["current_weather"]["temperature"], "°C")
```

**Projekt: Datový průzkum** (4 h)
- Žáci stáhnou reálná data (počasí, kurzy, sporty) via API nebo CSV
- Zpracují statistiky v Pythonu, vizualizují (matplotlib)
- Prezentace 5 min: grafy na obrazovce, interpretace dat

---

### LISTOPAD–PROSINEC (cca 14 hodin)

**Celek 2 – Závěrečný projekt: zahájení** (8 h)
- Zadání a brainstorming: volné téma, musí řešit reálný problém
- Příklady úspěšných projektů:
  - Aplikace na správu kapesného (Python + soubory)
  - Web s recenzemi knih (HTML + CSS + JS)
  - Bot na analýzu sportovních výsledků (Python + API)
  - Automatizovaný deník počasí (Python + matplotlib)
- Postup: Výběr tématu → schválení → analýza + návrh → kódování

**Celek 4 – Informační společnost a AI** (4 h)
- Co je strojové učení: trénink na datech vs. naprogramovaná pravidla
- Demo: teachablemachine.withgoogle.com (trénink rozpoznávače gest)
- Bias v datech → bias v AI
- Autorská práva na kód: open source, GPL, MIT licence
- Kariéry v IT: programátor, datový analytik, UX designér, kybernetická bezpečnost

**Opakování a příprava na pololetí** (2 h)
- Písemka: JavaScript, Python (CSV, JSON, matplotlib)

---

### LEDEN–ÚNOR (cca 14 hodin)

**Celek 2 – Závěrečný projekt: vývoj** (12 h)
- H40: Analýza + návrh (schéma, pseudokód, datový model)
- H41–H44: Kódování – učitel konzultuje, poskytuje zpětnou vazbu
- H45: Testování a ladění
- H46: Dokumentace (README, komentáře, uživatelská příručka)

**Celek 3 – Kybernetická bezpečnost** (2 h)
- Typy útoků: phishing, malware, ransomware, **social engineering**
- Social engineering: manipulace lidí k prozrazení informací (demo: analýza phishingového e-mailu)
- Šifrování: symetrické vs. asymetrické (RSA princip), HTTPS
- Dvoufaktorová autentizace (2FA), správce hesel

---

### BŘEZEN–DUBEN (cca 12 hodin)

**Celek 2 – Závěrečný projekt: prezentace** (8 h)
- Každý žák/pár má 7 minut:
  - 3 min: demo (ukázka funkčnosti)
  - 2 min: kód (co bylo nejzajímavější)
  - 2 min: Q&A (spolužáci + učitel)

Hodnocení (veřejná rubrika):
| Kritérium | Body |
|---|---|
| Funkčnost (bez pádu, splňuje zadání) | 5 |
| Technická úroveň (funkce, soubory/CSV/API, matplotlib…) | 4 |
| Nápad a originalita | 3 |
| Dokumentace a čitelnost kódu | 3 |
| Prezentace | 3 |
| Odpovědi na otázky | 2 |
| **Max** | **20** |

**Celek 3 – Kybernetická bezpečnost** (pokračování, 4 h)
- Sítě a protokoly: OSI model přehled, TCP/IP, HTTP(S), DNS
- XSS (cross-site scripting) – základní pojem
- DevTools → Network tab: sledovat HTTP požadavky
- GDPR: co to je, jaká máme práva jako uživatelé i vývojáři

---

### KVĚTEN–ČERVEN (cca 10 hodin)

**Celek 5 – Reflexe a závěr** (4 h)
- Myšlenková mapa: „Co vím o informatice" vs. 6. ročník
- „Dopis budoucímu žákovi 6. ročníku" – co bys poradil/a?
  (Archivováno, předčítáno novým šestákům)

**Volitelná témata** (4 h, dle zájmu třídy)
- Option A: Pokročilý Python (pandas, data science)
- Option B: Mobilní vývoj (MIT App Inventor)
- Option C: Herní vývoj (Pygame základy)
- Option D: Kryptografie a šifry v Pythonu

**Závěrečné hodiny** (2 h)
- Kahoot: nejlepší otázky z celého ZŠ cyklu
- Diplomy za projekty, doporučení pro SŠ

---

## Klíčové dovednosti pro konec 9. ročníku

- [ ] Napsat a spustit Python program (input, if, for, funkce, soubory/CSV)
- [ ] Použít API k načtení reálných dat a vizualizovat je v matplotlib
- [ ] Analyzovat data v tabulkovém procesoru (COUNTIF, kontingenční tabulka)
- [ ] Vysvětlit strukturu HTTP komunikace a principy HTTPS
- [ ] Vytvořit jednoduchou HTML stránku s CSS a interaktivním JavaScriptem
- [ ] Rozpoznat phishing, social engineering a dezinformaci; vysvětlit GDPR základy

---

## Typické problémy žáků a prevence

| Problém | Prevence |
|---|---|
| Projekt příliš ambiciózní, nestihne se | Při schvalování tématu odhadni rozsah; doporučit MVP |
| Žák nedokáže vysvětlit zkopírovaný kód | Povinnost odevzdat s komentáři; ústní otázky při prezentaci |
| Chybí dokumentace (README) | Dokumentace je součástí hodnocení (3b); ukázat vzor |

---

## Doporučené zdroje pro učitele i žáky

| Zdroj | Obsah | URL |
|---|---|---|
| Thonny IDE | Python vývojové prostředí (ZŠ-friendly) | thonny.org |
| replit.com | Online Python prostředí bez instalace | replit.com |
| cs50.harvard.edu/x | Harvard kurz CS50 (zdarma, anglicky) | cs50.harvard.edu/x |
| edu.cz/informatika | Metodická podpora RVP Informatika (MŠMT) | edu.cz |
| imysleni.cz | Materiály k výpočetnímu myšlení pro ZŠ | imysleni.cz |
| umimeprogramovat.cz | Česky, cvičení pro Python | umimeprogramovat.cz |
| kaggle.com | Datasety a data science kurzy | kaggle.com |
| github.com | Správa kódu, portfolio | github.com |
| teachablemachine.withgoogle.com | AI bez kódu | teachablemachine.withgoogle.com |
| w3schools.com | HTML, CSS, Python reference | w3schools.com |

---

## Hodnocení projektů – kritéria

| Kritérium | Body |
|---|---|
| Program / stránka funguje správně (splňuje zadání) | 40 % |
| Kód / HTML je čitelný a komentovaný | 20 % |
| Projekt je originální / má vlastní přínos | 20 % |
| Prezentace a vysvětlení (žák rozumí, co napsal) | 20 % |

> ⚠️ Pokud žák nedokáže vysvětlit, jak jeho kód funguje, projekt pravděpodobně zkopíroval. Vždy se zeptat na aspoň 1–2 detailní otázky.
