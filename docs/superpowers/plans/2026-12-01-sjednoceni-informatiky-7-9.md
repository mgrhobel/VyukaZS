# Sjednocení struktury Informatiky 7.–9. ročníku Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development or superpowers:executing-plans.

**Goal:** Předělat navigaci, souborovou strukturu a testová místa Informatiky 7.–9. ročníku podle vzoru 6. ročníku bez ztráty existujícího obsahu.

**Architecture:** Původní vícesouborové přípravy a rozcestníky zůstanou jako historický obsah nebo se rozdělí podle jejich hodinových rozsahů. Každý povinný H1–H35 dostane samostatný soubor; H36–H70 zůstane rozšířením. Sekvence a tematické plány budou jedinou navigací.

**Tech Stack:** Markdown, existující ŠVP/RVP zdroje, Git, ruční obsahová a odkazová kontrola.

**Spec:** [návrh sjednocení](<../../superpowers/specs/2026-12-01-sjednoceni-informatiky-7-9-design.md>)

## Global Constraints

- Piš česky.
- V 7.–9. ročníku používej `HNN - ` pro hodinové přípravy.
- Každá hodina H1–H35 má vlastní soubor a vlastní pozorovatelný cíl.
- Každá příprava musí mít časování, RVP vazbu, motivaci, aktivitu, procvičení, ověření cíle, SVP, rozšíření a reflexi.
- Používej konkrétní čísla, `UČ/SÚ/DÚ/TP` a citaci `SÚ str. X, č. Y–Z`; neověřené vydání označ jako orientační.
- Zachovávej historické názvy jako `v1`; novější varianty označ jako `v2`.
- Testové zadání a klíč jsou ve stejném souboru.
- RVP_2027 je pouze nezávazný model.
- 5. ročník neuvádět jako upravený bez zdrojové složky.

## Review Focus

1. Testování: čtvrtletní test nesmí být ponechaný na konci roku. Ověření: T1–T4 jsou přiřazeny čtyřem jasným H.
2. Časování: součet časů musí být 45 minut u běžné hodiny a 30 minut u čtvrtletního testu. Ověření: součty řádků v H9/H18/H27/H35 i odpovídajících ročníkových ekvivalentech.
3. Varianty: v2 nesmí skrýt nebo přepsat historický obsah v1. Ověření: oba soubory existují a sekvence odkazuje na novější v2.
4. Odkazy: starý nebo přesunutý název nesmí vést na neexistující cíle. Ověření: `rg` po typickém vzoru T1/T2/T3/T4 a ruční kontrola existujících cílových cest.
5. RVP: běžné téma nesmí být označeno jako povinný výstup bez konkrétního kódu. Ověření: každý povinný soubor obsahuje ověřený kód z RVP.

---

### Task 1: Inventarizace a mapování 7. ročníku

**Files:**
- Modify: `Informatika/ZŠ/7. ročník/00 - Sekvence hodin.md`
- Modify: `Informatika/ZŠ/7. ročník/00 - Tematický plán.md`
- Modify: `Informatika/ZŠ/7. ročník/00 - Testy a projekty/7. ročník - Projekty a testy.md`

- [ ] **Step 1:** Pro každé H1–H35 vytvořit nebo doplnit řádek sekvence s názvem, tematickou složkou a cílovým souborem.
- [ ] **Step 2:** Srovnat rozměry původních rozsahů H1–H10, H11–H12, H14, H17–H19, H20–H25, H26–H31 a H33–H35 s existujícími soubory.
- [ ] **Step 3:** Rozdělit vícesouborové přípravy tak, aby každé povinné H mělo vlastní soubor.
- [ ] **Step 4:** Rozvrhnout T1, T2 a volitelný T3 na H16, H32 a H69; přesunout projekt H33–H35 k projektové složce.
- [ ] **Step 5:** Ručně ověřit H1–H35, RVP kódy, body testů a 45minutové časy.

### Task 2: Inventarizace a mapování 8. ročníku

**Files:**
- Modify: `Informatika/ZŠ/8. ročník/00 - Sekvence hodin.md`
- Modify: `Informatika/ZŠ/8. ročník/00 - Tematický plán.md`
- Modify: `Informatika/ZŠ/8. ročník/00 - Testy a projekty/8. ročník - Projekty a testy.md`

- [ ] **Step 1:** Pro každé H1–H35 vytvořit nebo doplnit řádek sekvence s názvem, tematickou složkou a cílovým souborem.
- [ ] **Step 2:** Srovnat původní rozsahy evidence, tabulky, fotografie, Micro:bitu a projektů s existujícími H1–H35.
- [ ] **Step 3:** Každé povinné H oddělit na vlastní soubor; historické a alternativní verze zachovat jako v1/v2.
- [ ] **Step 4:** Rozvrhnout T1 na H21 a T2 na H34; H27–H30 vyčlenit jako fotografický projekt.
- [ ] **Step 5:** Ručně ověřit H1–H35, evidence 12 záznamů, fotografický projekt a časování testů.

### Task 3: Inventarizace a mapování 9. ročníku

**Files:**
- Modify: `Informatika/ZŠ/9. ročník/00 - Sekvence hodin.md`
- Modify: `Informatika/ZŠ/9. ročník/00 - Tematický plán.md`
- Modify: `Informatika/ZŠ/9. ročník/00 - Testy a projekty/9. ročník - Projekty a testy.md`

- [ ] **Step 1:** Pro každé H1–H35 vytvořit nebo doplnit řádek sekvence s názvem, tematickou složkou a cílovým souborem.
- [ ] **Step 2:** Srovnat původní rozsahy sítí, bezpečnosti, 3D modelu, algoritmizace a závěrečného projektu.
- [ ] **Step 3:** Každé povinné H oddělit na vlastní soubor; u 3D modelu zachovat H27–H31 jako povinnou přípravu a tisk jako rozšíření.
- [ ] **Step 4:** Rozvrhnout T1 na H10 a T2 na H34; T3 ponechat pouze jako rozšíření H68.
- [ ] **Step 5:** Ručně ověřit rozměry 40×20×5 mm, formát exportu, bezpečnostní testy a 45minutové časy.

### Task 4: Rozšíření H36–H70 a testová místa

**Files:**
- Modify: všechny existující soubory rozšíření 7.–9. ročníku
- Modify: příslušné rozcestníky testů/projektů

- [ ] **Step 1:** Do příslušných souborů a sekvencí doplnit označení „rozšíření“, pokud není potvrzené povinné ŠVP rozvržení.
- [ ] **Step 2:** Pojmenovat testy T3 pouze jako rozšířující a odlišit je od čtvrtletních testů povinného jádra.
- [ ] **Step 3:** Projekty 7.–9. ročníku přesunout do nejbližší tematické složky nebo do `00 - Testy a projekty`.
- [ ] **Step 4:** U projektů zachovat zadání a rubriku ve stejném souboru.
- [ ] **Step 5:** Pro H36–H70 nepřidávat povinnou hodinu ani povinný test bez zdroje ve ŠVP.

### Task 5: Propojení, kontrola a závěrečná oprava

**Files:**
- Modify: `Informatika/ZŠ/README.md`
- Modify: třikrát `00 - Sekvence hodin.md`
- Modify: dvě až tři souhrnné sekvence testů/projektů

- [ ] **Step 1:** Aktualizovat README u 7.–9. ročníku a klasifikaci tematických složek.
- [ ] **Step 2:** Spustit výpis souborů a ověřit, že všechny cesty z sekvencí existují.
- [ ] **Step 3:** Spustit `rg` na zastaralé vazby T1/T2/T3/T4 a opravit pouze vazby související s touto změnou.
- [ ] **Step 4:** Ručně provést dva průchody: kompletnost časů/návaznost RVP; klíče/bodování/a odkazy.
- [ ] **Step 5:** Spustit `git diff --check`; výsledek označit a nezahajovat kompilaci ani software testy.
