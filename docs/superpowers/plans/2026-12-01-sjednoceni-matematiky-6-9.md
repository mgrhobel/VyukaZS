# Ujednocení struktury Matematika 6.–9. ročníku Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Sjednotit Matematiku ZŠ 6.–9. ročníku na vlastní přípravy H1–Hxx, návodně propojené sekvence, tematické složky a rozložené testy podle stejného vzoru jako Informatika.

**Architecture:** Zachovat existující tematické složky a historické soubory jako zdroj obsahu. Přidat vlastní soubor pro každou hodinu povinného jádra, přejmenovat vícesouborové materiály na konkrétní H a při shodě názvů používat varianty v1/v2. Testy přiřadit k jednomu vlastnímu souboru H a klíč ponechat ve stejném souboru.

**Tech Stack:** Markdown, Git, RVP ZV 2023, školní M_osnovy.md / ŠVP, šablona matematických příprav.

**Spec:** uživatelský požadavek na stejný vzor jako u Informatiky ZŠ; [Matematika/AGENTS.md](../../../Matematika/AGENTS.md)

## Global Constraints

- Součástí každé přípravy jsou cílový výstup, RVP vazba, časování, ÚVOD → VÝKLAD → PROCVIČENÍ → SHRNUTÍ → DÚ, ověření cíle, SVP, rozšíření a reflexe.
- Každý příklad musí mít ověřený výsledek, jednotky a případně zkoušku.
- Doplňkový SÚ odkaz je orientační, pokud vydání není ověřeno.
- RVP_2027/ není závazný zdroj.
- Historické přípravy se nesmějí mazat ani nahrazovat bez zachování jejich obsahu jako alternativy nebo zdroje.
- Při vícehodinovém souboru vytvořit samostatné soubory podle konkrétních H.
- Stejné nové názvy mají varianty v1/v2; v2 je novější.
- U 9. ročníku CERMAT formát (50 b, bez kalkulačky) pouze u JPZ testu.
- Vše hodnotit ručními kontrolami; nepoužívat kompilaci ani automatické softwarové testy.

## Review Focus

- Kontrola počtu H: přesný součet 175, 155, 140, 140; ověří sekvence a tematické plány.
- Kontrola vazeb: každý soubor jádra musí mít konkrétní RVP nebo být označen jako rozšíření.
- Kontrola testů: T1–T6/T1–T5/T1–T5/T1–T9 jsou ve správné hodině a klíč je ve stejném souboru.
- Kontrola výsledků: všechny konkrétní čísla, jednotky, kořeny, převody a slovní úlohy mají ručně ověřený výsledek.
- Kontrola cizích změn: zachovat nové a upravené soubory Informatiky i ostatní rozpracované změny.

---

### Úkol 1: Zamknout návrh Matematických sekvencí

**Soubory:**
- Upravit: `Matematika/ZŠ/6. ročník/00 - Sekvence hodin.md`
- Upravit: `Matematika/ZŠ/7. ročník/00 - Sekvence hodin.md`
- Upravit: `Matematika/ZŠ/8. ročník/00 - Sekvence hodin.md`
- Upravit: `Matematika/ZŠ/9. ročník/00 - Sekvence hodin.md`

- [ ] **Krok 1:** U každého ročníku přidat do sekvence jednoznačný odkaz na samostatný soubor každé H.
- [ ] **Krok 2:** U testů přidat odkaz přímo na vlastní soubor testované H nebo na soubor testu ve stejné tematické složce.
- [ ] **Krok 3:** Označit rozšíření mimo povinné jádro a nepřidávat nové povinné H bez potvrzeného ŠVP výstupu.
- [ ] **Krok 4:** Ručně ověřit, že sekvence obsahuje přesně všechny H daného ročníku a žádnou duplicitu.

### Úkol 2: Rozdělit a pojmenovat přípravy 6. ročníku

**Soubory:**
- Upravit: všechny tematické složky a soubory H6.
- Zachovat: `01 - Ověření H1–H175 – doplněk k sekvenci.md`

- [ ] **Krok 1:** Pro H1–H175 vytvořit samostatný soubor s názvem `H<NN> - <téma>.md`.
- [ ] **Krok 2:** Vícehodinové historické soubory rozdělit podle jejich skutečných H a zachovat původní obsah jako zdroj nebo variantu.
- [ ] **Krok 3:** T1–T6 přesunout k jejich H12, H38, H64, H98, H134 a H172.
- [ ] **Krok 4:** Ručně ověřit dva průchody výsledků, jednotek a návaznosti témat H1–H175.

### Úkol 3: Rozdělit a pojmenovat přípravy 7. ročníku

**Soubory:**
- Upravit: všechny tematické složky a soubory H7.
- Zachovat: `01 - Ověření H1–H155 – doplněk k sekvenci.md`

- [ ] **Krok 1:** Pro H1–H155 vytvořit samostatný soubor H.
- [ ] **Krok 2:** Ponechat materiály lineárních rovnic, Pythagorovy věty, kruhu/kružnice, jehlanu a statistiky pouze jako rozšíření.
- [ ] **Krok 3:** T1–T5 přiřadit k H24, H40, H62, H108 a H152.
- [ ] **Krok 4:** Ručně ověřit poměry, procenta, konstrukce, hranoly a závěrečné výsledky.

### Úkol 4: Rozdělit a pojmenovat přípravy 8. ročníku

**Soubory:**
- Upravit: všechny tematické složky a soubory H8.

- [ ] **Krok 1:** Pro H1–H140 vytvořit samostatný soubor H.
- [ ] **Krok 2:** Zachovat přesahy lineárních funkcí, soustav, kužele, koule a statistiky jako rozšíření.
- [ ] **Krok 3:** T1–T5 přiřadit k H23–H24, H41–H42, H61–H62, H107–H108 a H136–H137.
- [ ] **Krok 4:** Ručně ověřit mocniny, odmocniny, mnohočleny, rovnice, kruh a válec.

### Úkol 5: Rozdělit a pojmenovat přípravy 9. ročníku

**Soubory:**
- Upravit: všechny tematické složky a soubory H9.
- Zachovat: `01 - Ověření H1–H140 – doplněk k sekvenci.md`

- [ ] **Krok 1:** Pro H1–H140 vytvořit samostatný soubor H.
- [ ] **Krok 2:** T1–T9 a JPZ T8 přiřadit k H16, H36, H53, H76, H89, H111, H124, H131 a H139.
- [ ] **Krok 3:** CERMAT 50 b, 70 min a bez kalkulačky ponechat pouze u T8/JPZ H131.
- [ ] **Krok 4:** Ručně ověřit podmínky lomených výrazů, soustavy, funkce, statistiku, tělesa a konstrukční diskusi.

### Úkol 6: Aktualizovat tematické plány a mapy

**Soubory:**
- Upravit: tematické plány všech ročníků.
- Upravit: `Matematika/ZŠ/00 - Mapa návaznosti ročníků.md`
- Upravit: `Matematika/ZŠ/00 - Přehled a plán.md`

- [ ] **Krok 1:** Přiřadit názvy složek k první nové hodině každého tématu.
- [ ] **Krok 2:** Přidat testové a projektové rozcestníky k odpovídajícím tematickým složkám.
- [ ] **Krok 3:** Aktualizovat stav otevřených materiálů, rozšíření a ověřené citace.
- [ ] **Krok 4:** Ručně ověřit odkazy na existující soubory a přesný součet H.

### Úkol 7: Finální ruční kontrola

- [ ] **Krok 1:** Spustit čitelnou kontrolu bez softwarového testu: každý řádek sekvence má existující odkaz.
- [ ] **Krok 2:** Pro každý test ověřit bodové maximum, čas, zadání, klíč a SVP.
- [ ] **Krok 3:** Pro každou přípravu ověřit záhlaví, časování, ÚVOD → VÝKLAD → PROCVIČENÍ → SHRNUTÍ → DÚ, RVP vazbu, SVP, rozšíření a reflexi.
- [ ] **Krok 4:** Spustit `git diff --check` a neprovádět commity, merge ani push bez samostatného rozhodnutí uživatele.
- [ ] **Krok 5:** Výsledek zapsat ve tvaru `Pass N: Found X | Resolved Y | Remaining Z`.
