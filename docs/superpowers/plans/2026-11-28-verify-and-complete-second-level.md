# Verify and Complete Second-Level Curriculum Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Dokončit ověření a doplnění příprav pro 2. stupeň tak, aby každý potvrzený chybějící povinný výstup měl vlastní přípravu nebo byla absence výslovně označena jako rozšiřující.

**Architecture:** Nejprve opravit chybná číslování a vazby stávajících dokumentů, poté přidat malé samostatné přípravy pro zjištěné mezery informatiky a matematiky. Aktualizovat oba README přehledy a provést dva ruční kontrolní průchody.

**Tech Stack:** České Markdown přípravy, RVP ZV 2023, tematické plány/sekvence, ŠVP/SVP materiály.

**Spec:** [předchozí ověřovací závěr z konverzace](C:\Users\admin\.copilot\session-state\2a5d5ac8-b49b-45a4-9d6e-ac0c82fd015d\files\plan-opravy-priprav.md)

## Global Constraints

- Piš česky.
- Nevytvářej zkompilovatelný ani spustitelný software a nepouštěj automatické testy.
- Ověřuj konkrétní RVP výstup; téma samo není důkazem vazby.
- Každá příprava musí mít pozorovatelný cíl, RVP vazbu nebo označení rozšíření, časování, motivaci, aktivitu, procvičení, ověření cíle, SVP diferenciaci, rozšíření a reflexi.
- Používej konkrétní čísla, SÚ pouze s potvrzeným vydáním nebo orientační zadání přímo v textu.
- Zachovej cizí rozpracované změny; bez commitu/push.

## Review Focus

- Rozbité číslování H: zkontrolovat každý nový název přípravy proti sekvenci daného ročníku.
- Neověřená RVP vazba: nepřidělovat výstup pouze podle tématu.
- Přesah do SŠ: SQL, databázový návrh, pokročilé Python koncepty označit jako rozšíření.
- Neúplná diferenciace: SVP i nadaní musí mít konkrétní postup nebo výstup.
- Neúplné ověření: každá příprava musí mít konkrétní vstup, očekávaný výstup a reflexi.

---

### Task 1: Opravit číslování stávajících příprav

**Files:**
- Modify: `Matematika/Přípravy na hodinu/01 - Znaky dělitelnosti (6. ročník).md`
- Modify: `Matematika/Přípravy na hodinu/02 - Procenta výpočet základu (7. ročník).md`
- Modify: `Matematika/Přípravy na hodinu/03 - Lineární funkce graf (8. ročník).md`
- Modify: `Informatika/Přípravy na hodinu/05 - Kódování dat a binární soustava (6. ročník).md`
- Modify: `Informatika/Přípravy na hodinu/06 - Hardware a software (7. ročník).md`
- Modify or rename: `Informatika/Přípravy na hodinu/22 - H5 Základy Pythonu — proměnné a vstup.md`

- [ ] **Step 1:** V matematických přípravách nahradit H21–H21/H19/H12 nesprávnými odkazy skutečnými hodnotami z sekvencí:
  - znaky dělitelnosti: H6–H8;
  - procenta výpočet základu: H16;
  - lineární funkce graf: H9–H16.
- [ ] **Step 2:** V informatických přípravách odstranit nesprávné pevné H36 a H4–H5 nebo nahradit přesným označením bloků H0a–H0c/H37.
- [ ] **Step 3:** Soubor 22 přejmenovat na `22 - Základy Pythonu — proměnné a vstup.md` a v README i souboru odstranit tvrzení o H5.
- [ ] **Step 4:** Ručně ověřit, že každé dvouciferné pořadové číslo přípravy je jedinečné a H označení odpovídá aktuální sekvenci.

### Task 2: Doplnit povinnou informatikovou přípravu evidence dat

**Files:**
- Create: `Informatika/Přípravy na hodinu/23 - Návrh a ověřování evidence dat (8. ročník).md`
- Modify: `Informatika/Přípravy na hodinu/README.md`

- [ ] **Step 1:** Vytvořit 45minutovou přípravu s cíli I-9-3-03 a I-9-3-04.
- [ ] **Step 2:** Použít pouze fiktivní data; témata: struktura tabulky, typy dat, pravidla záznamů, filtrování, kontrola správnosti, testování a úprava požadavků.
- [ ] **Step 3:** Nepoužívat SQL jako povinný nástroj; učivo realizovat v Excelu/Calc nebo na papíře.
- [ ] **Step 4:** Přidat konkrétní příklad 12 žáků ve 2 kategoriích a očekávané záznamy bez osobních údajů.
- [ ] **Step 5:** Doplnit čas, SVP podporu, rozšíření, dva odlišné chybné záznamy k opravě, uložení a reflexi.

### Task 3: Doplnit přípravu porovnávání a ladění algoritmu

**Files:**
- Create: `Informatika/Přípravy na hodinu/24 - Porovnání a ladění algoritmu (7. ročník).md`
- Modify: `Informatika/Přípravy na hodinu/README.md`

- [ ] **Step 1:** Vytvořit 45minutovou přípravu s výstupem I-9-2-03.
- [ ] **Step 2:** Porovnat dvě přehledné řešení pro hledání největšího čísla v seznamu: jednosměrné projití a použití vestavěné funkce/max; žáci zdůvodní rozdíl.
- [ ] **Step 3:** Upravit daný algoritmus pro třídění čísel od nejmenšího a ověřit správnost změnou vstupů.
- [ ] **Step 4:** Přidat konkrétní vstupy `[7, 2, 12, 12, -1]` a očekávané výstupy.
- [ ] **Step 5:** Zahrnout SVP vzor algoritmu po krocích a nadanému žákovi variantu s duplicitami a prázdným seznamem.

### Task 4: Doplnit přípravu typických závad a chybových stavů

**Files:**
- Create: `Informatika/Přípravy na hodinu/25 - Typické závady digitálních zařízení (9. ročník).md`
- Modify: `Informatika/Přípravy na hodinu/README.md`

- [ ] **Step 1:** Vytvořit 45minutovou přípravu s výstupem I-9-4-04.
- [ ] **Step 2:** Použít bezpečnou diagnostickou sekvenci: pozorování → jednoduchá kontrola → změna jednoho nastavení → ověření → pomoc dospělé osoba/správce.
- [ ] **Step 3:** Pokrýt bez odezvy nereagující aplikaci, nefungující síťové připojení a špatný výstup programu.
- [ ] **Step 4:** Nespouštět přepisy nastavení zařízení bez potvrzení školy; offline varianta musí fungovat na papíře nebo ve simulovaném pracovním listu.
- [ ] **Step 5:** Přidat konkrétní zadání pro 3 případové studie a kontrolní checklist.

### Task 5: Zpřesnit programovací přípravu 22

**Files:**
- Rename: `Informatika/Přípravy na hodinu/22 - H5 Základy Pythonu — proměnné a vstup.md` → `Informatika/Přípravy na hodinu/22 - Základy Pythonu — proměnné a vstup.md`
- Modify: `Informatika/Přípravy na hodinu/22 - Základy Pythonu — proměnné a vstup.md`
- Modify: `Informatika/Přípravy na hodinu/README.md`

- [ ] **Step 1:** Vytvořit jasný RVP kontext: základní proměnný vstup může rozvíjet I-9-2-05/I-9-2-06, ale není samostatně povinným blokem Pythonu.
- [ ] **Step 2:** Sjednotit cíle na konkrétní vstup 7 a 4, výstup součtu 11, průměru 5.5 a opravu nesprávného textového vstupu.
- [ ] **Step 3:** Přesunout DOMÁCÍ ÚKOL mimo učební čas a zachovat přesné součty 0–5, 5–15, 15–40, 40–43, 43–45 minut.
- [ ] **Step 4:** Přidat minimálně jeden konkrétní nápad na SVP a nadaný output.
- [ ] **Step 5:** Nahradit příliš obecné formulace „školní postup“ konkrétními názvy `D1_soucet_JMENO.py` a `Informatika/D1`.

### Task 6: Doplnit konstrukční přípravy matematiky

**Files:**
- Create: `Matematika/Přípravy na hodinu/23 - Středová souměrnost (8. ročník).md`
- Create: `Matematika/Přípravy na hodinu/24 - Množiny bodů dané vlastnosti (8. ročník).md`
- Create: `Matematika/Přípravy na hodinu/25 - Zobrazení těles v rovině (9. ročník).md`
- Create: `Matematika/Přípravy na hodinu/26 - Kombinační a logické úlohy (9. ročník).md`
- Modify: `Matematika/Přípravy na hodinu/README.md` only if it exists; otherwise add no README change.

- [ ] **Step 1:** Přidat středovou souměrnost s cílem M-9-3-08, konkrétními body A=[2,1], S=[0,0] a výsledkem A'=[-2,-1].
- [ ] **Step 2:** Přidat konstrukci osy úsečky a osy úhlu s cílem M-9-3-05/M-9-3-06 a Thaletovu kružnici jako konkrétní rozšíření.
- [ ] **Step 3:** Přidat načrtnutí kvádru a válce se zobrazenými viditelnými hraničními prvky; M-9-3-12 a M-9-3-11, nikoli jen výpočty.
- [ ] **Step 4:** Přidat ZŠ kombinační úlohu bez permutací/vzorů SŠ: 3 cesty A/B/C a 2 jídla 1/2, určený počet 6 cestových kombinací a jedna chybná řešení k opravě.
- [ ] **Step 5:** Každé nové přípravě dát 45 minut, konkrétní pomůcky, postup, SVP, nadaný rozšiřující úkol a reflexi.

### Task 7: Finální ruční kontrola

**Files:**
- Verify: všechny upravené a nové soubory příprav

- [ ] **Step 1:** Projít textový průchod 1: názvy souborů, H číslování, RVP kódy, časy, konkrétní čísla, jednotky a DÚ.
- [ ] **Step 2:** Projít průchod 2 jako nový odborný učitel bez znalosti původního auditu.
- [ ] **Step 3:** Spustit pouze `git diff --check` a `git --no-pager diff --stat`; nepouštět buildy ani testy.
- [ ] **Step 4:** Ve výstupu uvést `Pass N: Found X | Resolved Y | Remaining Z`.

## Realizace

- [x] Opraveny H odkazy ve 3 matematických přípravách.
- [x] Opraveny H odkazy ve 2 informatických přípravách.
- [x] Přejmenovaná a zpřesněná příprava 22.
- [x] Přidána příprava evidence dat 23.
- [x] Přidána příprava porovnávání algoritmu 24.
- [x] Přidána příprava typických závad 25.
- [x] Přidány matematické přípravy 23–26.
- [x] Přesunuty starší matematické soubory 27–28 kvůli jedinečným prefixům.
- [x] Provedena ruční kontrola nových a upravených souborů.
